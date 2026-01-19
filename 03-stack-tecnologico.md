# 🔧 Stack Tecnológico

## Core

### Flutter
- **Versión:** Latest stable
- **SDK:** Dart 3.10.0
- **Plataformas:** Android, iOS

### Dart
- **Versión:** 3.10.0
- **Null Safety:** ✅ Habilitado
- **Features:** Records, Patterns, etc.

## State Management

### Riverpod 2.x
- **Tipo:** StateNotifier, FutureProvider, Provider
- **Uso:** State management completo
- **Ventajas:** Type-safe, testable, performant

**Dependencia:**
```yaml
flutter_riverpod: ^2.x
```

## Base de Datos

### Isar
- **Tipo:** NoSQL database
- **Uso:** Cache local offline-first
- **Ventajas:** Rápido, type-safe, streams

**Dependencia:**
```yaml
isar: ^3.x
isar_flutter_libs: ^3.x
```

## Networking

### Dio
- **Tipo:** HTTP client
- **Uso:** Requests a PokeAPI
- **Interceptors:** Logging, Retry, Cache

**Dependencia:**
```yaml
dio: ^5.x
dio_cache_interceptor: ^3.x
dio_cache_interceptor_hive_store: ^3.x
```

## Programación Reactiva

### RxDart
- **Tipo:** Streams y observables
- **Uso:** Debounce, throttle en providers
- **Ventajas:** Control de flujo de datos

**Dependencia:**
```yaml
rxdart: ^0.28.x
```

## Utilidades

### Path Provider
- **Uso:** Rutas de archivos para Isar

### Responsive
- **Uso:** Diseño responsive

## Dependencias Principales

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.5.1
  isar: ^3.1.0+1
  isar_flutter_libs: ^3.1.0+1
  dio: ^5.4.0
  dio_cache_interceptor: ^3.4.2
  dio_cache_interceptor_hive_store: ^3.1.1
  rxdart: ^0.28.0
  path_provider: ^2.1.1
```

## Dev Dependencies

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.7
  isar_generator: ^3.1.0+1
```

## Versiones Mínimas

- **Flutter:** 3.10+
- **Dart:** 3.10+
- **Android:** API 21+
- **iOS:** 12.0+

---

**Última actualización:** 2026
