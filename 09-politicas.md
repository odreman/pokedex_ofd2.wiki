# 📋 Políticas del Proyecto

Este documento establece las políticas y convenciones que deben seguirse en el proyecto Pokedex Flutter 2026.

---

## 📝 Política de Documentación

### Regla Fundamental
**Todo cambio significativo debe documentarse en la Wiki de GitHub.**

### ¿Qué debe documentarse?

1. **Nuevas Features:**
   - Descripción de la feature
   - Arquitectura y diseño
   - Endpoints de API utilizados
   - Modelos de datos
   - Flujo de usuario

2. **Cambios Arquitectónicos:**
   - Migraciones (Riverpod, Isar, etc.)
   - Refactorizaciones importantes
   - Cambios en la estructura de carpetas
   - Nuevos patrones de diseño

3. **Correcciones Importantes:**
   - Bugs críticos corregidos
   - Mejoras de performance
   - Cambios en la lógica de negocio

4. **Configuraciones:**
   - Cambios en dependencias
   - Configuración de CI/CD
   - Variables de entorno
   - Configuración de base de datos

### Dónde documentar

- **Wiki de GitHub:** Documentación técnica detallada
- **README.md:** Resumen ejecutivo y enlaces
- **Comentarios en código:** Para lógica compleja

---

## 🎯 Política de Trazabilidad (Kanban)

### Regla Fundamental
**Todo cambio debe tener una tarea en el proyecto Kanban de GitHub.**

### Flujo de Trabajo

1. **Crear Tarea:**
   - Issue en GitHub con descripción completa
   - Labels apropiados
   - Criterios de aceptación
   - Estimación de tiempo

2. **Estados del Kanban:**
   - **Backlog:** Tarea identificada, sin detalles
   - **Ready:** Tarea con detalles completos, lista para desarrollo
   - **In Progress:** Tarea en desarrollo activo
   - **In Review:** Desarrollo completado, en revisión/testing
   - **Done:** Tarea completada y verificada

3. **Mover entre Estados:**
   - Usar scripts: `./scripts/mover_issue.sh <issue> <estado>`
   - O manualmente desde GitHub Projects

### ¿Qué necesita una tarea?

- ✅ Descripción clara del objetivo
- ✅ Criterios de aceptación
- ✅ Archivos a crear/modificar
- ✅ Dependencias identificadas
- ✅ Estimación de tiempo
- ✅ Labels apropiados

---

## 💻 Política de Código

### Regla Fundamental
**NO hardcodear datos. Siempre usar PokeAPI o datos reales.**

### Convenciones

1. **Arquitectura:**
   - Seguir Clean Architecture
   - Separación clara de capas (Data, Domain, Presentation)
   - Usar Riverpod para state management
   - Isar para persistencia local

2. **Código:**
   - NO inventar datos
   - Si no hay datos disponibles: mostrar "No disponible" o "Actualizando"
   - Usar PokeAPI como única fuente de verdad
   - Implementar offline-first

3. **Testing:**
   - Unit tests para lógica de negocio
   - Widget tests para componentes críticos
   - Integration tests para flujos completos

4. **Documentación en Código:**
   - Comentarios para lógica compleja
   - Documentación de funciones públicas
   - README en cada feature module

---

## 🔄 Política de Git

### Branches

- `main`: Código estable, listo para producción
- `develop`: Desarrollo activo
- `feature/*`: Nuevas features
- `fix/*`: Correcciones de bugs
- `docs/*`: Cambios de documentación

### Commits

- Mensajes descriptivos y claros
- Referenciar issues: `#123`
- Usar convenciones: `feat:`, `fix:`, `docs:`, `refactor:`

---

## 📊 Política de Métricas

### Seguimiento

- Progreso del proyecto en Kanban
- Features completadas vs. pendientes
- Cobertura de testing
- Performance metrics

### Reportes

- Actualizar README con estado actual
- Actualizar Wiki con progreso
- Documentar métricas en Wiki

---

## 🚫 Prohibiciones

1. **NO hardcodear datos** (ya mencionado)
2. **NO hacer cambios sin tarea en Kanban**
3. **NO hacer cambios sin documentar en Wiki**
4. **NO hacer commits directamente a `main`**
5. **NO eliminar documentación sin migrar a Wiki**

---

## ✅ Checklist Antes de Cerrar una Tarea

- [ ] Código implementado y funcionando
- [ ] Tests pasando (si aplica)
- [ ] Documentación actualizada en Wiki
- [ ] README actualizado (si aplica)
- [ ] Issue movido a "Done" en Kanban
- [ ] Code review completado (si aplica)
- [ ] Sin errores de linter

---

## 📚 Referencias

- **Wiki:** https://github.com/odreman/pokedex_ofd2/wiki
- **Kanban:** https://github.com/users/odreman/projects/4
- **Issues:** https://github.com/odreman/pokedex_ofd2/issues

---

**Última actualización:** 2026  
**Versión:** 1.0
