---
name: bleachbit-security
description: Checklist for writing or reviewing BleachBit code that writes, deletes or chmods files, runs subprocesses, parses XML, SQLite or downloads, loads cleaners, or runs as root or elevated. Use it before calling such a change done and when reviewing a diff for security.
---

BleachBit often runs as root or elevated and acts on folders other users or sandboxed processes can write. Route through the existing helpers below instead of re-implementing them. A raw sink that bypasses one is a finding.

## Helpers

| Concern | Use |
| --- | --- |
| Writing a file | `FileUtilities.open_for_overwrite()`, or `_open_nofollow_fd()` for flags of your own. Both refuse a link. `open_for_overwrite` truncates, so not for appends |
| Log files | `Log.NoFollowFileHandler` |
| Deleting below a folder | `FileUtilities.delete(path, top=...)` with a top from `pin_top()`, `pin_system_top()` or `pin_home_top()`; walk with `children_below()` |
| Paths as root | `root_owned_anchor()` then `check_below(anchor, path)` |
| Windows deletes | `Windows.with_parent_lock()`, `untrusted_chain()`, `reboot_delete_allowed()` |
| Subprocesses | `General.run_external()` / `run_external_nowait()`; a direct `subprocess` call that inherits the environment passes `env=sanitize_root_env(dict(os.environ))` |
| Finding a system tool | `General.resolve_exe()`, never a bare name |
| XML | `General.reject_xml_dtd(data)` on the raw bytes before any parse |
| SQLite | `Special._sqlite_uri()` / `_sqlite_readonly_uri()`; identifiers through `_quote_sqlite_identifier()`, string literals through `_escape_sqlite_str_literal()`, values as `?` parameters |
| Downloads | https only (`url.lower().startswith('https://')`), `Network.download_url_to_fn(..., expected_sha512=...)`; redirects go through `_refuse_insecure_redirect()` |
| Cleaners | `CleanerML.is_trusted_cleaner()`; untrusted ones lose the commands in `UNTRUSTED_BLOCKED_COMMANDS`; `PathUtils.is_world_writable()` skips world-writable files and folders |

## Rules

- After creating a file, keep the descriptor: write, `fchmod` and `fchown` through it. A chmod, chown or open by name afterwards follows a swapped link. For an existing file, `lstat` and refuse a link.
- Ownership checks with plain `os.stat()` follow links, so never use them to judge a path component.
- Widening a platform gate (`IS_LINUX` to `IS_POSIX`, adding macOS) re-arms every constant behind it: `/root` is `/var/root` on macOS.
- A guard that matters must raise. The Windows build strips `assert`.
- `py/overly-permissive-file` in CodeQL flags any group or other bit in an integer-literal mode.

## How to review a change

- For a review of a whole branch, run `/security-review` too and judge its findings against this skill. To load both at once, type `/security-review /bleachbit-security` at the prompt.

- For every changed hunk, follow each exit (success, every `except`, every early `return`) to the next write, delete, chmod or rename of the same file, and say what happens on each. A finding you skip needs the same evidence as one you fix.
- A guard on a path doesn't cover code that starts from that path. List the walkers and resolvers that take the guarded path as input and check one child and one link component for each.
- A check that raises inside a loop over many items aborts the whole loop: one odd file name disables the feature. Validate, log and skip per item at the call site that iterates.
- Grep new code for by-name file operations after a create and for hardcoded root paths, and check each against this list.
- Review every incoming commit this way, whoever wrote it. A change from a trusted author can still undo a guard other code relies on.
- Finish with what was checked: the functions, their callers and the exit paths. "Found nothing" without that list is not a verdict.
- Keep findings out of public places until they are fixed (see AGENTS.md).
