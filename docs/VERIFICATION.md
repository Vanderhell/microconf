# Verification

## Proven By Code Inspection In This Audit

- public API moved to fixed-width ABI types
- public schema entry layout no longer depends on `MCONF_ENABLE_NAMES`
- persistence code encodes field-aware canonical records instead of raw structs
- repository now contains package, consumer, workflow, and doc scaffolding

## Verified In GitHub Actions On 2026-07-02

- Linux GCC and Clang CMake configure/build matrix completed successfully
- Windows MSVC CMake configure/build completed successfully
- installed/generated CMake configuration is consumable by the in-tree build
- C and C++ consumer targets compile in the CI build graph

## Verified locally on 2026-12-30

- GCC host builds with UBSan, four names/float option combinations, 5/5 CTest each (20/20 total).
- Ordinary save/load and selection of the newer slot; seven simulated interrupted write boundaries per configuration using a NOR-style RAM backend.
- Installed-package C99 consumer smoke tests passed in all four configurations.
- Legacy format rejection verified without rewriting the simulated storage.

## Not Verified

- physical flash power-loss and endurance
- fault-injection sweep across every save interruption point
- ARM Cortex-M compile-only gates
- release workflow execution on a real tag
