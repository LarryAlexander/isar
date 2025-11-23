# Changelog - Jot's Isar Fork

All notable changes to Jot's Isar fork will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased] - Fork Phase 0

### Added

- Initial fork setup from `isar/isar` (original repository)
- Fork documentation:
  - `FORK_README.md` - Fork overview and quick start
  - `CHANGELOG_FORK.md` - Fork-specific changelog (this file)
  - `CONTRIBUTING_FORK.md` - Contributing guidelines
- Git remotes configured:
  - `upstream` - Original `isar/isar` (archived reference)
  - `community` - `isar-community/isar` (tracking for cherry-picks)
  - `origin` - `LarryAlexander/isar` (our fork)

### Changed

- None (baseline fork from original repository)

### Rationale

**Why We Forked**:

- Original Isar repository abandoned since 2023
- `isar_generator` locked to `analyzer <6.0.0`, blocking Dart 3.9+ / Flutter 3.32+ upgrades
- Jot requires modern SDK compatibility for Riverpod lints and future features
- Community forks (`isar-community`, `isar_plus`) lack rigorous CI/quality control
- Migration to alternative databases (Drift, ObjectBox) = massive refactor risk

**Decision**: Fork and maintain with strict quality gates, contribute back to community when beneficial.

---

## Future Phases

### Phase 1: Analyzer & SDK Compatibility (Planned)

**Goal**: Make Isar generator compatible with Dart 3.9.x, Flutter 3.32.x, analyzer 6.x

- [ ] Update `isar_generator` dependencies
- [ ] Fix analyzer API breaking changes
- [ ] Add Jot-like fixture models for code generation testing
- [ ] Resolve Dart 3.9 language feature warnings
- [ ] Document SDK compatibility baseline

### Phase 2: Cherry-Pick Community Fixes (Planned)

**Goal**: Integrate proven patches from community forks

- [ ] Audit `isar-community` and `isar_plus` for relevant fixes
- [ ] Cherry-pick platform-specific patches (iOS, macOS, Android)
- [ ] Update MDBX native binaries if needed
- [ ] Regression testing for all cherry-picked changes

### Phase 3: Jot Integration (Planned)

**Goal**: Integrate fork into Jot with zero behavioral changes

- [ ] Update Jot's `pubspec.yaml` to use forked Isar
- [ ] Run full Jot test suite with fork
- [ ] Performance baseline comparison
- [ ] Manual integration testing (CRUD flows, checkpoints, versions)

### Phase 4: Safety Rails (Planned)

**Goal**: Add health checks and observability

- [ ] Database health check API
- [ ] Backup/restore validation hooks
- [ ] Emergency data dump utility
- [ ] Error logging and monitoring

### Phase 5: Jot Optimizations (Future)

**Goal**: Tailor Isar for Jot's specific use cases

- [ ] Checkpoint grouping index optimizations
- [ ] Version diff caching strategies
- [ ] Full-text search tuning for notes
- [ ] Database compaction scheduler

---

## Maintenance Log

### 2025-11-23 - Phase 0 Setup

- Cloned original Isar repository
- Configured git remotes (upstream, community)
- Created fork documentation structure
- Prepared for CI pipeline setup

---

## License

Apache 2.0 (same as original Isar)
