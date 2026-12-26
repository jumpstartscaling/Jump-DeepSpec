# Jump-DeepSpec source dossier

[Source revision](https://github.com/jumpstartscaling/Jump-DeepSpec/commit/6443750b5cc6317b9dfd6e971b272577281c8d1c) · GitHub ID 1284247626

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 90 tracked paths at the checked commit. It contains 0 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Split a dataset for training and evaluation](https://github.com/jumpstartscaling/Jump-DeepSpec/blob/6443750b5cc6317b9dfd6e971b272577281c8d1c/scripts/data/download_and_split.py#L187-L187) — Use the configured test fraction and seed to split the dataset and write separate training and evaluation files.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Split a dataset for training and evaluation](https://github.com/jumpstartscaling/Jump-DeepSpec/tree/6443750b5cc6317b9dfd6e971b272577281c8d1c/scripts/data) · [line 187](https://github.com/jumpstartscaling/Jump-DeepSpec/blob/6443750b5cc6317b9dfd6e971b272577281c8d1c/scripts/data/download_and_split.py#L187-L187)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `988567b95c7c8bc46f643a03fe6a435c6aa42505` and the count with 90 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 6443750b5cc6317b9dfd6e971b272577281c8d1c^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 6443750b5cc6317b9dfd6e971b272577281c8d1c | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read split a dataset for training and evaluation
git show 6443750b5cc6317b9dfd6e971b272577281c8d1c:scripts/data/download_and_split.py | nl -ba | sed -n '185,189p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
