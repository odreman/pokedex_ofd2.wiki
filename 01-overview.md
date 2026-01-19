# 📱 Pokedex Flutter - Overview

## Descripción del Proyecto

Pokedex Flutter es una aplicación móvil desarrollada en Flutter que proporciona información completa sobre Pokémons, utilizando la API pública de PokeAPI. La aplicación ha sido completamente refactorizada en 2026 para seguir las mejores prácticas de desarrollo moderno.

## Objetivos

- Proporcionar información completa y actualizada de Pokémons
- Funcionalidad offline-first con sincronización inteligente
- Experiencia de usuario fluida y moderna
- Arquitectura escalable y mantenible
- Código limpio siguiendo Clean Architecture

## Estado Actual

### ✅ Completado (90%)

- **Arquitectura:** Migración completa a Clean Architecture + Riverpod
- **Base de Datos:** Migración de Hive a Isar
- **State Management:** 100% Riverpod
- **Features Core:** Pokémons, Items, Berries, Moves, Types, Abilities
- **Features Avanzadas:** Comparador, Equipo Builder, Calculadora de Daño
- **Filtros y Ordenamiento:** Implementado en Pokémons y Movimientos
- **Tabla de Tipos:** Visualización interactiva

### ⏳ En Progreso (10%)

- **Habilidades:** UI de filtros avanzados pendiente
- **Internacionalización:** Planificada pero no iniciada
- **Testing:** Suite básica pendiente

## Tecnologías Principales

- **Flutter:** Framework principal
- **Riverpod:** State management
- **Isar:** Base de datos local
- **Dio:** Cliente HTTP
- **PokeAPI:** Fuente de datos

## Características Principales

1. **Offline-First:** Funciona sin conexión con datos cacheados
2. **Sincronización Inteligente:** Actualiza datos en segundo plano
3. **Búsqueda Avanzada:** Filtros por tipo, generación, etc.
4. **Ordenamiento Flexible:** Múltiples criterios de ordenamiento
5. **Análisis de Equipos:** Herramientas para construir equipos competitivos
6. **Calculadora de Daño:** Cálculos precisos usando fórmulas oficiales

## Estructura del Proyecto

```
lib/
├── core/              # Módulo compartido
│   ├── constants/     # Constantes y endpoints
│   ├── database/      # Isar schemas y configuración
│   ├── network/       # ApiService e interceptors
│   └── utils/         # Utilidades compartidas
├── features/          # Features organizadas por módulo
│   ├── pokemon/
│   ├── items/
│   ├── berries/
│   ├── moves/
│   ├── abilities/
│   ├── types/
│   ├── team/
│   └── calculator/
├── models/            # Modelos de datos
├── screens/           # Pantallas principales
└── widgets/           # Widgets reutilizables
```

## Próximos Pasos

Ver [Roadmap](06-roadmap.md) para detalles completos.

## Contribuir

Ver [Guía de Desarrollo](04-guia-desarrollo.md) para información sobre cómo contribuir al proyecto.

---

**Última actualización:** 2026
