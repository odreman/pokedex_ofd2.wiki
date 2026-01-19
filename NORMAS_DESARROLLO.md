# 🚫 Normas de Desarrollo - Inquebrantables

## ⚠️ REGLA CRÍTICA: NO HARDCODEAR DATOS

### ❌ NUNCA HACER:
- **NUNCA** hardcodear datos que pueden ser incorrectos o incompletos
- **NUNCA** inventar datos para "hacer que funcione"
- **NUNCA** usar fallbacks con datos inventados
- **NUNCA** asumir valores por defecto sin validación

### ✅ SIEMPRE HACER:
- **SIEMPRE** obtener datos de fuentes confiables (APIs, bases de datos)
- **SIEMPRE** mostrar estados apropiados cuando no hay datos:
  - "Cargando..." cuando se están obteniendo datos
  - "No disponible" cuando no hay datos disponibles
  - "Error al cargar" cuando falla la obtención
  - "Actualizando..." cuando se está actualizando
- **SIEMPRE** validar que los datos existen antes de usarlos
- **SIEMPRE** manejar errores de forma explícita

### 📋 Ejemplos Correctos:

#### ✅ CORRECTO:
```dart
// Obtener datos de API
final data = await apiService.getData();
if (data == null || data.isEmpty) {
  return _buildUnavailableWidget(); // Mostrar "No disponible"
}
// Usar datos reales
```

#### ❌ INCORRECTO:
```dart
// NUNCA hacer esto:
final data = await apiService.getData();
final fallbackData = {'hardcoded': 'value'}; // ❌ Datos inventados
return data ?? fallbackData; // ❌ Usar datos inventados
```

### 🎯 Principio Fundamental:
> **"Es mejor mostrar 'No disponible' que mostrar datos incorrectos o inventados"**

### 📝 Casos Específicos:

1. **Datos de API:**
   - ✅ Obtener de la API
   - ✅ Cachear localmente para offline
   - ❌ NUNCA hardcodear como fallback

2. **Cálculos:**
   - ✅ Validar que todos los datos necesarios existen
   - ✅ Retornar valores vacíos o null si faltan datos
   - ❌ NUNCA inventar valores para "completar" el cálculo

3. **UI/UX:**
   - ✅ Mostrar estados de carga claros
   - ✅ Mostrar mensajes informativos cuando no hay datos
   - ❌ NUNCA mostrar datos inventados como si fueran reales

### 🔒 Esta es una norma INQUEBRANTABLE

Cualquier violación de esta norma debe ser corregida inmediatamente, sin excepciones.

---

**Última actualización:** 2026  
**Estado:** ✅ Activa y Enforzada
