# 📋 Flujo de Trabajo - Proyecto Kanban

**Proyecto:** https://github.com/users/odreman/projects/4  
**Última actualización:** 2026

---

## 🎯 Columnas del Proyecto Kanban

### 1. 📋 Backlog
**Descripción:** Tareas pendientes de implementar  
**Estado:** Issue creado, sin detalles de implementación  
**Criterios para estar aquí:**
- Issue creado en GitHub
- Descripción básica disponible
- Sin detalles técnicos de implementación

**Acción:** Agregar detalles de implementación para mover a "Ready"

---

### 2. ✅ Ready
**Descripción:** Tarea lista para comenzar desarrollo  
**Estado:** Detalles de implementación agregados  
**Criterios para estar aquí:**
- ✅ Issue tiene descripción completa
- ✅ Archivos a crear/modificar identificados
- ✅ Criterios de aceptación definidos
- ✅ Dependencias identificadas (si las hay)
- ✅ Estimación de tiempo actualizada

**Acción:** Asignar desarrollador y mover a "In Progress"

---

### 3. 🔄 In Progress
**Descripción:** Tarea en desarrollo activo  
**Estado:** Desarrollador trabajando en la tarea  
**Criterios para estar aquí:**
- ✅ Desarrollador asignado
- ✅ Branch creado (ej: `feature/nombre-feature`)
- ✅ Desarrollo iniciado
- ✅ Commits regulares en el branch

**Acción:** Completar desarrollo y crear PR para mover a "In Review"

---

### 4. 👀 In Review
**Descripción:** Desarrollo finalizado y desplegado en preview  
**Estado:** PR creado, código revisado, desplegado en ambiente de preview  
**Criterios para estar aquí:**
- ✅ Pull Request creado y abierto
- ✅ Código revisado y aprobado
- ✅ Tests pasando (si aplica)
- ✅ Desplegado en ambiente de preview/staging
- ✅ QA realizado en preview

**Acción:** Certificar y desplegar en producción para mover a "Done"

---

### 5. ✅ Done
**Descripción:** Tarea certificada y desplegada en producción  
**Estado:** Completada y en producción  
**Criterios para estar aquí:**
- ✅ PR mergeado a `main`
- ✅ Desplegado en producción
- ✅ Verificado en producción
- ✅ Documentación actualizada (si aplica)
- ✅ Issue cerrado

**Acción:** Tarea completada, archivar si es necesario

---

## 🔄 Flujo Completo

```
Backlog → Ready → In Progress → In Review → Done
   ↓         ↓          ↓            ↓         ↓
 Issue    Detalles  Desarrollo   Preview  Producción
creado   agregados  activo      deploy   deploy
```

---

## 📝 Checklist por Columna

### Para mover de Backlog → Ready
- [ ] Revisar issue y agregar detalles técnicos
- [ ] Identificar archivos a crear/modificar
- [ ] Definir criterios de aceptación claros
- [ ] Verificar dependencias
- [ ] Actualizar estimación si es necesario
- [ ] Agregar comentario en el issue con detalles

### Para mover de Ready → In Progress
- [ ] Asignar desarrollador al issue
- [ ] Crear branch desde `main`
- [ ] Actualizar issue con link al branch
- [ ] Comenzar desarrollo

### Para mover de In Progress → In Review
- [ ] Desarrollo completado
- [ ] Tests escritos y pasando
- [ ] Código revisado localmente
- [ ] Crear Pull Request
- [ ] Desplegar en preview/staging
- [ ] Notificar para QA

### Para mover de In Review → Done
- [ ] PR aprobado y mergeado
- [ ] Desplegado en producción
- [ ] Verificado en producción
- [ ] Documentación actualizada
- [ ] Issue cerrado

---

## 🏷️ Labels Útiles por Estado

### Backlog
- Sin labels adicionales necesarios
- Labels de prioridad: `high-priority`, `medium-priority`, `low-priority`

### Ready
- `ready-for-dev` (opcional)
- Labels de feature: `abilities`, `evolutions`, etc.

### In Progress
- `in-progress`
- Labels de desarrollador (si aplica)

### In Review
- `in-review`
- `needs-qa` (si necesita QA)
- `deployed-preview` (si está en preview)

### Done
- `done`
- `deployed-production`
- Issue cerrado

---

## 📊 Métricas y Seguimiento

### Tiempo en cada columna
- **Backlog:** Tiempo desde creación hasta Ready
- **Ready:** Tiempo desde Ready hasta In Progress
- **In Progress:** Tiempo de desarrollo activo
- **In Review:** Tiempo en revisión y preview
- **Done:** Tiempo total de la tarea

### KPIs
- **Throughput:** Issues completados por semana
- **Lead Time:** Tiempo desde Backlog hasta Done
- **Cycle Time:** Tiempo desde In Progress hasta Done
- **WIP Limit:** Máximo de issues en In Progress (recomendado: 3-5)

---

## 🔗 Enlaces

- **Proyecto Kanban:** https://github.com/users/odreman/projects/4
- **Issues:** https://github.com/odreman/pokedex_ofd2/issues
- **Pull Requests:** https://github.com/odreman/pokedex_ofd2/pulls

---

## 📝 Notas

- **WIP Limits:** Limitar el número de issues en "In Progress" para mantener el foco
- **Daily Standup:** Revisar columnas "In Progress" e "In Review" diariamente
- **Blockers:** Si un issue está bloqueado, agregar label `blocked` y comentario explicando el bloqueo
- **Dependencias:** Si un issue depende de otro, mencionarlo en la descripción y usar labels relacionados

---

**Última actualización:** 2026
