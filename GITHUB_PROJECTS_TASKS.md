# 📋 Tareas para GitHub Projects

Este documento contiene todas las tareas organizadas para importar a GitHub Projects.

---

## 🔴 Alta Prioridad

### Tarea 1: Completar UI de Filtros de Abilities
**Tipo:** Feature  
**Estado:** En Progreso  
**Prioridad:** Alta  
**Estimación:** 1-2 días

**Descripción:**
Completar el widget `AbilityFiltersSheet` con todos los filtros planificados:
- Filtros por generación (I-IX) con chips
- Toggle para abilities ocultas
- Botón "Limpiar filtros"
- Integración completa con `AbilityNotifier`

**Archivos:**
- `lib/features/abilities/presentation/widgets/ability_filters_sheet.dart`

**Criterios de Aceptación:**
- [ ] Chips de generación funcionan correctamente
- [ ] Toggle de abilities ocultas funciona
- [ ] Botón limpiar resetea todos los filtros
- [ ] UI consistente con otros filtros (Moves)
- [ ] Badge en AppBar muestra cuando hay filtros activos

**Labels:** `feature`, `abilities`, `ui`, `high-priority`

---

### Tarea 2: Pantalla de Detalles de Habilidad
**Tipo:** Feature  
**Estado:** Pendiente  
**Prioridad:** Alta  
**Estimación:** 2-3 días

**Descripción:**
Crear pantalla completa de detalles de habilidad que muestre:
- Nombre y descripción del efecto
- Generación de introducción
- Lista de Pokémon que tienen la habilidad (normal y oculta)
- Efecto corto y largo (effect_entries)
- Navegación a detalles de Pokémon desde la lista

**Archivos a crear:**
- `lib/screens/ability_details_screen.dart`
- `lib/widgets/ability/ability_details_contents.dart`
- `lib/widgets/ability/ability_pokemon_list.dart`

**Criterios de Aceptación:**
- [ ] Muestra toda la información de la habilidad
- [ ] Lista de Pokémon es clickeable
- [ ] Navegación a detalles de Pokémon funciona
- [ ] Diseño consistente con otras pantallas de detalles
- [ ] Maneja estados de carga y error

**Labels:** `feature`, `abilities`, `screen`, `high-priority`

---

### Tarea 3: Internacionalización (i18n)
**Tipo:** Feature  
**Estado:** Pendiente  
**Prioridad:** Alta  
**Estimación:** 5-7 días

**Descripción:**
Implementar soporte multi-idioma (español, inglés) siguiendo el plan detallado.

**Archivos:**
Ver `PLAN_INTERNACIONALIZACION.md` para lista completa

**Criterios de Aceptación:**
- [ ] Configuración de Flutter i18n
- [ ] Archivos .arb creados (es, en)
- [ ] LocaleProvider implementado
- [ ] Textos migrados en todas las pantallas
- [ ] Integración con PokeAPI (flavor_text_entries)
- [ ] Pantalla de configuración de idioma
- [ ] Testing multi-idioma

**Labels:** `feature`, `i18n`, `high-priority`, `large`

---

## 🟡 Media Prioridad

### Tarea 4: Mejorar UI de Lista de Abilities
**Tipo:** Mejora  
**Estado:** Pendiente  
**Prioridad:** Media  
**Estimación:** 1-2 días

**Descripción:**
Reemplazar el `ListView` simple por un grid de cards más visuales, similar a `MoveGrid` o `PokemonGrid`.

**Archivos:**
- `lib/screens/abilities_screen.dart`
- `lib/widgets/ability/grid/ability_grid.dart` (nuevo)
- `lib/widgets/ability/grid/ability_grid_card.dart` (nuevo)

**Criterios de Aceptación:**
- [ ] Grid visual con cards
- [ ] Información clara en cada card
- [ ] Navegación a detalles funciona
- [ ] Diseño consistente con otras listas

**Labels:** `improvement`, `abilities`, `ui`, `medium-priority`

---

### Tarea 5: Lista de Evoluciones con Filtros
**Tipo:** Feature  
**Estado:** Pendiente  
**Prioridad:** Media  
**Estimación:** 4-5 días

**Descripción:**
Implementar lista de cadenas de evolución con filtros por generación, método de evolución, número de etapas, etc.

**Archivos:**
Ver `FASE7_FEATURES_NUEVAS.md` sección 8

**Criterios de Aceptación:**
- [ ] Lista de todas las cadenas de evolución
- [ ] Filtros funcionan correctamente
- [ ] Vista de cadena completa
- [ ] Navegación a detalles de Pokémon

**Labels:** `feature`, `evolutions`, `medium-priority`

---

### Tarea 6: Localizaciones de Pokémons
**Tipo:** Feature  
**Estado:** Pendiente  
**Prioridad:** Media  
**Estimación:** 3-4 días

**Descripción:**
Implementar sistema de localizaciones mostrando dónde encontrar cada Pokémon.

**Archivos:**
Ver `FASE7_FEATURES_NUEVAS.md` sección 9

**Criterios de Aceptación:**
- [ ] Lista de localizaciones
- [ ] Filtros por región, juego, método
- [ ] Vista de detalles de localización
- [ ] Integración con detalles de Pokémon

**Labels:** `feature`, `locations`, `medium-priority`

---

## 🟢 Baja Prioridad

### Tarea 7: Otras Funcionalidades de PokeAPI
**Tipo:** Feature  
**Estado:** Pendiente  
**Prioridad:** Baja  
**Estimación:** Variable

**Descripción:**
Implementar funcionalidades adicionales disponibles en PokeAPI:
- Natures
- Egg Groups
- Growth Rates
- Colors
- Habitats
- Shapes
- Genders
- Regions
- Versions

**Criterios de Aceptación:**
- [ ] Cada feature implementada completamente
- [ ] Datos desde PokeAPI (no hardcodeados)
- [ ] UI consistente

**Labels:** `feature`, `low-priority`, `future`

---

### Tarea 8: Suite de Testing
**Tipo:** Testing  
**Estado:** Pendiente  
**Prioridad:** Media  
**Estimación:** 10-15 días

**Descripción:**
Implementar suite completa de testing:
- Unit tests para lógica de negocio
- Widget tests para componentes críticos
- Integration tests para flujos completos

**Criterios de Aceptación:**
- [ ] Coverage >70% en código crítico
- [ ] Tests para repositories
- [ ] Tests para providers
- [ ] Tests para widgets principales
- [ ] Integration tests para flujos clave

**Labels:** `testing`, `quality`, `medium-priority`, `large`

---

### Tarea 9: Optimizaciones de Performance
**Tipo:** Mejora  
**Estado:** Pendiente  
**Prioridad:** Baja  
**Estimación:** 5-7 días

**Descripción:**
Optimizaciones adicionales:
- Cache de imágenes mejorado
- Optimización de memoria
- Reducción de rebuilds
- Virtual scrolling para listas grandes

**Criterios de Aceptación:**
- [ ] Performance mejorada medible
- [ ] Menor uso de memoria
- [ ] Scroll más fluido
- [ ] Carga más rápida

**Labels:** `improvement`, `performance`, `low-priority`

---

## 🐛 Bugs Conocidos

### Bug 1: Warning de Analyzer Version
**Tipo:** Warning  
**Estado:** Menor  
**Prioridad:** Baja

**Descripción:**
Warning sobre versión de analyzer no actualizada. No es crítico pero debería actualizarse.

**Solución:**
```bash
flutter pub upgrade
```

**Labels:** `bug`, `minor`, `low-priority`

---

## 📝 Documentación

### Doc 1: Actualizar README.md
**Tipo:** Documentación  
**Estado:** Pendiente  
**Prioridad:** Media

**Descripción:**
Actualizar README.md con información actualizada del proyecto, incluyendo:
- Estado actual
- Features implementadas
- Setup del proyecto
- Contribución

**Labels:** `documentation`, `readme`, `medium-priority`

---

### Doc 2: Documentar API Endpoints
**Tipo:** Documentación  
**Estado:** Pendiente  
**Prioridad:** Baja

**Descripción:**
Crear documentación completa de todos los endpoints de PokeAPI utilizados.

**Labels:** `documentation`, `api`, `low-priority`

---

## 📊 Resumen por Prioridad

### Alta Prioridad: 3 tareas
- Completar UI de Filtros de Abilities
- Pantalla de Detalles de Habilidad
- Internacionalización

### Media Prioridad: 4 tareas
- Mejorar UI de Lista de Abilities
- Lista de Evoluciones
- Localizaciones
- Suite de Testing

### Baja Prioridad: 3 tareas
- Otras Funcionalidades PokeAPI
- Optimizaciones
- Documentación adicional

---

## 🏷️ Labels Sugeridos

### Por Tipo
- `feature` - Nueva funcionalidad
- `bug` - Corrección de error
- `improvement` - Mejora de existente
- `documentation` - Documentación
- `testing` - Tests

### Por Feature
- `pokemon` - Relacionado con Pokémons
- `abilities` - Relacionado con habilidades
- `moves` - Relacionado con movimientos
- `team` - Relacionado con equipos
- `calculator` - Calculadora de daño
- `i18n` - Internacionalización

### Por Prioridad
- `high-priority` - Alta prioridad
- `medium-priority` - Media prioridad
- `low-priority` - Baja prioridad

### Por Tamaño
- `small` - <1 día
- `medium` - 1-3 días
- `large` - >3 días

---

**Última actualización:** 2026
