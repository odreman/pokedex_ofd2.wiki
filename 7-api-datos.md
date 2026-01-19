# 🔌 API y Datos

## PokeAPI

### Base URL
```
https://pokeapi.co/api/v2
```

### Endpoints Utilizados

#### Pokémons
- `GET /pokemon` - Lista paginada
- `GET /pokemon/{id}` - Detalles
- `GET /pokemon-species/{id}` - Especie
- `GET /evolution-chain/{id}` - Evolución

#### Items
- `GET /item` - Lista paginada
- `GET /item/{id}` - Detalles

#### Berries
- `GET /berry` - Lista paginada
- `GET /berry/{id}` - Detalles

#### Movimientos
- `GET /move` - Lista paginada
- `GET /move/{name}` - Detalles

#### Tipos
- `GET /type/{id or name}` - Detalles con damage_relations

#### Habilidades
- `GET /ability` - Lista paginada
- `GET /ability/{id or name}` - Detalles

### Rate Limiting
- **Límite:** ~100 requests/minuto
- **Estrategia:** Cache agresivo + retry con backoff

## Estructura de Datos

### Modelos Principales
- `PokemonDetails` - Información completa de Pokémon
- `PokemonItemsDetails` - Detalles de items
- `PokemonBerryDetails` - Detalles de berries
- `PokemonMoveDetails` - Detalles de movimientos
- `AbilityModel` - Detalles de habilidades
- `TypeModel` - Información de tipos

### Cache Local (Isar)

#### Schemas
- `PokemonDetailsSchema`
- `ItemSchema`
- `BerrySchema`
- `MoveSchema`
- `AbilitySchema`
- `TypeSchema`
- `TeamSchema`
- `FavoriteSchema`

#### Estrategia de Cache
1. **Offline-First:** Siempre leer local primero
2. **Sincronización:** En segundo plano
3. **Invalidación:** Basada en tiempo (opcional)
4. **Streams:** Watch para cambios reactivos

## Sincronización

### SyncService
- **Frecuencia:** Al iniciar app
- **Estrategia:** Batch de 20 items
- **Prioridad:** Pokémons primero, luego otros

### Flujo de Sincronización
```
App Inicia
  ↓
SyncService.startSync()
  ↓
Verificar datos locales
  ↓
Si faltan datos → Cargar desde API
  ↓
Guardar en Isar
  ↓
Notificar cambios via Stream
```

## Offline-First

### Principios
1. **Local Primero:** Siempre intentar leer de Isar
2. **Fallback a API:** Solo si no hay datos locales
3. **Background Sync:** Sincronizar sin bloquear UI
4. **Estado de Carga:** Mostrar loading solo cuando es necesario

### Implementación
```dart
// Repository Pattern
Future<Model> getModel(String id) async {
  // 1. Intentar local
  final local = await localDataSource.getById(id);
  if (local != null) return local;
  
  // 2. Fallback a API
  final remote = await remoteDataSource.getById(id);
  await localDataSource.save(remote);
  return remote;
}
```

## Manejo de Errores

### Tipos de Error
- **Network Error:** Sin conexión
- **API Error:** Error del servidor
- **Parse Error:** Error al parsear JSON
- **Cache Error:** Error en base de datos local

### Estrategia
- **Offline:** Mostrar datos locales
- **Error de API:** Mostrar error pero mantener datos locales
- **Retry:** Reintentos automáticos con backoff

---

**Ver también:**
- [PLAN_REFACTOR_2026_V2.md](../PLAN_REFACTOR_2026_V2.md) - Sección API
- [core/constants/api_endpoints.dart](../lib/core/constants/api_endpoints.dart)
