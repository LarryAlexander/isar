# Contributing to Jot's Isar Fork

Thank you for your interest in contributing to Jot's Isar fork! This document outlines guidelines for contributing to this maintained fork.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [How to Contribute](#how-to-contribute)
3. [Development Setup](#development-setup)
4. [Pull Request Process](#pull-request-process)
5. [Testing Requirements](#testing-requirements)
6. [Commit Message Format](#commit-message-format)
7. [Cherry-Picking from Community](#cherry-picking-from-community)

---

## Code of Conduct

Be respectful, constructive, and professional. We're all here to improve Isar for Jot and the community.

---

## How to Contribute

### Types of Contributions

**Bug Fixes**:

- Fix analyzer compatibility issues
- Resolve platform-specific build problems
- Address data corruption or crash bugs

**Enhancements**:

- Performance optimizations
- Better error messages
- Code generation improvements

**Documentation**:

- Improve fork documentation
- Add code examples
- Update migration guides

**Testing**:

- Add test coverage
- Improve CI pipeline
- Create integration tests

---

## Development Setup

### Prerequisites

- Flutter 3.32.x or later
- Dart 3.9.x or later
- Xcode (for iOS/macOS builds)
- Rust toolchain (if modifying native layer)

### Local Setup

1. **Clone the fork**:

   ```bash
   git clone https://github.com/LarryAlexander/isar.git
   cd isar
   ```

2. **Set up remotes**:

   ```bash
   git remote add upstream https://github.com/isar/isar.git
   git remote add community https://github.com/isar-community/isar.git
   ```

3. **Install dependencies**:

   ```bash
   cd packages/isar
   dart pub get
   ```

4. **Run tests**:

   ```bash
   dart test
   ```

5. **Test code generation**:
   ```bash
   cd test_fixtures/codegen_smoke_test  # (to be created)
   flutter pub get
   dart run build_runner build --delete-conflicting-outputs
   ```

---

## Pull Request Process

### Before Submitting

1. **Create a feature branch**:

   ```bash
   git checkout -b fix/analyzer-compatibility
   # or
   git checkout -b feat/performance-optimization
   ```

2. **Make your changes**:

   - Write clean, documented code
   - Follow existing code style
   - Add tests for new functionality

3. **Test thoroughly**:

   - Run: `dart test`
   - Run: `dart analyze --fatal-infos --fatal-warnings`
   - Test on iOS/macOS if platform-specific

4. **Update documentation**:
   - Update `CHANGELOG_FORK.md`
   - Add comments to complex code
   - Update `FORK_README.md` if needed

### Submitting PR

1. **Push to your fork**:

   ```bash
   git push origin fix/analyzer-compatibility
   ```

2. **Open PR to `jot-dev` branch** (not `main`):

   - Provide clear description of changes
   - Link to related issue (e.g., "Fixes #119")
   - List breaking changes (if any)
   - Include test results

3. **PR Review Process**:

   - CI must pass (all quality gates)
   - Code review by maintainer
   - Address feedback
   - Squash commits if requested

4. **Merge**:
   - PRs merge to `jot-dev` first
   - After validation, `jot-dev` merges to `main`

---

## Testing Requirements

### All PRs Must Include

**Unit Tests**:

- Cover new functionality
- Maintain or increase coverage
- Test edge cases

**Integration Tests**:

- End-to-end code generation tests
- Platform build tests (iOS, macOS)

**Regression Tests**:

- Ensure no breaking changes
- Run existing Isar test suite

### Running Tests

```bash
# Unit tests
cd packages/isar
dart test

# Analyzer
dart analyze --fatal-infos --fatal-warnings

# Code generation smoke test
cd test_fixtures/codegen_smoke_test
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter analyze --fatal-warnings

# Platform builds
flutter build ios --simulator  # iOS
flutter build macos            # macOS
```

---

## Commit Message Format

Use conventional commits:

```
type(scope): brief description

Longer explanation if needed.

Fixes: #issue_number
Cherry-picked-from: commit_sha (if applicable)
```

**Types**:

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `test`: Adding or updating tests
- `ci`: CI/CD changes
- `refactor`: Code restructuring
- `perf`: Performance improvement
- `chore`: Maintenance tasks

**Examples**:

```
fix(generator): update analyzer API for 6.x compatibility

Updated Element hierarchy usage to match analyzer 6.x breaking changes.
Tested with Dart 3.9.0 and Flutter 3.32.0.

Fixes: #119
Cherry-picked-from: isar-community@abc123f
```

```
feat(codegen): add Jot-like fixture models for testing

Created fixture models matching Jot's usage patterns:
- Note with embedded Attachment union types
- NoteVersion with large text fields
- Checkpoint with composite indexes

These fixtures will be used in CI smoke tests.
```

---

## Cherry-Picking from Community

### Process

1. **Identify Commit**:

   - Browse `isar-community/isar` for relevant fixes
   - Note commit SHA and description

2. **Fetch Community Branch**:

   ```bash
   git fetch community
   ```

3. **Cherry-Pick**:

   ```bash
   git checkout jot-dev
   git cherry-pick <commit-sha>
   ```

4. **Test Thoroughly**:

   - Run full CI suite locally
   - Test with Jot integration (if possible)

5. **Update Changelog**:

   - Add entry to `CHANGELOG_FORK.md`
   - Note: `Cherry-picked-from: isar-community@<sha>`

6. **Submit PR**:
   - PR to `jot-dev`
   - Mention cherry-pick source in description

### Guidelines

**Do Cherry-Pick**:

- ✅ Analyzer/SDK compatibility fixes
- ✅ Critical bug fixes (crashes, data corruption)
- ✅ Performance improvements with tests
- ✅ Platform-specific fixes (iOS, macOS, Android)

**Don't Cherry-Pick**:

- ❌ Experimental features without tests
- ❌ Breaking API changes (unless necessary)
- ❌ Commits that fail our CI
- ❌ Android-specific changes (unless needed for future)

---

## Quality Standards

### Code Quality

- Zero analyzer errors: `dart analyze --fatal-infos --fatal-warnings`
- All tests passing
- Code coverage maintained or increased
- Clean, documented code

### Performance

- No regressions >5% from baseline
- Benchmark critical operations
- Profile memory usage for changes

### Documentation

- Update `CHANGELOG_FORK.md` for all changes
- Add inline comments for complex logic
- Update README if user-facing changes

---

## Submitting Upstream

If you create a generic fix (not Jot-specific):

1. **Test in our fork first**
2. **Submit PR to `isar-community/isar`**:
   - Helps the broader community
   - Follows good OSS citizenship
3. **Keep Jot-specific optimizations in our fork**:
   - Don't pollute upstream with Jot internals

---

## Questions?

- Open an issue in Jot repository: https://github.com/LarryAlexander/jot/issues
- Reference fork tracking issue: #119

---

Thank you for contributing! 🎉

**Maintainer**: Jot Development Team  
**Last Updated**: November 23, 2025
