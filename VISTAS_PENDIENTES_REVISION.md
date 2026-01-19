# 🔍 Vistas Pendientes de Revisión

**Fecha de creación:** 2026  
**Estado:** Pendiente de revisión y actualización ⚠️

---

## 📋 Resumen

Este documento lista todas las vistas (screens y widgets) que necesitan ser revisadas y actualizadas para:
1. ✅ Integrar los nuevos Repositories (Data Layer completada)
2. ⏳ Migrar de Provider a Riverpod (Fase 4)
3. ⏳ Actualizar manejo de estados con AsyncValue
4. ⏳ Usar los nuevos DataSources locales (Isar)

---

## 🎯 Pantallas (Screens) - 9 archivos

### ⚠️ **PRIORIDAD ALTA** - Pantallas principales

#### 1. `lib/screens/pokemons_screen.dart` ✅
**Estado:** ✅ Migrado a Riverpod  
**Cambios realizados:**
- [x] Migrado de `StatelessWidget` → `ConsumerWidget` (Riverpod) ✅
- [x] Cambiado `Consumer<PokemonProvider>` → `ref.watch(pokemonNotifierProvider)` ✅
- [x] Actualizado manejo de estados con `AsyncValue` (loading, error, data) ✅
- [x] Integrado `PokemonRepository` a través de providers ✅
- [x] Actualizado búsqueda y filtros para usar Repository ✅
- [x] Actualizado paginación virtual para usar datos locales ✅

**Dependencias:**
- ✅ `PokemonProvider` migrado a Riverpod (COMPLETADO)
- ✅ `PokemonRepository` integrado en Provider (COMPLETADO)
- ✅ **Migración completada** - La vista ahora usa Riverpod

---

#### 2. `lib/screens/pokemon_details_screen.dart` ✅
**Estado:** ✅ Migrado a Riverpod  
**Cambios realizados:**
- [x] Migrado de `StatefulWidget` → `ConsumerStatefulWidget` (Riverpod) ✅
- [x] Cambiado `FutureBuilder` → `ref.watch(pokemonSpeciesByUrlProvider)` ✅
- [x] Actualizado favoritos para usar `isFavoriteProvider` y `toggleFavoriteProvider` ✅
- [x] Actualizado evolution chain para usar `evolutionChainProvider` ✅
- [x] Integrado `PokemonRepository` a través de providers ✅
- [x] Mejorado manejo de errores con `AsyncValue.when()` ✅

**Dependencias:**
- ✅ `PokemonProvider` migrado a Riverpod (COMPLETADO)
- ✅ `PokemonRepository` integrado en Provider (COMPLETADO)
- ✅ **Migración completada** - La vista ahora usa Riverpod

---

#### 3. `lib/screens/home_screen.dart` ✅
**Estado:** ✅ Completamente migrado a Riverpod  
**Cambios realizados:**
- [x] Migrado de `StatelessWidget` → `ConsumerWidget` (Riverpod) ✅
- [x] Cambiado `Provider.of<PokemonProvider>` → `ref.watch(pokemonNotifierProvider)` ✅
- [x] Cambiado `Provider.of<ItemProvider>` → `ref.watch(itemNotifierProvider)` ✅
- [x] Cambiado `Provider.of<BerryProvider>` → `ref.watch(berryNotifierProvider)` ✅
- [x] Actualizado swipers y sliders para Pokemon, Items y Berries usando nuevos providers ✅
- [x] Integrado `PokemonRepository`, `ItemRepository` y `BerryRepository` a través de providers ✅
- [x] Actualizado manejo de estados con `AsyncValue` para todas las features ✅
- [x] Eliminado uso de Provider package (completamente migrado) ✅

**Dependencias:**
- ✅ `PokemonProvider` migrado a Riverpod (COMPLETADO)
- ✅ `ItemProvider` migrado a Riverpod (COMPLETADO)
- ✅ `BerryProvider` migrado a Riverpod (COMPLETADO)
- ✅ **Migración completa** - Todas las features usan Riverpod

---

### ⚠️ **PRIORIDAD MEDIA** - Pantallas secundarias

#### 4. `lib/screens/items_screen.dart` ✅
**Estado:** ✅ Migrado a Riverpod  
**Cambios realizados:**
- [x] Migrado de `StatefulWidget` → `ConsumerWidget` (Riverpod) ✅
- [x] Cambiado `Consumer<ItemProvider>` → `ref.watch(itemNotifierProvider)` ✅
- [x] Actualizado grid y búsqueda para usar nuevos providers ✅
- [x] Integrado `ItemRepository` a través de providers ✅
- [x] Actualizado paginación para usar datos locales ✅

**Dependencias:**
- ✅ `ItemProvider` migrado a Riverpod (COMPLETADO)
- ✅ `ItemRepository` integrado (COMPLETADO)
- ✅ **Migración completada** - La vista ahora usa Riverpod

---

#### 5. `lib/screens/berry_screen.dart` ✅
**Estado:** ✅ Migrado a Riverpod  
**Cambios realizados:**
- [x] Migrado de `StatefulWidget` → `ConsumerWidget` (Riverpod) ✅
- [x] Cambiado `Consumer<BerryProvider>` → `ref.watch(berryNotifierProvider)` ✅
- [x] Actualizado grid y búsqueda para usar nuevos providers ✅
- [x] Integrado `BerryRepository` a través de providers ✅
- [x] Actualizado paginación para usar datos locales ✅

**Dependencias:**
- ✅ `BerryProvider` migrado a Riverpod (COMPLETADO)
- ✅ `BerryRepository` integrado (COMPLETADO)
- ✅ **Migración completada** - La vista ahora usa Riverpod

---

#### 6. `lib/screens/favorites_screen.dart` ✅
**Estado:** ✅ Migrado a Riverpod  
**Cambios realizados:**
- [x] Migrado de `StatelessWidget` → `ConsumerWidget` (Riverpod) ✅
- [x] Cambiado `Consumer<PokemonProvider>` → `ref.watch(favoritePokemonsProvider)` ✅
- [x] Actualizado grid para usar nuevo provider ✅
- [x] Usa `favoritePokemonsProvider` que ya está disponible ✅
- [x] Corregido `withOpacity` → `withValues` ✅

**Dependencias:**
- ✅ `PokemonProvider` migrado a Riverpod (COMPLETADO)
- ✅ `favoritePokemonsProvider` disponible (COMPLETADO)
- ✅ **Migración completada** - La vista ahora usa Riverpod

---

### ⚠️ **PRIORIDAD BAJA** - Pantallas de detalles

#### 7. `lib/screens/item_details_screen.dart` ⚠️
**Estado:** Usa datos pasados como argumentos  
**Cambios necesarios:**
- [ ] Migrar a Riverpod si usa Provider internamente
- [ ] Actualizar obtención de datos con `ItemRepository`
- [ ] Mejorar manejo de errores
- [ ] Agregar soporte offline-first

**Dependencias:**
- `ItemRepository` integrado

---

#### 8. `lib/screens/berry_details_screen.dart` ⚠️
**Estado:** Usa datos pasados como argumentos  
**Cambios necesarios:**
- [ ] Migrar a Riverpod si usa Provider internamente
- [ ] Actualizar obtención de datos con `BerryRepository`
- [ ] Mejorar manejo de errores
- [ ] Agregar soporte offline-first

**Dependencias:**
- `BerryRepository` integrado

---

#### 9. `lib/screens/move_details_screen.dart` ⚠️
**Estado:** Usa datos pasados como argumentos  
**Cambios necesarios:**
- [ ] Migrar a Riverpod si usa Provider internamente
- [ ] Actualizar obtención de datos con `MoveRepository`
- [ ] Mejorar manejo de errores
- [ ] Agregar soporte offline-first
- [ ] Agregar botón "Calcular Daño" (nueva feature - Fase 5)

**Dependencias:**
- `MoveRepository` integrado

---

## 🧩 Widgets - 8+ archivos

### ⚠️ **PRIORIDAD ALTA** - Widgets principales

#### 1. `lib/widgets/pokemon/grid/pokemon_grid.dart` ⚠️
**Estado:** Recibe datos como parámetros, pero puede usar Provider internamente  
**Cambios necesarios:**
- [ ] Verificar si usa `Provider.of` internamente
- [ ] Si usa Provider, migrar a `ConsumerWidget` con `ref`
- [ ] O mantener como widget puro (recomendado)
- [ ] Actualizar para recibir datos del nuevo Provider (Riverpod)

---

#### 2. `lib/widgets/pokemon/grid/pokemon_grid_card.dart` ⚠️
**Estado:** Puede usar Provider para favoritos  
**Cambios necesarios:**
- [ ] Verificar uso de `Provider.of` o `Consumer`
- [ ] Migrar a `ConsumerWidget` con `ref.watch(isFavoriteProvider)`
- [ ] Actualizar toggle de favoritos para usar nuevo Repository

---

#### 3. `lib/widgets/pokemon/grid/pokemon_grid_card_contents.dart` ⚠️
**Estado:** Usa Provider para favoritos  
**Cambios necesarios:**
- [ ] Cambiar `Consumer<PokemonProvider>` → `ConsumerWidget` con `ref`
- [ ] Actualizar `isFavorite()` y `toggleFavorite()` para usar nuevo Repository

---

#### 4. `lib/widgets/pokemon/swiper/pokemon_swiper.dart` ⚠️
**Estado:** Usa `PokemonProvider`  
**Cambios necesarios:**
- [ ] Migrar de `Provider.of` → `ref.watch(pokemonNotifierProvider)`
- [ ] Actualizar para usar datos del Repository
- [ ] Mejorar manejo de estados

---

### ⚠️ **PRIORIDAD MEDIA** - Widgets de filtros y búsqueda

#### 5. `lib/widgets/filters/filter_sheet.dart` ✅
**Estado:** ✅ Migrado a Riverpod  
**Cambios realizados:**
- [x] Migrado a `ConsumerWidget` con `ref` ✅
- [x] Actualizado filtros para usar nuevo Provider (Riverpod) ✅
- [x] Corregido warning de `withOpacity` → `withValues` ✅

---

#### 6. `lib/widgets/search/search_bar.dart` ⚠️
**Estado:** Puede usar Provider para búsqueda  
**Cambios necesarios:**
- [ ] Verificar si usa Provider
- [ ] Si usa, migrar a `ConsumerWidget` con `ref`
- [ ] Actualizar búsqueda para usar Repository

---

### ⚠️ **PRIORIDAD BAJA** - Widgets de otras features

#### 7. `lib/widgets/items/grid/item_grid.dart` ⚠️
**Estado:** Similar a `pokemon_grid.dart`  
**Cambios necesarios:**
- [ ] Similar a `pokemon_grid.dart`
- [ ] Migrar a Riverpod si usa Provider
- [ ] Actualizar para usar `ItemRepository`

---

#### 8. `lib/widgets/berries/grid/berry_grid.dart` ⚠️
**Estado:** Similar a `pokemon_grid.dart`  
**Cambios necesarios:**
- [ ] Similar a `pokemon_grid.dart`
- [ ] Migrar a Riverpod si usa Provider
- [ ] Actualizar para usar `BerryRepository`

---

## 📊 Resumen por Prioridad

### 🔴 **PRIORIDAD ALTA** (Empezar aquí)
1. `lib/screens/pokemons_screen.dart`
2. `lib/screens/pokemon_details_screen.dart`
3. `lib/screens/home_screen.dart`
4. `lib/widgets/pokemon/grid/pokemon_grid_card_contents.dart`
5. `lib/widgets/pokemon/swiper/pokemon_swiper.dart`

### 🟡 **PRIORIDAD MEDIA**
6. `lib/screens/items_screen.dart`
7. `lib/screens/berry_screen.dart`
8. `lib/screens/favorites_screen.dart`
9. `lib/widgets/filters/filter_sheet.dart`
10. `lib/widgets/search/search_bar.dart`

### 🟢 **PRIORIDAD BAJA**
11. `lib/screens/item_details_screen.dart`
12. `lib/screens/berry_details_screen.dart`
13. `lib/screens/move_details_screen.dart`
14. `lib/widgets/items/grid/item_grid.dart`
15. `lib/widgets/berries/grid/berry_grid.dart`

---

## 🔄 Orden de Trabajo Recomendado

### Fase 1: Preparación (Ya completada ✅)
- ✅ Data Layer (Repositories, DataSources)
- ✅ Isar Database setup
- ✅ Interceptors y ApiService

### Fase 2: Migración de Providers (Próximo paso)
1. Migrar `PokemonProvider` a Riverpod
2. Migrar `ItemProvider` a Riverpod
3. Migrar `BerryProvider` a Riverpod
4. Migrar `MoveProvider` a Riverpod
5. Crear `FavoritesNotifierProvider` (Riverpod)

### Fase 3: Actualización de Vistas (Después de Fase 2)
1. Actualizar `pokemons_screen.dart` (PRIORIDAD ALTA)
2. Actualizar `pokemon_details_screen.dart` (PRIORIDAD ALTA)
3. Actualizar `home_screen.dart` (PRIORIDAD ALTA)
4. Actualizar widgets de Pokemon (PRIORIDAD ALTA)
5. Actualizar pantallas secundarias (PRIORIDAD MEDIA)
6. Actualizar pantallas de detalles (PRIORIDAD BAJA)

---

## 📝 Notas Importantes

1. **No modificar vistas hasta que los Providers estén migrados a Riverpod**
   - Las vistas dependen de los Providers
   - Es mejor migrar primero los Providers, luego las vistas

2. **Testing después de cada migración**
   - Probar cada pantalla después de migrarla
   - Verificar que los datos se cargan correctamente
   - Verificar que el offline-first funciona

3. **Mantener compatibilidad temporal**
   - Durante la migración, mantener Provider y Riverpod coexistiendo
   - Eliminar Provider solo cuando todas las vistas estén migradas

4. **Documentar cambios**
   - Actualizar este documento cuando se complete cada vista
   - Marcar con ✅ cuando esté completado

---

## ✅ Checklist de Completado

### Screens
- [x] `pokemons_screen.dart` ✅
- [x] `pokemon_details_screen.dart` ✅
- [x] `home_screen.dart` ✅ (Completamente migrado)
- [x] `berry_screen.dart` ✅
- [x] `items_screen.dart` ✅
- [x] `favorites_screen.dart` ✅
- [ ] `items_screen.dart`
- [ ] `berry_screen.dart`
- [ ] `favorites_screen.dart`
- [ ] `item_details_screen.dart`
- [ ] `berry_details_screen.dart`
- [ ] `move_details_screen.dart`

### Widgets
- [ ] `pokemon_grid.dart`
- [ ] `pokemon_grid_card.dart`
- [ ] `pokemon_grid_card_contents.dart`
- [ ] `pokemon_swiper.dart`
- [x] `filter_sheet.dart` ✅
- [ ] `search_bar.dart`
- [ ] `item_grid.dart`
- [ ] `berry_grid.dart`

---

**Última actualización:** 2026  
**Próximo paso:** Migrar Providers a Riverpod (Fase 2)
