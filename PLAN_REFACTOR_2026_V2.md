# 🗡️ Plan de Refactor e Inspiración - Pokedex Flutter 2026 (Versión Revisada)

**Basado en:** [skydoves/Pokedex](https://github.com/skydoves/Pokedex)  
**Fecha:** 2026  
**Versión:** 2.0 (Revisada con feedback de consultor externo)  
**Objetivo:** Modernizar la aplicación Flutter siguiendo las mejores prácticas de arquitectura, seguridad y desarrollo móvil del 2026, con enfoque en viabilidad y ROI.

---

## 📋 Tabla de Contenidos

1. [Business Case y Justificación](#business-case-y-justificación)
2. [Contexto del Proyecto](#contexto-del-proyecto)
3. [Documentación de API - PokeAPI](#-documentación-de-api---pokeapi)
4. [Análisis de Arquitectura](#análisis-de-arquitectura)
5. [Decisiones Técnicas Justificadas](#decisiones-técnicas-justificadas)
6. [Stack Tecnológico Propuesto](#stack-tecnológico-propuesto)
7. [Estrategia de Migración Gradual](#estrategia-de-migración-gradual)
8. [Funcionalidades Principales](#funcionalidades-principales)
9. [User Stories](#user-stories)
10. [Estimaciones y Recursos](#estimaciones-y-recursos)
11. [**Cambios Concretos y Detallados por Feature**](#-cambios-concretos-y-detallados-por-feature) ⭐ NUEVO
12. [Checklist de Implementación](#checklist-de-implementación)
13. [Consideraciones de Seguridad (Realistas)](#consideraciones-de-seguridad-realistas)
14. [Mejoras de Performance (Métricas Realistas)](#mejoras-de-performance-métricas-realistas)
15. [Testing Strategy (Realista)](#testing-strategy-realista)
16. [Métricas de Éxito](#métricas-de-éxito)
17. [Roadmap Realista](#roadmap-realista)
18. [Riesgos y Mitigaciones](#riesgos-y-mitigaciones)

---

## 💼 Business Case y Justificación

### Problema Actual

**Situación:**
- App desarrollada hace 3 años con arquitectura legacy
- Problemas de performance y fluidez
- Código difícil de mantener y extender
- Falta de testing (riesgo de regresiones)
- Base de datos local básica sin optimización

**Impacto:**
- Tiempo de desarrollo de nuevas features: +40% más lento
- Bugs frecuentes por falta de tests
- Experiencia de usuario subóptima (lag, lentitud)
- Dificultad para escalar funcionalidades

### Solución Propuesta

**Refactor gradual** con arquitectura moderna que permita:
- Desarrollo más rápido de nuevas features (-30% tiempo)
- Reducción de bugs (-60% con testing adecuado)
- Mejor experiencia de usuario (performance mejorada)
- Base sólida para crecimiento futuro

### ROI Estimado

**Inversión:**
- Tiempo: 1,200-1,400 horas (6-8 meses con 1 FTE)
- Costo estimado: [A completar según tarifas del equipo]

**Retorno:**
- **Corto plazo (3-6 meses):**
  - Reducción de bugs: -60% (ahorro en tiempo de fix)
  - Mejora en velocidad de desarrollo: +30% (nuevas features más rápidas)
  
- **Medio plazo (6-12 meses):**
  - Mejor experiencia de usuario → más engagement
  - Facilidad para agregar features → más valor al usuario
  - Reducción de deuda técnica → menos tiempo en mantenimiento

- **Largo plazo (12+ meses):**
  - Base sólida para escalar
  - Facilidad para onboarding de nuevos desarrolladores
  - Capacidad de agregar features complejas

**Break-even:** ~8-10 meses después de completar refactor

### Alternativas Consideradas

1. **No hacer nada:**
   - Riesgo: Deuda técnica creciente, más difícil mantener
   - Costo: Continuar con problemas actuales

2. **Refactor completo (Big Bang):**
   - Riesgo: Alto (puede romper app en producción)
   - Costo: Similar pero con mayor riesgo

3. **Refactor gradual (Recomendado):**
   - Riesgo: Bajo (app funcional durante transición)
   - Costo: Similar, pero más seguro

**Decisión:** Refactor gradual (Opción 3)

---

## 🎯 Contexto del Proyecto

### Información del Equipo

**Por completar:**
- [ ] ¿Cuántos desarrolladores trabajan en el proyecto?
- [ ] ¿Qué nivel de experiencia tienen con Flutter?
- [ ] ¿Tienen experiencia con Clean Architecture?
- [ ] ¿Trabajan full-time o part-time en este proyecto?

**Asumido para el plan:**
- 1-2 desarrolladores
- Experiencia media-alta con Flutter
- Experiencia limitada con Clean Architecture (aprenderán)
- Trabajo part-time o full-time según disponibilidad

### Información del Proyecto

**Por completar:**
- [ ] ¿Cuántos usuarios activos tiene la app?
- [ ] ¿Es proyecto comercial o personal?
- [ ] ¿Hay presión de negocio o timeline crítico?
- [ ] ¿Qué problemas críticos tiene la app actual?

**Asumido para el plan:**
- Proyecto personal/pequeño comercial
- Sin presión crítica de timeline
- Problemas: Performance, mantenibilidad, falta de tests

### Recursos Disponibles

**Por completar:**
- [ ] ¿Hay presupuesto para el refactor?
- [ ] ¿Pueden pausar features nuevas durante refactor?
- [ ] ¿Hay soporte de QA/testing?
- [ ] ¿Hay infraestructura de CI/CD?

**Asumido para el plan:**
- Recursos limitados (desarrollador principal)
- Features nuevas pueden pausarse o desarrollarse en paralelo
- Testing manual por desarrollador
- CI/CD básico a implementar

### Recomendación Basada en Contexto

**Si equipo pequeño (<3 personas) y proyecto personal:**
→ **Simplificar arquitectura, enfoque en mejoras incrementales**

**Estrategia adaptada:**
- Clean Architecture simplificada (no sobre-ingeniería)
- Migración gradual feature por feature
- Testing enfocado en áreas críticas
- Modularización parcial (solo core/features, no módulos separados)

---

## 🏗️ Análisis de Arquitectura

### Arquitectura Actual vs. Propuesta

| Aspecto | Actual | Propuesto | Justificación |
|---------|--------|-----------|---------------|
| **Arquitectura** | Provider + Cambios manuales | Clean Architecture simplificada | Mejor mantenibilidad, testabilidad |
| **Inyección de Dependencias** | Provider básico | GetIt (simple, efectivo) | Más simple que Injectable, suficiente para proyecto |
| **Estado** | ChangeNotifier | Riverpod completo | Mejor performance, type-safe, moderno |
| **Base de Datos** | Hive (básico) | Isar | Mejor performance, más rápido, moderno |
| **Networking** | Dio básico | Dio + interceptors + cache | Mejora incremental, no requiere Retrofit |
| **Modularización** | Monolítico | Parcial (core/features) | Suficiente para tamaño actual, no over-engineering |
| **Offline-first** | Parcial | Completo con sync inteligente | Mejora UX significativa |
| **Testing** | Mínimo | Enfoque en crítico (60-70%) | Realista para recursos disponibles |

### Principios de Arquitectura a Implementar

1. **Clean Architecture Simplificada**
   - Separación en capas: Presentation, Domain, Data
   - Independencia de frameworks donde sea práctico
   - Testabilidad en áreas críticas

2. **MVVM Pattern**
   - ViewModels para lógica de negocio
   - Views reactivas
   - Separación de responsabilidades

3. **Repository Pattern**
   - Single Source of Truth
   - Abstracción de fuentes de datos
   - Offline-first con sync

4. **Dependency Injection (GetIt)**
   - Inversión de control
   - Testabilidad mejorada
   - Gestión de ciclo de vida

5. **Modularización Parcial**
   - Módulo core (network, database, utils)
   - Features organizadas por carpetas (no módulos separados aún)
   - Re-evaluar cuando proyecto crezca

---

## 🔧 Decisiones Técnicas Justificadas

### 1. Base de Datos: Isar ⭐ DECIDIDO

#### Análisis Comparativo

| Criterio | Isar | Hive Optimizado | Decisión |
|---------|------|-----------------|----------|
| **Performance** | ⭐⭐⭐⭐⭐ (más rápido) | ⭐⭐⭐⭐ (suficiente) | **Isar** (mejor performance) |
| **Curva de aprendizaje** | ⭐⭐ (nuevo para equipo) | ⭐⭐⭐⭐⭐ (ya conocido) | Isar (inversión en aprendizaje) |
| **Migración de datos** | ⭐⭐ (requiere migración completa) | ⭐⭐⭐⭐⭐ (compatible) | Isar (migración planificada) |
| **Tamaño de bundle** | ⭐⭐⭐ | ⭐⭐⭐⭐ | Similar, diferencia mínima |
| **Comunidad y soporte** | ⭐⭐⭐ (más nuevo) | ⭐⭐⭐⭐⭐ (maduro) | Isar (suficiente soporte) |
| **Complejidad** | ⭐⭐ (más complejo) | ⭐⭐⭐⭐ (más simple) | Isar (complejidad aceptable) |

**Decisión:** **Isar** ⭐
- Mejor performance (crítico para app con muchos datos)
- Type-safe con code generation
- Queries más potentes y eficientes
- Mejor escalabilidad a largo plazo
- Inversión en aprendizaje justificada por beneficios

**Plan de Migración:**
- Migrar datos de Hive a Isar en Fase 1
- Script de migración para datos existentes
- Testing exhaustivo de migración
- Rollback plan si es necesario

**Características a aprovechar:**
- Índices automáticos para búsquedas rápidas
- Queries complejas nativas
- Mejor manejo de relaciones
- Performance superior en operaciones batch

---

### 2. State Management: Migración Completa a Riverpod ⭐ DECIDIDO

#### Análisis de Opciones

**Opción 1: Migrar completamente a Riverpod** ⭐ DECIDIDO
- Pros: Moderno, type-safe, mejor performance, código más limpio
- Contras: Curva de aprendizaje, refactor completo
- Esfuerzo: Alto (3-4 semanas)
- Riesgo: Medio-Alto (mitigado con testing)

**Opción 2: Optimizar Provider actual**
- Pros: Equipo ya conoce, menos riesgo
- Contras: Menos features modernas, limitaciones técnicas
- Esfuerzo: Bajo (1 semana)
- Riesgo: Bajo
- **No seleccionada**

**Opción 3: Híbrido (Provider + Riverpod gradual)**
- Pros: Migración gradual, menor riesgo, aprendizaje progresivo
- Contras: Dos sistemas coexistiendo temporalmente, complejidad adicional
- Esfuerzo: Medio (2-3 semanas)
- Riesgo: Bajo-Medio
- **No seleccionada**

**Decisión:** **Opción 1 - Migración Completa a Riverpod** ⭐

**Estrategia de Migración:**
1. **Fase 1: Setup y Preparación (1 semana)**
   - Instalar y configurar Riverpod
   - Crear estructura base de providers
   - Documentar patrones y convenciones
   - Training del equipo

2. **Fase 2: Migración por Feature (2-3 semanas)**
   - Migrar Pokémons primero (feature más compleja)
   - Migrar Items, Berries, Moves en paralelo
   - Testing exhaustivo después de cada feature
   - Feature flags para rollback si es necesario

3. **Fase 3: Cleanup (1 semana)**
   - Remover Provider completamente
   - Limpiar dependencias
   - Optimizar providers finales

**Beneficios de Migración Completa:**
- Código más consistente y mantenible
- Mejor performance global
- Type-safety completo
- Sin deuda técnica de sistemas híbridos
- Mejor experiencia de desarrollo a largo plazo

**Mitigación de Riesgos:**
- Testing exhaustivo antes de cada deploy
- Feature flags para rollback rápido
- Migración feature por feature (no big bang)
- Documentación detallada durante migración

---

### 3. Modularización: Parcial vs Completa

#### Análisis

**Tamaño actual del proyecto:**
- ~15,000-20,000 líneas de código
- 4 features principales (Pokémons, Items, Berries, Moves)
- 1-2 desarrolladores activos

**Modularización completa:**
- Overhead: +30% tiempo de setup inicial
- Beneficio: Builds paralelos (solo útil con >3 módulos grandes)
- Mantenimiento: Más complejo
- **Veredicto:** Over-engineering para tamaño actual

**Modularización parcial:**
- Overhead: +10% tiempo de organización
- Beneficio: Mejor organización, preparación para futuro
- Mantenimiento: Similar a actual
- **Veredicto:** Apropiado

**Decisión:** **Modularización Parcial**

**Estructura:**
```
lib/
├── core/           # Módulo compartido (network, database, utils)
├── features/       # Features organizadas por carpetas
│   ├── pokemon/
│   ├── items/
│   ├── berries/
│   └── moves/
└── main.dart
```

**Re-evaluar cuando:**
- Proyecto crezca a >30,000 LOC
- Equipo crezca a >3 desarrolladores
- Build times se vuelvan problemáticos

---

### 4. Networking: Dio + Interceptors vs Retrofit

#### Análisis

**Opción 1: Dio + Interceptors (actual mejorado)**
- Pros: Ya en uso, suficiente para necesidades
- Contras: Más código manual
- Esfuerzo: Bajo (mejoras incrementales)
- **Decisión:** ✅ Esta opción

**Opción 2: Retrofit-style con code generation**
- Pros: Menos código, type-safe
- Contras: Curva de aprendizaje, overhead de build
- Esfuerzo: Medio-Alto
- **Decisión:** ❌ No necesario para tamaño del proyecto

**Mejoras a aplicar en Dio:**
- Interceptors para logging
- Interceptors para cache
- Interceptors para error handling
- Retry logic con backoff
- Timeouts apropiados

---

## 📡 Documentación de API - PokeAPI

### Información General

**Base URL:** `https://pokeapi.co/api/v2`  
**Tipo:** REST API pública  
**Autenticación:** No requerida  
**Rate Limiting:** Recomendado implementar (no especificado por PokeAPI)  
**Documentación Oficial:** https://pokeapi.co/docs/v2

### Características de la API

- **Paginación:** Todos los endpoints de lista soportan `limit` y `offset`
- **URLs Completas:** Las respuestas incluyen URLs completas para recursos relacionados
- **Cache:** Datos relativamente estáticos (cambian raramente)
- **Tamaño de Respuestas:** Variables, algunas muy grandes (PokemonDetails puede ser >50KB)

### Endpoints Utilizados

#### 1. Pokémons

##### GET `/pokemon`
**Descripción:** Lista paginada de todos los Pokémons  
**Query Parameters:**
- `limit` (int): Número de resultados (default: 20, max: 1302)
- `offset` (int): Offset para paginación (default: 0)

**Respuesta:**
```json
{
  "count": 1302,
  "next": "https://pokeapi.co/api/v2/pokemon?offset=20&limit=20",
  "previous": null,
  "results": [
    {
      "name": "bulbasaur",
      "url": "https://pokeapi.co/api/v2/pokemon/1/"
    }
  ]
}
```

**Uso Actual:**
- `SyncService`: `/pokemon?limit=1300` (catalog completo)
- `PokemonProvider`: `/pokemon?limit=20&offset=X` (paginación)
- URL completa para detalles individuales

##### GET `/pokemon/{id}` o URL completa
**Descripción:** Detalles completos de un Pokémon  
**Parámetros:**
- `id` (int): ID del Pokémon (1-1302)
- O usar URL completa: `https://pokeapi.co/api/v2/pokemon/1/`

**Respuesta:** `PokemonDetails` (estructura compleja, ~50KB)
- Información básica (id, name, height, weight)
- Tipos (types[])
- Estadísticas (stats[])
- Movimientos (moves[])
- Sprites (sprites con múltiples variantes)
- Habilidades (abilities[])
- Especies (species con URL)
- Y más...

**Uso Actual:**
- Descarga individual por URL completa
- Guardado en BD local después de descargar
- Cache en memoria en providers

##### GET `/pokemon-species/{id}` o URL completa
**Descripción:** Información de especie del Pokémon  
**Incluye:**
- Descripciones multi-idioma (flavor_text_entries)
- Información de cría (egg_groups, hatch_counter)
- Cadena de evolución (evolution_chain con URL)
- Generación, habitat, etc.

**Uso Actual:**
- Llamado desde `PokemonDetailsScreen`
- Cache en memoria (`_speciesbyIdpokemon`)
- URL obtenida de `pokemonDetails.species.url`

##### GET `/evolution-chain/{id}` o URL completa
**Descripción:** Cadena de evolución completa  
**Incluye:**
- Evoluciones (evolves_to[])
- Condiciones de evolución
- Especies involucradas

**Uso Actual:**
- Llamado desde `PokemonDetailsScreen`
- Cache en memoria (`_getEvolutionbyIdPokemon`)
- URL obtenida de `PokemonSpecies.evolutionChain.url`

#### 2. Items

##### GET `/item`
**Descripción:** Lista paginada de items  
**Query Parameters:**
- `limit` (int): Número de resultados (default: 20)
- `offset` (int): Offset para paginación

**Respuesta:**
```json
{
  "count": 1607,
  "next": "https://pokeapi.co/api/v2/item?offset=20&limit=20",
  "previous": null,
  "results": [
    {
      "name": "master-ball",
      "url": "https://pokeapi.co/api/v2/item/1/"
    }
  ]
}
```

**Uso Actual:**
- `ItemProvider`: `/item?limit=20` (paginación)
- Descarga detalles on-demand por URL

##### GET `/item/{id}` o URL completa
**Descripción:** Detalles completos de un item  
**Incluye:**
- Nombre, descripción
- Categoría
- Costo
- Efectos
- Sprites
- Información de uso

**Uso Actual:**
- Descarga individual por URL
- Cache en memoria (`_itembyId`)

#### 3. Berries

##### GET `/berry`
**Descripción:** Lista paginada de berries  
**Query Parameters:**
- `limit` (int): Número de resultados (default: 20)
- `offset` (int): Offset para paginación

**Respuesta:** Similar a `/item`

**Uso Actual:**
- `BerryProvider`: `/berry?limit=20&offset=0` (paginación)
- Descarga detalles por URL

##### GET `/berry/{id}` o URL completa
**Descripción:** Detalles completos de una berry  
**Incluye:**
- Nombre, tamaño
- Firmeza, suavidad
- Efectos naturales
- Información de crecimiento

**Uso Actual:**
- Descarga individual por URL
- Sin cache persistente (solo en memoria)

#### 4. Movimientos

##### GET `/move`
**Descripción:** Lista paginada de movimientos  
**Query Parameters:**
- `limit` (int): Número de resultados (default: 20)
- `offset` (int): Offset para paginación

**Respuesta:** Similar a `/item`

**Uso Actual:**
- `MoveProvider`: `/move?limit=20&offset=0` (paginación)
- Descarga detalles por URL

##### GET `/move/{name}` o URL completa
**Descripción:** Detalles completos de un movimiento  
**Incluye:**
- Nombre, precisión, poder
- Tipo, categoría
- Efectos
- Información de aprendizaje

**Uso Actual:**
- Descarga individual por URL
- Cache en memoria (`_movebyName`)

### Patrones de Uso Actual

#### 1. Patrón de Lista + Detalles
```
1. GET /resource?limit=20 → Obtener lista
2. Para cada item en results[]:
   - GET item.url → Obtener detalles
```

**Problemas Actuales:**
- Múltiples llamadas HTTP (N+1 problem)
- Sin batch requests
- Sin paralelización optimizada

#### 2. Cache Actual
- **HTTP Cache:** DioCacheInterceptor (7 días)
- **Memoria:** Maps en providers (`_itembyId`, `_movebyName`, etc.)
- **BD Local:** Solo Pokémons (Hive actual, migrar a Isar)

**Problemas:**
- Cache inconsistente entre features
- No hay cache para Items/Berries/Moves en BD
- Invalidación manual

#### 3. Sincronización
- **Pokémons:** SyncService en segundo plano
- **Items/Berries/Moves:** Carga on-demand, sin sync

**Problemas:**
- Solo Pokémons tienen sync
- No hay indicador de estado de sync
- No hay gestión de conflictos

### Estructura de Respuestas Clave

#### PokemonDetails (Complejo)
```json
{
  "id": 1,
  "name": "bulbasaur",
  "height": 7,
  "weight": 69,
  "types": [
    {
      "slot": 1,
      "type": {
        "name": "grass",
        "url": "https://pokeapi.co/api/v2/type/12/"
      }
    }
  ],
  "stats": [...],
  "moves": [...],
  "sprites": {
    "front_default": "...",
    "front_shiny": "...",
    "other": {
      "official-artwork": {
        "front_default": "..."
      }
    }
  },
  "species": {
    "name": "bulbasaur",
    "url": "https://pokeapi.co/api/v2/pokemon-species/1/"
  }
}
```

#### PokemonSpecies
```json
{
  "id": 1,
  "name": "bulbasaur",
  "flavor_text_entries": [
    {
      "flavor_text": "A strange seed was planted...",
      "language": {
        "name": "en",
        "url": "..."
      }
    }
  ],
  "evolution_chain": {
    "url": "https://pokeapi.co/api/v2/evolution-chain/1/"
  },
  "egg_groups": [...],
  "hatch_counter": 20
}
```

### Limitaciones y Consideraciones

#### Rate Limiting
- **No especificado por PokeAPI**
- **Recomendación:** Implementar rate limiting propio
- **Estrategia:** Max 10 requests/segundo, backoff exponencial

#### Tamaño de Respuestas
- **PokemonDetails:** ~50-100KB (grande)
- **Listas:** ~5-10KB (pequeñas)
- **Consideración:** Comprimir respuestas, cache agresivo

#### Disponibilidad
- **API pública:** Puede tener downtime
- **Estrategia:** Offline-first obligatorio
- **Fallback:** Cache local extenso

#### URLs Completas
- **Patrón:** API devuelve URLs completas
- **Uso:** Llamadas directas a URLs (no endpoints relativos)
- **Consideración:** Manejar tanto endpoints relativos como URLs completas

### Arquitectura Propuesta para API

#### RemoteDataSource Pattern
```dart
abstract class PokemonRemoteDataSource {
  Future<PokemonListResponse> getPokemonList({
    int limit = 20,
    int offset = 0,
  });
  
  Future<PokemonDetails> getPokemonDetails(int id);
  Future<PokemonDetails> getPokemonDetailsByUrl(String url);
  Future<PokemonSpecies> getPokemonSpecies(int id);
  Future<PokemonEvolutionChain> getEvolutionChain(int id);
}
```

#### Mejoras Propuestas

1. **Batch Requests**
   - Agrupar requests cuando sea posible
   - Paralelización controlada (max 5 concurrentes)

2. **Cache Estratégico**
   - Listas: Cache corto (1 hora)
   - Detalles: Cache largo (7 días)
   - BD local para Pokémons (ya implementado)
   - Extender BD local a Items/Berries/Moves

3. **Error Handling**
   - Retry con backoff exponencial
   - Fallback a cache cuando sea posible
   - Manejo de timeouts

4. **Optimizaciones**
   - Prefetching inteligente
   - Lazy loading de detalles
   - Compresión de respuestas

### Endpoints No Utilizados (Oportunidades Futuras)

- `/type` - Información de tipos
- `/ability` - Información de habilidades
- `/generation` - Información por generación
- `/location` - Ubicaciones
- `/region` - Regiones

---

## 🛠️ Stack Tecnológico Propuesto (Revisado)

### Core Dependencies

```yaml
# State Management (Migración completa a Riverpod)
flutter_riverpod: ^2.5.1  # Migración completa, remover Provider

# Dependency Injection
get_it: ^7.6.4            # Simple y efectivo, suficiente para proyecto

# Database (Isar - Decidido)
isar: ^3.1.0+1
isar_flutter_libs: ^3.1.0+1
# Migrar de Hive a Isar

# Networking (Mejorado)
dio: ^5.4.2
dio_cache_interceptor: ^3.5.1
dio_cache_interceptor_hive_store: ^3.2.1  # Temporal durante migración, luego evaluar alternativa para Isar
pretty_dio_logger: ^1.3.1  # Para debugging

# Local Storage
shared_preferences: ^2.2.2
path_provider: ^2.1.2

# Image Loading
cached_network_image: ^3.3.1

# Reactive Programming
rxdart: ^0.28.0  # Ya en uso, mantener

# Code Generation (Solo para modelos)
build_runner: ^2.4.7
json_serializable: ^6.7.1
# NO retrofit_generator - no necesario
# NO injectable - GetIt es suficiente

# Testing
mockito: ^5.4.4
flutter_test: any
integration_test: any
```

### Arquitectura de Módulos (Parcial)

```
lib/
├── core/
│   ├── constants/
│   ├── errors/
│   ├── network/
│   │   ├── api_service.dart
│   │   ├── interceptors/
│   │   └── endpoints.dart
│   ├── database/
│   │   ├── pokemon_database_service.dart
│   │   └── favorites_service.dart
│   ├── di/
│   │   └── service_locator.dart  # GetIt
│   └── utils/
│       ├── colors.dart
│       ├── spacing.dart
│       └── responsive.dart
├── features/
│   ├── pokemon/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   ├── pokemon_remote_datasource.dart
│   │   │   │   └── pokemon_local_datasource.dart
│   │   │   ├── models/
│   │   │   │   └── pokemon_details.dart
│   │   │   └── repositories/
│   │   │       └── pokemon_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── pokemon_entity.dart
│   │   │   ├── repositories/
│   │   │   │   └── pokemon_repository.dart
│   │   │   └── usecases/
│   │   │       ├── get_pokemons_usecase.dart
│   │   │       └── search_pokemons_usecase.dart
│   │   └── presentation/
│   │       ├── providers/  # Riverpod (migración completa)
│   │       │   └── pokemon_provider.dart
│   │       ├── screens/
│   │       │   └── pokemons_screen.dart
│   │       └── widgets/
│   │           └── pokemon_grid.dart
│   ├── items/
│   ├── berries/
│   ├── moves/
│   └── favorites/
└── main.dart
```

---

## 🔄 Estrategia de Migración Gradual

### Principios

1. **Strangler Fig Pattern**: Reemplazar código legacy gradualmente
2. **Feature Flags**: Permitir rollback rápido
3. **App funcional**: Mantener app 100% funcional durante migración
4. **Testing continuo**: Validar cada paso antes de continuar

### Fase 0: Preparación (2-3 semanas)

#### Setup de Infraestructura
- [ ] Feature flags infrastructure (usar `feature_flags` package o simple)
- [ ] Monitoring y analytics mejorados
- [ ] Backup completo de datos actuales
- [ ] Plan de rollback documentado
- [ ] CI/CD básico configurado
- [ ] Ambiente de testing configurado

#### Preparación Técnica
- [ ] Configurar GetIt para DI
- [ ] Setup de estructura Clean Architecture (carpetas)
- [ ] Configurar code generation para modelos
- [ ] Documentar arquitectura actual (as-is)

### Estrategia de Migración por Feature

#### Patrón de Migración

```
1. Crear nueva implementación en nueva estructura
2. Feature flag para activar/desactivar
3. Deploy a 10% de usuarios (canary)
4. Monitoreo de métricas (crashes, performance, errores)
5. Si OK → Gradual rollout (25% → 50% → 100%)
6. Si problemas → Rollback inmediato
7. Deprecar código legacy después de 2 semanas estables
```

#### Orden de Migración (Priorizado)

1. **Core/Network** (Semana 1-2)
   - Mejorar ApiService con interceptors
   - Agregar cache mejorado
   - Testing de cambios

2. **Core/Database** (Semana 3-4)
   - Optimizar Hive
   - Agregar índices
   - Migrar servicios existentes

3. **Feature: Pokémons** (Semana 5-10)
   - Crear estructura Clean Architecture
   - Migrar a Riverpod gradualmente
   - Migrar pantallas una por una
   - Testing después de cada pantalla

4. **Feature: Favoritos** (Semana 11-12)
   - Similar a Pokémons
   - Más simple, buena práctica

5. **Features: Items, Berries, Moves** (Semana 13-18)
   - Aplicar patrón aprendido
   - Más rápido por experiencia

6. **Polish y Optimización** (Semana 19-24)
   - Performance tuning
   - Testing completo
   - Documentación

### Feature Flags

**Implementación simple:**
```dart
class FeatureFlags {
  static bool useNewPokemonList = false;  // Cambiar a true cuando listo
  static bool useNewSearch = false;
  static bool useNewFavorites = false;
  // etc.
}
```

**Uso:**
```dart
if (FeatureFlags.useNewPokemonList) {
  return NewPokemonList();
} else {
  return LegacyPokemonList();
}
```

---

## 🎯 Funcionalidades Principales

### 1. Gestión de Pokémons
- [x] Listado con paginación virtual (ya implementado)
- [x] Búsqueda en tiempo real (debounced) (ya implementado)
- [x] Filtrado por tipos (múltiples) (mejorar lógica)
- [x] Vista de detalle completa (ya implementado)
- [ ] Sprites y variantes (shiny, female, etc.) - mejorar
- [x] Estadísticas base (ya implementado)
- [x] Evoluciones (ya implementado)
- [x] Movimientos (ya implementado)
- [x] Información de cría (ya implementado)
- [ ] Descripciones multi-idioma - mejorar

### 2. Sistema de Favoritos
- [x] Agregar/remover favoritos (ya implementado)
- [x] Sincronización offline (ya implementado)
- [x] Vista dedicada de favoritos (ya implementado)
- [ ] Compartir lista de favoritos
- [ ] Exportar favoritos

### 3. Items y Berries
- [x] Catálogo completo (ya implementado)
- [x] Búsqueda y filtrado (ya implementado)
- [x] Detalles de items (ya implementado)
- [ ] Efectos y usos - mejorar presentación

### 4. Movimientos
- [x] Base de datos de movimientos (ya implementado)
- [x] Búsqueda avanzada (ya implementado)
- [x] Detalles técnicos (ya implementado)
- [x] Compatibilidad con Pokémons (ya implementado)

### 5. Offline-First
- [x] Sincronización en segundo plano (ya implementado)
- [x] Cache inteligente (ya implementado parcialmente)
- [ ] Indicadores de estado de sync - mejorar
- [ ] Gestión de conflictos - agregar
- [x] Modo offline completo (ya funcional)

### 6. Performance
- [x] Lazy loading de imágenes (ya implementado)
- [x] Virtual scrolling (ya implementado)
- [x] Cache de resultados de búsqueda (ya implementado)
- [x] Debouncing de búsquedas (ya implementado)
- [x] Throttling de scroll events (ya implementado)
- [x] Optimización de rebuilds (ya implementado)

### 7. UI/UX Moderna
- [x] Material Design 3 (ya implementado)
- [x] Dark mode completo (ya implementado)
- [ ] Animaciones fluidas - mejorar
- [ ] Transiciones entre pantallas - mejorar
- [ ] Gestos intuitivos - agregar
- [ ] Accesibilidad (a11y) - mejorar

### 8. Características Avanzadas
- [ ] Comparador de Pokémons
- [ ] Equipo builder
- [ ] Calculadora de daño
- [ ] Búsqueda por habilidades
- [ ] Filtros avanzados combinados
- [ ] Historial de búsquedas

**Nota:** Muchas funcionalidades ya están implementadas. El refactor se enfoca en mejorar arquitectura, mantenibilidad y agregar features faltantes.

---

## 📖 User Stories (Revisadas)

### Epic 1: Arquitectura y Base

#### US-1.1: Implementar Clean Architecture Simplificada
**Como** desarrollador  
**Quiero** que la app siga Clean Architecture simplificada  
**Para** tener código mantenible y testable sin over-engineering

**Criterios de Aceptación:**
- [ ] Separación en capas: Presentation, Domain, Data
- [ ] Entities en Domain layer
- [ ] Use cases para lógica de negocio crítica
- [ ] Repositories como interfaces en Domain
- [ ] Implementaciones en Data layer
- [ ] **NO sobre-ingeniería**: Simplicidad donde sea apropiado

**Prioridad:** Alta  
**Esfuerzo:** 3-4 semanas

#### US-1.2: Configurar Dependency Injection con GetIt
**Como** desarrollador  
**Quiero** usar GetIt para DI  
**Para** facilitar testing y gestión de dependencias de forma simple

**Criterios de Aceptación:**
- [ ] Configuración de GetIt
- [ ] Registro de servicios principales
- [ ] Registro de repositorios
- [ ] Inyección en providers/viewmodels
- [ ] Tests de DI funcionando

**Prioridad:** Alta  
**Esfuerzo:** 1 semana

#### US-1.3: Organizar en Estructura Modular Parcial
**Como** desarrollador  
**Quiero** organizar código en estructura modular  
**Para** mejor organización sin complejidad de módulos separados

**Criterios de Aceptación:**
- [ ] Carpeta core/ con módulos compartidos
- [ ] Features organizadas por carpetas
- [ ] Dependencias claras documentadas
- [ ] **NO módulos separados** (suficiente con carpetas)

**Prioridad:** Media  
**Esfuerzo:** 1 semana

### Epic 2: Base de Datos y Offline

#### US-2.1: Optimizar Hive (NO migrar a Isar)
**Como** desarrollador  
**Quiero** optimizar Hive existente  
**Para** mejor performance sin riesgo de migración

**Criterios de Aceptación:**
- [ ] Cache inteligente implementado
- [ ] Índices para búsquedas frecuentes
- [ ] Batch operations optimizadas
- [ ] Migraciones versionadas
- [ ] Backup y restore funcional
- [ ] **NO migrar a Isar** (quedarse con Hive)

**Prioridad:** Alta  
**Esfuerzo:** 2 semanas

#### US-2.2: Mejorar Sincronización Inteligente
**Como** usuario  
**Quiero** que los datos se sincronicen automáticamente  
**Para** tener información actualizada

**Criterios de Aceptación:**
- [x] Sync en segundo plano (ya implementado)
- [ ] Sync incremental mejorado
- [ ] Indicador de estado de sync visible
- [ ] Manejo de errores mejorado
- [ ] Retry con backoff exponencial
- [ ] Opción de sync solo en WiFi

**Prioridad:** Media  
**Esfuerzo:** 1-2 semanas

### Epic 3: State Management (Migración Completa a Riverpod)

#### US-3.1: Setup Completo de Riverpod
**Como** desarrollador  
**Quiero** configurar Riverpod completamente  
**Para** migrar todo el state management a Riverpod

**Criterios de Aceptación:**
- [ ] Riverpod instalado y configurado
- [ ] Provider removido de dependencias
- [ ] Estructura base de providers creada
- [ ] Patrones y convenciones documentados
- [ ] Training del equipo completado
- [ ] Ejemplos de migración documentados

**Prioridad:** Alta  
**Esfuerzo:** 1 semana

#### US-3.2: Migrar Todas las Features a Riverpod
**Como** desarrollador  
**Quiero** migrar todas las features a Riverpod  
**Para** tener state management consistente y moderno

**Criterios de Aceptación:**
- [ ] Pokémons migrado a Riverpod (feature flag para rollback)
- [ ] Items migrado a Riverpod
- [ ] Berries migrado a Riverpod
- [ ] Moves migrado a Riverpod
- [ ] Favorites migrado a Riverpod
- [ ] Testing exhaustivo después de cada migración
- [ ] Performance mejorada verificada
- [ ] Provider completamente removido
- [ ] Documentación actualizada

**Prioridad:** Alta  
**Esfuerzo:** 3-4 semanas (migración completa)

### Epic 4: Testing (Enfoque Realista)

#### US-4.1: Unit Tests para Lógica Crítica
**Como** desarrollador  
**Quiero** tests unitarios para lógica crítica  
**Para** prevenir regresiones

**Criterios de Aceptación:**
- [ ] Tests para use cases (>85% cobertura)
- [ ] Tests para repositories (>80% cobertura)
- [ ] Tests para utils críticos
- [ ] CI/CD ejecuta tests automáticamente
- [ ] **Cobertura realista: 60-70% total** (no 80%)

**Prioridad:** Alta  
**Esfuerzo:** 3-4 semanas

#### US-4.2: Widget Tests para Componentes Críticos
**Como** desarrollador  
**Quiero** widget tests para componentes críticos  
**Para** validar UI sin necesidad de integración completa

**Criterios de Aceptación:**
- [ ] Tests para componentes con lógica compleja
- [ ] Tests para formularios
- [ ] Tests para navegación crítica
- [ ] **Solo componentes críticos** (no todos)

**Prioridad:** Media  
**Esfuerzo:** 2 semanas

#### US-4.3: Integration Tests para Flujos Principales
**Como** desarrollador  
**Quiero** integration tests para flujos principales  
**Para** validar flujos completos de usuario

**Criterios de Aceptación:**
- [ ] Test de flujo: Listar → Buscar → Ver detalle
- [ ] Test de flujo: Agregar favorito
- [ ] Test de flujo: Offline mode
- [ ] **Solo 5-10 flujos críticos** (no todos)

**Prioridad:** Media  
**Esfuerzo:** 2 semanas

---

## 🔧 Cambios Concretos y Detallados por Feature

> **📄 Documento Detallado:** Ver [`CAMBIOS_DETALLADOS.md`](./CAMBIOS_DETALLADOS.md) para la lista completa de archivos a crear, modificar y eliminar, junto con cambios específicos en cada vista y funcionalidad.

### Resumen de Cambios por Categoría

#### Archivos a Crear (Nuevos)
- **Core:** ~15 archivos (DI, errors, constants, database setup)
- **Data Layer:** ~20 archivos (Remote/Local DataSources, Repositories)
- **Domain Layer:** ~15 archivos (Entities, Repository interfaces, Use Cases)
- **Presentation:** ~10 archivos (Riverpod providers, nuevas screens)
- **Features Nuevas:** ~8 archivos (Comparador, Equipo Builder, Calculadora)

**Total:** ~68 archivos nuevos

#### Archivos a Modificar
- **Screens:** 9 archivos (migrar de Provider a Riverpod)
- **Providers:** 4 archivos (migrar a Riverpod)
- **Widgets:** 8+ archivos (actualizar para Riverpod)
- **Services:** 2 archivos (migrar a nueva estructura)
- **Models:** 10 archivos (mover a features, agregar mappers)
- **Main:** 1 archivo (setup Isar, Riverpod, remover Provider)

**Total:** ~34 archivos a modificar

#### Archivos a Eliminar
- `lib/providers/pokedex_provider.dart` (legacy)
- `lib/services/pokemon_database_service.dart` (reemplazado por Isar)
- `lib/services/favorites_service.dart` (reemplazado por repository)

**Total:** 3 archivos a eliminar

### Cambios Específicos en Vistas

#### 1. `lib/screens/pokemons_screen.dart`
- **Cambiar:** `StatelessWidget` → `ConsumerWidget`
- **Cambiar:** `Provider.of<PokemonProvider>` → `ref.watch(pokemonNotifierProvider)`
- **Cambiar:** `Consumer<PokemonProvider>` → `AsyncValue.when()`
- **Actualizar:** Manejo de estados con `AsyncValue` (loading, error, data)

#### 2. `lib/screens/pokemon_details_screen.dart`
- **Cambiar:** `StatefulWidget` → `ConsumerStatefulWidget`
- **Cambiar:** `FutureBuilder` → `ref.watch(getPokemonSpeciesProvider)`
- **Cambiar:** Favoritos de `Consumer` → `ref.watch(isFavoriteProvider)`
- **Actualizar:** Manejo de especies y evolución con Riverpod

#### 3. `lib/screens/home_screen.dart`
- **Cambiar:** 3 providers → 3 Riverpod providers
- **Actualizar:** Todos los `Provider.of` a `ref.watch`
- **Actualizar:** Swipers y sliders para usar nuevos providers

#### 4. `lib/screens/items_screen.dart`
- **Similar a pokemons_screen.dart**
- Migrar `ItemProvider` a Riverpod
- Actualizar grid y búsqueda

#### 5. `lib/screens/berry_screen.dart`
- **Similar a pokemons_screen.dart**
- Migrar `BerryProvider` a Riverpod
- Actualizar grid y búsqueda

#### 6. `lib/screens/favorites_screen.dart`
- **Crear:** Nuevo provider Riverpod para favoritos
- **Actualizar:** Grid para usar nuevo provider
- **Mejorar:** Indicadores de estado de sync

#### 7. `lib/screens/item_details_screen.dart`
- Migrar a Riverpod
- Actualizar obtención de datos

#### 8. `lib/screens/berry_details_screen.dart`
- Migrar a Riverpod
- Actualizar obtención de datos

#### 9. `lib/screens/move_details_screen.dart`
- Migrar a Riverpod
- Agregar botón "Calcular Daño" (nueva feature)

### Cambios en Widgets

#### Widgets que usan Provider directamente:
1. `lib/widgets/pokemon/grid/pokemon_grid_card_contents.dart` - Favoritos
2. `lib/widgets/filters/filter_sheet.dart` - Filtros de tipos
3. `lib/widgets/search/search_bar.dart` - Búsqueda (si usa Provider)
4. `lib/widgets/pokemon/swiper/pokemon_swiper.dart` - Swiper
5. `lib/widgets/items/grid/item_grid.dart` - Grid de items
6. `lib/widgets/berries/grid/berry_grid.dart` - Grid de berries

**Todos deben migrar a usar `ref` de Riverpod en lugar de `Provider.of`**

### Migración de Base de Datos

#### Cambios en `lib/main.dart`:
```dart
// REMOVER:
await Hive.initFlutter();
final dbService = PokemonDatabaseService();
await dbService.initialize();
final favoritesService = FavoritesService();
await favoritesService.initialize();

// AGREGAR:
await IsarDatabase.initialize();
await HiveToIsarMigration.migrate(); // Solo primera vez
```

#### Cambios en Providers:
- **PokemonProvider:** Usar `PokemonLocalDataSource` (Isar) en lugar de `PokemonDatabaseService` (Hive)
- **Favorites:** Usar `FavoritesRepository` (Isar) en lugar de `FavoritesService` (Hive)

### Nuevas Features - Archivos a Crear

#### Comparador de Pokémons:
1. `lib/features/pokemon/presentation/screens/pokemon_comparator_screen.dart`
2. `lib/features/pokemon/presentation/widgets/pokemon_comparator_widget.dart`
3. `lib/features/pokemon/domain/usecases/compare_pokemons_usecase.dart`

#### Equipo Builder:
1. `lib/features/team/presentation/screens/team_builder_screen.dart`
2. `lib/features/team/presentation/widgets/team_slot_widget.dart`
3. `lib/features/team/data/repositories/team_repository_impl.dart`

#### Calculadora de Daño:
1. `lib/features/calculator/presentation/screens/damage_calculator_screen.dart`
2. `lib/features/calculator/domain/usecases/calculate_damage_usecase.dart`

### Integración de Features Nuevas en Vistas Existentes

#### En `pokemon_details_screen.dart`:
- Agregar botón "Comparar" en AppBar
- Agregar botón "Agregar a Equipo" (si hay slots disponibles)

#### En `move_details_screen.dart`:
- Agregar botón "Calcular Daño" que abre calculadora

#### En `home_screen.dart`:
- Agregar botón "Equipo Builder" en AppBar o Drawer

---

**Para detalles completos de cada cambio, ver [`CAMBIOS_DETALLADOS.md`](./CAMBIOS_DETALLADOS.md)**

---

## 📅 Estimaciones y Recursos

### Recursos Necesarios

**Equipo:**
- **Desarrollador Senior/Mid Flutter:** 1 FTE (Full Time Equivalent)
- **QA/Tester (opcional):** 0.25 FTE (part-time, testing manual)
- **Duración Total:** 6-8 meses (considerando otras responsabilidades)

### Estimación por Fase (con Buffers)

| Fase | Duración | Esfuerzo (horas) | Buffer | Total | Dependencias |
|------|----------|------------------|--------|-------|--------------|
| **Fase 0: Preparación** | 2-3 semanas | 80-120h | +1 semana | 3-4 semanas | - |
| **Fase 1: Fundación** | 5-7 semanas | 200-280h | +2 semanas | 7-9 semanas | Fase 0 |
| **Fase 2: Data Layer** | 3-4 semanas | 120-160h | +1 semana | 4-5 semanas | Fase 1 |
| **Fase 3: Domain Layer** | 2-3 semanas | 80-120h | +1 semana | 3-4 semanas | Fase 2 |
| **Fase 4: Presentation** | 5-6 semanas | 200-240h | +2 semanas | 7-8 semanas | Fase 3 |
| **Fase 5: Features** | 6-8 semanas | 240-320h | +3 semanas | 9-11 semanas | Fase 4 |
| **Fase 6: Performance** | 2-3 semanas | 80-120h | +1 semana | 3-4 semanas | Fase 5 |
| **Fase 7: Testing** | 3-4 semanas | 120-160h | +2 semanas | 5-6 semanas | Fase 6 |
| **Fase 8: Seguridad** | 1-2 semanas | 40-80h | +1 semana | 2-3 semanas | Fase 7 |
| **Fase 9: Deployment** | 1 semana | 40h | +0.5 semana | 1.5 semanas | Fase 8 |

**Total Optimista:** 39 semanas (~10 meses)  
**Total Realista (con buffers):** 53 semanas (~13-14 meses)  
**Total Pesimista:** 62 semanas (~15-16 meses)

**Recomendación:** Planificar para **13-15 meses**, celebrar si se completa en 11-12.

### Distribución de Esfuerzo

- **Arquitectura y Setup:** 20%
- **Data y Domain Layers:** 25%
- **Presentation y Features:** 30%
- **Testing:** 15%
- **Performance, Seguridad, Polish:** 10%

---

## ✅ Checklist de Implementación (Revisado)

### Fase 0: Preparación (2-3 semanas + 1 buffer)

#### Setup de Infraestructura
- [ ] Feature flags infrastructure
- [ ] Monitoring básico configurado
- [ ] Backup completo de datos actuales
- [ ] Plan de rollback documentado
- [ ] CI/CD básico (GitHub Actions)
- [ ] Code coverage setup
- [ ] Pre-commit hooks

#### Preparación Técnica
- [ ] Documentar arquitectura actual (as-is)
- [ ] Setup de estructura de carpetas
- [ ] Configurar GetIt
- [ ] Configurar code generation (json_serializable)
- [ ] Setup de testing básico

### Fase 1: Fundación y Arquitectura (4-6 semanas + 2 buffer)

#### Setup Inicial
- [ ] Actualizar Flutter SDK a última versión estable (3.24+)
- [ ] Configurar análisis estático mejorado
- [ ] Configurar CI/CD completo
- [ ] Setup de code coverage
- [ ] Configurar pre-commit hooks

#### Arquitectura Base
- [ ] Implementar estructura de carpetas Clean Architecture
- [ ] Configurar GetIt para DI
- [ ] Crear módulos base (core/network, core/database, core/utils)
- [ ] Implementar error handling centralizado
- [ ] Crear base classes para repositories
- [ ] Implementar Result/Either pattern para manejo de errores

#### Base de Datos (Isar - Migración)
- [ ] Instalar y configurar Isar
- [ ] Crear modelos Isar (code generation)
- [ ] Script de migración de datos Hive → Isar
- [ ] Migrar PokemonDatabaseService a Isar
- [ ] Migrar FavoritesService a Isar
- [ ] Testing exhaustivo de migración
- [ ] Optimizar queries con índices Isar
- [ ] Remover dependencias de Hive

#### Base de Datos (Isar - Migración)
- [ ] Instalar y configurar Isar
- [ ] Crear modelos Isar (code generation)
- [ ] Script de migración de datos Hive → Isar
- [ ] Migrar PokemonDatabaseService a Isar
- [ ] Migrar FavoritesService a Isar
- [ ] Testing exhaustivo de migración
- [ ] Optimizar queries con índices Isar
- [ ] Remover dependencias de Hive

### Fase 2: Networking y Data Layer (3-4 semanas + 1 buffer)

#### Networking
- [ ] Mejorar Dio con interceptors
  - [ ] Interceptor de logging (pretty_dio_logger)
  - [ ] Interceptor de error handling centralizado
  - [ ] Interceptor de retry con backoff exponencial
  - [ ] Interceptor de rate limiting (max 10 req/s)
- [ ] Configurar cache de HTTP responses
  - [ ] Cache estratégico (listas: 1h, detalles: 7d)
  - [ ] Invalidación inteligente
- [ ] Implementar retry logic con backoff
  - [ ] Max 3 reintentos
  - [ ] Backoff: 1s, 2s, 4s
  - [ ] No retry en errores 4xx (excepto 429)
- [ ] Agregar logging de requests/responses
- [ ] **NO implementar SSL pinning** (no necesario para API pública)

#### Data Sources
- [ ] Crear RemoteDataSource para cada feature
  - [ ] `PokemonRemoteDataSource` (ver documentación API)
  - [ ] `ItemRemoteDataSource`
  - [ ] `BerryRemoteDataSource`
  - [ ] `MoveRemoteDataSource`
- [ ] Crear LocalDataSource para cada feature
  - [ ] Extender BD local a Items/Berries/Moves
  - [ ] Índices para búsquedas
- [ ] Implementar Repository pattern
  - [ ] Abstracción de fuentes de datos
  - [ ] Offline-first logic
- [ ] Agregar offline-first logic mejorada
- [ ] Mejorar sync service
  - [ ] Sync para Items/Berries/Moves
  - [ ] Indicadores de estado
  - [ ] Gestión de conflictos

### Fase 3: Domain Layer (2-3 semanas + 1 buffer)

#### Entities y Models
- [ ] Crear entities para cada feature
- [ ] Mejorar models con json_serializable
- [ ] Implementar mappers (Entity <-> Model)
- [ ] Validar modelos

#### Use Cases
- [ ] Crear use cases para operaciones principales
- [ ] Implementar lógica de negocio
- [ ] Agregar validaciones
- [ ] Tests unitarios para use cases críticos

### Fase 4: Presentation Layer (4-5 semanas + 2 buffer)

#### State Management (Migración Completa a Riverpod)
- [x] Setup básico de Riverpod (ProviderScope en main.dart) ✅
- [x] Setup básico de Riverpod (ProviderScope en main.dart) ✅
- [x] **Mantener Provider temporalmente** (coexistencia hasta Fase 4) ✅
- [x] Crear estructura base para Riverpod ✅
- [ ] Migrar Pokémons a Riverpod (feature flag para rollback) - Fase 4
- [ ] Migrar Items a Riverpod - Fase 4
- [ ] Migrar Berries a Riverpod - Fase 4
- [ ] Migrar Moves a Riverpod - Fase 4
- [ ] Migrar Favorites a Riverpod - Fase 4
- [ ] Testing exhaustivo de cada migración - Fase 4
- [ ] Optimizar rebuilds con Riverpod - Fase 4
- [ ] Remover Provider completamente - Fase 4
- [ ] Documentar patrones Riverpod - Fase 4

#### UI Components
- [ ] Mejorar design system existente
- [ ] Optimizar componentes reutilizables
- [ ] Mejorar animaciones
- [ ] Mejorar dark mode
- [ ] Mejorar accesibilidad

#### Screens
- [ ] Refactorizar pantallas existentes gradualmente
- [ ] Implementar nuevas pantallas con nueva arquitectura
- [ ] Mejorar navegación
- [ ] Implementar deep linking (opcional)

### Fase 5: Features Específicas (6-8 semanas + 3 buffer)

#### Pokémons (Prioridad Alta)
- [x] Listado con paginación virtual (ya implementado)
- [ ] Mejorar búsqueda y filtrado (corregir bug de tipos)
- [ ] Mejorar vista de detalle
- [ ] Agregar comparador (nuevo)
- [ ] Implementar equipo builder (nuevo)

#### Favoritos
- [x] Sistema básico (ya implementado)
- [ ] Mejorar sincronización
- [ ] Implementar compartir/exportar (nuevo)

#### Items y Berries
- [ ] Refactorizar módulos
- [ ] Mejorar búsqueda
- [ ] Agregar filtros avanzados

#### Movimientos
- [ ] Completar módulo
- [ ] Agregar búsqueda avanzada
- [ ] Implementar calculadora de daño (nuevo)

### Fase 6: Performance y Optimización (2-3 semanas + 1 buffer)

#### Optimizaciones
- [x] Lazy loading de imágenes (ya implementado)
- [x] Virtual scrolling (ya implementado)
- [x] Cache de resultados (ya implementado)
- [ ] Optimizar imágenes (compression)
- [ ] Optimizar rebuilds adicionales
- [ ] Optimizar uso de memoria
- [ ] Code splitting (opcional)

#### Monitoring
- [ ] Agregar analytics básico (con consentimiento)
- [ ] Implementar crash reporting
- [ ] Agregar performance monitoring básico
- [ ] Implementar error tracking

### Fase 7: Testing (3-4 semanas + 2 buffer)

#### Unit Tests (70% del esfuerzo)
- [ ] Tests para use cases críticos (>85% cobertura)
- [ ] Tests para repositories (>80% cobertura)
- [ ] Tests para data sources críticos
- [ ] Tests para utils críticos
- [ ] **Cobertura objetivo realista: 60-70% total**

#### Widget Tests (20% del esfuerzo)
- [ ] Tests para componentes críticos
- [ ] Tests para pantallas principales
- [ ] Tests de integración de widgets críticos

#### Integration Tests (10% del esfuerzo)
- [ ] Tests de flujos principales (5-10 flujos)
- [ ] Tests de navegación crítica
- [ ] Tests de sincronización
- [ ] Tests de offline mode

### Fase 8: Seguridad y Calidad (1-2 semanas + 1 buffer)

#### Seguridad (Realista)
- [ ] **NO encriptar BD** (evaluar necesidad - puede ser overkill)
- [ ] **NO SSL pinning** (no necesario para API pública)
- [ ] Validar todos los inputs
- [ ] Sanitizar datos
- [ ] Revisar logs por información sensible
- [ ] Rate limiting para proteger API
- [ ] Security audit básico

#### Calidad
- [ ] Code review completo
- [ ] Refactoring de código legacy
- [ ] Documentación de código crítica
- [ ] Documentación de arquitectura
- [ ] Guías de contribución básicas

### Fase 9: Deployment (1 semana + 0.5 buffer)

#### Preparación
- [ ] Versionar la app correctamente
- [ ] Actualizar changelog
- [ ] Preparar release notes
- [ ] Screenshots y assets de store
- [ ] Configurar signing

#### Distribución
- [ ] Build de producción
- [ ] Testing en dispositivos reales
- [ ] Beta testing (opcional)
- [ ] Release a stores
- [ ] Monitoreo post-release

---

## 🔒 Consideraciones de Seguridad (Realistas)

### Análisis de Seguridad

**Contexto:**
- API pública (PokeAPI) - No requiere autenticación
- Datos no sensibles (información de Pokémons)
- App offline-first con datos locales
- Favoritos almacenados localmente

### Medidas Críticas (Implementar)

#### Datos Locales
- [ ] Validación de integridad de datos
- [ ] **Evaluar encriptación BD:** Solo si se agregan datos sensibles (usuarios, preferencias privadas)
- [ ] Limpieza de datos al desinstalar (opcional)

#### Comunicación
- [x] HTTPS obligatorio (ya implementado)
- [ ] **NO SSL Pinning:** No necesario para API pública
- [ ] Validación de certificados (básica)
- [ ] Timeouts apropiados
- [ ] Rate limiting para proteger API

#### Input Validation
- [ ] Validar todos los inputs del usuario
- [ ] Sanitizar datos antes de procesar
- [ ] Validar respuestas de API
- [ ] Manejar errores sin exponer información sensible

#### Logging
- [ ] No loggear información sensible
- [ ] Logs solo en modo debug
- [ ] Sanitizar datos en logs
- [ ] Rotación de logs (opcional)

### Medidas Opcionales (Evaluar Necesidad)

- [ ] Encriptación BD: **Solo si hay datos sensibles**
- [ ] SSL Pinning: **NO necesario** (API pública)
- [ ] Certificados avanzados: **NO necesario**

**Recomendación:** Enfoque en validación, sanitización y rate limiting. No sobre-ingeniería de seguridad.

---

## ⚡ Mejoras de Performance (Métricas Realistas)

### Dispositivos de Referencia

- **High-end:** Pixel 7, iPhone 14 (target: excelente)
- **Mid-range:** Pixel 5a, iPhone 12 (target: bueno)
- **Low-end:** Dispositivos de 3-4 años (target: aceptable)

### Métricas Realistas

| Métrica | High-end | Mid-range | Low-end | Objetivo Realista |
|---------|----------|-----------|---------|-------------------|
| **Tiempo inicio** | <1.5s | <2.5s | <4s | <3s promedio |
| **FPS promedio** | 60 | 55-60 | 45-55 | >50 en 90% casos |
| **Memoria** | <120MB | <150MB | <200MB | <180MB promedio |
| **Búsqueda** | <50ms | <100ms | <200ms | <150ms promedio |
| **Scroll fluido** | 60 FPS | 55-60 FPS | 45-55 FPS | >50 FPS en 90% |

### Priorización de Optimizaciones

1. **Búsqueda rápida** (impacto UX alto) - ✅ Ya implementado
2. **Scroll fluido** (impacto UX alto) - ✅ Ya implementado
3. **Tiempo de inicio** (impacto UX medio) - Mejorar
4. **Memoria** (impacto técnico) - Optimizar

### Optimizaciones a Implementar

#### Rendering
- [x] Usar `const` constructors (ya aplicado parcialmente)
- [ ] Implementar `RepaintBoundary` en widgets complejos
- [x] Optimizar `ListView.builder` (ya implementado)
- [ ] Usar `AutomaticKeepAliveClientMixin` selectivamente

#### Memoria
- [ ] Limpiar recursos no utilizados
- [ ] Optimizar tamaño de imágenes
- [x] Limitar cache size (ya implementado)
- [ ] Garbage collection optimization

#### Network
- [x] Cache agresivo (ya implementado)
- [ ] Compresión de imágenes (mejorar)
- [ ] Prefetching inteligente (agregar)
- [x] Lazy loading (ya implementado)

---

## 🧪 Testing Strategy (Realista)

### Test Pyramid Strategy

**Nivel 1: Unit Tests (70% del esfuerzo)**
- **Focus:** Use cases, repositories, utils críticos
- **Cobertura objetivo:** >85% en áreas críticas
- **Cobertura total realista:** 60-70%
- **Razón:** Más rápidos, más fáciles de mantener

**Nivel 2: Widget Tests (20% del esfuerzo)**
- **Focus:** Componentes con lógica compleja
- **Cobertura objetivo:** Componentes críticos de UI
- **Razón:** Validar UI sin necesidad de integración completa

**Nivel 3: Integration Tests (10% del esfuerzo)**
- **Focus:** Flujos críticos de usuario (happy paths)
- **Cobertura objetivo:** 5-10 flujos principales
- **Razón:** Validar integración, pero costosos de mantener

### Cobertura Realista

- **Unit:** 85-90% (áreas críticas)
- **Widget:** 40-50% (solo críticos)
- **Integration:** 10-15% (flujos principales)
- **Total efectivo:** ~60-70% (más realista que 80%)

### Tools

- **Unit Tests:** flutter_test, mockito
- **Widget Tests:** flutter_test, golden tests (opcional)
- **Integration Tests:** integration_test
- **Performance:** Flutter DevTools, performance overlay

---

## 📊 Métricas de Éxito

### Performance (Realistas)

- [ ] Tiempo de inicio < 3 segundos (promedio)
- [ ] FPS > 50 en 90% de casos
- [ ] Uso de memoria < 180MB (promedio)
- [ ] Tiempo de búsqueda < 150ms (promedio)
- [ ] Scroll fluido sin lag perceptible

### Calidad

- [ ] Cobertura de tests > 60% (realista)
- [ ] 0 errores críticos en producción
- [ ] Crash-free rate > 99%
- [ ] Code quality score > 7/10

### UX

- [ ] Tiempo de carga de pantallas < 500ms
- [ ] Scroll fluido sin lag
- [ ] Búsquedas rápidas (< 150ms)
- [ ] Offline mode funcional 100%

### Negocio

- [ ] Reducción de bugs: -60%
- [ ] Velocidad de desarrollo: +30%
- [ ] Tiempo de onboarding: -40%
- [ ] Satisfacción del desarrollador: +50%

---

## 🚀 Roadmap Realista (con Buffers)

### Q1 2026: Fundación y Preparación (13 semanas)

**Semanas 1-4: Preparación**
- Setup de infraestructura
- Feature flags
- Documentación as-is
- Plan de migración

**Semanas 5-13: Fundación**
- Arquitectura base
- Core modules
- Base de datos optimizada
- Networking layer mejorado

**Entregables:**
- Infraestructura lista
- Arquitectura base implementada
- Core modules funcionando

### Q2 2026: Data y Domain Layers (11 semanas)

**Semanas 14-18: Data Layer**
- Remote y Local DataSources
- Repository implementations
- Sync service mejorado

**Semanas 19-24: Domain Layer**
- Entities
- Use cases
- Repository interfaces

**Entregables:**
- Data layer completo
- Domain layer completo
- Tests unitarios básicos

### Q3 2026: Presentation y Features Core (15 semanas)

**Semanas 25-30: Presentation Base**
- Riverpod setup
- Migración gradual de Pokémons
- UI components mejorados

**Semanas 31-39: Features Core**
- Pokémons refactorizado
- Favoritos mejorado
- Búsqueda y filtrado corregidos

**Entregables:**
- Presentation layer funcionando
- Features core migradas
- Testing de features

### Q4 2026: Features Restantes, Testing y Polish (12 semanas)

**Semanas 40-44: Features Restantes**
- Items, Berries, Moves refactorizados
- Features avanzadas (comparador, etc.)

**Semanas 45-49: Testing Completo**
- Unit tests completos
- Widget tests críticos
- Integration tests principales

**Semanas 50-51: Polish y Release**
- Performance tuning
- Security audit
- Documentación final
- Release preparation

**Entregables:**
- Todas las features migradas
- Testing completo
- App lista para release

**Total:** 51 semanas (~13 meses) con buffers realistas

---

## ⚠️ Riesgos y Mitigaciones

### Riesgos Técnicos

#### R1: Migración rompe funcionalidad existente
- **Probabilidad:** Media
- **Impacto:** Alto
- **Mitigación:**
  - Feature flags para rollback rápido
  - Testing exhaustivo antes de rollout
  - Migración gradual feature por feature
  - Canary releases (10% → 100%)

#### R2: Performance empeora durante migración
- **Probabilidad:** Baja
- **Impacto:** Medio
- **Mitigación:**
  - Monitoring continuo
  - Performance tests antes/después
  - Optimización continua
  - Rollback si necesario

#### R3: Equipo no domina nuevas tecnologías
- **Probabilidad:** Media
- **Impacto:** Medio
- **Mitigación:**
  - Migración gradual (aprendizaje progresivo)
  - Documentación detallada
  - Code reviews
  - Pair programming si es posible

### Riesgos de Negocio

#### R4: Refactor toma más tiempo del estimado
- **Probabilidad:** Alta
- **Impacto:** Medio
- **Mitigación:**
  - Buffers incluidos en estimaciones
  - Priorización de features críticas
  - Revisión mensual de progreso
  - Ajuste de scope si necesario

#### R5: Usuarios afectados durante migración
- **Probabilidad:** Baja
- **Impacto:** Alto
- **Mitigación:**
  - App funcional durante migración
  - Feature flags para control
  - Testing exhaustivo
  - Comunicación con usuarios (si aplica)

### Riesgos de Proyecto

#### R6: Falta de recursos/presupuesto
- **Probabilidad:** Media
- **Impacto:** Alto
- **Mitigación:**
  - Priorización clara
  - MVP primero, nice-to-have después
  - Revisión de scope si necesario

#### R7: Cambios en requerimientos
- **Probabilidad:** Media
- **Impacto:** Medio
- **Mitigación:**
  - Arquitectura flexible
  - Documentación de decisiones (ADR)
  - Revisión periódica de requerimientos

### Plan de Contingencia

**Si timeline se alarga:**
1. Priorizar features críticas
2. Postponer nice-to-have
3. Simplificar implementaciones no críticas

**Si recursos se reducen:**
1. Enfoque en core features
2. Postponer features avanzadas
3. Reducir scope de testing (mantener crítico)

**Si problemas técnicos graves:**
1. Rollback inmediato con feature flags
2. Revisión de arquitectura
3. Ajuste de estrategia

---

## 📚 Referencias

- [skydoves/Pokedex](https://github.com/skydoves/Pokedex) - Repositorio de inspiración
- [Flutter Clean Architecture](https://resocoder.com/flutter-clean-architecture-tdd/)
- [Material Design 3](https://m3.material.io/)
- [Flutter Best Practices](https://docs.flutter.dev/development/best-practices)
- [OWASP Mobile Security](https://owasp.org/www-project-mobile-security/)

---

## 📝 Notas de Implementación

### Prioridades Revisadas

1. **Crítico:** Arquitectura base, offline-first, performance (ya parcialmente implementado)
2. **Alto:** Migración gradual, testing crítico, corrección de bugs existentes
3. **Medio:** Features avanzadas, UI polish, testing completo
4. **Bajo:** Nice-to-have features, optimizaciones avanzadas

### Decisiones Técnicas Finales

- [x] **Isar** (migración completa) - Decidido
- [x] **Migración completa a Riverpod** (no gradual) - Decidido
- [x] **Modularización parcial** (carpetas, no módulos) - Decidido
- [x] **GetIt para DI** (NO Injectable) - Decidido
- [x] **Dio mejorado** (NO Retrofit) - Decidido
- [x] **Testing realista 60-70%** (NO 80%) - Decidido
- [x] **Seguridad realista** (NO over-engineering) - Decidido

### Próximos Pasos Inmediatos

1. **Completar Contexto del Proyecto**
   - Llenar información del equipo
   - Llenar información del proyecto
   - Validar recursos disponibles

2. **Aprobar Business Case**
   - Validar ROI con stakeholders
   - Aprobar timeline y recursos
   - Definir métricas de éxito de negocio

3. **Iniciar Fase 0: Preparación**
   - Setup de feature flags
   - Documentación as-is
   - Plan de migración detallado

---

**Última actualización:** 2026  
**Versión del documento:** 2.0 (Revisada)  
**Revisado por:** Consultor Externo  
**Mantenido por:** Equipo de Desarrollo
