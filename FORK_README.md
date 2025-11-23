# Jot's Isar Fork

## Overview

This is Jot's maintained fork of Isar database. The original Isar repository was abandoned in 2023, blocking critical SDK upgrades for Jot.

**Fork Maintainer**: Jot Development Team  
**Original Repository**: https://github.com/isar/isar  
**Community Fork**: https://github.com/isar-community/isar  
**Jot Project**: https://github.com/LarryAlexander/jot

---

## Why We Forked

**Problem**: Original Isar abandoned, blocking modern Flutter/Dart SDK upgrades

- `isar_generator` locked to `analyzer <6.0.0`, conflicts with Riverpod lints
- Flutter 3.32 / Dart 3.9 upgrades blocked by outdated code generation
- No maintainer response for 2+ years despite critical issues

**Solution**: Fork and maintain ourselves

- Preserve Jot's excellent database performance
- Avoid massive refactor to alternative databases
- Enable Jot-specific optimizations
- Contribute back to community when beneficial

---

## Branch Strategy

- **`main`**: Stable releases, protected, CI-gated
- **`jot-dev`**: Active development, feature branches merge here
- **`upstream-community`**: Tracking branch for community fork

---

## Quick Start

### For Jot Integration

Add to `pubspec.yaml`:

```yaml
dependencies:
  isar:
    git:
      url: https://github.com/LarryAlexander/isar.git
      ref: main
      path: packages/isar
  isar_flutter_libs:
    git:
      url: https://github.com/LarryAlexander/isar.git
      ref: main
      path: packages/isar_flutter_libs
```

Then run:

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
```

### For Local Development

1. Clone this fork:

   ```bash
   git clone https://github.com/LarryAlexander/isar.git
   cd isar
   ```

2. Set up remotes:

   ```bash
   git remote add upstream https://github.com/isar/isar.git
   git remote add community https://github.com/isar-community/isar.git
   ```

3. Run tests:
   ```bash
   cd packages/isar
   dart pub get
   dart test
   ```

---

## SDK Compatibility

| Component | Jot Current | Fork Target |
| --------- | ----------- | ----------- |
| Flutter   | 3.9.0       | 3.32.0+     |
| Dart      | 3.2.x       | 3.9.x+      |
| Analyzer  | <6.0.0 ❌   | >=6.0.0 ✅  |
| iOS       | 14+         | 14+         |
| macOS     | 11+         | 11+         |

---

## Quality Gates

Every PR to `main` must pass:

- ✅ All Isar unit tests passing
- ✅ Code generation smoke test (fixture project)
- ✅ `dart analyze --fatal-infos --fatal-warnings` clean
- ✅ Platform builds (iOS, macOS) successful
- ✅ Jot integration test passing
- ✅ No performance regression (>5% threshold)

---

## Fork Changelog

See [`CHANGELOG_FORK.md`](./CHANGELOG_FORK.md) for detailed fork-specific changes.

### Summary of Fork Modifications

- **Phase 0** (Nov 2025): Initial fork setup, CI pipeline, documentation
- **Phase 1** (Planned): Analyzer 6.x compatibility, Dart 3.9 support
- **Phase 2** (Planned): Cherry-pick community fixes, native layer updates
- **Phase 3** (Planned): Jot integration, regression testing
- **Phase 4** (Planned): Safety rails, health checks, observability

---

## Contributing

We welcome contributions! Please see [`CONTRIBUTING_FORK.md`](./CONTRIBUTING_FORK.md) for guidelines.

**Cherry-Picking from Community Fork**:

1. Identify useful commit in `isar-community/isar`
2. Test locally with full CI suite
3. If all tests pass, submit PR to our `jot-dev` branch
4. Document in `CHANGELOG_FORK.md`

**Submitting Upstream**:

- Generic fixes should be submitted to `isar-community` as well
- Jot-specific optimizations stay in our fork

---

## License

Apache 2.0 (same as original Isar)

See [`LICENSE`](./LICENSE) for full text.

---

## Support

- **Jot Issues**: https://github.com/LarryAlexander/jot/issues
- **Fork Tracking**: https://github.com/LarryAlexander/jot/issues/119

---

## Acknowledgments

Thank you to:

- **Simon Leier** (@simc) - Original Isar creator
- **Isar Community** - Continued maintenance efforts
- All Isar contributors - For the excellent foundation

---

**Last Updated**: November 23, 2025  
**Fork Status**: Phase 0 - Initial Setup
