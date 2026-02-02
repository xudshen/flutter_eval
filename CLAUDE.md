# CLAUDE.md - AI Assistant Guide for flutter_eval

## Project Overview

**flutter_eval** is a Flutter bridge library for [dart_eval](https://pub.dev/packages/dart_eval) that enables dynamic Flutter app execution. It allows:
- **Code push/hot-swapping**: Dynamically update parts of your app via over-the-air updates
- **Dynamic widget loading**: Load UI from a server at runtime
- **Runtime code evaluation**: Execute code based on user input (e.g., calculators)

The library uses dart_eval's custom bytecode interpreter (EVC format) and supports all Flutter platforms including iOS.

**Version**: 0.8.2 | **License**: BSD-3-Clause

## Technology Stack

- **Dart SDK**: >=3.4.0 <4.0.0
- **Flutter SDK**: >=3.19.0 <4.0.0
- **Core dependency**: dart_eval ^0.8.1
- **Platforms**: Android, iOS, Linux, macOS, Web, Windows

## Directory Structure

```
flutter_eval/
├── lib/                           # Main source library
│   ├── flutter_eval.dart          # Main public API export
│   ├── animation.dart             # Animation exports
│   ├── cupertino.dart             # Cupertino exports
│   ├── foundation.dart            # Foundation exports
│   ├── gestures.dart              # Gestures exports
│   ├── material.dart              # Material Design exports
│   ├── painting.dart              # Painting/styling exports
│   ├── security.dart              # Security API exports
│   ├── services.dart              # Services exports
│   ├── ui.dart                    # UI/dart:ui exports
│   ├── widgets.dart               # Widget exports
│   └── src/                       # Implementation
│       ├── flutter_eval.dart      # Core widgets (CompilerWidget, EvalWidget, etc.)
│       ├── flutter_eval_security.dart # Permission classes
│       ├── animation/             # Animation wrapper classes
│       ├── foundation/            # Foundation wrappers
│       ├── gestures/              # Gesture detail wrappers
│       ├── material/              # Material Design wrappers (30+ files)
│       ├── painting/              # Painting/decoration wrappers
│       ├── rendering/             # Rendering layer wrappers
│       ├── scheduler/             # Scheduler/ticker wrappers
│       ├── services/              # Services wrappers (MethodChannel, etc.)
│       ├── sky_engine/ui/         # Low-level UI wrappers
│       └── widgets/               # Widget wrappers
├── test/                          # Unit tests
├── example/                       # Example Flutter app
├── examples/code_push_app/        # Code push example with hot_update
├── tool/                          # Build tools (generate_bindings.dart)
└── .github/workflows/             # CI/CD configuration
```

## Key Source Files

### Core API (`lib/src/flutter_eval.dart`)

1. **CompilerWidget** - Compiles and runs Dart source at runtime
2. **RuntimeWidget** - Loads and runs pre-compiled EVC bytecode
3. **EvalWidget** - Smart mode-switching (compile in debug, load in release)
4. **HotSwapLoader** - Root widget for managing hot-swap updates
5. **HotSwap** - Individual widget that can be hot-swapped

### Plugin System (`lib/src/flutter_eval.dart`)

- **FlutterEvalPlugin** implements `EvalPlugin` from dart_eval
- Exported as `const flutterEvalPlugin = FlutterEvalPlugin()`
- Two phases: `configureForCompile()` and `configureForRuntime()`

## Code Conventions

### Naming Conventions

- **Wrapper classes**: Prefixed with `$` (e.g., `$Widget`, `$Container`, `$Text`)
- **Compile-time metadata**: `$declaration`, `$type`
- **Constructor methods**: `$new`, `$from*` (e.g., `$Rect.$fromLTRB`)
- **Factory methods**: Static with `$` prefix (e.g., `$BorderRadius.$all`)
- **Property accessors**: `$getProperty()`, `$setProperty()`
- **Static property getters**: `$propertyName` (e.g., `$Alignment.$center`)
- **Source definitions**: Const strings ending with "Source" (e.g., `widgetsBasicSource`)

### Wrapper Implementation Pattern

Each Flutter class has a corresponding wrapper implementing both the Flutter class and `$Instance`:

```dart
class $Container implements Container, $Instance {
  static const $type = BridgeTypeRef(BridgeTypeSpec(...));
  static const $declaration = BridgeClassDef(...);

  $Container.wrap(this.$value);
  final Container $value;

  @override
  $Value? $getProperty(Runtime runtime, String identifier) { ... }

  @override
  void $setProperty(Runtime runtime, String identifier, $Value value) { ... }

  @override
  int $getRuntimeType(Runtime runtime) { ... }

  static $Value? $new(Runtime runtime, $Value? target, List<$Value?> args) { ... }
}
```

### File Organization

- **Library files** (`lib/*.dart`): Re-export public APIs from src/
- **Implementation files** (`lib/src/*.dart`): Group by Flutter package structure
- **Subdirectories**: Mirror Flutter's package structure (material/, widgets/, etc.)

## Development Workflow

### Running Tests

```bash
flutter test
```

Tests are located in `test/` and use `flutter_test` framework.

### Building Bindings

```bash
make flutter_bindings
# or manually:
flutter pub get
flutter test tool/generate_bindings.dart || true
```

### Linting

Uses `flutter_lints` package. Configuration in `analysis_options.yaml`:
```yaml
include: package:flutter_lints/flutter.yaml
```

Run analysis:
```bash
flutter analyze
```

## Adding New Widget Wrappers

When adding support for a new Flutter widget:

1. **Create wrapper class** in appropriate subdirectory (e.g., `lib/src/material/new_widget.dart`)

2. **Define type and declaration**:
```dart
static const $type = BridgeTypeRef(
  BridgeTypeSpec('package:flutter/src/material/new_widget.dart', 'NewWidget'));

static const $declaration = BridgeClassDef(
  BridgeClassType($type, isAbstract: false, $extends: $Widget.$type),
  constructors: { ... },
  methods: { ... },
  wrap: true);
```

3. **Implement constructor**:
```dart
static $Value? $new(Runtime runtime, $Value? target, List<$Value?> args) {
  return $NewWidget.wrap(NewWidget(
    param1: args[0]?.$value,
    param2: args[1]?.$value,
  ));
}
```

4. **Implement property access**:
```dart
@override
$Value? $getProperty(Runtime runtime, String identifier) {
  switch(identifier) {
    case 'property': return $Type.wrap($value.property);
  }
  return _superclass.$getProperty(runtime, identifier);
}
```

5. **Register in FlutterEvalPlugin**:
   - Add `$declaration` in `configureForCompile()`
   - Call `configureForRuntime()` in the runtime phase

6. **Add source stub** if needed for imports/autocomplete

## Security Model

Two permission classes extend dart_eval's `Permission`:

1. **AssetPermission**: Control access to Flutter assets
```dart
AssetPermission(Pattern matchPattern)  // Match pattern-based access
AssetPermission.asset(String asset)    // Specific asset access
AssetPermission.any                    // Allow all asset access
```

2. **MethodChannelPermission**: Control MethodChannel access
```dart
MethodChannelPermission(String channel)  // Allow specific channel name
```

Applied via `permissions` parameter on all eval widgets.

## Testing Guidelines

### Test Structure

```dart
void main() {
  late final Compiler compiler;

  setUpAll(() {
    compiler = Compiler();
    compiler.addPlugin(flutterEvalPlugin);
  });

  test('Description', () {
    final program = compiler.compile({
      'example': {
        'main.dart': '''
        import 'package:flutter/material.dart';
        // ... test code
        '''
      }
    });
    final runtime = Runtime(program.write().buffer.asByteData());
    runtime.addPlugin(flutterEvalPlugin);
    final result = runtime.executeLib('package:example/main.dart', 'main');
    expect(result, ...);
  });

  testWidgets('Widget test', (WidgetTester tester) async {
    // ... compile and run
    await tester.pumpWidget(result);
    // ... assertions
  });
}
```

### Key Testing Patterns

- Use `compiler.compile()` with inline Dart source
- Create `Runtime` from compiled bytecode
- Add `flutterEvalPlugin` to both compiler and runtime
- Use `executeLib()` to run and get results
- For widget tests, use `tester.pumpWidget()` with the result

## CI/CD

GitHub Actions workflows in `.github/workflows/`:

- **test.yaml**: Runs `flutter test` on pull requests to master
- **generate_bindings.yaml**: Automated binding generation

## Common Pitfalls

1. **Missing runtime registration**: Always call both `configureForCompile()` and `configureForRuntime()`

2. **Incorrect argument handling**: Arguments in `$new` are positional including named params. Use `args[n]?.$value` with null fallbacks.

3. **Property access fallthrough**: Always call superclass `$getProperty`/`$setProperty` for unhandled identifiers

4. **Type wrapping**: Always wrap return values with appropriate `$Type.wrap()` in `$getProperty`

5. **Plugin registration order**: Add plugin to compiler BEFORE compile, and to runtime BEFORE execute

## Useful Commands

```bash
# Run all tests
flutter test

# Run specific test file
flutter test test/flutter_eval_test.dart

# Analyze code
flutter analyze

# Get dependencies
flutter pub get

# Generate bindings
make flutter_bindings
```

## External Resources

- [dart_eval documentation](https://pub.dev/packages/dart_eval)
- [flutter_eval on pub.dev](https://pub.dev/packages/flutter_eval)
- [GitHub repository](https://github.com/ethanblake4/flutter_eval)
