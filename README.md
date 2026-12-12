# noqeri-fs

A Noqeri fs library for Noqeri edition 2026. The source stays portable; host-dependent operations are exposed only through explicit, validated extern boundaries.

## Layout

- `package.noqeri`: canonical package manifest.
- `src/fs.noqeri`: exported library source.
- `tests/release_smoke.noqeri`: deterministic source-level smoke fixture.
- `API_REFERENCE.md`: public API and host-boundary notes.

Run the smoke fixture with the Noqeri compiler available in the SDK:

```sh
noqeri check src/fs.noqeri
noqeri test tests
```

The canonical distribution archive is a deterministic `.ndl` tar.gz containing this manifest, source, docs, and tests.

## Host filesystem

Import `src/host.noqeri` for real OS-backed directory, file metadata, rename and copy operations. This module uses the Noqeri runtime ABI and is distinct from the in-memory volume API. It does not provide a security sandbox; callers must enforce trusted paths and symlink policy. Test it only inside a disposable working directory with `tests/host_smoke.noqeri`.
