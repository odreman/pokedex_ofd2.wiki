# 📱 Pokedex Flutter 2026

Una aplicación móvil moderna desarrollada en Flutter que proporciona información completa sobre Pokémons, utilizando la API pública de [PokeAPI](https://pokeapi.co/).

[![Flutter](https://img.shields.io/badge/Flutter-3.10+-02569B?logo=flutter)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.10+-0175C2?logo=dart)](https://dart.dev)
[![Riverpod](https://img.shields.io/badge/Riverpod-2.5.1-4A90E2)](https://riverpod.dev)
[![Isar](https://img.shields.io/badge/Isar-3.1.0+-FF6B6B)](https://isar.dev)

## 🎯 Características Principales

- ✅ **Offline-First:** Funciona sin conexión con datos cacheados localmente
- ✅ **Búsqueda Avanzada:** Filtros por tipo, generación, categoría, etc.
- ✅ **Ordenamiento Flexible:** 18+ criterios de ordenamiento diferentes
- ✅ **Comparador de Pokémons:** Compara hasta 4 Pokémons lado a lado
- ✅ **Equipo Builder:** Construye y analiza equipos competitivos con análisis de tipos
- ✅ **Calculadora de Daño:** Cálculos precisos usando fórmulas oficiales de Pokémon
- ✅ **Tabla de Tipos:** Visualización interactiva de efectividad de tipos
- ✅ **Arquitectura Moderna:** Clean Architecture + Riverpod + Isar

## 📊 Estado del Proyecto

**Progreso:** ~90% Completado

### ✅ Completado
- Migración completa a Riverpod (State Management)
- Migración de Hive a Isar (Base de datos local)
- Clean Architecture implementada
- 6 features avanzadas implementadas
- Sistema de filtros y ordenamiento avanzado
- Offline-first con sincronización inteligente

### ⏳ En Progreso
- Completar UI de filtros de Abilities
- Internacionalización (i18n) - Español/Inglés

### 📋 Pendiente
- Lista de Evoluciones con Filtros
- Localizaciones de Pokémons
- Suite de Testing completa
- Optimizaciones adicionales de performance

## 🚀 Inicio Rápido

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

## 📚 Documentación Completa

**Toda la documentación técnica está disponible en la [Wiki del proyecto](https://github.com/odreman/pokedex_ofd2/wiki).**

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

## 🔗 Enlaces

- **Repositorio:** https://github.com/odreman/pokedex_ofd2
- **Wiki:** https://github.com/odreman/pokedex_ofd2/wiki
- **Kanban Board:** https://github.com/users/odreman/projects/4
- **Issues:** https://github.com/odreman/pokedex_ofd2/issues
- **PokeAPI:** https://pokeapi.co/

## 🤝 Contribuir

Ver [Guía de Desarrollo](https://github.com/odreman/pokedex_ofd2/wiki/04-guia-desarrollo) en la Wiki para información sobre cómo contribuir.

### Convenciones
- Seguir Clean Architecture
- Usar Riverpod para state management
- **NO hardcodear datos** (siempre usar PokeAPI)
- Mantener código limpio y documentado
- **Todo cambio debe tener tarea en Kanban**
- **Todo cambio debe documentarse en Wiki**

## 📝 Licencia

Este proyecto es de código abierto.

---

**Última actualización:** 2026  
**Versión:** 2.0 (Refactorizado)  
**Estado:** En desarrollo activo
