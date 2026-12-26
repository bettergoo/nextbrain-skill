#!/usr/bin/env python3
"""NextBrain single-step capture script (stdlib only).

Appends a note entry to today's inbox or diary (YYMM/YYYY-MM-DD.md, compatible
with existing flat files), optionally copying and embedding local images with
Obsidian thumbnail width syntax, and verifies written files in one invocation.
"""

from __future__ import annotations

import argparse
import json
import os
import re
import shutil
import sys
from datetime import datetime
from pathlib import Path
from typing import Any

try:
    from zoneinfo import ZoneInfo
except ImportError:  # pragma: no cover
    ZoneInfo = None  # type: ignore[assignment]


DEFAULT_IMAGE_WIDTH = 240
DEFAULT_ATTACHMENT_DIR = "99-Attaches"
KNOWN_ATTACHMENT_DIRS = (
    "99-Attaches",
    "99 附件",
    "Attachments",
    "attachments",
    "assets",
)
TARGET_DIRS = {
    "inbox": ("01 收件箱", "收件箱"),
    "diary": ("02 日记", "日记"),
}
ILLEGAL_FILENAME_RE = re.compile(r'[\\/:*?"<>|\r\n\t]+')
MULTI_DASH_RE = re.compile(r'-{2,}')
YYYY_MM_RE = re.compile(r'^\d{4}-\d{2}$')
YYMM_RE = re.compile(r'^\d{4}$')
DATE_RE = re.compile(r'^\d{4}-\d{2}-\d{2}$')


class CaptureError(Exception):
    def __init__(self, code: str, message: str) -> None:
        super().__init__(message)
        self.code = code
        self.message = message


def _config_path() -> Path:
    home = os.environ.get("HOME") or os.environ.get("USERPROFILE")
    base = Path(home) if home else Path.home()
    return base / ".nextbrain" / "config.json"


def _load_config() -> dict[str, Any]:
    cfg_path = _config_path()
    if not cfg_path.exists():
        return {}
    try:
        data = json.loads(cfg_path.read_text(encoding="utf-8"))
    except Exception as exc:
        raise CaptureError("INVALID_CONFIG", f"配置文件无法解析: {cfg_path} ({exc})") from exc
    if not isinstance(data, dict):
        raise CaptureError("INVALID_CONFIG", f"配置文件根节点必须为对象: {cfg_path}")
    return data


def _resolve_vault(explicit_vault: str | None, config: dict[str, Any]) -> Path:
    raw = explicit_vault or os.environ.get("NEXTBRAIN_VAULT") or config.get("vault")
    if not raw or not isinstance(raw, str):
        raise CaptureError(
            "VAULT_NOT_CONFIGURED",
            "未找到可用的笔记库配置（请先初始化，或通过 --vault / NEXTBRAIN_VAULT 指定）。",
        )
    vault = Path(os.path.expanduser(raw)).resolve()
    if not vault.exists() or not vault.is_dir():
        raise CaptureError("VAULT_NOT_FOUND", f"笔记库目录不存在或不是目录: {vault}")
    return vault


def _resolve_date(date_str: str | None, config: dict[str, Any]) -> str:
    if date_str:
        if not DATE_RE.match(date_str):
            raise CaptureError("INVALID_DATE", f"日期格式必须为 YYYY-MM-DD: {date_str}")
        try:
            datetime.strptime(date_str, "%Y-%m-%d")
        except ValueError as exc:
            raise CaptureError("INVALID_DATE", f"无效日期: {date_str}") from exc
        return date_str
    tz_name = config.get("timeZone")
    if tz_name and isinstance(tz_name, str) and ZoneInfo is not None:
        try:
            return datetime.now(ZoneInfo(tz_name)).strftime("%Y-%m-%d")
        except Exception:
            pass
    return datetime.now().astimezone().strftime("%Y-%m-%d")


def _resolve_note_path(vault: Path, target: str, date_str: str) -> Path:
    if target not in TARGET_DIRS:
        raise CaptureError("INVALID_TARGET", f"不支持的目标类型: {target}（可选 inbox / diary）")
    dir_name, _ = TARGET_DIRS[target]
    base_dir = vault / dir_name
    flat_path = base_dir / f"{date_str}.md"
    if flat_path.exists():
        return flat_path

    yyyy_mm = date_str[:7]
    yymm = date_str[2:4] + date_str[5:7]
    yymm_path = base_dir / yymm / f"{date_str}.md"
    yyyy_mm_path = base_dir / yyyy_mm / f"{date_str}.md"
    if yymm_path.exists():
        return yymm_path
    if yyyy_mm_path.exists():
        return yyyy_mm_path

    # Adapt to an existing YYYY-MM convention if present and no YYMM dirs exist.
    if base_dir.exists() and base_dir.is_dir():
        subdirs = [p.name for p in base_dir.iterdir() if p.is_dir()]
        has_yymm = any(YYMM_RE.match(name) for name in subdirs)
        has_yyyy_mm = any(YYYY_MM_RE.match(name) for name in subdirs)
        if has_yyyy_mm and not has_yymm:
            return yyyy_mm_path

    return yymm_path


def _resolve_attachment_dir(vault: Path, explicit_dir: str | None, config: dict[str, Any]) -> str:
    configured = explicit_dir or config.get("attachmentDir")
    if configured and isinstance(configured, str):
        cleaned = configured.strip().strip("/\\")
        if cleaned:
            candidate = (vault / cleaned).resolve()
            try:
                candidate.relative_to(vault)
            except ValueError as exc:
                raise CaptureError("INVALID_ATTACHMENT_DIR", f"附件目录不能超出笔记库范围: {configured}") from exc
            return Path(cleaned).as_posix()
    for name in KNOWN_ATTACHMENT_DIRS:
        if (vault / name).is_dir():
            return name
    return DEFAULT_ATTACHMENT_DIR


def _sanitize_slug(text: str, fallback: str = "image") -> str:
    cleaned = ILLEGAL_FILENAME_RE.sub("-", text.strip())
    cleaned = re.sub(r"\s+", "-", cleaned)
    cleaned = MULTI_DASH_RE.sub("-", cleaned).strip("-. ")
    if not cleaned:
        return fallback
    return cleaned[:48].rstrip("-. ") or fallback


def _resolve_image_width(explicit_width: Any, config: dict[str, Any]) -> int:
    raw = explicit_width if explicit_width is not None else config.get("imageWidth", DEFAULT_IMAGE_WIDTH)
    try:
        width = int(raw)
    except (TypeError, ValueError) as exc:
        raise CaptureError("INVALID_IMAGE_WIDTH", f"无效的图片宽度: {raw}") from exc
    if width <= 0:
        raise CaptureError("INVALID_IMAGE_WIDTH", f"图片宽度必须为正整数: {width}")
    return width


def _prepare_images(
    vault: Path,
    attach_rel_dir: str,
    date_str: str,
    images: list[dict[str, Any]],
    default_width: int,
) -> list[dict[str, Any]]:
    if not images:
        return []
    attach_dir = (vault / attach_rel_dir).resolve()
    results: list[dict[str, Any]] = []

    # Validate all sources before creating/copying anything.
    validated: list[tuple[Path, str, int]] = []
    for idx, item in enumerate(images, start=1):
        src_raw = item.get("src") or item.get("path")
        if not src_raw or not isinstance(src_raw, str):
            raise CaptureError("INVALID_IMAGE", f"第 {idx} 张图片缺少路径")
        src = Path(os.path.expanduser(src_raw)).resolve()
        if not src.exists() or not src.is_file():
            raise CaptureError("IMAGE_NOT_FOUND", f"源图片不存在或不可读: {src}")
        if src.stat().st_size <= 0:
            raise CaptureError("EMPTY_IMAGE", f"源图片为空文件: {src}")
        topic = item.get("topic") or item.get("name") or src.stem
        width = _resolve_image_width(item.get("width"), {"imageWidth": default_width})
        validated.append((src, str(topic), width))

    attach_dir.mkdir(parents=True, exist_ok=True)

    # Count identical topics in the same batch to add -01/-02 cleanly.
    slugs = [_sanitize_slug(topic, src.stem or "image") for src, topic, _ in validated]
    slug_totals: dict[str, int] = {}
    for slug in slugs:
        slug_totals[slug] = slug_totals.get(slug, 0) + 1
    slug_seen: dict[str, int] = {}

    for (src, _topic, width), slug in zip(validated, slugs):
        # If already inside the vault's attachment directory, reuse in place.
        reused = False
        try:
            rel_inside = src.relative_to(attach_dir)
            dest = src
            rel_path = (Path(attach_rel_dir) / rel_inside).as_posix()
            reused = True
        except ValueError:
            ext = src.suffix or ".png"
            slug_seen[slug] = slug_seen.get(slug, 0) + 1
            if slug_totals[slug] > 1:
                base_name = f"{date_str}-{slug}-{slug_seen[slug]:02d}"
            else:
                base_name = f"{date_str}-{slug}"
            dest = attach_dir / f"{base_name}{ext}"
            counter = 2
            while dest.exists():
                dest = attach_dir / f"{base_name}-{counter:02d}{ext}"
                counter += 1
            shutil.copy2(src, dest)
            rel_path = (Path(attach_rel_dir) / dest.name).as_posix()

        if not dest.exists() or dest.stat().st_size <= 0:
            raise CaptureError("IMAGE_VERIFY_FAILED", f"附件写入校验失败: {dest}")

        embed = f"![[{rel_path}|{width}]]"
        results.append({
            "path": str(dest),
            "rel_path": rel_path,
            "embed": embed,
            "size": dest.stat().st_size,
            "reused": reused,
            "source": str(src),
        })
    return results


def _inject_embeds(entry: str, attachments: list[dict[str, Any]]) -> str:
    if not attachments:
        return entry
    result = entry
    replaced_any = False
    for idx, att in enumerate(attachments, start=1):
        token = f"{{{{IMAGE_{idx}}}}}"
        if token in result:
            result = result.replace(token, att["embed"])
            replaced_any = True
    if "{{IMAGES}}" in result:
        block = "\n".join(att["embed"] for att in attachments)
        result = result.replace("{{IMAGES}}", block)
        replaced_any = True
    if not replaced_any:
        missing = [att["embed"] for att in attachments if att["embed"] not in result]
        if missing:
            lines = ["- 原图："] + [f"  {e}" for e in missing]
            result = result.rstrip() + "\n" + "\n".join(lines)
    return result


def run_capture(payload: dict[str, Any]) -> dict[str, Any]:
    config = _load_config()
    vault = _resolve_vault(payload.get("vault"), config)
    target = str(payload.get("target") or "inbox").strip().lower()
    date_str = _resolve_date(payload.get("date"), config)
    entry_raw = payload.get("entry")
    if not entry_raw or not isinstance(entry_raw, str) or not entry_raw.strip():
        raise CaptureError("EMPTY_ENTRY", "entry 不能为空")
    entry = entry_raw.strip()

    note_path = _resolve_note_path(vault, target, date_str)
    existed_before = note_path.exists()
    existing_text = note_path.read_text(encoding="utf-8") if existed_before else ""

    raw_images = payload.get("images") or []
    if not isinstance(raw_images, list):
        raise CaptureError("INVALID_IMAGE", "images 必须为数组")
    allow_duplicate = bool(payload.get("allow_duplicate", False))

    # Check text-only duplicate BEFORE copying any images to avoid orphan files.
    if existed_before and not allow_duplicate and not raw_images and entry in existing_text:
        return {
            "ok": True,
            "status": "duplicate_skipped",
            "vault": str(vault),
            "note_path": str(note_path),
            "note_rel_path": note_path.relative_to(vault).as_posix(),
            "attachments": [],
        }

    default_width = _resolve_image_width(payload.get("image_width"), config)
    attachments: list[dict[str, Any]] = []
    if raw_images:
        attach_rel_dir = _resolve_attachment_dir(vault, payload.get("attachment_dir"), config)
        attachments = _prepare_images(vault, attach_rel_dir, date_str, raw_images, default_width)

    final_entry = _inject_embeds(entry, attachments)

    if existed_before and not allow_duplicate and final_entry in existing_text:
        return {
            "ok": True,
            "status": "duplicate_skipped",
            "vault": str(vault),
            "note_path": str(note_path),
            "note_rel_path": note_path.relative_to(vault).as_posix(),
            "attachments": attachments,
        }

    note_path.parent.mkdir(parents=True, exist_ok=True)
    _, label = TARGET_DIRS[target]

    if not existed_before:
        if final_entry.startswith("# "):
            content_to_write = final_entry + "\n"
            line_start = 1
        else:
            header = f"# {date_str} {label}\n\n"
            content_to_write = header + final_entry + "\n"
            line_start = 3
        with open(note_path, "x", encoding="utf-8") as fh:
            fh.write(content_to_write)
        status = "created"
        line_end = content_to_write.count("\n")
    else:
        # Append-only to avoid overwriting concurrent edits.
        if not existing_text.strip():
            prefix = ""
            base_lines = existing_text.count("\n")
        elif existing_text.endswith("\n\n"):
            prefix = ""
            base_lines = existing_text.count("\n")
        elif existing_text.endswith("\n"):
            prefix = "\n"
            base_lines = existing_text.count("\n") + 1
        else:
            prefix = "\n\n"
            base_lines = existing_text.count("\n") + 2
        chunk = prefix + final_entry + "\n"
        with open(note_path, "a", encoding="utf-8") as fh:
            fh.write(chunk)
        status = "appended"
        line_start = base_lines + 1
        line_end = line_start + final_entry.count("\n")

    # Verify note exists and contains every expected image embed.
    if not note_path.exists() or note_path.stat().st_size <= 0:
        raise CaptureError("WRITE_VERIFY_FAILED", f"笔记写入校验失败: {note_path}")
    if attachments:
        written = note_path.read_text(encoding="utf-8")
        for att in attachments:
            if att["embed"] not in written:
                raise CaptureError("EMBED_VERIFY_FAILED", f"笔记中未找到预期图片嵌入: {att['embed']}")

    return {
        "ok": True,
        "status": status,
        "vault": str(vault),
        "note_path": str(note_path),
        "note_rel_path": note_path.relative_to(vault).as_posix(),
        "line_start": line_start,
        "line_end": line_end,
        "attachments": attachments,
    }


def _parse_args(argv: list[str]) -> dict[str, Any]:
    parser = argparse.ArgumentParser(description="NextBrain single-step note & image capture")
    parser.add_argument("--json", dest="json_input", help="JSON payload string, or '-' to read JSON from stdin")
    parser.add_argument("--vault", help="Explicit vault path (overrides env/config)")
    parser.add_argument("--target", choices=("inbox", "diary"), default="inbox")
    parser.add_argument("--date", help="Record date in YYYY-MM-DD (defaults to local date)")
    parser.add_argument("--entry", help="Markdown entry text, or '-' to read from stdin")
    parser.add_argument("--attachment-dir", help="Relative attachment dir inside vault")
    parser.add_argument("--image-width", type=int, help="Default display width in px")
    parser.add_argument("--image", action="append", default=[], help="Local image path (repeatable)")
    parser.add_argument("--image-topic", action="append", default=[], help="Topic slug for each --image (repeatable)")
    parser.add_argument("--allow-duplicate", action="store_true")
    args = parser.parse_args(argv)

    if args.json_input is not None:
        raw = sys.stdin.read() if args.json_input == "-" else args.json_input
        try:
            data = json.loads(raw)
        except json.JSONDecodeError as exc:
            raise CaptureError("INVALID_JSON", f"输入 JSON 无法解析: {exc}") from exc
        if not isinstance(data, dict):
            raise CaptureError("INVALID_JSON", "输入 JSON 根节点必须是对象")
        return data

    entry = sys.stdin.read() if args.entry == "-" else args.entry
    images: list[dict[str, Any]] = []
    for idx, img_path in enumerate(args.image):
        item: dict[str, Any] = {"src": img_path}
        if idx < len(args.image_topic) and args.image_topic[idx]:
            item["topic"] = args.image_topic[idx]
        images.append(item)

    return {
        "vault": args.vault,
        "target": args.target,
        "date": args.date,
        "entry": entry,
        "attachment_dir": args.attachment_dir,
        "image_width": args.image_width,
        "images": images,
        "allow_duplicate": args.allow_duplicate,
    }


def main(argv: list[str] | None = None) -> int:
    try:
        payload = _parse_args(argv if argv is not None else sys.argv[1:])
        result = run_capture(payload)
        print(json.dumps(result, ensure_ascii=False, indent=2))
        return 0
    except CaptureError as exc:
        print(json.dumps({"ok": False, "code": exc.code, "message": exc.message}, ensure_ascii=False))
        return 1
    except Exception as exc:  # pragma: no cover
        print(json.dumps({"ok": False, "code": "UNEXPECTED_ERROR", "message": str(exc)}, ensure_ascii=False))
        return 2


if __name__ == "__main__":
    raise SystemExit(main())
