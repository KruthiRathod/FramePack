# FramePack v0.1.0

FramePack creates portable delivery packages from deliberately selected files. A single new package directory contains a portable inventory with SHA-256 checksums and a payload preserving relative source paths. Give the complete directory to a recipient, who can verify every file even after moving the package.

FramePack is not a disk imaging tool or card ingest manager. It packages a selected delivery set (for example a final video, stems, subtitles and project export), not an entire card by default.

## Run

Requirements: Python 3.10+, Linux or Windows for atomic package creation, no external runtime dependencies. Verification is standard-library Python. Source-only distribution; no installer or GUI.

From the extracted source folder:

```
python -m framepack --help
python -m framepack pack --root "D:/Film/Exports" --out "D:/Deliveries/Film_v01" "Picture/master.mov" "Sound/mix.wav" "Subtitles/en.srt"
python -m framepack verify "D:/Deliveries/Film_v01"
```

Or install the package:

```
python -m pip install .
framepack --version
```

Choose an existing source-root directory and a new output package name in an existing destination parent **outside the source root**. All selected files must be inside that root. Inputs are relative to the root unless explicitly absolute. The tool does not scan unrelated disks or folders. For a selected directory, opt in to recursion:

```
framepack pack --root exports --out delivery_v02 --recursive picture audio
framepack verify delivery_v02
```

Regular files within those directories are included, including hidden files; empty directories are not preserved. Duplicate selections, overlapping recursive selections, unsafe paths, links, special files, outside-root selections, existing destination and case-insensitive/path-prefix collisions are refused rather than renamed. Files are copied with their exact bytes, not transcoded. Permissions, timestamps, extended attributes, alternate data streams, ACLs and hardlink identity are not cloned.

## Package layout

```text
Film_v01/
    manifest.json
    payload/
        Picture/master.mov
        Sound/mix.wav
        Subtitles/en.srt
```

The manifest contains schema version 1, the relative payload paths, each byte size and lowercase SHA-256 checksum, and total payload bytes. No original absolute paths or private metadata are stored. The verification report includes the manifest's own SHA-256 so sender and recipient can compare it through a trusted channel.

## Integrity and safety

- The source is opened read-only. FramePack rejects symlinks, junctions/reparse points, special files and observed file identity changes. POSIX path components are opened relative to held directory descriptors with no-follow flags when supported.
- Copies are created exclusively in a temporary sibling staging directory. Each is flushed and checked independently against a fresh source hash. All sources are rehashed again before publication, and the full staged package is verified.
- A new directory is published in one atomic no-replace rename (Linux renameat2 RENAME_NOREPLACE, Windows rename without replacement). If no safe no-replace operation is available, creation fails; it does not downgrade to an overwrite-capable move. The filesystem must support that operation.
- Interrupted or failed work never becomes a completed package. Ordinary errors clean up the tool's own temporary stage. Hard process termination or power loss can leave a hidden .framepack-* staging directory; it is not an approved delivery and is never silently resumed.
- Recipient verification is read-only. It strictly parses the manifest and checks payload byte sizes and SHA-256 values, expected files and directories, extra files/directories, missing files, corrupt files and unsafe links/special paths. Returns a JSON report with explicit lists. Inventory and manifest are rechecked for observed changes during the run.
- Deliberately rejects parent traversal, absolute/backslash/drive syntax inside manifest paths, invalid portable names, reserved Windows device names, case-fold collisions, control characters, trailing dots/spaces and non-NFC path forms. The tool does not guess or sanitize filenames.
- Manifest cap 16 MiB, 100,000 payload files; payload is processed in chunks.

Use a stable source tree and package during creation/verification. File-identity checks and multiple reads catch observed concurrent changes, but cannot form a filesystem snapshot; do not let another writer modify these directories. The tool does not guarantee protection from an adversarial concurrent filesystem process, storage failure after checking, or filesystem power-loss durability.

SHA-256 detects integrity changes relative to the manifest; it does **not authenticate** the sender. An attacker able to alter payload and manifest together can produce an internally valid package. Compare the manifest hash over a trusted channel or use a separate digital signing solution. This version does not encrypt, archive/compress, digitally sign, or upload packages.

## Exit codes and verification report

- 0: package creation and full staged verification passed, or recipient package verified.
- 1: build refused, setup error, or failed atomic publication.
- 2: verification did not pass (invalid/missing manifest, unsafe paths, missing/extra/corrupt content; argparse also uses 2 for invalid command syntax).

Example report includes `status`, `files_expected`, `files_verified`, `bytes_verified`, `manifest_sha256`, `missing`, `extra`, `corrupt`, `unsafe`, and a reason when verification cannot proceed.

## Tests

```
python -m unittest discover -s tests -v
```

22 synthetic local tests cover exact file copies (including empty and multi-chunk files), preserved paths, package relocation, CLI pack and verify, selected-only/recursive rules, changed sources, malformed/duplicate manifests, path traversal, reserved/ambiguous names, collision and overwrite prevention, symlinks, missing/extra/corrupt content, and atomic staging/cleanup. Linux/Python 3.12 local test run verified; Windows/Linux CI configuration is included but not run on hosted CI. Windows symlink test may skip without symlink privileges. No production footage or physical drive compatibility tested.

## License

No public reuse license is included.
