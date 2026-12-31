# GROW SAFE V2 — fail-closed normal-grid growth and visualization
**Project Alejandría / Operación Fénix**, José Castillejo (independent researcher; AI-assisted development, experimental execution and writing). Private candidate, generated 31 December 2026. **Not publicly submitted, not merged and not independently reviewed.**

## Problem and distinct contribution

Issue [#2883](https://github.com/ScrollPrize/villa/issues/2883) by Jay (`jpawspractice`) traces a remote CT exception escaping an OpenMP region in the old GrowPatch reference-ray cost. Its exact original route is no longer an appropriate target: current main `9ee16ebed686ee367225fb700c64758f603a9459` has a geometry-only reference clearance cost, while the merger-lock CT sampler already captures and rethrows failures. We acknowledge Jay's companion observation that `vc_ngrids --vis-ply` could omit failed whole-file slices; #2817 provides related precedent for exception marshalling. We do not claim to invent the original issue or its earlier fixes.

Our **distinct reproducible remaining bug** is an unreadable whole normal-grid file (including a seemingly successful HTTP 200 response carrying malformed bytes) during the real GrowPatch parallel candidate solve. `GridStore` detects malformed header, magic, JSON and payload bucket ranges by exceptions, but those escape the native Ceres/OpenMP worker and terminate the official CLI. The corresponding visualization exporter may overwrite a valid prior PLY with incomplete geometry even when it later reports an error, and failed whole-file transport reads previously returned success while omitting real guidance paths.

The two patches are designed to be applied **together**:

1. `normal-grid-load-v2.patch`: specifically opts whole-file `NormalGridVolume` stores into an error callback; it records exact file path/reason, distinguishes true absence from invalid reads, invalidates the generation and discards a partially decoded query. A failed immutable file is not retried blindly or treated as successful empty data. Existing `NormalGridVolume::readFailures()` and GrowPatch's publication checks prevent a misleading snapshot/final result. Standalone `GridStore(path)` retains strict exception behavior. Existing whole-file network retries are unchanged. This covers header/metadata and observed query-decoding runtime errors, not every possible exception, process kill, disk fault or all range-reading paths.
2. `normal-grid-export.patch`: checks the failure counter for both slice lookup and payload decoding, stages PLY beside the destination, preserves prior-file permission and write-access checks, and renames the complete result only once every required read succeeds. Ordinary missing slices remain permissible in a sparse fixture. A failed run leaves the previous PLY intact (or creates no new file) and returns nonzero. The two patches are grouped because otherwise the newly recorded whole-file payload failure would still be ignored by the existing `--vis-ply` consumer.

## Exact tested release and main compatibility

Official Linux x86-64 AppImage commit `583a11aa0c5ccdb2b9bc2a772b2a6bb52c100519`: [asset](https://github.com/ScrollPrize/villa/releases/download/vc3d-archive-latest-501806473/VC3D-583a11a-2026-12-29-linux-x86_64.AppImage), SHA-256 `3931aa61634d60b652495595c47e84347f16240c513edbec008c04b698b37123`. The release's exact source of both edited modules, GridStore header, GrowPatch, and normal cost are identical to the current-main files at `9ee16ebed`; both patches pass `git apply --check` there. See `results/source-compatibility.txt`.

We compiled the two changed C++ translation units against the release's exported native shared-library ABI (including exact `nlohmann::json_abi_v3_11_3`, confirmed in its exported symbols), then loaded that test-only shared object with the released ELF loader into the unmodified official `vc_grow_seg_from_seed`. The changed native `vc_ngrids.cpp` was separately rebuilt and executed using the same official loader, libraries and corrected native translation units. This is native execution of real upstream entrypoints, **not** a mock, Python approximation, full rebuilt upstream application/GUI, upstream merge, or ABI claim for other releases. The preload is for controlled testing only; normal deployment should build both modifications directly into Villa with its CMake build.

## Controlled evidence (final ABI-matched runs)

Captured two independent real published m7 normal-grid subsets, PHerc0211 and PHerc0139, along with corresponding single seed chunks of the published surface-prediction volumes and pyramid metadata. These are **normal guidance and model surface predictions, not raw CT ground truth**. Exact URLs, bytes and SHA-256 are in manifests. The clean native growth pilot uses a deliberately bounded sparse fixture, actual seed and three generations, producing 16 valid vertices. Data outside captured regions are absent by fixture design; the tests measure failure integrity, not large-scale geometric accuracy or historical text. The corruption and transport failures are **deliberately injected**, not measurements of natural incidence. No raw normal-grid, CT, model-prediction, or mesh files are redistributed.

| Paired test | Stock release | Final guard |
|---|---|---|
| Local corruption, both scrolls, deterministic base matrix | 10 SIGABRT failures | 10 controlled exit-1 failures; no new output |
| Local faults, 1 and 2 OpenMP threads, four malformed-data classes; preexisting valid surfaces | 40 SIGABRT failures | 40 controlled exit-1 failures, all artifact hashes preserved, no temporary snapshot files |
| Local deterministic clean/unused-corrupt controls | 18 successful runs | 18 byte-identical sets of x/y/z/generations TIFFs |
| HTTP-200 malformed header/payload on both scrolls | 4 SIGABRT failures | 4 controlled exit-1 failures, no new output |
| Native HTTP clean and transient 503×2→200 | 4 successful runs | 4 byte-identical TIFF sets |
| Persistent 503 on both scrolls | 2 already-controlled exit-1 failures | same controlled behavior; no claimed improvement |
| Native diagnostic `--vis-ply` persistent 410/503 (including destination absent) | 6 false exit-0 successes with missing geometry | 6 controlled exit-1 failures |
| Native diagnostic HTTP-200 malformed data | 4 exit-1 runs, prior output truncated | prior valid PLY bytes and mode preserved in all 4 |
| Native diagnostic clean local/HTTP and recovered transient 503 | 6 successful runs | 6 byte-identical PLY files, same modes |

Totals: **54 deliberately induced growth crashes controlled**, 40 existing surfaces protected in the dedicated test, 18 base deterministic controls and 4 network success controls exactly matched, 10 diagnostic failure cases prevented from publishing partial data: 8 previous PLYs protected and 2 absent destinations remained absent. These are scenario counts, not 54 naturally occurring incidents or independent scientific samples. Both scrolls use distinct real data, but repeated fault variants on the same slice are correlated test cases. The new methods do not improve surface-reading accuracy, discover ink or identify letters. They turn an unsafe failure into a specific actionable error while keeping valid work intact.

Normal-grid output losses observed after injected transport fault: PHerc0211 clean 416 vertices/208 edges; 410 led stock to 388/194, 503 to 408/204. PHerc0139 clean 170/85; 410 led stock to 158/79, 503 to 162/81. See `figures/` for the exact native PLY geometry projected with identical scale; gold marks the lost lines, not ink. The guard keeps the clean prior PLY rather than accepting the incomplete replacement. The figure is derived from public Vesuvius m7 normal grids, CC BY-NC 4.0, attribution retained.

The 1-thread base matrices compare exact TIFF bytes. Multi-thread RNG scheduling is not strictly deterministic per upstream warning; multi-thread tests assert failure, no new snapshot files and preservation of the prior target, **not** identical fresh growth geometry. Recovered transport 503s pass through the existing retry and both stock/guard produce matching results; permanently malformed immutable content must be repaired or reacquired in a fresh validated cache before rerunning, not silently retried as empty. This implementation deliberately does not automate cache invalidation or mutate original files.

## Reproduction

All captures use official public object URLs with SHA-256 verification; no account or fee. Run from an empty directory. First acquire `real211-normal-grids.json`, `combined211-normal-grids.json`, `real139-normal-grids.json`, `combined139-normal-grids.json`, and both `real*-volume.json` into separate directories with `tests/acquire.py`. Every captured file is checked before use. `real*` means 18 central slices plus metadata; `combined*` includes seven/eight outer slices chosen from the stock baseline coordinates. A loopback replay serves only these captured exact files and reports 404 for unrecorded paths by fixture design.

```bash
# Fetch a verified official AppImage (asset and SHA above), then extract:
chmod +x VC3D.AppImage
./VC3D.AppImage --appimage-extract
APP=$(realpath squashfs-root/usr)
# Obtain pinned release source. Apply both patches to a copy; do not modify an official installed binary.
git clone --filter=blob:none --no-checkout https://github.com/ScrollPrize/villa.git villa
git -C villa checkout 583a11aa0c5ccdb2b9bc2a772b2a6bb52c100519
git -C villa apply "$PWD/patches/normal-grid-load-v2.patch" "$PWD/patches/normal-grid-export.patch"
# Prepare headers as in build-provenance.json (see SDK.md); then compile the controlled replay.
bash tests/build_native_replay.sh villa sdk/usr/include "$APP" vc-delta3d/include native-replay
python tests/acquire.py manifests/combined211-normal-grids.json combined211
python tests/acquire.py manifests/real211-normal-grids.json real211
python tests/acquire.py manifests/real211-volume.json real211-volume
python tests/acquire.py manifests/combined139-normal-grids.json combined139
python tests/acquire.py manifests/real139-normal-grids.json real139
python tests/acquire.py manifests/real139-volume.json real139-volume
# Stock and final deterministic growth, both papyri:
for sc in 211 139; do
  python tests/growth_matrix.py --app-root "$APP" --fixture combined$sc --volume real$sc-volume --scroll $sc --output matrix$sc-stock
  python tests/growth_matrix.py --app-root "$APP" --guard native-replay/libnormalgrid_guard.so --fixture combined$sc --volume real$sc-volume --scroll $sc --output final$sc-guard
  python tests/growth_remote_matrix.py --app-root "$APP" --fixture combined$sc --volume real$sc-volume --scroll $sc --output remote$sc-stock
  python tests/growth_remote_matrix.py --app-root "$APP" --guard native-replay/libnormalgrid_guard.so --fixture combined$sc --volume real$sc-volume --scroll $sc --output finalremote$sc-guard
  python tests/vis_matrix.py --app-root "$APP" --fixture real$sc --scroll $sc --output finalvis$sc-stock
  python tests/vis_matrix.py --app-root "$APP" --guard native-replay/libnormalgrid_guard.so --binary native-replay/vc_ngrids_guard --fixture real$sc --scroll $sc --output finalvis$sc-guard
done
# Preexisting-artifact / four-class / 1 and 2 threads matrix:
for sc in 211 139; do
  if [ "$sc" = 211 ]; then targets='xy/008294.grid xz/003341.grid xz/003349.grid'; else targets='xy/004564.grid xy/004620.grid'; fi
  for th in 1 2; do
    python tests/growth_matrix.py --app-root "$APP" --fixture combined$sc --volume real$sc-volume --scroll $sc --output matrix$sc-stock-preserve-t$th --threads $th --faults header payload magic json --preserve matrix$sc-stock/clean/out --targets $targets
    python tests/growth_matrix.py --app-root "$APP" --guard native-replay/libnormalgrid_guard.so --fixture combined$sc --volume real$sc-volume --scroll $sc --output final$sc-guard-preserve-t$th --threads $th --faults header payload magic json --preserve matrix$sc-stock/clean/out --targets $targets
  done
done
# Check the archived final result record:
python tests/verify_results.py
```

This test replay uses a Debian development-header SDK, gcc 14.2.0, one compiler job at a time, official bundle's runtime libs and Linux x86-64. The official release CMake build on an appropriately provisioned machine is preferred for actual deployment (apply the same patches, build target `vc_grow_seg_from_seed` and `vc_ngrids`). No alternative binary was published. Runtime validates real native entrypoints, not a complete independent rebuild of every shared dependent module.

## Limits and rejection criteria

- No proof naturally corrupt files frequently; only injected examples demonstrate failure modes. No independent user adoption, external review, or guarantee of a prize.
- Whole-file reads only, including local files and accepted HTTP-200 objects; the range-specific cache/fetch strategy is not modified or independently stress-tested here. The old specific reference-ray CT path was removed upstream; this is not a claim to fix a now-obsolete route. Other exceptions and true power loss are not covered.
- Only observed file-load and payload `runtime_error`/metadata JSON errors are classified; no broad catch of memory exhaustion or unrelated caller exceptions. A legitimately empty GridStore remains valid as upstream defines it, and deliberately unused corrupt slices do not fail a trace. No validated external per-slice manifest for detecting a 0-byte file of ambiguous origin is included.
- Atomic final PLY rename demonstrated on Linux. Permission modes checked; inode/owner/ACL semantics on other OS/file systems, external simultaneous writers, and power-loss durability not certified. Existing symlinks/nonregular destination refused. The existing diagnostic format is unchanged.
- No increase in scientific accuracy, successful unrolling coverage or recovered letters is claimed. No timing improvement claim: reconstructed export uses -O0 vs upstream optimized binary.

## Licensing and credit

The patched target is the Volume Cartographer subtree (EduceLab, GPLv3-or-later notice and license retained). The root Villa MIT license does not override the subtree license. Distribute these derived patches under GPLv3-or-later consistent with upstream; standalone reproduction scripts are offered under MIT, and original data-derived figures are CC BY-NC 4.0, credit to Vesuvius Challenge. The official contest explicitly invites VC3D improvements, but the organizer decides eligibility and award amount under its terms. No raw research data or official/compiled binary is included here. Prior independent work in issue #2883 is credited; the new failure reproduction and patch are distinct. AI assistance disclosed above.

## Additional limitations from adversarial review
A subsequent adversarial source review identified additional possible failure-publication ordering races, filesystem-stat ambiguity and normal-grid snapshot timing cases, including a failure during snapshot creation. A separate experimental hardening addendum passes standalone concurrency/filesystem/predicate checks but has not been re-executed in the native program. V2 claims are restricted to the tested scenarios; this is not a blanket guarantee of safe snapshots in every parallel path. Further native review and upstream integration are needed.

## Authorship and disclosure
Directed by José Castillejo (Proyecto Alejandría). AI-assisted research, implementation, testing and documentation. No claim of external validation, independently observed natural fault frequency, ink discovery, or award.

## Public reproducibility archive
Download `reproducibility.zip` for source, pinned inputs, build instructions, detailed result records and retained upstream notices. No raw data or binary is redistributed. Logs have local environment prefixes redacted.

Original standalone scripts and other original additions are made available under MIT. Modified Volume Cartographer upstream source and combined derivative work remain GPLv3-or-later; its LICENSE and NOTICE are in the evidence archive. Derived comparisons are CC BY-NC 4.0 with attribution. No original data or compiled library redistributed.
