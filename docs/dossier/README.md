# Jump-DeepSpec source dossier

[Source revision](https://github.com/jumpstartscaling/Jump-DeepSpec/commit/6443750b5cc6317b9dfd6e971b272577281c8d1c) · GitHub ID 1284247626

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 90 tracked paths at the checked commit. It contains 0 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Split a dataset for training and evaluation](https://github.com/jumpstartscaling/Jump-DeepSpec/blob/6443750b5cc6317b9dfd6e971b272577281c8d1c/scripts/data/download_and_split.py#L187-L187) — Use the configured test fraction and seed to split the dataset and write separate training and evaluation files.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
