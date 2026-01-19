# 📝 Cambios Concretos y Detallados por Feature

Este documento detalla todos los archivos a crear, modificar o eliminar, junto con los cambios específicos necesarios para implementar el refactor completo.

---

## 🗂️ Estructura de Carpetas Nueva

```
lib/
├── core/
│   ├── constants/
│   │   ├── api_endpoints.dart          # NUEVO
│   │   ├── app_constants.dart          # NUEVO
│   │   └── error_messages.dart         # NUEVO
│   ├── errors/
│   │   ├── exceptions.dart             # NUEVO
│   │   ├── failures.dart               # NUEVO
│   │   └── error_handler.dart          # NUEVO
│   ├── network/
│   │   ├── api_service.dart            # MODIFICAR (actual: services/api_service.dart)
│   │   ├── interceptors/
│   │   │   ├── logging_interceptor.dart    # NUEVO
│   │   │   ├── error_interceptor.dart      # NUEVO
│   │   │   ├── retry_interceptor.dart      # NUEVO
│   │   │   └── rate_limit_interceptor.dart # NUEVO
│   │   └── endpoints.dart              # NUEVO
│   ├── database/
│   │   ├── isar_database.dart          # NUEVO (reemplaza pokemon_database_service.dart)
│   │   ├── favorites_database.dart     # NUEVO (reemplaza favorites_service.dart)
│   │   ├── items_database.dart         # NUEVO
│   │   ├── berries_database.dart       # NUEVO
│   │   ├── moves_database.dart         # NUEVO
│   │   └── migration/
│   │       └── hive_to_isar_migration.dart # NUEVO
│   ├── di/
│   │   └── service_locator.dart        # NUEVO (GetIt setup)
│   └── utils/
│       ├── colors.dart                 # MOVER (actual: utils/colors.dart)
│       ├── spacing.dart                 # MOVER (actual: utils/spacing.dart)
│       ├── responsive.dart              # MOVER (actual: utils/responsive.dart)
│       └── result.dart                 # NUEVO (Result/Either pattern)
├── features/
│   ├── pokemon/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   ├── pokemon_remote_datasource.dart    # NUEVO
│   │   │   │   └── pokemon_local_datasource.dart     # NUEVO
│   │   │   ├── models/
│   │   │   │   ├── pokemon_details_model.dart        # MODIFICAR (actual: models/pokemon_details.dart)
│   │   │   │   ├── pokemon_model.dart                 # MODIFICAR (actual: models/pokemon.dart)
│   │   │   │   ├── pokemon_species_model.dart         # MODIFICAR (actual: models/pokemon_species.dart)
│   │   │   │   └── pokemon_evolution_chain_model.dart # MODIFICAR (actual: models/pokemon_evolution_chain.dart)
│   │   │   └── repositories/
│   │   │       └── pokemon_repository_impl.dart       # NUEVO
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   ├── pokemon_entity.dart                # NUEVO
│   │   │   │   ├── pokemon_species_entity.dart        # NUEVO
│   │   │   │   └── pokemon_evolution_chain_entity.dart # NUEVO
│   │   │   ├── repositories/
│   │   │   │   └── pokemon_repository.dart            # NUEVO (interface)
│   │   │   └── usecases/
│   │   │       ├── get_pokemons_usecase.dart          # NUEVO
│   │   │       ├── get_pokemon_details_usecase.dart   # NUEVO
│   │   │       ├── search_pokemons_usecase.dart       # NUEVO
│   │   │       ├── filter_pokemons_by_type_usecase.dart # NUEVO
│   │   │       └── get_pokemon_species_usecase.dart   # NUEVO
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── pokemon_provider.dart              # MODIFICAR (migrar a Riverpod)
│   │       ├── screens/
│   │       │   ├── pokemons_screen.dart               # MODIFICAR (actual: screens/pokemons_screen.dart)
│   │       │   └── pokemon_details_screen.dart        # MODIFICAR (actual: screens/pokemon_details_screen.dart)
│   │       └── widgets/
│   │           ├── pokemon_grid.dart                  # MODIFICAR (actual: widgets/pokemon/grid/pokemon_grid.dart)
│   │           ├── pokemon_grid_card.dart             # MODIFICAR (actual: widgets/pokemon/grid/pokemon_grid_card.dart)
│   │           └── pokemon_swiper.dart                # MODIFICAR (actual: widgets/pokemon/swiper/pokemon_swiper.dart)
│   ├── items/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   ├── item_remote_datasource.dart        # NUEVO
│   │   │   │   └── item_local_datasource.dart         # NUEVO
│   │   │   ├── models/
│   │   │   │   ├── item_model.dart                    # MODIFICAR (actual: models/pokemon_items_details.dart)
│   │   │   │   └── item_response_model.dart            # MODIFICAR (actual: models/pokemon_items_response.dart)
│   │   │   └── repositories/
│   │   │       └── item_repository_impl.dart          # NUEVO
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── item_entity.dart                   # NUEVO
│   │   │   ├── repositories/
│   │   │   │   └── item_repository.dart               # NUEVO
│   │   │   └── usecases/
│   │   │       ├── get_items_usecase.dart             # NUEVO
│   │   │       └── get_item_details_usecase.dart     # NUEVO
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── item_provider.dart                 # MODIFICAR (migrar a Riverpod)
│   │       ├── screens/
│   │       │   ├── items_screen.dart                  # MODIFICAR (actual: screens/items_screen.dart)
│   │       │   └── item_details_screen.dart           # MODIFICAR (actual: screens/item_details_screen.dart)
│   │       └── widgets/
│   │           └── item_grid.dart                    # MODIFICAR (actual: widgets/items/grid/item_grid.dart)
│   ├── berries/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   ├── berry_remote_datasource.dart       # NUEVO
│   │   │   │   └── berry_local_datasource.dart        # NUEVO
│   │   │   ├── models/
│   │   │   │   ├── berry_model.dart                   # MODIFICAR (actual: models/pokemon_berry_details.dart)
│   │   │   │   └── berry_response_model.dart           # MODIFICAR (actual: models/pokemon_berrys_response.dart)
│   │   │   └── repositories/
│   │   │       └── berry_repository_impl.dart         # NUEVO
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── berry_entity.dart                  # NUEVO
│   │   │   ├── repositories/
│   │   │   │   └── berry_repository.dart             # NUEVO
│   │   │   └── usecases/
│   │   │       ├── get_berries_usecase.dart           # NUEVO
│   │   │       └── get_berry_details_usecase.dart     # NUEVO
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── berry_provider.dart                # MODIFICAR (migrar a Riverpod)
│   │       ├── screens/
│   │       │   ├── berry_screen.dart                  # MODIFICAR (actual: screens/berry_screen.dart)
│   │       │   └── berry_details_screen.dart          # MODIFICAR (actual: screens/berry_details_screen.dart)
│   │       └── widgets/
│   │           └── berry_grid.dart                    # MODIFICAR (actual: widgets/berries/grid/berry_grid.dart)
│   ├── moves/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   ├── move_remote_datasource.dart        # NUEVO
│   │   │   │   └── move_local_datasource.dart         # NUEVO
│   │   │   ├── models/
│   │   │   │   ├── move_model.dart                    # MODIFICAR (actual: models/pokemon_move_details.dart)
│   │   │   │   └── move_response_model.dart           # MODIFICAR (actual: models/pokemon_move_response.dart)
│   │   │   └── repositories/
│   │   │       └── move_repository_impl.dart          # NUEVO
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── move_entity.dart                   # NUEVO
│   │   │   ├── repositories/
│   │   │   │   └── move_repository.dart               # NUEVO
│   │   │   └── usecases/
│   │   │       ├── get_moves_usecase.dart             # NUEVO
│   │   │       └── get_move_details_usecase.dart     # NUEVO
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── move_provider.dart                 # MODIFICAR (migrar a Riverpod)
│   │       ├── screens/
│   │       │   └── move_details_screen.dart           # MODIFICAR (actual: screens/move_details_screen.dart)
│   │       └── widgets/
│   │           └── move_card.dart                     # MODIFICAR (actual: widgets/move/move_card_data.dart)
│   └── favorites/
│       ├── data/
│       │   └── repositories/
│       │       └── favorites_repository_impl.dart      # NUEVO
│       ├── domain/
│       │   ├── entities/
│       │   │   └── favorite_entity.dart                # NUEVO
│       │   ├── repositories/
│       │   │   └── favorites_repository.dart           # NUEVO
│       │   └── usecases/
│       │       ├── get_favorites_usecase.dart         # NUEVO
│       │       └── toggle_favorite_usecase.dart       # NUEVO
│       └── presentation/
│           ├── providers/
│           │   └── favorites_provider.dart            # NUEVO (Riverpod)
│           └── screens/
│               └── favorites_screen.dart              # MODIFICAR (actual: screens/favorites_screen.dart)
├── shared/
│   └── widgets/
│       ├── pokemon_types.dart                         # MOVER (actual: widgets/generals/pokemon_types.dart)
│       ├── pokemon_image_cache.dart                   # MOVER (actual: widgets/generals/pokemon_image_cache.dart)
│       └── search_bar.dart                            # MOVER (actual: widgets/search/search_bar.dart)
└── main.dart                                          # MODIFICAR
```

---

## 🔄 Cambios Detallados por Fase

### Fase 0: Preparación

#### Archivos a Crear

1. **`lib/core/di/service_locator.dart`**
   ```dart
   // Setup de GetIt para Dependency Injection
   // Registrar todos los servicios, repositorios, datasources
   ```

2. **`lib/core/constants/api_endpoints.dart`**
   ```dart
   // Constantes de endpoints de PokeAPI
   class ApiEndpoints {
     static const String baseUrl = 'https://pokeapi.co/api/v2';
     static const String pokemon = '/pokemon';
     static const String item = '/item';
     // etc.
   }
   ```

3. **`lib/core/errors/exceptions.dart`**
   ```dart
   // Excepciones personalizadas
   class ServerException implements Exception {}
   class CacheException implements Exception {}
   class NetworkException implements Exception {}
   ```

4. **`lib/core/errors/failures.dart`**
   ```dart
   // Failures para Result pattern
   abstract class Failure {}
   class ServerFailure extends Failure {}
   class CacheFailure extends Failure {}
   ```

5. **`lib/core/utils/result.dart`**
   ```dart
   // Result/Either pattern
   sealed class Result<T> {}
   class Success<T> extends Result<T> {}
   class Error<T> extends Result<T> {}
   ```

#### Archivos a Modificar

1. **`pubspec.yaml`**
   - Agregar: `isar: ^3.1.0+1`
   - Agregar: `isar_flutter_libs: ^3.1.0+1`
   - Agregar: `flutter_riverpod: ^2.5.1`
   - Agregar: `get_it: ^7.6.4`
   - Remover: `provider: ^6.1.2`
   - Agregar: `build_runner: ^2.4.7` (para Isar code generation)

---

### Fase 1: Fundación y Arquitectura

#### 1.1 Migración a Isar

**Archivos a Crear:**

1. **`lib/core/database/isar_database.dart`**
   ```dart
   // Setup de Isar, abrir instancia, configuración
   class IsarDatabase {
     static late Isar instance;
     static Future<void> initialize() async {
       instance = await Isar.open([
         PokemonDetailsSchema,
         PokemonSpeciesSchema,
         // etc.
       ]);
     }
   }
   ```

2. **`lib/core/database/migration/hive_to_isar_migration.dart`**
   ```dart
   // Script para migrar datos de Hive a Isar
   class HiveToIsarMigration {
     static Future<void> migrate() async {
       // 1. Leer datos de Hive
       // 2. Convertir a modelos Isar
       // 3. Guardar en Isar
       // 4. Verificar integridad
       // 5. Marcar migración como completa
     }
   }
   ```

3. **Modelos Isar (con code generation):**
   - `lib/core/database/schemas/pokemon_details_schema.dart`
   - `lib/core/database/schemas/pokemon_species_schema.dart`
   - `lib/core/database/schemas/item_schema.dart`
   - `lib/core/database/schemas/berry_schema.dart`
   - `lib/core/database/schemas/move_schema.dart`
   - `lib/core/database/schemas/favorite_schema.dart`

**Archivos a Modificar:**

1. **`lib/services/pokemon_database_service.dart`** → **ELIMINAR**
   - Reemplazar por `lib/core/database/isar_database.dart` y `lib/features/pokemon/data/datasources/pokemon_local_datasource.dart`

2. **`lib/services/favorites_service.dart`** → **ELIMINAR**
   - Reemplazar por `lib/core/database/favorites_database.dart` y `lib/features/favorites/data/repositories/favorites_repository_impl.dart`

3. **`lib/main.dart`**
   ```dart
   // CAMBIOS:
   // 1. Mantener: await Hive.initFlutter(); (temporal para migración)
   // 2. Agregar: await IsarDatabase.initialize();
   // 3. Ejecutar migración si es primera vez: await HiveToIsarMigration.migrate();
   // 4. Agregar: ProviderScope (Riverpod) - setup básico
   // 5. Mantener: MultiProvider (Provider) - TEMPORAL hasta Fase 4
   // 6. Usar prefijo 'provider.' para evitar conflictos con Riverpod
   // 7. ProviderScope envuelve MultiProvider (coexistencia temporal)
   ```

#### 1.2 Setup de Riverpod

**Archivos a Crear:**

1. **`lib/core/di/riverpod_setup.dart`**
   ```dart
   // Configuración de providers Riverpod
   // Providers globales, configuración
   ```

**Archivos a Modificar:**

1. **`lib/main.dart`**
   ```dart
   // CAMBIOS:
   // 1. Remover: MultiProvider con ChangeNotifierProvider
   // 2. Agregar: ProviderScope (Riverpod)
   // 3. Remover imports de Provider
   // 4. Agregar imports de Riverpod
   ```

---

### Fase 2: Data Layer

#### 2.1 Remote DataSources

**Archivos a Crear:**

1. **`lib/features/pokemon/data/datasources/pokemon_remote_datasource.dart`**
   ```dart
   abstract class PokemonRemoteDataSource {
     Future<PokemonListResponse> getPokemonList({
       int limit = 20,
       int offset = 0,
     });
     Future<PokemonDetailsModel> getPokemonDetails(int id);
     Future<PokemonDetailsModel> getPokemonDetailsByUrl(String url);
     Future<PokemonSpeciesModel> getPokemonSpecies(int id);
     Future<PokemonEvolutionChainModel> getEvolutionChain(int id);
   }
   
   class PokemonRemoteDataSourceImpl implements PokemonRemoteDataSource {
     final ApiService _apiService;
     // Implementación usando ApiService
   }
   ```

2. **`lib/features/items/data/datasources/item_remote_datasource.dart`**
   ```dart
   // Similar estructura para Items
   ```

3. **`lib/features/berries/data/datasources/berry_remote_datasource.dart`**
   ```dart
   // Similar estructura para Berries
   ```

4. **`lib/features/moves/data/datasources/move_remote_datasource.dart`**
   ```dart
   // Similar estructura para Moves
   ```

#### 2.2 Local DataSources

**Archivos a Crear:**

1. **`lib/features/pokemon/data/datasources/pokemon_local_datasource.dart`**
   ```dart
   abstract class PokemonLocalDataSource {
     Future<List<PokemonDetailsModel>> getAllPokemons();
     Future<PokemonDetailsModel?> getPokemonById(int id);
     Future<void> savePokemon(PokemonDetailsModel pokemon);
     Future<void> saveBatch(List<PokemonDetailsModel> pokemons);
     Stream<List<PokemonDetailsModel>> watchPokemons();
   }
   
   class PokemonLocalDataSourceImpl implements PokemonLocalDataSource {
     final Isar _isar;
     // Implementación usando Isar
   }
   ```

2. **Similar para Items, Berries, Moves**

#### 2.3 Repositories

**Archivos a Crear:**

1. **`lib/features/pokemon/data/repositories/pokemon_repository_impl.dart`**
   ```dart
   class PokemonRepositoryImpl implements PokemonRepository {
     final PokemonRemoteDataSource _remoteDataSource;
     final PokemonLocalDataSource _localDataSource;
     
     // Implementar lógica offline-first
     // Primero intentar local, luego remote si es necesario
   }
   ```

**Archivos a Modificar:**

1. **`lib/services/api_service.dart`** → **MOVER a `lib/core/network/api_service.dart`**
   - Agregar interceptors (logging, error, retry, rate limit)
   - Mejorar manejo de errores

---

### Fase 3: Domain Layer

**Archivos a Crear:**

1. **Entities:**
   - `lib/features/pokemon/domain/entities/pokemon_entity.dart`
   - `lib/features/pokemon/domain/entities/pokemon_species_entity.dart`
   - Similar para Items, Berries, Moves

2. **Repository Interfaces:**
   - `lib/features/pokemon/domain/repositories/pokemon_repository.dart`
   - Similar para otras features

3. **Use Cases:**
   - `lib/features/pokemon/domain/usecases/get_pokemons_usecase.dart`
   - `lib/features/pokemon/domain/usecases/search_pokemons_usecase.dart`
   - `lib/features/pokemon/domain/usecases/filter_pokemons_by_type_usecase.dart`
   - Similar para otras features

---

### Fase 4: Presentation Layer - Migración a Riverpod

#### 4.1 Providers (Riverpod)

**Archivos a Modificar:**

1. **`lib/providers/pokemon_provider.dart`** → **`lib/features/pokemon/presentation/providers/pokemon_provider.dart`**
   ```dart
   // CAMBIOS:
   // 1. Cambiar de ChangeNotifier a StateNotifier (Riverpod)
   // 2. Usar AsyncValue para estados asíncronos
   // 3. Usar use cases en lugar de llamadas directas a API
   // 4. Implementar con Riverpod providers
   
   @riverpod
   class PokemonNotifier extends _$PokemonNotifier {
     @override
     FutureOr<PokemonState> build() async {
       // Inicialización
     }
     
     Future<void> loadMorePokemons() async {
       // Usar use case
     }
     
     void searchPokemons(String query) {
       // Usar use case
     }
   }
   ```

2. **`lib/providers/item_provider.dart`** → **`lib/features/items/presentation/providers/item_provider.dart`**
   - Similar migración a Riverpod

3. **`lib/providers/berry_provider.dart`** → **`lib/features/berries/presentation/providers/berry_provider.dart`**
   - Similar migración a Riverpod

4. **`lib/providers/move_provider.dart`** → **`lib/features/moves/presentation/providers/move_provider.dart`**
   - Similar migración a Riverpod

5. **NUEVO: `lib/features/favorites/presentation/providers/favorites_provider.dart`**
   ```dart
   @riverpod
   class FavoritesNotifier extends _$FavoritesNotifier {
     // Implementar con Riverpod
   }
   ```

#### 4.2 Screens - Cambios Específicos

**1. `lib/screens/pokemons_screen.dart`**

**Cambios:**
```dart
// ANTES:
final pokemonProvider = Provider.of<PokemonProvider>(context);

// DESPUÉS:
final pokemonState = ref.watch(pokemonNotifierProvider);
final pokemonNotifier = ref.read(pokemonNotifierProvider.notifier);

// Cambiar Consumer<PokemonProvider> por ConsumerWidget
// Usar AsyncValue para manejar estados de carga/error
```

**Archivo completo a modificar:**
- Cambiar imports de Provider a Riverpod
- Cambiar `Consumer` por `ConsumerWidget` con `ref`
- Actualizar manejo de estados con `AsyncValue`
- Actualizar llamadas a métodos del provider

**2. `lib/screens/pokemon_details_screen.dart`**

**Cambios:**
```dart
// ANTES:
final pokemonProvider = Provider.of<PokemonProvider>(context, listen: false);
final species = await pokemonProvider.getSpeciesbyUrl(...);

// DESPUÉS:
final speciesAsync = ref.watch(getPokemonSpeciesProvider(pokemonId));
// Usar AsyncValue para manejar estados
```

**3. `lib/screens/home_screen.dart`**

**Cambios:**
```dart
// ANTES:
final pokemonProvider = Provider.of<PokemonProvider>(context);
final itemProvider = Provider.of<ItemProvider>(context);
final berryProvider = Provider.of<BerryProvider>(context);

// DESPUÉS:
final pokemonState = ref.watch(pokemonNotifierProvider);
final itemState = ref.watch(itemNotifierProvider);
final berryState = ref.watch(berryNotifierProvider);
```

**4. `lib/screens/items_screen.dart`**

**Cambios:**
- Similar a pokemons_screen.dart
- Cambiar Provider por Riverpod
- Actualizar manejo de estados

**5. `lib/screens/berry_screen.dart`**

**Cambios:**
- Similar a pokemons_screen.dart
- Cambiar Provider por Riverpod
- Actualizar manejo de estados

**6. `lib/screens/favorites_screen.dart`**

**Cambios:**
```dart
// ANTES:
final favorites = provider.favoritePokemons;

// DESPUÉS:
final favoritesAsync = ref.watch(favoritesNotifierProvider);
// Usar AsyncValue
```

**7. `lib/screens/item_details_screen.dart`**

**Cambios:**
- Cambiar Provider por Riverpod
- Actualizar obtención de datos

**8. `lib/screens/berry_details_screen.dart`**

**Cambios:**
- Cambiar Provider por Riverpod
- Actualizar obtención de datos

**9. `lib/screens/move_details_screen.dart`**

**Cambios:**
- Cambiar Provider por Riverpod
- Actualizar obtención de datos

#### 4.3 Widgets - Cambios Específicos

**1. `lib/widgets/pokemon/grid/pokemon_grid.dart`**

**Cambios:**
```dart
// Si usa Provider internamente, cambiar a recibir datos como parámetros
// O usar ConsumerWidget con ref si necesita acceso directo
```

**2. `lib/widgets/pokemon/grid/pokemon_grid_card.dart`**

**Cambios:**
```dart
// Si usa Provider para favoritos, cambiar a:
final isFavorite = ref.watch(isFavoriteProvider(pokemonId));
final toggleFavorite = ref.read(toggleFavoriteProvider(pokemonId).notifier);
```

**3. `lib/widgets/pokemon/grid/pokemon_grid_card_contents.dart`**

**Cambios:**
- Similar a pokemon_grid_card.dart para favoritos

**4. `lib/widgets/pokemon/swiper/pokemon_swiper.dart`**

**Cambios:**
- Actualizar para usar Riverpod providers

**5. `lib/widgets/items/grid/item_grid.dart`**

**Cambios:**
- Actualizar para usar Riverpod providers

**6. `lib/widgets/berries/grid/berry_grid.dart`**

**Cambios:**
- Actualizar para usar Riverpod providers

**7. `lib/widgets/filters/filter_sheet.dart`**

**Cambios:**
```dart
// ANTES:
provider.toggleTypeFilter(type);

// DESPUÉS:
ref.read(pokemonNotifierProvider.notifier).toggleTypeFilter(type);
```

**8. `lib/widgets/search/search_bar.dart`**

**Cambios:**
```dart
// Si usa Provider, cambiar a Riverpod
// Actualizar callback para usar ref
```

---

### Fase 5: Features Específicas

#### 5.1 Comparador de Pokémons (NUEVO)

**Archivos a Crear:**

1. **`lib/features/pokemon/presentation/screens/pokemon_comparator_screen.dart`**
   ```dart
   // Pantalla para comparar 2 Pokémons lado a lado
   // Mostrar: stats, tipos, habilidades, etc.
   ```

2. **`lib/features/pokemon/presentation/widgets/pokemon_comparator_widget.dart`**
   ```dart
   // Widget para mostrar comparación
   ```

3. **`lib/features/pokemon/domain/usecases/compare_pokemons_usecase.dart`**
   ```dart
   // Lógica de comparación
   ```

**Cambios en Vistas Existentes:**

1. **`lib/screens/pokemon_details_screen.dart`**
   ```dart
   // Agregar botón "Comparar" en AppBar
   // Navegar a pokemon_comparator_screen.dart
   ```

#### 5.2 Equipo Builder (NUEVO)

**Archivos a Crear:**

1. **`lib/features/team/presentation/screens/team_builder_screen.dart`**
   ```dart
   // Pantalla para construir equipo de 6 Pokémons
   ```

2. **`lib/features/team/presentation/widgets/team_slot_widget.dart`**
   ```dart
   // Widget para cada slot del equipo
   ```

3. **`lib/features/team/data/repositories/team_repository_impl.dart`**
   ```dart
   // Guardar/cargar equipos en Isar
   ```

**Cambios en Vistas Existentes:**

1. **`lib/screens/home_screen.dart`**
   ```dart
   // Agregar botón "Equipo Builder" en AppBar o drawer
   ```

2. **`lib/screens/pokemon_details_screen.dart`**
   ```dart
   // Agregar botón "Agregar a Equipo" si hay slots disponibles
   ```

#### 5.3 Calculadora de Daño (NUEVO)

**Archivos a Crear:**

1. **`lib/features/calculator/presentation/screens/damage_calculator_screen.dart`**
   ```dart
   // Pantalla para calcular daño entre Pokémons
   ```

2. **`lib/features/calculator/domain/usecases/calculate_damage_usecase.dart`**
   ```dart
   // Lógica de cálculo de daño
   ```

**Cambios en Vistas Existentes:**

1. **`lib/screens/move_details_screen.dart`**
   ```dart
   // Agregar botón "Calcular Daño" que abre calculadora
   ```

---

### Archivos a Eliminar

1. **`lib/providers/pokedex_provider.dart`** (legacy, no se usa)
2. **`lib/services/pokemon_database_service.dart`** (reemplazado por Isar)
3. **`lib/services/favorites_service.dart`** (reemplazado por Isar + repository)
4. Modelos antiguos en `lib/models/` (mover a features correspondientes)

---

## 📋 Checklist de Archivos por Fase

### Fase 0: Preparación
- [ ] Crear `lib/core/di/service_locator.dart`
- [ ] Crear `lib/core/constants/api_endpoints.dart`
- [ ] Crear `lib/core/errors/exceptions.dart`
- [ ] Crear `lib/core/errors/failures.dart`
- [ ] Crear `lib/core/utils/result.dart`
- [ ] Modificar `pubspec.yaml` (agregar Isar, Riverpod, GetIt; remover Provider)

### Fase 1: Fundación
- [x] Crear `lib/core/database/isar_database.dart` ✅
- [x] Crear modelos Isar (schemas) ✅
  - [x] `pokemon_details_schema.dart` ✅
  - [x] `favorite_schema.dart` ✅
- [x] Crear `lib/core/database/migration/hive_to_isar_migration.dart` ✅
- [x] Modificar `lib/main.dart` (remover Hive, agregar Isar, remover Provider, agregar Riverpod) ✅
- [x] Crear `lib/core/di/riverpod_setup.dart` ✅
- [x] Actualizar `pubspec.yaml` (agregar Isar, Riverpod, GetIt; remover Provider) ✅
- [x] Generar archivos Isar con build_runner ✅
- [x] Corregir errores de lint (shared_preferences, imports) ✅
- [ ] Eliminar `lib/services/pokemon_database_service.dart` (pendiente - después de migración completa en Fase 2)
- [ ] Eliminar `lib/services/favorites_service.dart` (pendiente - después de migración completa en Fase 2)

### Fase 2: Data Layer
- [ ] Crear Remote DataSources (Pokemon, Item, Berry, Move)
- [ ] Crear Local DataSources (Pokemon, Item, Berry, Move)
- [ ] Crear Repository Implementations
- [ ] Mover `lib/services/api_service.dart` a `lib/core/network/api_service.dart`
- [ ] Agregar interceptors a ApiService

### Fase 3: Domain Layer
- [ ] Crear Entities (Pokemon, Item, Berry, Move, Favorite)
- [ ] Crear Repository Interfaces
- [ ] Crear Use Cases (todos los necesarios)

### Fase 4: Presentation Layer
- [ ] Migrar `pokemon_provider.dart` a Riverpod
- [ ] Migrar `item_provider.dart` a Riverpod
- [ ] Migrar `berry_provider.dart` a Riverpod
- [ ] Migrar `move_provider.dart` a Riverpod
- [ ] Crear `favorites_provider.dart` con Riverpod
- [ ] Modificar todas las screens (9 archivos)
- [ ] Modificar widgets que usan Provider (8+ archivos)

### Fase 5: Features Nuevas
- [ ] Crear Comparador de Pokémons (3 archivos)
- [ ] Crear Equipo Builder (3 archivos)
- [ ] Crear Calculadora de Daño (2 archivos)
- [ ] Modificar screens para integrar nuevas features

---

## 🔍 Detalles de Cambios en Vistas Específicas

### `lib/screens/pokemons_screen.dart` - Cambios Detallados

**Líneas a modificar:**

```dart
// LÍNEA 1-10: Imports
// ANTES:
import 'package:provider/provider.dart';
import '../providers/pokemon_provider.dart';

// DESPUÉS:
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../features/pokemon/presentation/providers/pokemon_provider.dart';

// LÍNEA 19: Class definition
// ANTES:
class PokemonsScreen extends StatelessWidget {

// DESPUÉS:
class PokemonsScreen extends ConsumerWidget {
  const PokemonsScreen({super.key});

// LÍNEA 22: Build method
// ANTES:
Widget build(BuildContext context) {
  return Consumer<PokemonProvider>(
    builder: (context, pokemonProvider, child) {

// DESPUÉS:
Widget build(BuildContext context, WidgetRef ref) {
  final pokemonState = ref.watch(pokemonNotifierProvider);
  
  return pokemonState.when(
    data: (state) => _buildContent(ref, state),
    loading: () => const CircularProgressIndicator(),
    error: (error, stack) => ErrorWidget(error),
  );

// LÍNEA 30-50: Uso de provider
// ANTES:
final pokemons = pokemonProvider.displayPokemons;
pokemonProvider.searchPokemons(value);
pokemonProvider.loadMorePokemons();

// DESPUÉS:
final pokemons = state.pokemons;
ref.read(pokemonNotifierProvider.notifier).searchPokemons(value);
ref.read(pokemonNotifierProvider.notifier).loadMorePokemons();
```

### `lib/screens/pokemon_details_screen.dart` - Cambios Detallados

**Líneas a modificar:**

```dart
// LÍNEA 1-10: Imports
// ANTES:
import 'package:provider/provider.dart';
import '../providers/pokemon_provider.dart';

// DESPUÉS:
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../features/pokemon/presentation/providers/pokemon_provider.dart';
import '../features/pokemon/domain/usecases/get_pokemon_species_usecase.dart';

// LÍNEA 15: Class definition
// ANTES:
class _PokemonDetailsScreenState extends State<PokemonDetailsScreen> {

// DESPUÉS:
class _PokemonDetailsScreenState extends ConsumerState<PokemonDetailsScreen> {

// LÍNEA 25-35: FutureBuilder para species
// ANTES:
final pokemonProvider = Provider.of<PokemonProvider>(context, listen: false);
return FutureBuilder<PokemonSpecies>(
  future: pokemonProvider.getSpeciesbyUrl(...),

// DESPUÉS:
final speciesAsync = ref.watch(getPokemonSpeciesProvider(pokemonDetails.id!));
return speciesAsync.when(
  data: (species) => _buildDetails(species),
  loading: () => CircularProgressIndicator(),
  error: (error, stack) => ErrorWidget(error),
);

// LÍNEA 45: Favoritos
// ANTES:
Consumer<PokemonProvider>(
  builder: (context, provider, child) {
    final isFav = provider.isFavorite(pokemonDetails.id!);
    return FloatingActionButton(
      onPressed: () => provider.toggleFavorite(pokemonDetails.id!),

// DESPUÉS:
final isFavorite = ref.watch(isFavoriteProvider(pokemonDetails.id!));
FloatingActionButton(
  onPressed: () => ref.read(toggleFavoriteProvider(pokemonDetails.id!).notifier).toggle(),
```

---

## 📊 Estado Actual de Implementación

### Fase 1: Fundación - ✅ Base Completada

**Archivos Creados:**
- ✅ `lib/core/database/isar_database.dart`
- ✅ `lib/core/database/schemas/pokemon_details_schema.dart`
- ✅ `lib/core/database/schemas/favorite_schema.dart`
- ✅ `lib/core/database/migration/hive_to_isar_migration.dart`
- ✅ `lib/core/di/riverpod_setup.dart`

**Archivos Generados:**
- ✅ `lib/core/database/schemas/pokemon_details_schema.g.dart`
- ✅ `lib/core/database/schemas/favorite_schema.g.dart`

**Archivos Modificados:**
- ✅ `pubspec.yaml` (Isar, Riverpod, GetIt agregados; Provider removido)
- ✅ `lib/main.dart` (Isar + Riverpod setup)

**Errores Esperados:**
- ⚠️ ~30 errores de lint por uso de Provider en pantallas/widgets
- **Resolución:** Fase 4 (migración completa a Riverpod)

**Próximos Pasos:**
1. Testing de migración en dispositivo
2. ✅ Fase 2: Crear DataSources y Repositories - EN PROGRESO
   - ✅ Estructura base creada
   - ✅ Pokemon DataSources y Repository completados
   - ⏳ Integración con Providers pendiente

---

Este documento se actualizará conforme avance la implementación. Cada cambio debe ser probado antes de continuar con el siguiente.

**Ver también:**
- [`FASE1_PROGRESO.md`](./FASE1_PROGRESO.md) - Progreso detallado de Fase 1
- [`FASE1_RESUMEN.md`](./FASE1_RESUMEN.md) - Resumen ejecutivo de Fase 1
