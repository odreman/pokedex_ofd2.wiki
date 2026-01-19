# 📊 Progreso Fase 2: Data Layer

**Fecha de inicio:** 2026  
**Estado:** En progreso ⏳

---

## ✅ Completado

### 1. Estructura de Carpetas
- [x] Creada estructura `lib/features/pokemon/`
  - [x] `data/datasources/`
  - [x] `data/repositories/`
  - [x] `domain/repositories/`
- [x] Creada estructura `lib/core/network/`
  - [x] `interceptors/`
  - [x] `api_service.dart` (movido desde `services/`)

### 2. Constantes y Configuración
- [x] Creado `lib/core/constants/api_endpoints.dart`
  - [x] Endpoints de Pokemon
  - [x] Endpoints de Items
  - [x] Endpoints de Berries
  - [x] Endpoints de Moves
  - [x] Helpers para construir URLs con parámetros

### 3. Interceptors
- [x] Creado `LoggingInterceptor`
  - [x] Logging de requests/responses en modo debug
  - [x] Manejo de errores
- [x] Creado `RetryInterceptor`
  - [x] Exponential backoff
  - [x] Reintentos automáticos para errores de red/timeout
  - [x] Configuración de max retries

### 4. ApiService Mejorado
- [x] Movido a `lib/core/network/api_service.dart`
- [x] Integrado con `ApiEndpoints` para baseUrl
- [x] Agregados interceptors (Logging, Retry, Cache)
- [x] Configurado `validateStatus` para aceptar 304 (Not Modified) ✅
- [x] Mantenida compatibilidad con código existente

### 5. Items, Berries y Moves - DataSources y Repositories ✅
- [x] **Items:**
  - [x] `ItemRemoteDataSource` y `ItemRemoteDataSourceImpl`
  - [x] `ItemLocalDataSource` y `ItemLocalDataSourceImpl` (Isar)
  - [x] `ItemSchema` para Isar
  - [x] `ItemRepository` (interface)
  - [x] `ItemRepositoryImpl` (offline-first)

- [x] **Berries:**
  - [x] `BerryRemoteDataSource` y `BerryRemoteDataSourceImpl`
  - [x] `BerryLocalDataSource` y `BerryLocalDataSourceImpl` (Isar)
  - [x] `BerrySchema` para Isar
  - [x] `BerryRepository` (interface)
  - [x] `BerryRepositoryImpl` (offline-first)

- [x] **Moves:**
  - [x] `MoveRemoteDataSource` y `MoveRemoteDataSourceImpl`
  - [x] `MoveLocalDataSource` y `MoveLocalDataSourceImpl` (Isar)
  - [x] `MoveSchema` para Isar (con índice en name)
  - [x] `MoveRepository` (interface)
  - [x] `MoveRepositoryImpl` (offline-first)

- [x] **Isar Database:**
  - [x] Actualizado para incluir ItemSchema, BerrySchema, MoveSchema
  - [x] Archivos .g.dart generados con build_runner

### 6. Pokemon Remote DataSource
- [x] Creado `PokemonRemoteDataSource` (abstract)
- [x] Creado `PokemonRemoteDataSourceImpl`
  - [x] `getPokemonList()` - lista paginada
  - [x] `getPokemonDetails()` - por ID
  - [x] `getPokemonDetailsByUrl()` - por URL
  - [x] `getPokemonSpecies()` - especie por ID
  - [x] `getPokemonSpeciesByUrl()` - especie por URL
  - [x] `getEvolutionChain()` - evolución por ID
  - [x] `getEvolutionChainByUrl()` - evolución por URL

### 6. Pokemon Local DataSource
- [x] Creado `PokemonLocalDataSource` (abstract)
- [x] Creado `PokemonLocalDataSourceImpl` usando Isar
  - [x] `getAllPokemons()` - todos los Pokémons locales
  - [x] `getPokemonById()` - por ID
  - [x] `savePokemon()` - guardar uno
  - [x] `saveBatch()` - guardar múltiples
  - [x] `watchPokemons()` - stream de cambios (polling temporal)
  - [x] `hasPokemon()` - verificar existencia
  - [x] `getCount()` - conteo total
  - [x] Conversión Schema ↔ Model (JSON serializado temporal)

### 7. Pokemon Repository
- [x] Creado `PokemonRepository` (interface en domain)
- [x] Creado `PokemonRepositoryImpl`
  - [x] Lógica offline-first implementada
  - [x] Métodos que intentan local primero, luego remote
  - [x] Guardado automático después de fetch remoto
  - [x] Métodos de acceso directo a local

### 8. Actualización de Imports
- [x] Actualizado `main.dart`
- [x] Actualizado `pokemon_provider.dart`
- [x] Actualizado `item_provider.dart`
- [x] Actualizado `berry_provider.dart`
- [x] Actualizado `move_provider.dart`
- [x] Actualizado `sync_service.dart`
- [x] Actualizado `pokedex_provider.dart`

---

## ⏳ En Progreso

### 1. Testing y Validación
- [ ] Probar RemoteDataSource con API real
- [ ] Probar LocalDataSource con Isar
- [ ] Probar Repository offline-first
- [ ] Validar conversión Schema ↔ Model

---

## 📋 Pendiente

### 1. Integración con Providers Existentes
- [ ] Refactorizar `PokemonProvider` para usar `PokemonRepository`
- [ ] Actualizar `SyncService` para usar `PokemonRepository`
- [ ] Migrar lógica de `PokemonDatabaseService` a `PokemonLocalDataSource`

### 2. Otras Features (Items, Berries, Moves) ✅
- [x] Crear Remote DataSources para Items, Berries, Moves ✅
- [x] Crear Local DataSources para Items, Berries, Moves ✅
- [x] Crear Repositories para Items, Berries, Moves ✅
- [x] Crear Schemas Isar para Items, Berries, Moves ✅
- [x] Generar archivos .g.dart con build_runner ✅
- [x] Actualizar IsarDatabase para incluir nuevos schemas ✅

### 3. Mejoras
- [ ] Implementar watch() real para Isar (en lugar de polling)
- [ ] Refactorizar Schema para usar relaciones Isar (en lugar de JSON)
- [ ] Agregar cache local para Species y EvolutionChain
- [ ] Implementar error handling más robusto

### 4. Limpieza
- [ ] Eliminar `PokemonDatabaseService` (después de migración completa)
- [ ] Actualizar todos los usos de servicios antiguos

---

## 🐛 Problemas Conocidos / Limitaciones Temporales

0. **Status Code 304 (Not Modified):**
   - **Problema:** Dio trata 304 como error por defecto, pero 304 es válido cuando se usa cache HTTP
   - **Solución:** 
     - Configurado `validateStatus` en `BaseOptions` para aceptar 200-499
     - Configurado `validateStatus` en método `get()` para asegurar que siempre se respete
   - **Estado:** ✅ Resuelto

0.1. **HiveError: Box not found:**
   - **Problema:** `PokemonDatabaseService` intenta usar cajas de Hive que no han sido abiertas
   - **Solución:** Agregada inicialización de `PokemonDatabaseService` en `main.dart` antes de usar el servicio
   - **Estado:** ✅ Resuelto

1. **Watch de Isar:**
   - **Problema:** Isar no tiene método `watch()` directo en collections
   - **Solución temporal:** Usar `Stream.periodic` con polling
   - **Solución futura:** Implementar queries reactivas o usar eventos de escritura

2. **Schema con JSON:**
   - **Problema:** Datos complejos se serializan como JSON en lugar de relaciones Isar
   - **Razón:** Migración rápida y compatible
   - **Solución futura:** Refactorizar a relaciones Isar apropiadas en Fase 2.1

3. **Species y EvolutionChain:**
   - **Problema:** No se guardan localmente aún
   - **Razón:** Prioridad en PokemonDetails primero
   - **Solución futura:** Agregar schemas y cache local

---

## 📝 Notas

- La estructura sigue Clean Architecture con separación clara de capas
- El Repository implementa patrón offline-first correctamente
- Los DataSources son testables y mockeables
- La migración es gradual: código nuevo coexiste con código antiguo

---

## 🔄 Próximos Pasos

1. ✅ Crear estructura base - COMPLETADO
2. ✅ Crear DataSources y Repository - COMPLETADO
3. Integrar Repository en Providers existentes
4. Probar y validar funcionamiento
5. Continuar con Items, Berries, Moves

---

## 📊 Resumen de Fase 2 (Hasta Ahora)

**Archivos Creados:** 20
- `lib/core/constants/api_endpoints.dart`
- `lib/core/network/interceptors/logging_interceptor.dart`
- `lib/core/network/interceptors/retry_interceptor.dart`
- **Pokemon:**
  - `lib/features/pokemon/data/datasources/pokemon_remote_datasource.dart`
  - `lib/features/pokemon/data/datasources/pokemon_local_datasource.dart`
  - `lib/features/pokemon/domain/repositories/pokemon_repository.dart`
  - `lib/features/pokemon/data/repositories/pokemon_repository_impl.dart`
- **Items:**
  - `lib/core/database/schemas/item_schema.dart`
  - `lib/features/items/data/datasources/item_remote_datasource.dart`
  - `lib/features/items/data/datasources/item_local_datasource.dart`
  - `lib/features/items/domain/repositories/item_repository.dart`
  - `lib/features/items/data/repositories/item_repository_impl.dart`
- **Berries:**
  - `lib/core/database/schemas/berry_schema.dart`
  - `lib/features/berries/data/datasources/berry_remote_datasource.dart`
  - `lib/features/berries/data/datasources/berry_local_datasource.dart`
  - `lib/features/berries/domain/repositories/berry_repository.dart`
  - `lib/features/berries/data/repositories/berry_repository_impl.dart`
- **Moves:**
  - `lib/core/database/schemas/move_schema.dart`
  - `lib/features/moves/data/datasources/move_remote_datasource.dart`
  - `lib/features/moves/data/datasources/move_local_datasource.dart`
  - `lib/features/moves/domain/repositories/move_repository.dart`
  - `lib/features/moves/data/repositories/move_repository_impl.dart`
- `FASE2_PROGRESO.md` (este documento)

**Archivos Movidos:** 1
- `lib/services/api_service.dart` → `lib/core/network/api_service.dart`

**Archivos Modificados:** 7
- `lib/core/network/api_service.dart` (mejorado con interceptors)
- `lib/main.dart` (import actualizado)
- `lib/providers/pokemon_provider.dart` (import actualizado)
- `lib/providers/item_provider.dart` (import actualizado)
- `lib/providers/berry_provider.dart` (import actualizado)
- `lib/providers/move_provider.dart` (import actualizado)
- `lib/services/sync_service.dart` (import actualizado)
- `lib/providers/pokedex_provider.dart` (import actualizado)

**Estado:** ✅ Data Layer Base Completada para todas las Features
- ✅ Pokemon: DataSources y Repository completados
- ✅ Items: DataSources y Repository completados
- ✅ Berries: DataSources y Repository completados
- ✅ Moves: DataSources y Repository completados
- ⏳ Pendiente: Integración con Providers existentes
- ⏳ Pendiente: Testing y validación
- ⚠️ **Ver:** `VISTAS_PENDIENTES_REVISION.md` para lista completa de vistas a actualizar
