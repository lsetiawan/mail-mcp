# Troubleshooting

**Load when:** a documented command fails or behaves unexpectedly.

## Issue: `okf` not found or command fails

**Solution:** Run `pixi install` first, then use `pixi run okf ...`.

## Issue: `cargo fmt -- --check` fails

**Solution:** Run `cargo fmt`, re-stage the files, and re-run the check.

## Issue: Modifying pixi.toml breaks the environment

**Solution:**

```bash
# Validate syntax, reinstall environment
pixi install

# If still broken, remove and reinstall
rm -rf .pixi
pixi install
```

## Issue: Platform-specific problems (non-macOS)

**Solution:** Edit `pixi.toml` and add platforms:

```toml
platforms = ["osx-arm64", "linux-64", "win-64"]
```

Then run `pixi install`.
