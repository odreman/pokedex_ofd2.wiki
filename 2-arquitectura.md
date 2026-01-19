# 🏗️ Arquitectura

## Overview

El proyecto sigue **Clean Architecture** con separación clara de capas:
- **Presentation:** UI y widgets
- **Domain:** Lógica de negocio y modelos
- **Data:** Fuentes de datos (API y local)

## Capas de Arquitectura

### Presentation Layer
- **Screens:** Pantallas principales
- **Widgets:** Componentes reutilizables
- **Providers:** State management con Riverpod
- **State:** Estados de las features

**Ubicación:** `lib/features/{feature}/presentation/`

### Domain Layer
- **Models:** Modelos de dominio
- **Repositories:** Interfaces de repositorios
- **Services:** Servicios de negocio

**Ubicación:** `lib/features/{feature}/domain/`

### Data Layer
- **DataSources:** Remote y Local
- **Repositories:** Implementaciones
- **Schemas:** Schemas de Isar

**Ubicación:** `lib/features/{feature}/data/`

## State Management

### Riverpod
- **StateNotifier:** Para estado complejo
- **FutureProvider:** Para datos asíncronos
- **Provider:** Para dependencias

**Patrón:**
```dart
// State
class FeatureState {
  final AsyncValue<List<Model>> items;
  final String searchQuery;
  // ...
}

// Notifier
class FeatureNotifier extends StateNotifier<FeatureState> {
  // Lógica de negocio
}

// Provider
final featureNotifierProvider = 
    StateNotifierProvider<FeatureNotifier, FeatureState>((ref) {
  // ...
});
```

## Base de Datos

### Isar
- **Schemas:** Definidos con `@collection`
- **Offline-First:** Cache local con sincronización
- **Streams:** Watch para cambios reactivos

**Patrón:**
```dart
@collection
class ModelSchema {
  Id id = Isar.autoIncrement;
  @Index()
  int? modelId;
  // ...
}
```

## Networking

### Dio con Interceptors
- **LoggingInterceptor:** Logs de requests
- **RetryInterceptor:** Reintentos automáticos
- **Cache:** Cache HTTP con `dio_cache_interceptor`

## Flujo de Datos

```
UI (Widget)
  ↓
Provider (Riverpod)
  ↓
Notifier
  ↓
Repository
  ↓
DataSource (Remote/Local)
  ↓
API / Isar
```

## Principios

1. **Offline-First:** Siempre intentar local primero
2. **Single Source of Truth:** Riverpod como única fuente de estado
3. **Separation of Concerns:** Capas bien definidas
4. **Dependency Injection:** A través de Riverpod
5. **Reactive:** Streams y watch para cambios

---

**Ver también:**
- [State Management](arquitectura/state-management.md)
- [Data Layer](arquitectura/data-layer.md)
- [Domain Layer](arquitectura/domain-layer.md)
