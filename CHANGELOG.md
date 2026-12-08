# Changelog

eider-logging's versions (semver). Before 1.0 the MAJOR.MINOR is the Eider toolchain's it goes
with (`eider` in eider.toml), the PATCH its own.

## 0.10.0

For Eider 0.10: the version and the `eider` series move to 0.10 with the toolchain; no source changes.

## 0.9.0

For Eider 0.9: the version and the `eider` series move to 0.9 with the toolchain; no source changes.

## 0.8.0

For Eider 0.8: the version and the `eider` series move to 0.8 with the toolchain; no source changes.

## 0.7.1

For Eider 0.7.10. No library change; the 0.7.0 section of this file is corrected.

## 0.7.0

First release, for Eider 0.7 (`eider = "0.7"`): `std/log` of Eider 0.7.2 moved out of std (eider-lang #216).

- The API is std/log's under the package name: `import logging`, `logging.new`, `to_stdout`, `fields`, `format`, `rfc3339`, `Logger` with `with`, `at`, `enabled`, `log`, `debug`, `info`, `warn`, `error`.
- Added (eider-lang #213): the level `Off` (`logging.off()`; nothing is written at or below it) and a memory sink for tests (`logging.memory()`, `logging.to_memory`, `Memory.records`, `lines`, `len`, `clear`, `Record.field`).
- Added: `Logger.with_context(f)`, a function supplying fields for every record written, the hook for trace and span ids (eider-lang #215).
- Changed: `Logger` has a fourth field (`ctx`) and `Dest` a variant `Mem`; build a logger with `new`, `to_stdout` or `to_memory`.
