# Astro-star source dossier

[Source revision](https://github.com/jumpstartscaling/Astro-star/commit/90b8b9087495324ed2570ba8b2fe4f682f92ddec) · GitHub ID 1189002538

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 2 tracked paths at the checked commit. It contains 0 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

The site is packaged as a ZIP archive. Require a reviewed source tree or an immutable upstream source link before citing code.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The [source tree](https://github.com/jumpstartscaling/Astro-star/tree/90b8b9087495324ed2570ba8b2fe4f682f92ddec) supports an inventory check only. No operation or exact line is asserted.

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `252d27a2f28236140b77ade74b8961110b9c0adb` and the count with 2 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 90b8b9087495324ed2570ba8b2fe4f682f92ddec^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 90b8b9087495324ed2570ba8b2fe4f682f92ddec | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
