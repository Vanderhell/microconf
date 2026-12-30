# Changelog

## 2.0.0 - 2026-12-30

- Fixed the persistence record layout: the commit marker no longer overlaps the CRC32.
- Introduced storage format v2 with a NOR-compatible erased-to-committed marker. The reader rejects v1 records; no automatic migration or erase is performed by load. Back up or export old settings before explicitly provisioning v2 storage.
- Fixed generated CMake names/float options and enabled runtime CTest in existing CI workflows.
- Verified all four names/float configurations locally, including simulated NOR write interruptions and install consumers.

- Reworked the public ABI around fixed-width error/type identifiers.
- Added caller-owned `mconf_t` context validation and schema fingerprints.
- Replaced raw-struct persistence with canonical, field-aware two-slot records.
- Added CMake packaging, consumer examples, release workflow, and expanded docs.
- Physical flash and exhaustive power-loss verification remain outside the local host tests.

## 1.0.0 - 2026-03-20

- Initial public release of `microconf`.
