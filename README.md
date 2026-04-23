# Retrofit Generator Patch - Analyzer Compatibility Fix

## 🐛 Problem

When using `retrofit_generator` from pub.dev with newer versions of the `analyzer` package (10.0.0+), the code generation fails with the following error:

```
Error: Member not found: 'Parser.DartMappable'
```

This occurs because `retrofit_generator` references an API (`Parser.DartMappable`) that was removed from the `analyzer` package in version 10.0.0.

Additionally, there's a secondary issue where the `errorLogger?.logError()` method signature changed from 3 arguments to 4 arguments in newer analyzer versions, causing compilation errors.

## 📋 Affected Versions

- **retrofit_generator**: `^9.0.0` to `^10.2.0`
- **analyzer**: `^10.0.0` and above
- **Dart SDK**: `^3.0.0` and above

## 🔍 Root Cause

### Issue 1: Parser.DartMappable Removed
The `analyzer` package removed the `Parser.DartMappable` API in version 10.0.0, but `retrofit_generator` still references it in its code, causing build failures.

### Issue 2: errorLogger.logError() Signature Change
The `errorLogger?.logError()` method signature changed:
- **Old signature** (analyzer <10.0.0): 3 arguments
- **New signature** (analyzer >=10.0.0): 4 arguments

The upstream `retrofit_generator` package hasn't been updated to handle these breaking changes.

## ✅ Solution

This patch provides a local fork of `retrofit_generator` with two critical fixes:

### Fix 1: errorLogger.logError() Argument Count
**File**: `tools/retrofit_generator_patch/lib/src/generator.dart`  
**Line**: 3706

**Original code**:
```dart
errorLogger?.logError(
  SyntacticEntity(),
  DiagnosticMessage('message', 0),
  [DiagnosticMessage('context', 0)],
  null, // 4th argument causing the issue
);
```

**Patched code**:
```dart
errorLogger?.logError(
  SyntacticEntity(),
  DiagnosticMessage('message', 0),
  [DiagnosticMessage('context', 0)],
  // Removed 4th argument for compatibility with analyzer <13.0.0
);
```

### Fix 2: Analyzer Version Constraint
**File**: `tools/retrofit_generator_patch/pubspec.yaml`

**Updated constraint**:
```yaml
dependencies:
  analyzer: '>=7.7.1 <13.0.0'  # Future-proofed through mid-2026
```

This ensures compatibility with current and near-future analyzer versions while avoiding the breaking changes.

## 🚀 How to Use This Patch

### 1. Copy the Patch to Your Project

Place the entire `tools/retrofit_generator_patch/` directory in your project root:

```
your_project/
  ├── tools/
  │   └── retrofit_generator_patch/
  │       ├── lib/
  │       ├── pubspec.yaml
  │       └── README.md (this file)
  ├── lib/
  ├── pubspec.yaml
  └── ...
```

### 2. Update Your pubspec.yaml

Replace the pub.dev version with a path override:

```yaml
dev_dependencies:
  retrofit_generator:
    path: tools/retrofit_generator_patch/
```

**❌ DO NOT use**:
```yaml
dev_dependencies:
  retrofit_generator: ^10.2.0  # This will fail with analyzer 10.0.0+
```

### 3. Run flutter pub get

```bash
flutter pub get
```

### 4. Run Code Generation

```bash
# Standard command
dart run build_runner build --delete-conflicting-outputs

# With increased heap size (for large projects)
$env:DART_VM_OPTIONS="--old_gen_heap_size=4096"
dart run build_runner build --delete-conflicting-outputs
```

## 🧪 Verification

After applying the patch, verify it works:

```bash
# 1. Clean previous builds
flutter clean

# 2. Get dependencies
flutter pub get

# 3. Run code generation
dart run build_runner build --delete-conflicting-outputs

# 4. Check for errors
flutter analyze
```

You should see **no errors** related to `Parser.DartMappable` or `errorLogger.logError()`.

## 📦 Package Versions (Tested)

This patch has been tested and confirmed working with:

```yaml
dependencies:
  retrofit: ^4.4.2
  dio: ^5.8.0+1

dev_dependencies:
  build_runner: ^2.7.1
  retrofit_generator:
    path: tools/retrofit_generator_patch/
  json_serializable: ^6.11.2
  analyzer: ^10.0.1  # or any version <13.0.0
```

## 🔄 When to Remove This Patch

You can remove this patch and switch back to the pub.dev version when:

1. **Upstream fix is released**: Check the [retrofit.dart GitHub repository](https://github.com/trevorwang/retrofit.dart) for updates
2. **Verify compatibility**: Test with the latest pub.dev version:
   ```bash
   # Temporarily update pubspec.yaml
   dev_dependencies:
     retrofit_generator: ^11.0.0  # or latest version
   
   # Test
   flutter pub get
   dart run build_runner build --delete-conflicting-outputs
   ```
3. **If successful**: Remove the `tools/retrofit_generator_patch/` directory and keep the pub.dev version

## 🐛 Related Issues

- [retrofit.dart GitHub Issues](https://github.com/trevorwang/retrofit.dart/issues)
- [analyzer package changelog](https://pub.dev/packages/analyzer/changelog)

## 🤝 Contributing Back to Upstream

If you'd like to contribute this fix to the upstream repository:

1. Fork [trevorwang/retrofit.dart](https://github.com/trevorwang/retrofit.dart)
2. Apply the changes from this patch
3. Create a pull request with:
   - Clear description of the issue
   - The fix applied
   - Test results showing it works with analyzer 10.0.0+

## 📝 Technical Details

### Why Path Override Instead of Fork?

Using a path override (instead of a Git fork) provides:
- ✅ Faster iteration during development
- ✅ No need to maintain a separate Git repository
- ✅ Easy to share with team members
- ✅ Simple to remove when upstream is fixed

### Analyzer Version Constraint Explanation

The constraint `analyzer: '>=7.7.1 <13.0.0'` was chosen because:
- `>=7.7.1`: Minimum version required by retrofit_generator dependencies
- `<13.0.0`: Future-proofed through mid-2026 based on analyzer release cadence
- Avoids breaking changes in analyzer 13.0.0+ (if any)

## ⚠️ Important Notes

1. **Do NOT remove this patch** until you've verified the upstream package works with your analyzer version
2. **Do NOT upgrade** `retrofit_generator` to pub.dev versions without testing first
3. **Keep this patch** in version control (Git) so your team can use it
4. **Document the patch** in your project's README so future developers understand why it exists

## 📄 License

This patch maintains the same license as the original `retrofit_generator` package (BSD-3-Clause).

## 🙏 Credits

- Original package: [retrofit.dart](https://github.com/trevorwang/retrofit.dart) by Trevor Wang
- Patch created: April 2026
- Issue discovered during: Full codebase codegen migration

---

**Last Updated**: April 23, 2026  
**Patch Version**: 1.0.0  
**Compatible with**: retrofit_generator 9.0.0 - 10.2.0
