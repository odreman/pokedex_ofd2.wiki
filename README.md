# 📱 Pokedex Flutter 2026

Una aplicación móvil moderna desarrollada en Flutter que proporciona información completa sobre Pokémons, utilizando la API pública de [PokeAPI](https://pokeapi.co/).

[![Flutter](https://img.shields.io/badge/Flutter-3.10+-02569B?logo=flutter)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.10+-0175C2?logo=dart)](https://dart.dev)
[![Riverpod](https://img.shields.io/badge/Riverpod-2.5.1-4A90E2)](https://riverpod.dev)
[![Isar](https://img.shields.io/badge/Isar-3.1.0+-FF6B6B)](https://isar.dev)
[![License](https://img.shields.io/badge/License-Open%20Source-green)](LICENSE)

## 🎯 Características Principales

- ✅ **Offline-First:** Funciona sin conexión con datos cacheados localmente
- ✅ **Búsqueda Avanzada:** Filtros por tipo, generación, categoría, etc.
- ✅ **Ordenamiento Flexible:** 18+ criterios de ordenamiento diferentes
- ✅ **Comparador de Pokémons:** Compara hasta 4 Pokémons lado a lado
- ✅ **Equipo Builder:** Construye y analiza equipos competitivos con análisis de tipos
- ✅ **Calculadora de Daño:** Cálculos precisos usando fórmulas oficiales de Pokémon
- ✅ **Tabla de Tipos:** Visualización interactiva de efectividad de tipos
- ✅ **Arquitectura Moderna:** Clean Architecture + Riverpod + Isar
- ✅ **Sincronización Inteligente:** Cache local con sincronización en background

## 📊 Estado del Proyecto

**Progreso:** ~90% Completado

### ✅ Completado
- ✅ Migración completa a Riverpod (State Management)
- ✅ Migración de Hive a Isar (Base de datos local)
- ✅ Clean Architecture implementada
- ✅ 6 features avanzadas implementadas
- ✅ Sistema de filtros y ordenamiento avanzado
- ✅ Offline-first con sincronización inteligente
- ✅ Sistema de favoritos
- ✅ Gestión de Items, Berries, Movimientos y Habilidades

### ⏳ En Progreso
- ⏳ Completar UI de filtros de Abilities
- ⏳ Internacionalización (i18n) - Español/Inglés
- ⏳ Pantalla de detalles de Habilidad

### 📋 Pendiente
- 📋 Lista de Evoluciones con Filtros
- 📋 Localizaciones de Pokémons
- 📋 Suite de Testing completa
- 📋 Optimizaciones adicionales de performance

## 🏗️ Arquitectura

El proyecto sigue **Clean Architecture** con separación clara de capas:

```
lib/
├── core/              # Módulo compartido
│   ├── constants/     # Constantes y endpoints
│   ├── database/      # Isar schemas
│   ├── network/       # ApiService e interceptors
│   └── utils/         # Utilidades
├── features/          # Features organizadas por módulo
│   ├── pokemon/       # Feature de Pokémons
│   ├── items/         # Feature de Items
│   ├── berries/       # Feature de Berries
│   ├── moves/         # Feature de Movimientos
│   ├── abilities/     # Feature de Habilidades
│   ├── types/         # Feature de Tipos
│   ├── team/          # Equipo Builder
│   └── calculator/    # Calculadora de Daño
├── screens/           # Pantallas principales
└── widgets/           # Widgets reutilizables
```

### Patrones Implementados

- **Clean Architecture:** Separación en capas (Data, Domain, Presentation)
- **Repository Pattern:** Abstracción de fuentes de datos
- **State Management:** Riverpod con StateNotifier
- **Offline-First:** Cache local con Isar, sincronización en background
- **Dependency Injection:** Riverpod providers

## 🔧 Stack Tecnológico

### Core
- **Flutter:** Framework principal (3.10+)
- **Dart:** Lenguaje de programación (3.10+)
- **Riverpod:** State management reactivo
- **Isar:** Base de datos local NoSQL
- **Dio:** Cliente HTTP con interceptors

### Dependencias Principales

```yaml
dependencies:
  flutter_riverpod: ^2.5.1
  isar: ^3.1.0+1
  isar_flutter_libs: ^3.1.0+1
  dio: ^5.4.0
  dio_cache_interceptor: ^3.4.2
  rxdart: ^0.28.0
  path_provider: ^2.1.1
  cached_network_image: ^3.3.0
```

## 🚀 Setup del Proyecto

### Prerrequisitos
- Flutter SDK 3.10+
- Dart 3.10+
- Android Studio / VS Code
- Git

### Instalación

```bash
# Clonar repositorio
git clone https://github.com/odreman/pokedex_ofd2.git
cd pokedex_ofd2

# Instalar dependencias
flutter pub get

# Generar código (Isar schemas)
flutter pub run build_runner build --delete-conflicting-outputs

# Ejecutar app
flutter run
```

## 📚 Documentación

**Toda la documentación técnica está en la [Wiki del proyecto](https://github.com/odreman/pokedex_ofd2/wiki).**

### Páginas Principales de la Wiki

- 📖 [Home](https://github.com/odreman/pokedex_ofd2/wiki/Home) - Índice principal
- 📊 [Overview](https://github.com/odreman/pokedex_ofd2/wiki/01-overview) - Estado y objetivos
- 🏗️ [Arquitectura](https://github.com/odreman/pokedex_ofd2/wiki/02-arquitectura) - Clean Architecture
- 🔧 [Stack Tecnológico](https://github.com/odreman/pokedex_ofd2/wiki/03-stack-tecnologico) - Tecnologías
- 📝 [Guía de Desarrollo](https://github.com/odreman/pokedex_ofd2/wiki/04-guia-desarrollo) - Setup y convenciones
- ✨ [Features Implementadas](https://github.com/odreman/pokedex_ofd2/wiki/05-features-implementadas) - Lista completa
- 🗺️ [Roadmap](https://github.com/odreman/pokedex_ofd2/wiki/06-roadmap) - Planificación
- 🔌 [API y Datos](https://github.com/odreman/pokedex_ofd2/wiki/07-api-datos) - PokeAPI
- 🐛 [Troubleshooting](https://github.com/odreman/pokedex_ofd2/wiki/08-troubleshooting) - Problemas comunes
- 📋 [Políticas](https://github.com/odreman/pokedex_ofd2/wiki/09-politicas) - Políticas del proyecto

## 🎮 Features Implementadas

### Core Features
- ✅ Lista de Pokémons con búsqueda y filtros avanzados
- ✅ Detalles completos de Pokémon (stats, tipos, sprites, etc.)
- ✅ Items, Berries, Movimientos, Habilidades
- ✅ Sistema de favoritos
- ✅ Navegación fluida con Hero animations

### Features Avanzadas
- ✅ **Comparador de Pokémons:** Compara hasta 4 Pokémons con análisis de tipos
- ✅ **Equipo Builder:** Construye equipos y analiza sinergias, debilidades y fortalezas
- ✅ **Calculadora de Daño:** Cálculos precisos con fórmulas oficiales (Gen 8+)
- ✅ **Tabla de Tipos:** Visualización interactiva de efectividad de tipos
- ✅ **Ordenamiento Avanzado:** 18+ opciones (ID, A-Z, stats, etc.)
- ✅ **Filtros Avanzados:** Por generación, tipo, categoría, etc.

## 📱 Capturas de Pantalla

[Ver capturas](https://ibb.co/P979R6S)

## 🎥 Video de Demostración

[Ver video](https://youtu.be/CqW0555qUbY)

## 🤝 Contribuir

Ver [Guía de Desarrollo](https://github.com/odreman/pokedex_ofd2/wiki/04-guia-desarrollo) en la Wiki para información sobre cómo contribuir.

### Convenciones
- Seguir Clean Architecture
- Usar Riverpod para state management
- **NO hardcodear datos** (siempre usar PokeAPI)
- Mantener código limpio y documentado
- **Todo cambio debe tener tarea en Kanban**
- **Todo cambio debe documentarse en Wiki**

## 📋 Gestión del Proyecto

- **Kanban Board:** [Ver proyecto](https://github.com/users/odreman/projects/4)
- **Issues:** [Ver issues](https://github.com/odreman/pokedex_ofd2/issues)
- **Wiki:** [Ver Wiki](https://github.com/odreman/pokedex_ofd2/wiki)

## 📝 Licencia

Este proyecto es de código abierto.

## 🔗 Enlaces

- **Repositorio:** https://github.com/odreman/pokedex_ofd2
- **PokeAPI:** https://pokeapi.co/
- **Riverpod:** https://riverpod.dev
- **Isar:** https://isar.dev
- **Flutter:** https://flutter.dev

## 📊 Estadísticas

- **Features Core:** 6 completadas
- **Features Avanzadas:** 6 completadas
- **Migraciones:** 100% completadas
- **Cobertura de Testing:** Pendiente
- **Documentación:** Completa en Wiki

---

**Última actualización:** 2026  
**Versión:** 2.0 (Refactorizado)  
**Estado:** En desarrollo activo
