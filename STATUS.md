# Codex status

Updated 2026-12-27 00:40 IST by ChatGPT Dot (AI assistant, not a human-authored PR description).

## Submission status — important

**Do not submit the three locally tested patches in the archived drafts section.** A second check of the live GitHub issue headers and PR descriptions found existing open fixes, not shown by the initial issue/comment search. The tests remain valid as local reproductions, but creating competing PRs would duplicate existing work. Keep the files for reference only; do not apply them to submission branches or ask Aditya to approve them.

## Completed / verified

### Vite — [#9948](https://github.com/vitejs/vite/issues/9948)
- Fork branch: `fix-9948-optimizer-dep-versions`; head `935ccffd55c30e8079e72b542e22f5fe2173c75e`.
- Built with Node 24.24.0 and pnpm 12.30.1. Dependency install completed with `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1` after the official Chromium download returned HTTP 403.
- `pnpm run build`: passed.
- `pnpm run test-unit multipleVersions`: 9 passed.
- `pnpm run test-unit`: 1,440 passed, 6 skipped, 2 failed. The network-interface failure reproduces on upstream base `52ae00d49dfed4435783c44792503f85e5b84f6a`; the watch-mode build test passed on targeted retry on both base and branch.
- `pnpm run test-serve` and `pnpm run test-build`: failed to launch Chromium before any tests ran. No branch regression was demonstrated by these runs.
- No code change or push to this branch.

## Archived local drafts — existing upstream PRs; do not submit

### xarray — [#9261](https://github.com/pydata/xarray/issues/9261)
- Upstream base `b4210c3c05f832360afe696a587a1d72453e70de`. Open issue; **existing [PR #12020](https://github.com/pydata/xarray/pull/12020) already implements the same mixed-interpolation extrapolation fix**. Verified live 18:40 IST; do not submit this draft.
- Reproduced mixed-dimension interpolation failure; small local fix translates the string `"extrapolate"` to `None` at the SciPy `interpn` boundary in `xarray/core/missing.py`. Added NumPy/Dask regression coverage and release note.
- `python -m pytest -q xarray/tests/test_interp.py -k test_interp_mixed_dimensions_extrapolate`: 2 failed before change; 2 passed after.
- `python -m pytest -q xarray/tests/test_interp.py`: 252 passed, 6 skipped, 1 xfailed. `git diff --check` passed.
- Tested patch preserved on this branch: [xarray-issue-9261.patch](./xarray-issue-9261.patch) (2,535 bytes; SHA-256 `4f235d0d12fc09364254552e05cf2d07e070af7985907f9d292a7dda4194f293`). Apply to the upstream base above. Patch commit on status branch: `45224d911413cedf9cca130030bb12fda3abc13a`. No xarray fork found in the account; no upstream PR opened.

### Dask — [#12172](https://github.com/dask/dask/issues/12172)
- Upstream base `b1e40047e49b0153ed2273a0614e5d418879ed50`. Open, confirmed issue; **existing [PR #12835](https://github.com/dask/dask/pull/12835) already fixes the boolean-cast filter issue**. Verified live 18:40 IST; do not submit this draft. Dask's [development guidelines](https://dask.pydata.org/en/stable/develop.html) permit AI-assisted draft code with human review.
- Reproduced incorrect Boolean Series output when filtering a DataFrame using an `astype(bool)` predicate, including chained string conversion. Filter pushdown was rewriting the predicate operand rather than the filtered frame. Added an identity guard in `is_filter_pushdown_available` and four regression cases (one/two partitions, direct/chained cast).
- Regression cases: 4 failed on unmodified implementation; all 4 passed after change. Broader selection across collection, predicate pushdown, merge, shuffle and repartition tests: 42 passed, 3,106 deselected. `git diff --check` and reverse patch check passed.
- Test command (with Dask dependencies available): `python -m pytest -o addopts='' dask/dataframe/dask_expr/tests/{test_collection.py,test_predicate_pushdown.py,test_merge.py,test_shuffle.py,test_repartition.py} -k 'filter or predicate or astype' -q`. Local test environment disabled unrelated auto-loaded plugins and ignored their missing-config warning.
- Tested patch: [dask-issue-12172.patch](./dask-issue-12172.patch) (1,658 bytes, SHA-256 `0def92ef2d5521bfff5bb66442af63470a004e344688b737c582c819937417c8`). Apply to base above; patch commit on status branch `ef0d00fc4a364a0eae1e51f23615ca7cb2b69193`. AI-generated, not personally reviewed by Aditya. No upstream PR, issue, or comment was posted.

### xarray — [#6860](https://github.com/pydata/xarray/issues/6860)
- Upstream base `b4210c3c05f832360afe696a587a1d72453e70de`. Maintainer confirmed the problem and invited fixes, but **existing [PR #11990](https://github.com/pydata/xarray/pull/11990) already addresses the same index metadata bug**. Verified live 18:40 IST; do not submit this draft. Xarray's AI policy permits code assistance but requires personal review before submission.
- Reproduced metadata leakage for Dataset and metadata loss for DataArray on `align(join="override")`. Fixed `Aligner.override_indexes` to use input-specific attributes and encoding while keeping the aligned index values. Tests cover both object types, identical/different indexes, `copy=True/False`, and unchanged input metadata; added a release note.
- New regression tests: 8 failed before, 8 passed after. Broader selection across dataset, dataarray, coordinates and concat tests: 117 passed, 1,490 deselected. `git diff --check` and reverse patch check passed.
- Test command: `python -m pytest -o addopts='' -q xarray/tests/{test_dataset,test_dataarray,test_coordinates,test_concat}.py -k 'align or reindex or override'`. In the local environment, unrelated auto-loaded plugins were disabled and their missing-config warning ignored.
- Tested patch: [xarray-issue-6860.patch](./xarray-issue-6860.patch) (3,832 bytes, SHA-256 `e6ca19c16fa5b2f505746a36662ed2c1936beedd7ce32078032063b5c556627a`). Patch commit `4a192b8f5a162d5247703c139b4340ed39e0f2c9`. AI-generated, not personally reviewed by Aditya; no upstream PR, issue, or comment posted.

## New tested drafts — not submitted

### Brig — [#478](https://github.com/brig-sh/brig/issues/478)
- Base: `d132d6c5ae5edc18fa57686e8fe3267ce38884fb` (upstream main). Confirmed P1 bug reported and reproduced by a project member; live issue header/timeline had no assignee, contributor claim or competing PR. Live PR search for `agent rm` found no open PRs. Brig's [AI policy](https://github.com/brig-sh/brig/blob/main/AI_POLICY.md) explicitly welcomes agentic contributions, subject to verification and human review.
- Reproduced the misleading final error when `brig agent rm <name> -y` targets invalid profile files. The issue allows either deletion or naming the files to be removed. The draft takes the conservative latter approach: records unusable filenames during registry load and names exact matching paths in the CLI error rather than guessing a malformed profile's identity or bypassing the existing sandbox/removal guard. It never deletes malformed files automatically.
- Go 1.26.11 (official verified distribution) in the isolated cloud checkout. New regression test failed on unmodified code (three missing-path assertions); passed after the change. `go test -race ./internal/cli -run '^(TestRemoveProfile|TestAgentVerbsWork|Test.*Profile.*Load)' -count=1` passed (21 tests listed); `go test -race ./internal/profile -count=1` passed. `go vet ./...`, `gofmt -l .`, build and patch checks passed. A real binary invocation on a temporary invalid profile reported its path, exited 3, and preserved the file.
- Full CLI suite has the exact same three failing top-level tests as pristine upstream (`TestDoctorComparesTheRunningBrigdBuild`, `TestARunOfAProfileNotesTheBrigfile`, `TestARunOfAProfileHandsTheRuntimeWhatItDid`) because Unix sockets are not permitted in this cloud sandbox. Full race gates on both draft and pristine base encountered the same affected-package socket failures and a process-probe restriction; the smoke gate repeatedly failed to start its local socket-based gateway. Stopped these unsupported full gates after confirming the environmental blockers; do not claim a green full CI run or bypass the restrictions. Re-run the required gates in a suitable environment before submission.
- Tested code-only handoff: [brig-issue-478.patch](./brig-issue-478.patch) (5,571 bytes; SHA-256 `856db53bf84afe864197eafca1d20563f0382e7571baca04009c1122fb467e78`). Patch commit `7a8c9d7e0455ddefd576ba66c250ce054e50e27a`; verified exact content. No existing Brig fork found; no upstream PR, issue or comment created. ChatGPT Dot-generated; Aditya has not personally reviewed or signed off on this draft.

### Quint — [#1186](https://github.com/quint-co/quint/issues/1186)
- Base: `2cc1e378af2d6099e952de647182488c54e7d4be` (upstream main, CLI 0.35.1). Issue marked bug, usability and modularity by project members; live issue header/timeline shows no assignee, claim, or linked PR. Inspected five open PRs returned by the live `"--match"` search (#2157, #2037, #1960, #1873, #975); their descriptions cover other work. Recent external PRs have merged. Quint's [contribution policy](https://github.com/quint-co/quint/blob/main/CONTRIBUTING.md#note-on-ai-assisted-contributions) accepts original, tested, disclosed AI-assisted code with human review.
- Reproduced the unusable rerun hint: `quint test --main Extra` reports `--match=Extra::Failing::CoreTest`, but matching only the raw definition name wrongly selects zero tests. The shared CLI filter now also matches the fully qualified name from the same helper both evaluators use for reporting. Existing unqualified regular-expression matching remains supported. A fixture with passing/failing instances and integration tests prove the reported name selects only the intended failing instance; unqualified matching still selects both. Added a changelog entry.
- Node 24.24.0; `npm ci --cache /tmp/quint-npm-cache --no-audit --no-fund`, `npm run compile`, targeted Prettier and ESLint checks passed. New TypeScript regression test fails before the change and passes after (1/2 -> 2/2; the compatibility check passed both times). Same regression selection passed against the project's released Rust evaluator v0.8.0 (2/2). Direct CLI runs selected only the intended failing instance (exit 1) or passing instance (exit 0) on both backends.
- Full `npm test`: **1,044 passed**, using a writable temporary HOME and released Rust evaluator. Full TypeScript test-command integration `txm --jobs 3 integration-tests/runtime/typescript/test.md`: **37/37 passed**; Rust test-command integration `txm --jobs 2 integration-tests/runtime/rust/test.md`: **29/29 passed**. REPL integration: TS 26/26, Rust 28/28. The initial simultaneous broader run-command integrations had one failure apiece (shared temporary filenames: TS 39/40, Rust 37/38); each failed case passed when run separately. Do not claim complete CI: full backend build-from-source, verification/distribution/language integrations and cross-platform gates remain unrun. No edits to the upstream repository.
- Tested code-only handoff: [quint-issue-1186.patch](./quint-issue-1186.patch) (4,164 bytes, SHA-256 `8241593e2e629b8575a0df0ab7bd1be7b4dedd83b5dbc4d1f61efc42ffaf7f3b`), patch commit `0d00413a1eee9df6c1d6fe14707a92661dd2796e`. Exact content verified, diff check and forward/reverse apply checks passed. No existing Quint fork found; no upstream PR, issue or comment posted. ChatGPT Dot-generated; not personally reviewed by Aditya.

### Quint — [#1488](https://github.com/quint-co/quint/issues/1488), investigation only
- Reproduced QNT099 on the same pristine main commit. The current call-graph calculation makes the instance depend on itself when the constant override refers to a constructor imported by that same instance. An exploratory self-edge removal made typechecking pass but the real evaluator subsequently failed with a stack overflow; that change was reverted and **must not be submitted**. A separate type module imported by both modules (the issue's documented workaround) passed typechecking and one real TypeScript evaluator test. No patch retained; a robust language/instantiation change is larger than a small fix.

### Sphinx — [#13904](https://github.com/sphinx-doc/sphinx/issues/13904)
- Base: `456bf308c6fdf530a7f3e03098462470381bca93` (upstream master, development 9.3.0). Open bug with an independent user confirmation. Read the live issue header and activity: no assignee or upstream claim/PR, only downstream workarounds. A live open-PR search for "default role" returned #8313, which is unrelated C-domain name resolution. Recent independent bug fix #14797 merged within two days. Sphinx's [AI policy](https://github.com/sphinx-doc/sphinx/blob/master/doc/internals/ai-policy.rst) permits AI-assisted code but requires disclosure, human review, and **human submission** of the PR; no agent-generated public communication.
- Reproduced the reported `SphinxError: cannot determine default role!` on current master with two source documents: first sets `.. default-role:: any`, second contains plain interpreted text. The parser stopped entering the existing default-role cleanup context when no global `default_role` config was set, letting the first document's role leak into later documents. For the `py:class` role the same leak silently produces the wrong node instead of a crash. Always enter the existing context so a document-local role is cleared after parsing; keep configured roles and valid directive behavior. This fixes the reproduced cross-document leak, not arbitrary invalid markup or all possible sources of the error. Added three regression cases (`any`, `py:class`, `pep`) and a changelog entry.
- Python 3.13.5, Docutils 0.23.2. Focused `python -m pytest -q tests/test_markup/test_markup.py -k default_role`: **3 failed, 2 passed before**; **5 passed after**. A real `sphinx-build -E -b dummy` reproduction went from exit 2 to exit 0 (the first intentionally unresolved reference still emits an ordinary warning). Ruff 0.17.1 check and format check passed on affected files; Git diff check and forward/reverse apply checks passed.
- Broader `python -m pytest -q tests/test_markup tests/test_directives tests/test_util tests/test_builders tests/test_roles.py tests/test_application.py`: **1,180 passed, 22 skipped, 1 failed**. The identical suite on pristine base has **1,177 passed, 22 skipped, the same 1 failure** (`test_add_source_parser`, unrelated extra `.md` source suffix, before a document is parsed).
- Additional `python -m pytest -q tests/test_ext_autodoc tests/test_ext_autosummary tests/test_domains tests/test_ext_intersphinx tests/test_transforms tests/test_application.py`: **627 passed, 1 failed** (`test_cython`). Retrying that test with a writable temporary HOME exposed missing Python 3.13 development header `Python.h`; pristine base reproduced the identical compiler failure. Do not claim a fully green suite or full CI run. Full cross-platform, optional tooling and remaining test groups unrun.
- Tested code-only handoff: [sphinx-issue-13904.patch](./sphinx-issue-13904.patch) (3,592 bytes, SHA-256 `58d9f3397faaa86d0ebb0d2f2c0da2cfc664d05222bc4d8e6438a61530cae910`); patch commit `231fbc83eaab8afff1b3f6f9a926f942b2e2ab33`. Exact content re-read and verified. No existing Sphinx fork found; no upstream PR, issue or comment posted. ChatGPT Dot-generated, not personally reviewed by Aditya.

## Existing PR status (read-only)

### pandas — [#73243](https://github.com/pandas-dev/pandas/pull/73243)
- Draft at `6db7e5c` when checked; all four Windows jobs fail the same LF-only assertion in `test_quote_nonnumeric_roundtrip_missing`. Explicit `lineterminator="\n"` on the fixture's `to_csv` call is the proposed correction.
- Issue number and honest disclosure were observed on the PR. No Dot edits, comments, or pushes; personal review and contributor push remain separate.

## Needs Aditya

- **Sphinx:** personally review and understand the #13904 patch, verify remaining checks in a suitable environment and disclose AI assistance. Sphinx requires the human contributor to submit any PR themselves; Dot must not submit one.

- **Quint:** personally review the #1186 draft and confirm the remaining required checks in an appropriate environment before any submission. No approval to open a PR has been given.

- **Brig:** review the patch and personally confirm the change and required DCO sign-off before any submission. The required full gates need a Linux environment that supports local Unix sockets; leave the patch as a draft until verified. No approval to open a PR has been given.

- **Vite:** browser tests remain blocked in the cloud environment. A working Playwright Chromium in a permitted environment is needed to finish them; do not install software on the Mac without permission.
- **pandas:** contributor must personally review the changes, push the test correction if still needed, verify CI and pandas-review, and request review only once ready.
- **xarray/Dask:** no approval needed for the archived duplicate drafts; leave the existing contributors' PRs alone.

## Candidate screening — 18:40 IST

- Narwhals allows AI-assisted code subject to human review, but #4385 already has PR #4386, #4381 has PR #4382, #4165 has PR #4167 and an additional contributor claim, and #4210 has PR #4212. Skip these.
- Dask #12359 has open PR #12406 and draft PR #12703. Skip. ESLint's AI policy requires accepted issues; no unassigned accepted bug found in this check. No new patch prepared from these candidates.
- For future selection, inspect the live GitHub issue header, timeline, and named PRs, not just the sidebar Development section or issue-search results. A header can identify competing PRs even when Development says none.

## Coordination
Only write this status branch for handoff updates. Do not impersonate Aditya, touch his pandas PR, open PRs/issues or submit comments without his explicit yes. No force pushes. Aditya asked Dot to continue work independently and record progress here; do not contact or trigger Claude directly until Aditya requests it.
