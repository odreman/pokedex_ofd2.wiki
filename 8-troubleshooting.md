# 🔧 Troubleshooting

## Problemas Comunes

### 1. Error: "Box not found" (Hive)
**Causa:** Intentando usar Hive cuando ya se migró a Isar  
**Solución:** Asegurarse de que todos los providers usen Isar, no Hive

### 2. Error: "Schema not found" (Isar)
**Causa:** No se ejecutó `build_runner`  
**Solución:**
```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

### 3. Error: "ParentDataWidget" incorrecto
**Causa:** Uso incorrecto de `Expanded` en ciertos contextos  
**Solución:** Reemplazar `Expanded` con `Flexible` cuando sea necesario

### 4. Paginación infinita
**Causa:** Lógica de paginación virtual incorrecta  
**Solución:** Verificar que `currentPage` se incremente correctamente

### 5. Filtros no funcionan
**Causa:** Normalización de tipos incorrecta  
**Solución:** Asegurar que tipos se normalicen (lowercase, trim)

## Debug Tips

### Riverpod
```dart
// Ver estado actual
ref.read(provider.notifier).state

// Escuchar cambios
ref.listen(provider, (previous, next) {
  // ...
});
```

### Isar
```dart
// Ver datos en Isar
final isar = IsarDatabase.instance;
final pokemons = await isar.pokemonDetailsSchemas.where().findAll();
print('Pokémons en BD: ${pokemons.length}');
```

### Network
```dart
// Ver requests
// Activar logging en ApiService
// Revisar logs en consola
```

## Performance Issues

### Lista lenta
- **Causa:** Demasiados rebuilds
- **Solución:** Usar `const` widgets, `Consumer` selectivo

### Memoria alta
- **Causa:** Imágenes no cacheadas
- **Solución:** Usar `cached_network_image`

### Scroll lag
- **Causa:** Widgets pesados en lista
- **Solución:** Lazy loading, virtual scrolling

## FAQ

### ¿Cómo agregar una nueva feature?
1. Crear estructura en `features/{feature}/`
2. Crear schema en `core/database/schemas/`
3. Ejecutar `build_runner`
4. Crear providers, screens, widgets
5. Agregar ruta en `main.dart`

### ¿Cómo migrar un provider antiguo?
1. Crear nuevo provider en Riverpod
2. Migrar vista para usar nuevo provider
3. Probar exhaustivamente
4. Eliminar provider antiguo

### ¿Cómo agregar un nuevo filtro?
1. Agregar campo en `State`
2. Agregar lógica en `Notifier`
3. Agregar UI en `FiltersSheet`
4. Actualizar `displayItems` getter

---

**Ver también:**
- [Guía de Desarrollo](04-guia-desarrollo.md)
- [Arquitectura](02-arquitectura.md)
