---
name: mac-bulk-storage-cleanup-skill
description: "Autonomously reclaim macOS disk space and clean up backups, .bak/.tmp/atomic browser temp files, logs, build bloat, caches, and SHA-256 duplicates in parallel 80/20 batches moved safely to ~/.Trash. Uses mdfind plus targeted dotdir and Library walks without head/tail shortcuts, skips iCloud dataless stubs and virtual mounts, preserves AI agent sessions, memories, and personal media, and verifies zero leftovers."
---

# Mac Bulk Storage & Clutter Cleanup (80/20 Fast Gains)

Reclaim maximum disk space safely and autonomously in parallel bulk batches, moving all removals into Mac Trash (`~/.Trash`) instead of irreversible deletion while strictly preserving AI agent sessions, memories, and personal data.

## 1. Hard Exclusions (NEVER delete or overwrite)

- **AI agent sessions, transcripts, memories, skills, and live settings:** `~/.codex/{sessions,archived_sessions,memories,memories_v2,memories_extensions,thread_history_1.sqlite*,state_5.sqlite*,skills,agents,rules,AGENTS.md,config.toml,auth.json}`, sibling session archives (e.g. `~/.codex-sessions-archive`, `~/agent_sessions_archive`), `~/.claude/{projects,history.jsonl,agents,commands,skills,settings.json,.claude.json,CLAUDE.md}`, `~/.gemini/antigravity/{brain,conversations,conversation_summaries.db*,GEMINI.md,settings.json}`, and exported `session-export-*` bundles.
- **Always-on user recordings & native stores:** never expire `~/.screenpipe` history, Apple Notes native database (`group.com.apple.notes`), Voice Memos (`group.com.apple.VoiceMemos.shared`), or personal photos/videos unless SHA-256 verified identical to another surviving copy.
- **Intentional structured bundles:** never deduplicate blindly by file content across separate bundle folders (vendor JDK/JRE runtimes, tender/legal submission packs, WhatsApp export trees, `.cargo` crate registries containing `Cargo.toml.orig`, or legal/forensic evidence directories).

## 2. Cloud-Safe, Full-Context Discovery Rules

- **No truncation shortcuts on inventories:** start with full directory listings (`ls -la`) and `mdfind` for indexed folders (`~`, `~/Downloads`, `~/git`), ingesting complete lists rather than piping through `head` or `tail`.
- **Never `find /` or recursive `du` on cloud-synced trees:** scanning `~/Desktop`, `~/Documents`, `~/Library/CloudStorage`, or `~/Library/Mobile Documents` triggers iCloud/Drive load spikes and hangs. Use Spotlight (`mdfind`) for indexed spaces; run through Desktop Commander MCP or an unsandboxed host shell if sandboxed Bash stalls on `~/Downloads` due to macOS TCC privacy prompts.
- **Cover `mdfind`'s blind spots:** Spotlight skips hidden dotfiles (`~/.claude`, `~/.codex`, `~/.gemini`, `~/.config`, `~/.local`) and `~/Library/*`. Pair `mdfind` with targeted Python `os.walk` scans over dotdirs and `~/Library/Application Support` (pruning `.git`, `node_modules`, `sessions`, `archived_sessions`, `projects`, `brain`, `conversations`).
- **Skip virtual mounts & sparse illusions:** run `mount` and `du -shx` first so virtual `fskit`/`devicefs` mounts (such as `CoreDevice/DeviceFS`, `4 KB` local vs `65+ GB` apparent) are never mistaken for real storage, and measure sparse disk images like `Docker.raw` with `du -sh`, never `ls -lh`.
- **Skip iCloud dataless stubs before reading or hashing (and evict safely):** always check `os.lstat` and skip `st.st_blocks == 0 and st.st_size > 0` so duplicate hashing never triggers cloud downloads or hangs. When reclaiming local copies of iCloud-backed files, use `brctl evict` rather than deleting dataless stubs or cloud originals.
- **Account for every `10+ GB` / `100+ GB` block:** map the entire disk breakdown clearly (user media/archives vs developer build artifacts vs silent CloudKit/Drive caches vs protected AI history), and never stall on slow video transcoding when fast cleanup is requested.

```bash
mount | grep -E 'devicefs|fskit|fuse|smbfs|nfs'
du -shx ~/* ~/.[!.]* ~/Library/Caches/* ~/Library/Developer/* ~/Library/Containers/* ~/Library/Application\ Support/* 2>/dev/null | sort -hr
mdfind -onlyin "$HOME" 'kMDItemFSName == "*.bak" || kMDItemFSName == "*.bak-*" || kMDItemFSName == "*.bak.*" || kMDItemFSName == "*.tmp" || kMDItemFSName == "*.tmp-*" || kMDItemFSName == "*.orig" || kMDItemFSName == "*.crdownload" || kMDItemFSName == "*.part"'
```

## 3. Iterative Sibling-Class Workflow (Batch -> Learn -> Generalize)

Execute an initial audit batch, inspect every newly discovered clutter pattern, generalize that exact class across ALL sibling apps, dotdirs, Electron Partitions, and repo trees, and continue in parallel batches until clean:

1. Move removals to timestamped batches inside `~/.Trash/cleanup-batchN-<label>-<timestamp>/` preserving relative paths (avoids destructive-command blocks and keeps everything recoverable until the owner empties Trash).
2. For owner-locked read-only duplicate dirs (`Errno 13`), `chmod u+w` only on verified local junk (never bypass SIP/root permissions on system items like `TCC.db.bak-*`).
3. Move deeply self-nested recursive backup loops at the root directory to avoid `PATH_MAX` (`File name too long`) failures.
4. Note that APFS `df` updates lag deletions/emptying by minutes; measure real freed/staged sizes with `du -sk`.

## 4. Ranked 80/20 Cleanup Target Classes

### Batch A — Multi-10 GB Cloud & App Caches (First Check When Free < 30 GB)

Swap cannot grow on `/System/Volumes/Data` once free space drops below `~30 GB`, causing freezes and Jetsam kills. Check these first:
- **Apple Notes CloudKit cache:** `~/Library/Containers/com.apple.Notes/Data/Library/Caches/CloudKit/*/Assets` (can exceed `100+ GB` while `cloudd` refills it; quit Notes first, then move `Assets` to Trash). Never touch `group.com.apple.notes`.
- **Cloud caches:** `~/Library/Caches/CloudKit/com.apple.bird`, `~/Library/Application Support/Google/DriveFS/{lost_and_found,canceled_uploads,Logs,Crashpad}`, `com.docker.install/in_progress`, or `docker system prune -af --volumes` when Docker is running.

### Batch B — Developer Builds, Simulators & Package Caches (20–70+ GB)

- **Official tool commands first:** `xcrun simctl delete unavailable`, `brew cleanup --prune=all`, `npm cache clean`, `go clean -cache`. Check booted simulators (`xcrun simctl list devices -j`) before cleaning shutdown/unused QA simulators or `Xcode/{DerivedData,iOS DeviceSupport,Archives}`.
- **Repo build outputs & deps:** Rust `src-tauri/target` (or `target/debug`), Swift `.build/`, Android `android/app/build`, `ios/Pods`, older `~/.gradle/caches/<old-ver>` (keep active latest version), `.gitignore`d verification/parity/test dump trees (`verify/`, `parity/`, `playwright-report/`, `midscene_run/`, retaining live state JSONs), and stale `venv`/`.venv`.
- **`node_modules` rule:** remove `node_modules` ONLY when sitting next to a lockfile (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock*`) in inactive/archived repos — never remove bundled `dist/**/node_modules`, `build/**/node_modules`, or `.xcarchive/**/node_modules`. Skip `uv` caches when locked by a live `uv` process.
- **Package caches:** `~/Library/Caches/{CocoaPods,ReactNative,org.swift.swiftpm}`, `~/.npm`, `~/.bun/install/cache`, `~/.cache/chrome-devtools-mcp`.

### Batch C — Backups, Logs, Temp Files & Electron/Chromium Atomic Leftovers

- All `.bak`, `.bak-*`, `.tmp*`, `.screenpipe-backup-*`, `.old`, `.crdownload`, `.part`, and non-registry `.orig`.
- **Chromium/Electron atomic-save orphan temp files** across `~/Library/Application Support/*`:
  `^\.(?:[A-Z0-9]{10}\.)?com\.(?:google\.Chrome|microsoft\.edgemac|anthropic\.claudefordesktop|openai\.codex)\..*\.[A-Za-z0-9]{6}$`
- Browser/Electron caches (`Snapshots`, `Service Worker`, `Cache`, `Code Cache`, `GPUCache`, `Dawn*`, `File System`, `extensions_crx_cache`, `component_crx_cache`, `CachedExtensionVSIXs`, app `logs` in Chrome, Edge, VS Code, Cursor, Notion, Claude Desktop, etc.), superseded CLI version directories, old daily state dumps (retaining latest 48 h + `seen.json`), `~/.codex/.tmp` >1 h old, and non-session oversized JSON caches (`~/.codex/cache/*`).

### Batch D — SHA-256 Verified Deduplication (Zero Filename Guessing)

Always skip `st.st_blocks == 0 and st.st_size > 0` placeholders and verify `(size, partial+full SHA-256)` before moving duplicates:
- **Same-directory numbered copies (`* (1).*`, `* 2.*`, `* copy.*`):** move only when an exact SHA-256 twin without the copy suffix exists in the same folder.
- **Synced-folder pairs (e.g. backup copy vs canonical synced tree, `_Duplicates-Review`):** compare by content hash regardless of filename/extension drift (e.g. missing `.mp4` suffix), moving only verified matches and leaving unique files untouched.
- **Cross-folder `>=5 MB` duplicates:** score canonical paths highest (canonical cloud/git/category folders over `Archives`, download dumps, `_old-organization-attempts`, or numbered copies), keeping one canonical survivor per hash group.

```bash
# Reusable Trash batch mover & cross-root SHA-256 deduper skeleton (macOS-safe, skips dataless & sessions)
python3 -I - <<'PY'
import os, hashlib, shutil, stat, time

TS = time.strftime("%Y%m%d-%H%M%S")
TRASH_BATCH = os.path.expanduser(f"~/.Trash/cleanup-batch-{TS}")
PROTECTED = ("/.codex/", "/.claude/", "/.gemini/", "/.screenpipe", "session-export-")
SKIP_DIRS = {"node_modules", ".git", "Photos Library.photoslibrary", "Photo Booth Library"}

def is_local_reg(target_path):
    if os.path.islink(target_path): return None
    try: st = os.lstat(target_path)
    except OSError: return None
    if not stat.S_ISREG(st.st_mode): return None
    if st.st_blocks == 0 and st.st_size > 0: return None
    return st.st_size

def full_sha256(target_path):
    h = hashlib.sha256()
    with open(target_path, "rb") as f:
        while chunk := f.read(1048576):
            h.update(chunk)
    return h.hexdigest()

def move_to_trash(src):
    if any(tok in src for tok in PROTECTED) or not os.path.lexists(src):
        return False
    dst = os.path.join(TRASH_BATCH, src.lstrip("/"))
    os.makedirs(os.path.dirname(dst), exist_ok=True)
    shutil.move(src, dst)
    return True

print("Helper ready; batch root:", TRASH_BATCH)
PY
```

## 5. Post-Cleanup Verification & Reporting

Before finishing every cleanup run:
1. Re-run `mdfind` and the dotdir/`~/Library/Application Support` walk to verify zero remaining `.bak*`/`.tmp*`/`.crdownload`/atomic Chromium temp files (noting any SIP/root-protected or active lockfile exclusions explicitly).
2. Check protected AI session, memory, and screen-recording folders and record their entry counts to confirm none were touched.
3. Measure exact `du -sk ~/.Trash/cleanup-batch*` totals and `df -h /System/Volumes/Data`.
4. Report: per-batch item counts and GiB staged in `~/.Trash`, verification results, any remaining multi-10 GB user-owned blocks or unreadable archives for user judgment, and remind the owner to empty Mac Trash to reclaim disk space.
