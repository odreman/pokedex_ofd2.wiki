# 🚀 Fase 7: Features Nuevas

**Fecha:** 2026  
**Estado:** ⏳ En Progreso

**Nota:** Para internacionalización (i18n/l10n), ver `PLAN_INTERNACIONALIZACION.md`

---

## 📋 Features a Implementar

### 1. Comparador de Pokémons ✅
**Prioridad:** Alta  
**Complejidad:** Media  
**Tiempo estimado:** 2-3 días  
**Estado:** ✅ Completado

**Funcionalidad:**
- Comparar 2-4 pokémons lado a lado
- Mostrar: stats, tipos, habilidades, peso, altura
- Visualización clara de diferencias
- Acceso desde pantalla de detalles

**Archivos creados:**
1. ✅ `lib/features/pokemon/presentation/screens/pokemon_comparator_screen.dart`
2. ✅ `lib/features/pokemon/presentation/widgets/pokemon_comparison_card.dart`
3. ✅ `lib/features/pokemon/presentation/widgets/stat_comparison_bar.dart`

**Integración:**
- ✅ Botón "Comparar" en `pokemon_details_screen.dart`
- ✅ Ruta agregada en `main.dart`
- ✅ Funcionalidad de agregar/remover pokémons
- ⏳ Navegación desde lista de pokémons (selección múltiple) - Pendiente

---

### 2. Equipo Builder ✅
**Prioridad:** Media  
**Complejidad:** Alta  
**Tiempo estimado:** 4-5 días  
**Estado:** ✅ Completado

**Funcionalidad:**
- Crear y guardar equipos de 6 pokémons
- Múltiples equipos guardados
- Análisis de cobertura de tipos
- Compartir equipos

**Archivos creados:**
1. ✅ `lib/core/database/schemas/team_schema.dart`
2. ✅ `lib/features/team/domain/models/team_model.dart`
3. ✅ `lib/features/team/data/datasources/team_local_datasource.dart`
4. ✅ `lib/features/team/data/repositories/team_repository_impl.dart`
5. ✅ `lib/features/team/domain/repositories/team_repository.dart`
6. ✅ `lib/features/team/presentation/providers/team_state.dart`
7. ✅ `lib/features/team/presentation/providers/team_notifier.dart`
8. ✅ `lib/features/team/presentation/providers/team_providers.dart`
9. ✅ `lib/features/team/presentation/screens/team_builder_screen.dart`
10. ✅ `lib/features/team/presentation/widgets/team_slot_widget.dart`
11. ✅ `lib/features/team/presentation/widgets/type_coverage_widget.dart`

**Integración:**
- ✅ Botón "Equipo Builder" en `home_screen.dart`
- ✅ Botón "Agregar a Equipo" en `pokemon_details_screen.dart`
- ✅ Ruta `teamBuilder` agregada en `main.dart`
- ✅ Schema `TeamSchema` agregado a `IsarDatabase`

---

### 3. Calculadora de Daño ✅
**Prioridad:** Baja  
**Complejidad:** Alta  
**Tiempo estimado:** 5-6 días  
**Estado:** ✅ Completado

**Funcionalidad:**
- Calcular daño entre pokémons
- Considerar tipos, stats, movimientos
- Mostrar efectividad de tipos
- Guardar cálculos

**Archivos creados:**
1. ✅ `lib/features/calculator/domain/models/damage_calculation.dart`
2. ✅ `lib/features/calculator/domain/services/damage_calculator_service.dart`
3. ✅ `lib/features/calculator/presentation/providers/damage_calculator_providers.dart`
4. ✅ `lib/features/calculator/presentation/screens/damage_calculator_screen.dart`
5. ✅ `lib/features/calculator/presentation/widgets/damage_result_widget.dart`
6. ✅ `lib/features/calculator/presentation/widgets/pokemon_selector_widget.dart`
7. ✅ `lib/features/calculator/presentation/widgets/move_selector_widget.dart`

**Integración:**
- ✅ Botón "Calculadora de Daño" en `move_details_app_bar.dart`
- ✅ Ruta `damageCalculator` agregada en `main.dart`

---

### 4. Ordenamiento y "¡Sorpréndeme!" en Lista de Pokémons ✅
**Prioridad:** Media  
**Complejidad:** Media-Alta  
**Tiempo estimado:** 3-4 días  
**Estado:** ✅ Completado

**Funcionalidad:**
- Botón "¡Sorpréndeme!" para seleccionar un Pokémon aleatorio
- Dropdown "Ordenar por" con opciones básicas:
  - Número inferior (ascendente por ID)
  - Número superior (descendente por ID)
  - A-Z (alfabético ascendente)
  - Z-A (alfabético descendente)
- **Ordenamiento por atributos (stats):**
  - Total (suma de todos los stats)
  - HP (ascendente/descendente)
  - Attack (ascendente/descendente)
  - Defense (ascendente/descendente)
  - Sp. Atk (Special Attack) (ascendente/descendente)
  - Sp. Def (Special Defense) (ascendente/descendente)
  - Speed (ascendente/descendente)
- Cada atributo permite ordenar de mayor a menor o menor a mayor
- Indicador visual del atributo activo (highlight/color diferente)
- Iconos de flecha (↑↓) para indicar ordenamiento disponible
- Persistir preferencia de ordenamiento
- Integración con búsqueda y filtros existentes

**Archivos creados/modificados:**
1. ✅ `lib/features/pokemon/presentation/widgets/sort_dropdown_widget.dart`
2. ✅ `lib/features/pokemon/presentation/widgets/surprise_me_button.dart`
3. ✅ `lib/features/pokemon/presentation/providers/pokemon_state.dart` (agregado SortOrder enum y lógica de ordenamiento)
4. ✅ `lib/features/pokemon/presentation/providers/pokemon_notifier.dart` (agregados métodos setSortOrder y getRandomPokemon)
5. ✅ `lib/screens/pokemons_screen.dart` (integrados widgets en AppBar)

**Lógica de ordenamiento:**
- Aplicar ordenamiento después de filtros y búsqueda
- Mantener ordenamiento durante paginación
- Resetear ordenamiento al cambiar filtros (opcional)
- Calcular "Total" como suma de todos los stats base
- Ordenar por stat específico: acceder a `pokemon.stats` y filtrar por `stat.name`
- Soporte para ordenamiento ascendente (menor a mayor) y descendente (mayor a menor)

**UI/UX:**
- Botón "¡Sorpréndeme!" con icono de shuffle/refresh
- Dropdown con icono de Poké Ball
- Header de stats con columnas ordenables:
  - Cada columna clickeable
  - Icono de flechas (↑↓) cuando no está activa
  - Flecha única (↑ o ↓) cuando está activa
  - Highlight/color diferente en columna activa
  - Animación suave al cambiar ordenamiento
- Feedback visual al usar "¡Sorpréndeme!"
- Tooltip en cada columna explicando el stat

**Integración:**
- Agregar widgets en `pokemons_screen.dart` (barra superior)
- Agregar header de stats ordenables (opcional, puede ser toggle)
- Integrar con `PokemonState` y `PokemonNotifier`
- Actualizar `displayPokemons` para aplicar ordenamiento
- Considerar mostrar header de stats solo en vista de lista (no en grid)

**Consideraciones técnicas:**
- Los stats están en `pokemon.stats` como lista de objetos `Stat`
- Cada stat tiene `stat.name` ('hp', 'attack', 'defense', 'special-attack', 'special-defense', 'speed')
- Cada stat tiene `baseStat` (valor numérico)
- Calcular "Total" sumando todos los `baseStat`
- Manejar casos donde un Pokémon no tenga todos los stats

---

### 5. Filtrado y Ordenamiento Avanzado en Lista de Movimientos ✅
**Prioridad:** Media  
**Complejidad:** Media-Alta  
**Tiempo estimado:** 3-4 días  
**Estado:** ✅ Completado

**Funcionalidad:**

#### Filtros:
- **Filtrar por Generación:**
  - Dropdown o chips para seleccionar generación (I, II, III, IV, V, VI, VII, VIII, IX)
  - Múltiples generaciones seleccionables
  - Basado en `move.generation.name` o `move.versionGroupDetails`
- **Filtrar por Tipo de Pokémon:**
  - Filtro similar al de la lista de Pokémons
  - Múltiples tipos seleccionables
  - Basado en `move.type.name`
- **Filtrar por Categoría:**
  - Physical (Físico)
  - Special (Especial)
  - Status (Estado)
  - Basado en `move.damageClass.name`

#### Ordenamiento:
- **Ordenamiento por atributos (header de tabla ordenable):**
  - **Power** (ascendente/descendente)
  - **Accuracy** (ascendente/descendente)
  - **PP** (Power Points) (ascendente/descendente)
  - **Cat.** (Categoría) - alfabético
  - **Effect** - alfabético (opcional)
- Cada columna clickeable para cambiar ordenamiento
- Iconos de flecha (↑↓) cuando no está activa
- Flecha única (↑ o ↓) cuando está activa
- Highlight/color diferente en columna activa
- Ordenamiento básico adicional:
  - A-Z (alfabético ascendente)
  - Z-A (alfabético descendente)

**Archivos creados/modificados:**
1. ✅ `lib/features/moves/presentation/widgets/move_filters_sheet.dart` (filtros en bottom sheet)
2. ✅ `lib/features/moves/presentation/widgets/move_sort_header.dart` (header de tabla ordenable)
3. ✅ `lib/features/moves/presentation/providers/move_state.dart` (agregado: selectedGenerations, selectedTypes, selectedCategories, MoveSortBy enum, lógica de filtrado y ordenamiento)
4. ✅ `lib/features/moves/presentation/providers/move_notifier.dart` (agregados métodos: toggleGenerationFilter, toggleTypeFilter, toggleCategoryFilter, setSortBy, clearFilters)
5. ✅ `lib/screens/moves_screen.dart` (integrado botón de filtros en AppBar, header de ordenamiento, bottom sheet)

**Lógica de filtrado:**
- Aplicar filtros en orden: generación → tipo → categoría → búsqueda
- Combinar múltiples filtros con AND lógico
- Mantener filtros durante paginación
- Resetear filtros con botón "Limpiar filtros"

**Lógica de ordenamiento:**
- Aplicar ordenamiento después de todos los filtros
- Mantener ordenamiento durante paginación
- Soporte para ordenamiento ascendente (menor a mayor) y descendente (mayor a menor)
- Manejar valores null (Power, Accuracy pueden ser null)
- Para valores null, colocarlos al final (o al inicio según preferencia)

**UI/UX:**
- Botón de filtros en AppBar (icono de filtro)
- Bottom sheet o drawer para filtros:
  - Sección de Generación (chips o checkboxes)
  - Sección de Tipo (chips con colores de tipo)
  - Sección de Categoría (chips o radio buttons)
  - Botón "Aplicar" y "Limpiar"
- Header de tabla ordenable (similar a imagen):
  - Columnas: Cat. | Power | Acc. | PP | Effect
  - Cada columna clickeable
  - Iconos de flechas indicando estado
  - Highlight en columna activa
- Vista de tabla o lista (opcional, puede ser toggle entre grid y tabla)
- Animación suave al cambiar ordenamiento
- Indicador de filtros activos (badge en botón de filtros)

**Integración:**
- Agregar botón de filtros en `moves_screen.dart` AppBar
- Agregar header de ordenamiento antes del grid/lista
- Integrar con `MoveState` y `MoveNotifier`
- Actualizar `displayMoves` para aplicar filtros y ordenamiento
- Considerar cambiar `MoveGrid` a `MoveTable` o agregar vista de tabla opcional

**Consideraciones técnicas:**
- Los moves tienen `move.generation` o se puede inferir de `move.versionGroupDetails`
- Los moves tienen `move.type` (tipo del movimiento)
- Los moves tienen `move.damageClass` ('physical', 'special', 'status')
- Los moves tienen `move.power` (puede ser null para moves de estado)
- Los moves tienen `move.accuracy` (puede ser null)
- Los moves tienen `move.pp` (Power Points)
- Los moves tienen `move.effectEntries` para el efecto
- Manejar casos donde un move no tenga todos los atributos
- Generaciones: I (1-151), II (152-251), III (252-386), IV (387-493), V (494-649), VI (650-721), VII (722-809), VIII (810-905), IX (906+)

**Datos de referencia:**
- Generaciones basadas en rangos de IDs de Pokémons o en `move.generation.name`
- Tipos: normal, fighting, flying, poison, ground, rock, bug, ghost, steel, fire, water, grass, electric, psychic, ice, dragon, dark, fairy
- Categorías: physical, special, status

---

### 6. Tabla de Tipos (Type Chart) Visual ✅
**Prioridad:** Media  
**Complejidad:** Media  
**Tiempo estimado:** 3-4 días  
**Estado:** ✅ Completado

**Funcionalidad:**
- Visualización interactiva de la tabla de efectividad de tipos
- Grid 18x18 mostrando efectividad de cada tipo atacante vs cada tipo defensor
- **Datos desde PokeAPI (NO hardcodeados):**
  - Usar endpoint `/api/v2/type/{id or name}` que devuelve `damage_relations`
  - Ya implementado: `typeEffectivenessMapProvider` obtiene datos reales
  - Cache en Isar para acceso offline
- **Valores mostrados:**
  - **0** (No effect - 0%) - Fondo oscuro/gris
  - **½** (Not very effective - 50%) - Fondo rojo oscuro
  - **1** (Normal - 100%) - Fondo blanco/gris claro (default)
  - **2** (Super-effective - 200%) - Fondo verde
- **Características interactivas:**
  - Click en fila (tipo atacante) para resaltar
  - Click en columna (tipo defensor) para resaltar
  - Hover/tap para ver tooltip con detalles
  - Scroll horizontal y vertical para navegar
  - Zoom opcional para mejor visualización
- **Información adicional:**
  - Leyenda de colores y valores
  - Nota sobre generación (Gen 6+)
  - Link a información de generaciones anteriores (opcional)
  - Botón para descargar/exportar tabla como imagen (opcional)

**Archivos creados:**
1. ✅ `lib/features/types/presentation/screens/type_chart_screen.dart` (pantalla principal)
2. ✅ `lib/features/types/presentation/widgets/type_chart_grid.dart` (grid interactivo)
3. ✅ `lib/features/types/presentation/widgets/type_chart_cell.dart` (celda individual)
4. ✅ `lib/features/types/presentation/widgets/type_chart_legend.dart` (leyenda)
5. ✅ `lib/features/types/presentation/widgets/type_chart_header.dart` (headers de filas/columnas)
6. ✅ `lib/main.dart` (agregada ruta `typeChart`)
7. ✅ `lib/screens/home_screen.dart` (agregado botón de acceso en AppBar)

**Datos de PokeAPI:**
- **Endpoint:** `/api/v2/type/{id or name}`
- **Campo relevante:** `damage_relations` que contiene:
  - `double_damage_to`: tipos que reciben 2x daño
  - `half_damage_to`: tipos que reciben 0.5x daño
  - `no_damage_to`: tipos que reciben 0x daño
  - `double_damage_from`: tipos que hacen 2x daño a este tipo
  - `half_damage_from`: tipos que hacen 0.5x daño a este tipo
  - `no_damage_from`: tipos que hacen 0x daño a este tipo
- **Ya implementado:** `TypeModel` con `TypeDamageRelations` parsea estos datos
- **Ya implementado:** `typeEffectivenessMapProvider` construye el mapa de efectividad

**Lógica de cálculo:**
- Para cada tipo atacante (fila):
  - Obtener `damage_relations.double_damage_to` → valor 2.0
  - Obtener `damage_relations.half_damage_to` → valor 0.5
  - Obtener `damage_relations.no_damage_to` → valor 0.0
  - Para tipos no listados → valor 1.0 (normal)
- Construir matriz 18x18 con todos los valores
- Manejar tipos duales (multiplicar efectividades)

**UI/UX:**
- Grid responsive con scroll horizontal y vertical
- Headers fijos (sticky) para filas y columnas
- Colores consistentes con tipos de Pokémon
- Animación suave al resaltar fila/columna
- Tooltip al hacer hover/tap en celda
- Modo compacto/expandido (toggle)
- Búsqueda rápida de tipo (opcional)
- Filtro para mostrar solo super-efectivo / no efectivo (opcional)

**Integración:**
- Agregar ruta `typeChart` en `main.dart`
- Botón/icono en AppBar de pantalla principal o en menú
- Acceso desde pantalla de detalles de tipo (opcional)
- Integrar con `typeEffectivenessMapProvider` existente
- Reutilizar `TypeModel` y `TypeRepository` existentes

**Consideraciones técnicas:**
- Los datos ya vienen de PokeAPI (no hardcodeados) ✅
- Ya existe `typeEffectivenessMapProvider` que obtiene datos reales ✅
- Cache en Isar para acceso offline ✅
- Manejar 18 tipos: normal, fire, water, electric, grass, ice, fighting, poison, ground, flying, psychic, bug, rock, ghost, dragon, dark, steel, fairy
- La tabla es para Gen 6+ (X/Y, OR/AS, Sun/Moon, etc.)
- Considerar agregar nota sobre diferencias en generaciones anteriores
- Performance: renderizar solo celdas visibles (virtual scrolling si necesario)

**Notas:**
- ✅ **NO hardcodeado**: Todos los datos vienen de PokeAPI
- ✅ **Ya implementado**: Infraestructura de tipos y efectividad existe
- ⏳ **Pendiente**: Solo falta la visualización UI de la tabla

---

### 7. Lista de Habilidades (Abilities) con Filtros ✅
**Prioridad:** Media  
**Complejidad:** Media  
**Tiempo estimado:** 3-4 días  
**Estado:** ✅ Completado (Estructura básica)

**Funcionalidad:**
- Lista completa de habilidades de Pokémon
- **Datos desde PokeAPI (NO hardcodeados):**
  - Endpoint: `/api/v2/ability/` (lista paginada)
  - Endpoint: `/api/v2/ability/{id or name}` (detalles)
  - Datos incluyen: id, name, generation, is_main_series, effect_entries, pokemon (lista de Pokémon que la tienen)
- **Filtros:**
  - Por nombre (búsqueda)
  - Por generación (I-IX)
  - Por tipo de efecto (basado en effect_entries - categorías locales)
  - Por si es ability oculta (is_hidden)
  - Por popularidad (número de Pokémon que la tienen)
- **Ordenamiento:**
  - Alfabético (A-Z, Z-A)
  - Por generación
  - Por popularidad (más/menos Pokémon)
  - Por ID
- **Vista de detalle:**
  - Nombre y descripción del efecto
  - Generación de introducción
  - Lista de Pokémon que tienen la ability (normal y oculta)
  - Efecto corto y largo (effect_entries)

**Archivos creados:**
1. ✅ `lib/features/abilities/domain/models/ability_model.dart`
2. ✅ `lib/features/abilities/data/datasources/ability_remote_datasource.dart`
3. ✅ `lib/features/abilities/data/datasources/ability_local_datasource.dart`
4. ✅ `lib/features/abilities/data/repositories/ability_repository_impl.dart`
5. ✅ `lib/features/abilities/domain/repositories/ability_repository.dart`
6. ✅ `lib/features/abilities/presentation/providers/ability_state.dart`
7. ✅ `lib/features/abilities/presentation/providers/ability_notifier.dart`
8. ✅ `lib/features/abilities/presentation/providers/ability_providers.dart`
9. ✅ `lib/screens/abilities_screen.dart` (pantalla básica)
10. ✅ `lib/core/database/schemas/ability_schema.dart`
11. ✅ `lib/widgets/ability/slider/ability_slider.dart`
12. ✅ `lib/widgets/ability/slider/ability_slider_card.dart`
13. ✅ `lib/main.dart` (agregada ruta `abilitiesList`)
14. ✅ `lib/screens/home_screen.dart` (agregado slider de habilidades)
15. ⏳ `lib/features/abilities/presentation/widgets/ability_filters_sheet.dart` (pendiente - estructura básica lista)
16. ⏳ `lib/features/abilities/presentation/widgets/ability_grid_card.dart` (pendiente - usar ListView por ahora)

**Datos de PokeAPI:**
- **Lista:** `/api/v2/ability/` con paginación (limit, offset)
- **Detalle:** `/api/v2/ability/{id or name}`
- **Campos relevantes:**
  - `id`, `name`
  - `generation.name` (generación)
  - `is_main_series` (boolean)
  - `effect_entries[]` (descripciones multi-idioma)
  - `pokemon[]` (lista con `pokemon.name`, `is_hidden`)

**Integración:**
- Agregar ruta `abilitiesList` en `main.dart`
- Agregar sección en `home_screen.dart` (similar a Movimientos)
- Botón en AppBar o menú
- Integrar con sistema de búsqueda existente

---

### 8. Lista de Evoluciones con Filtros ⏳
**Prioridad:** Baja  
**Complejidad:** Media-Alta  
**Tiempo estimado:** 4-5 días  
**Estado:** ⏳ Pendiente

**Funcionalidad:**
- Lista de cadenas de evolución
- **Datos desde PokeAPI (NO hardcodeados):**
  - Endpoint: `/api/v2/evolution-chain/{id}` (ya usado, pero solo individual)
  - Necesario: Obtener todas las cadenas de evolución
  - Datos incluyen: chain (especies), evolution_details (condiciones)
- **Filtros:**
  - Por generación
  - Por tipo de evolución (nivel, piedra, intercambio, amistad, etc.)
  - Por número de etapas (2, 3, 4 etapas)
  - Por tipo de Pokémon (tipo inicial)
  - Por método de evolución específico
- **Vista de detalle:**
  - Cadena completa de evolución
  - Condiciones de cada evolución
  - Información de cada especie en la cadena

**Archivos a crear:**
1. `lib/features/evolutions/domain/models/evolution_chain_list_model.dart`
2. `lib/features/evolutions/data/datasources/evolution_remote_datasource.dart`
3. `lib/features/evolutions/data/datasources/evolution_local_datasource.dart`
4. `lib/features/evolutions/data/repositories/evolution_repository_impl.dart`
5. `lib/features/evolutions/domain/repositories/evolution_repository.dart`
6. `lib/features/evolutions/presentation/providers/evolution_state.dart`
7. `lib/features/evolutions/presentation/providers/evolution_notifier.dart`
8. `lib/features/evolutions/presentation/providers/evolution_providers.dart`
9. `lib/features/evolutions/presentation/screens/evolutions_screen.dart`
10. `lib/features/evolutions/presentation/widgets/evolution_chain_card.dart`
11. `lib/core/database/schemas/evolution_chain_schema.dart`

**Datos de PokeAPI:**
- **Nota:** PokeAPI no tiene endpoint directo para listar todas las cadenas
- **Solución:** Obtener desde `pokemon-species` → `evolution_chain.url` → extraer IDs
- **Alternativa:** Obtener todas las especies y extraer sus evolution_chain
- **Datos relevantes:**
  - `chain.species` (especie base)
  - `chain.evolves_to[]` (evoluciones)
  - `evolution_details` (condiciones: min_level, item, trigger, etc.)

**Consideraciones:**
- Las cadenas de evolución se obtienen indirectamente desde especies
- Necesario cachear para evitar múltiples requests
- Agrupar por cadena única (evitar duplicados)

---

### 9. Localizaciones de Pokémons ⏳
**Prioridad:** Baja  
**Complejidad:** Media  
**Tiempo estimado:** 3-4 días  
**Estado:** ⏳ Pendiente

**Funcionalidad:**
- Lista de localizaciones donde aparecen Pokémons
- **Datos desde PokeAPI (NO hardcodeados):**
  - Endpoint: `/api/v2/location/` (lista de localizaciones)
  - Endpoint: `/api/v2/location/{id}` (detalles de localización)
  - Endpoint: `/api/v2/location-area/` (áreas de localización)
  - Endpoint: `/api/v2/pokemon/{id}/encounters` (encuentros de un Pokémon)
- **Filtros:**
  - Por región (Kanto, Johto, Hoenn, Sinnoh, Unova, Kalos, Alola, Galar, Paldea)
  - Por juego/versión
  - Por método de encuentro (walk, surf, old-rod, good-rod, super-rod, etc.)
  - Por raridad (encounter_rate)
  - Por nivel (min_level, max_level)
- **Vista de detalle:**
  - Información de la localización
  - Lista de Pokémons que aparecen
  - Métodos de encuentro
  - Condiciones (nivel, raridad, etc.)

**Archivos a crear:**
1. `lib/features/locations/domain/models/location_model.dart`
2. `lib/features/locations/domain/models/location_area_model.dart`
3. `lib/features/locations/data/datasources/location_remote_datasource.dart`
4. `lib/features/locations/data/datasources/location_local_datasource.dart`
5. `lib/features/locations/data/repositories/location_repository_impl.dart`
6. `lib/features/locations/domain/repositories/location_repository.dart`
7. `lib/features/locations/presentation/providers/location_state.dart`
8. `lib/features/locations/presentation/providers/location_notifier.dart`
9. `lib/features/locations/presentation/providers/location_providers.dart`
10. `lib/features/locations/presentation/screens/locations_screen.dart`
11. `lib/features/locations/presentation/widgets/location_card.dart`
12. `lib/core/database/schemas/location_schema.dart`

**Datos de PokeAPI:**
- **Lista de localizaciones:** `/api/v2/location/`
- **Detalle de localización:** `/api/v2/location/{id}`
- **Áreas de localización:** `/api/v2/location-area/{id}`
- **Encuentros de Pokémon:** `/api/v2/pokemon/{id}/encounters`
- **Campos relevantes:**
  - `region.name` (región)
  - `areas[]` (áreas dentro de la localización)
  - `pokemon_encounters[]` (Pokémons que aparecen)
  - `version_details[]` (versiones del juego)
  - `encounter_method` (método de encuentro)

**Integración:**
- Agregar ruta `locationsList` en `main.dart`
- Agregar sección en `home_screen.dart`
- Link desde pantalla de detalles de Pokémon (mostrar dónde aparece)

---

### 10. Otras Funcionalidades Disponibles en PokeAPI ⏳
**Prioridad:** Baja  
**Complejidad:** Variable  
**Tiempo estimado:** Variable  
**Estado:** ⏳ Pendiente (evaluar prioridad)

**Funcionalidades adicionales disponibles en PokeAPI:**

#### 10.1. Natures (Naturalezas) ⏳
- **Endpoint:** `/api/v2/nature/`
- **Datos:** Nombres, stats modificados (increased_stat, decreased_stat)
- **Uso:** Útil para construcción de equipos competitivos
- **Complejidad:** Baja

#### 10.2. Egg Groups (Grupos de Huevo) ⏳
- **Endpoint:** `/api/v2/egg-group/`
- **Datos:** Grupos de huevo para cría
- **Uso:** Información de cría de Pokémons
- **Complejidad:** Baja

#### 10.3. Growth Rates (Ritmos de Crecimiento) ⏳
- **Endpoint:** `/api/v2/growth-rate/`
- **Datos:** Ritmos de crecimiento (slow, medium, fast, etc.)
- **Uso:** Información de experiencia y niveles
- **Complejidad:** Baja

#### 10.4. Pokeathlon Stats ⏳
- **Endpoint:** `/api/v2/pokeathlon-stat/`
- **Datos:** Estadísticas de Pokeathlon (solo Gen 4-5)
- **Uso:** Información histórica
- **Complejidad:** Baja

#### 10.5. Colors (Colores) ⏳
- **Endpoint:** `/api/v2/pokemon-color/`
- **Datos:** Colores de Pokémons
- **Uso:** Filtrado visual
- **Complejidad:** Baja

#### 10.6. Habitats (Hábitats) ⏳
- **Endpoint:** `/api/v2/pokemon-habitat/`
- **Datos:** Hábitats de Pokémons
- **Uso:** Categorización y filtrado
- **Complejidad:** Baja

#### 10.7. Shapes (Formas) ⏳
- **Endpoint:** `/api/v2/pokemon-shape/`
- **Datos:** Formas corporales de Pokémons
- **Uso:** Categorización visual
- **Complejidad:** Baja

#### 10.8. Genders (Géneros) ⏳
- **Endpoint:** `/api/v2/gender/`
- **Datos:** Información de género
- **Uso:** Información de cría
- **Complejidad:** Baja

#### 10.9. Regions (Regiones) ⏳
- **Endpoint:** `/api/v2/region/`
- **Datos:** Regiones del mundo Pokémon
- **Uso:** Organización y filtrado
- **Complejidad:** Baja

#### 10.10. Versions (Versiones de Juegos) ⏳
- **Endpoint:** `/api/v2/version/`
- **Datos:** Versiones de juegos Pokémon
- **Uso:** Filtrado por versión
- **Complejidad:** Baja

#### 10.11. Version Groups (Grupos de Versión) ⏳
- **Endpoint:** `/api/v2/version-group/`
- **Datos:** Grupos de versiones (ej: red-blue, gold-silver)
- **Uso:** Organización de datos por generación
- **Complejidad:** Baja

**Nota:** Estas funcionalidades son de menor prioridad y pueden implementarse según demanda de usuarios o como mejoras incrementales.

---

## 🎯 Orden de Implementación

1. **Comparador de Pokémons** ✅
   - Más simple
   - Alto valor para usuarios
   - Buena práctica para features más complejas

2. **Equipo Builder** ✅
   - Requiere persistencia
   - Más complejo pero muy útil

3. **Calculadora de Daño** ✅
   - Más complejo matemáticamente
   - Requiere más lógica de negocio

4. **Ordenamiento y "¡Sorpréndeme!" en Pokémons** ⏳
   - Mejora UX de la lista principal
   - Funcionalidad presente en la página oficial de PokeAPI
   - Relativamente simple de implementar
   - Alto valor para usuarios que exploran la app

5. **Filtrado y Ordenamiento Avanzado en Movimientos** ⏳
   - Mejora significativa de UX para búsqueda de movimientos
   - Funcionalidad presente en la página oficial de PokeAPI
   - Permite encontrar movimientos específicos rápidamente
   - Alto valor para usuarios que construyen equipos

6. **Tabla de Tipos (Type Chart) Visual** ✅
   - Visualización interactiva de efectividad de tipos
   - Datos reales desde PokeAPI (ya implementado)
   - Funcionalidad presente en la página oficial de PokeAPI
   - Alto valor educativo y estratégico
   - Útil para construcción de equipos y análisis

7. **Lista de Habilidades (Abilities) con Filtros** ⏳
   - Catálogo completo de habilidades
   - Datos reales desde PokeAPI
   - Filtros por generación, efecto, popularidad
   - Útil para construcción de equipos

8. **Lista de Evoluciones con Filtros** ⏳
   - Catálogo de cadenas de evolución
   - Datos reales desde PokeAPI
   - Filtros por método, generación, tipo
   - Información de condiciones de evolución

9. **Localizaciones de Pokémons** ⏳
   - Dónde encontrar cada Pokémon
   - Datos reales desde PokeAPI
   - Filtros por región, juego, método de encuentro
   - Útil para completar Pokédex

10. **Otras Funcionalidades de PokeAPI** ⏳
    - Natures, Egg Groups, Growth Rates, etc.
    - Evaluar prioridad según demanda
    - Implementación incremental

---

## 📝 Notas Técnicas

### Arquitectura:
- Seguir Clean Architecture
- Usar Riverpod para estado
- Isar para persistencia (equipos)
- Reutilizar providers existentes

### UI/UX:
- Material Design 3
- Animaciones suaves
- Responsive design
- Dark mode support

---

**Última actualización:** 2026
