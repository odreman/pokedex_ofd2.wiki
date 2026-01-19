# 👨‍💻 Guía de Desarrollo

## Setup del Proyecto

### Prerrequisitos
- Flutter SDK 3.10+
- Dart 3.10+
- Android Studio / VS Code
- Git

### Instalación

```bash
# Clonar repositorio
git clone [repository-url]
cd pokedex_ofd2

# Instalar dependencias
flutter pub get

# Generar código (Isar schemas)
flutter pub run build_runner build --delete-conflicting-outputs

# Ejecutar app
flutter run
```

## Convenciones de Código

### Nombres de Archivos
- **snake_case** para archivos Dart
- **PascalCase** para clases
- **camelCase** para variables y métodos

### Estructura de Features
```
features/
└── {feature}/
    ├── domain/
    │   ├── models/
    │   ├── repositories/
    │   └── services/
    ├── data/
    │   ├── datasources/
    │   └── repositories/
    └── presentation/
        ├── providers/
        ├── screens/
        └── widgets/
```

### State Management
- Usar `StateNotifier` para estado complejo
- Usar `FutureProvider` para datos asíncronos
- Mantener estado inmutable

### Base de Datos
- Siempre usar Isar (no Hive)
- Generar schemas con `@collection`
- Ejecutar `build_runner` después de cambios

## Proceso de Desarrollo

### 1. Crear Issue
- Describir feature o bug
- Asignar labels y milestones
- Estimar tiempo

### 2. Crear Branch
```bash
git checkout -b feature/nombre-feature
# o
git checkout -b fix/nombre-bug
```

### 3. Desarrollar
- Seguir arquitectura establecida
- Escribir código limpio
- Comentar código complejo
- NO hardcodear datos

### 4. Testing
- Probar offline-first
- Verificar paginación
- Validar filtros
- Probar sincronización

### 5. Commit
```bash
git add .
git commit -m "feat: descripción breve"
```

**Convenciones de commits:**
- `feat:` Nueva feature
- `fix:` Corrección de bug
- `refactor:` Refactorización
- `docs:` Documentación
- `test:` Tests

### 6. Push y PR
```bash
git push origin feature/nombre-feature
```

Crear Pull Request con:
- Descripción detallada
- Screenshots si aplica
- Checklist de testing
- Referencia a issue

## Code Review

### Checklist
- [ ] Código sigue convenciones
- [ ] No hay datos hardcodeados
- [ ] Offline-first funciona
- [ ] Tests pasan
- [ ] ] Documentación actualizada

## Testing

### Unit Tests
- Testear lógica de negocio
- Testear repositories
- Testear services

### Widget Tests
- Testear widgets críticos
- Testear interacciones

### Integration Tests
- Testear flujos completos
- Testear offline-first

## Debugging

### Herramientas
- Flutter DevTools
- Riverpod DevTools
- Isar Inspector

### Logs
- Usar `debugPrint` para logs
- No loggear información sensible
- Usar niveles de log apropiados

## Normas Importantes

### ⚠️ NO Hardcodear Datos
- Siempre usar PokeAPI
- Si no hay datos, mostrar "No disponible"
- Nunca inventar datos

### ✅ Offline-First
- Siempre intentar local primero
- Sincronizar en segundo plano
- Manejar estados de error

### ✅ Clean Code
- Código legible y mantenible
- Funciones pequeñas y enfocadas
- Nombres descriptivos

---

**Ver también:**
- [NORMAS_DESARROLLO.md](../NORMAS_DESARROLLO.md)
- [Arquitectura](02-arquitectura.md)
