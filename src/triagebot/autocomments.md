# Autocomments

Auto comments will automatically post comments to GitHub issues and PRs based on the `[autocomment]` configuration in `triagebot.toml`.

## Configuration

### Triggered by labels

Comments can be posted when another label is added.

The `trigger_labels` config option specifies which labels will cause this to trigger.

```toml
[autocomment.unique-name]
comment = """
This is the comment to be posted on GitHub.
"""
trigger_labels = [
    "good first issue",
]
exclude_labels = [
    "P-*",
]
```

Trigger and exclude labels support `*` glob patterns.

## Implementation

See [`src/handlers/autocomment.rs`](https://github.com/rust-lang/triagebot/blob/HEAD/src/handlers/autocomment.rs).
