# 🌍 Plan de Internacionalización (i18n/l10n)

**Fecha:** 2026  
**Estado:** 📋 Planificado  
**Prioridad:** Media-Alta

---

## 📋 Resumen Ejecutivo

Este documento detalla el plan completo para implementar soporte multi-idioma en la aplicación Pokedex, incluyendo:
- Configuración de Flutter para i18n
- Estructura de archivos de traducción
- Integración con PokeAPI para datos multi-idioma
- Pantalla de configuración de idioma
- Migración de textos hardcodeados
- Documentación para el equipo

---

## 🎯 Objetivos

1. **Soporte Multi-idioma:**
   - Español (es) - Idioma actual
   - Inglés (en) - Idioma secundario
   - Extensible a más idiomas (fr, de, it, pt, ja, ko, zh)

2. **Datos de la API:**
   - Usar `flavor_text_entries` de PokeAPI según idioma seleccionado
   - Nombres de pokémons, items, berries según idioma
   - Descripciones y efectos traducidos

3. **UI Traducible:**
   - Todos los textos de la interfaz
   - Mensajes de error y validación
   - Tooltips y ayudas

---

## 🔍 Análisis de la API PokeAPI

### Endpoints que soportan idiomas:

1. **`/pokemon-species/{id}`**
   - `flavor_text_entries[]` - Descripciones por idioma
   - `names[]` - Nombres por idioma
   - Campo `language.name`: 'en', 'es', 'fr', 'de', 'it', 'pt', 'ja', 'ko', 'zh-Hans', 'zh-Hant'

2. **`/item/{id}`**
   - `names[]` - Nombres por idioma
   - `effect_entries[]` - Efectos por idioma
   - `flavor_text_entries[]` - Descripciones por idioma

3. **`/berry/{id}`**
   - `names[]` - Nombres por idioma
   - `flavor_text_entries[]` - Descripciones por idioma

4. **`/move/{name}`**
   - `names[]` - Nombres por idioma
   - `effect_entries[]` - Efectos por idioma
   - `flavor_text_entries[]` - Descripciones por idioma

### Códigos de idioma soportados:
- `en` - English
- `es` - Español
- `fr` - Français
- `de` - Deutsch
- `it` - Italiano
- `pt` - Português
- `ja` - 日本語
- `ko` - 한국어
- `zh-Hans` - 简体中文
- `zh-Hant` - 繁體中文

---

## 📁 Estructura de Archivos

```
lib/
├── l10n/                          # Archivos de localización
│   ├── app_en.arb                 # Inglés (template)
│   ├── app_es.arb                 # Español
│   ├── app_fr.arb                 # Francés (futuro)
│   └── app_de.arb                 # Alemán (futuro)
│
├── core/
│   ├── localization/
│   │   ├── app_localizations.dart # Generado automáticamente
│   │   ├── locale_provider.dart   # Provider para manejar locale
│   │   └── locale_service.dart    # Servicio para persistir preferencia
│
└── features/
    └── settings/
        └── presentation/
            └── screens/
                └── settings_screen.dart  # Pantalla de configuración
```

---

## 🛠️ Implementación Técnica

### Paso 1: Configurar Flutter para i18n

**1.1. Actualizar `pubspec.yaml`:**

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_localizations:
    sdk: flutter
  intl: ^0.19.0

flutter:
  generate: true
```

**1.2. Crear `l10n.yaml` en la raíz:**

```yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
output-class: AppLocalizations
synthetic-package: false
```

**1.3. Generar localizaciones:**

```bash
flutter pub get
flutter gen-l10n
```

---

### Paso 2: Crear Archivos .arb

**2.1. `lib/l10n/app_en.arb` (Template):**

```json
{
  "@@locale": "en",
  
  "appTitle": "Pokedex",
  "@appTitle": {
    "description": "Application title"
  },
  
  "pokemonComparator": "Pokemon Comparator",
  "@pokemonComparator": {
    "description": "Title of the comparator screen"
  },
  
  "addPokemon": "Add Pokemon",
  "@addPokemon": {
    "description": "Button to add a pokemon to comparison"
  },
  
  "shareComparison": "Share Comparison",
  "@shareComparison": {
    "description": "Button to share comparison"
  },
  
  "noPokemonsToCompare": "No pokemons to compare",
  "@noPokemonsToCompare": {
    "description": "Message when no pokemons in comparator"
  },
  
  "baseStats": "Base Stats",
  "@baseStats": {
    "description": "Section title for base statistics"
  },
  
  "types": "Types",
  "@types": {
    "description": "Section title for types"
  },
  
  "basicInfo": "Basic Information",
  "@basicInfo": {
    "description": "Section title for basic information"
  },
  
  "primaryType": "Primary Type",
  "@primaryType": {
    "description": "Label for primary type in comparison table"
  },
  
  "secondaryType": "Secondary Type",
  "@secondaryType": {
    "description": "Label for secondary type in comparison table"
  },
  
  "height": "Height",
  "@height": {
    "description": "Label for height"
  },
  
  "weight": "Weight",
  "@weight": {
    "description": "Label for weight"
  },
  
  "baseExperience": "Base Experience",
  "@baseExperience": {
    "description": "Label for base experience"
  },
  
  "stats": {
    "hp": "HP",
    "attack": "Attack",
    "defense": "Defense",
    "specialAttack": "Special Attack",
    "specialDefense": "Special Defense",
    "speed": "Speed"
  },
  "@stats": {
    "description": "Stat names"
  },
  
  "pokemonAlreadyInComparator": "This pokemon is already in the comparator",
  "@pokemonAlreadyInComparator": {
    "description": "Error message when trying to add duplicate pokemon"
  },
  
  "maxPokemonsReached": "You have reached the limit of 4 pokemons",
  "@maxPokemonsReached": {
    "description": "Error message when trying to add more than 4 pokemons"
  },
  
  "shareFeatureComingSoon": "Share feature coming soon",
  "@shareFeatureComingSoon": {
    "description": "Message for share feature placeholder"
  },
  
  "compare": "Compare",
  "@compare": {
    "description": "Button to compare pokemons"
  },
  
  "favorite": "Favorite",
  "@favorite": {
    "description": "Button to toggle favorite"
  },
  
  "settings": "Settings",
  "@settings": {
    "description": "Settings screen title"
  },
  
  "language": "Language",
  "@language": {
    "description": "Language setting label"
  },
  
  "selectLanguage": "Select Language",
  "@selectLanguage": {
    "description": "Dialog title for language selection"
  },
  
  "english": "English",
  "@english": {
    "description": "English language name"
  },
  
  "spanish": "Spanish",
  "@spanish": {
    "description": "Spanish language name"
  }
}
```

**2.2. `lib/l10n/app_es.arb`:**

```json
{
  "@@locale": "es",
  
  "appTitle": "Pokédex",
  "pokemonComparator": "Comparador de Pokémons",
  "addPokemon": "Agregar Pokémon",
  "shareComparison": "Compartir Comparación",
  "noPokemonsToCompare": "No hay pokémons para comparar",
  "baseStats": "Estadísticas Base",
  "types": "Tipos",
  "basicInfo": "Información Básica",
  "primaryType": "Tipo Principal",
  "secondaryType": "Tipo Secundario",
  "height": "Altura",
  "weight": "Peso",
  "baseExperience": "Experiencia Base",
  "stats": {
    "hp": "PS",
    "attack": "Ataque",
    "defense": "Defensa",
    "specialAttack": "Ataque Especial",
    "specialDefense": "Defensa Especial",
    "speed": "Velocidad"
  },
  "pokemonAlreadyInComparator": "Este pokémon ya está en el comparador",
  "maxPokemonsReached": "Ya has alcanzado el límite de 4 pokémons",
  "shareFeatureComingSoon": "Función de compartir próximamente",
  "compare": "Comparar",
  "favorite": "Favorito",
  "settings": "Ajustes",
  "language": "Idioma",
  "selectLanguage": "Seleccionar Idioma",
  "english": "Inglés",
  "spanish": "Español"
}
```

---

### Paso 3: Crear Provider de Locale

**3.1. `lib/core/localization/locale_provider.dart`:**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'locale_service.dart';

final localeProvider = StateNotifierProvider<LocaleNotifier, Locale>((ref) {
  return LocaleNotifier();
});

class LocaleNotifier extends StateNotifier<Locale> {
  final LocaleService _localeService = LocaleService();
  
  LocaleNotifier() : super(const Locale('es')) {
    _loadLocale();
  }
  
  Future<void> _loadLocale() async {
    final savedLocale = await _localeService.getLocale();
    if (savedLocale != null) {
      state = savedLocale;
    }
  }
  
  Future<void> setLocale(Locale locale) async {
    state = locale;
    await _localeService.saveLocale(locale);
  }
}
```

**3.2. `lib/core/localization/locale_service.dart`:**

```dart
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class LocaleService {
  static const String _localeKey = 'app_locale';
  
  Future<Locale?> getLocale() async {
    final prefs = await SharedPreferences.getInstance();
    final localeCode = prefs.getString(_localeKey);
    if (localeCode != null) {
      return Locale(localeCode);
    }
    return null; // Usar locale del sistema
  }
  
  Future<void> saveLocale(Locale locale) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString(_localeKey, locale.languageCode);
  }
}
```

---

### Paso 4: Actualizar main.dart

```dart
import 'package:flutter/material.dart';
import 'package:flutter_localizations/flutter_localizations.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_gen/gen_l10n/app_localizations.dart';
import 'package:pokedex_ofd2/core/localization/locale_provider.dart';

class MyApp extends ConsumerWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final locale = ref.watch(localeProvider);
    
    return MaterialApp(
      title: 'Pokedex OFD',
      debugShowCheckedModeBanner: false,
      
      // Localizaciones
      localizationsDelegates: const [
        AppLocalizations.delegate,
        GlobalMaterialLocalizations.delegate,
        GlobalWidgetsLocalizations.delegate,
        GlobalCupertinoLocalizations.delegate,
      ],
      supportedLocales: const [
        Locale('en'),
        Locale('es'),
        // Agregar más idiomas aquí cuando estén listos
      ],
      locale: locale,
      
      initialRoute: 'splash',
      routes: {
        // ... rutas existentes
      },
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,
      themeMode: ThemeMode.system,
    );
  }
}
```

---

### Paso 5: Actualizar Vistas para usar Localizaciones

**5.1. Ejemplo: `pokemon_comparator_screen.dart`:**

```dart
import 'package:flutter_gen/gen_l10n/app_localizations.dart';

class PokemonComparatorScreen extends StatefulWidget {
  // ...
  
  @override
  Widget build(BuildContext context) {
    final l10n = AppLocalizations.of(context)!;
    
    return Scaffold(
      appBar: AppBar(
        title: Text(l10n.pokemonComparator),
        actions: [
          if (widget.pokemons.length < 4)
            IconButton(
              icon: const Icon(Icons.add),
              onPressed: () => _addPokemon(context),
              tooltip: l10n.addPokemon,
            ),
          // ...
        ],
      ),
      body: // ...
    );
  }
  
  Widget _buildStatsComparison() {
    final l10n = AppLocalizations.of(context)!;
    
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(Spacing.md),
        child: Column(
          children: [
            Text(
              l10n.baseStats,
              style: const TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
            // ...
          ],
        ),
      ),
    );
  }
  
  List<String> _getStatNames() {
    final l10n = AppLocalizations.of(context)!;
    return [
      l10n.stats.hp,
      l10n.stats.attack,
      l10n.stats.defense,
      l10n.stats.specialAttack,
      l10n.stats.specialDefense,
      l10n.stats.speed,
    ];
  }
}
```

---

### Paso 6: Integrar Idioma con PokeAPI

**6.1. Actualizar `PokemonRepository` para filtrar por idioma:**

```dart
class PokemonRepositoryImpl implements PokemonRepository {
  // ...
  
  Future<PokemonSpecies> getPokemonSpecies(String url, String languageCode) async {
    final species = await remoteDataSource.getPokemonSpecies(url);
    
    // Filtrar flavor_text_entries por idioma
    if (species.flavorTextEntries != null) {
      species.flavorTextEntries = species.flavorTextEntries!
          .where((entry) => entry.language?.name == languageCode)
          .toList();
    }
    
    // Filtrar names por idioma
    if (species.names != null) {
      final translatedName = species.names!
          .firstWhere(
            (name) => name.language?.name == languageCode,
            orElse: () => species.names!.first,
          );
      // Usar nombre traducido si existe
    }
    
    return species;
  }
}
```

**6.2. Actualizar providers para usar locale:**

```dart
final pokemonSpeciesProvider = FutureProvider.family<PokemonSpecies, String>(
  (ref, url) async {
    final locale = ref.watch(localeProvider);
    final repository = ref.watch(pokemonRepositoryProvider);
    return await repository.getPokemonSpecies(url, locale.languageCode);
  },
);
```

---

### Paso 7: Crear Pantalla de Configuración

**7.1. `lib/features/settings/presentation/screens/settings_screen.dart`:**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_gen/gen_l10n/app_localizations.dart';
import 'package:pokedex_ofd2/core/localization/locale_provider.dart';

class SettingsScreen extends ConsumerWidget {
  const SettingsScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final l10n = AppLocalizations.of(context)!;
    final currentLocale = ref.watch(localeProvider);
    
    return Scaffold(
      appBar: AppBar(
        title: Text(l10n.settings),
      ),
      body: ListView(
        children: [
          ListTile(
            leading: const Icon(Icons.language),
            title: Text(l10n.language),
            subtitle: Text(_getLanguageName(currentLocale.languageCode, l10n)),
            trailing: const Icon(Icons.chevron_right),
            onTap: () => _showLanguageDialog(context, ref, l10n),
          ),
        ],
      ),
    );
  }
  
  void _showLanguageDialog(BuildContext context, WidgetRef ref, AppLocalizations l10n) {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text(l10n.selectLanguage),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            ListTile(
              title: Text(l10n.spanish),
              leading: const Icon(Icons.check),
              onTap: () {
                ref.read(localeProvider.notifier).setLocale(const Locale('es'));
                Navigator.pop(context);
              },
            ),
            ListTile(
              title: Text(l10n.english),
              leading: const Icon(Icons.check),
              onTap: () {
                ref.read(localeProvider.notifier).setLocale(const Locale('en'));
                Navigator.pop(context);
              },
            ),
          ],
        ),
      ),
    );
  }
  
  String _getLanguageName(String code, AppLocalizations l10n) {
    switch (code) {
      case 'es':
        return l10n.spanish;
      case 'en':
        return l10n.english;
      default:
        return code;
    }
  }
}
```

---

## 📝 Checklist de Textos a Traducir

### Comparador de Pokémons ✅
- [ ] "Comparador de Pokémons" → `pokemonComparator`
- [ ] "Agregar Pokémon" → `addPokemon`
- [ ] "Compartir Comparación" → `shareComparison`
- [ ] "No hay pokémons para comparar" → `noPokemonsToCompare`
- [ ] "Estadísticas Base" → `baseStats`
- [ ] "Tipos" → `types`
- [ ] "Información Básica" → `basicInfo`
- [ ] "Tipo Principal" → `primaryType`
- [ ] "Tipo Secundario" → `secondaryType`
- [ ] "Altura" → `height`
- [ ] "Peso" → `weight`
- [ ] "Experiencia Base" → `baseExperience`
- [ ] Nombres de stats (HP, Ataque, etc.) → `stats.*`
- [ ] "Este pokémon ya está en el comparador" → `pokemonAlreadyInComparator`
- [ ] "Ya has alcanzado el límite de 4 pokémons" → `maxPokemonsReached`
- [ ] "Función de compartir próximamente" → `shareFeatureComingSoon`

### Otras Vistas
- [ ] Textos en `pokemon_details_screen.dart`
- [ ] Textos en `pokemons_screen.dart`
- [ ] Textos en `home_screen.dart`
- [ ] Textos en `favorites_screen.dart`
- [ ] Textos en `items_screen.dart`
- [ ] Textos en `berry_screen.dart`
- [ ] Mensajes de error y validación
- [ ] Tooltips y ayudas

---

## 🔄 Orden de Implementación Recomendado

### Fase 1: Configuración Base (1-2 días)
1. ✅ Agregar dependencias a `pubspec.yaml`
2. ✅ Crear `l10n.yaml`
3. ✅ Crear archivos `.arb` básicos (en, es)
4. ✅ Generar `AppLocalizations`
5. ✅ Configurar `main.dart` con localizations

### Fase 2: Provider y Servicio (1 día)
1. ✅ Crear `LocaleProvider` con Riverpod
2. ✅ Crear `LocaleService` para persistencia
3. ✅ Integrar en `main.dart`

### Fase 3: Migración de Textos (2-3 días)
1. ✅ Migrar textos del comparador
2. ✅ Migrar textos de otras vistas nuevas
3. ✅ Migrar textos de vistas existentes (gradual)

### Fase 4: Integración con API (2-3 días)
1. ✅ Actualizar repositorios para filtrar por idioma
2. ✅ Actualizar providers para usar locale
3. ✅ Probar con diferentes idiomas

### Fase 5: UI de Configuración (1 día)
1. ✅ Crear pantalla de settings
2. ✅ Agregar selector de idioma
3. ✅ Agregar ruta en `main.dart`

### Fase 6: Testing y Documentación (1-2 días)
1. ✅ Probar todos los idiomas
2. ✅ Verificar que los datos de API se muestran correctamente
3. ✅ Documentar proceso para agregar nuevos idiomas

**Tiempo Total Estimado:** 8-12 días

---

## 📚 Documentación para el Equipo

### Cómo Agregar una Nueva Cadena de Texto

1. **Agregar en `app_en.arb` (template):**
```json
{
  "newStringKey": "New String",
  "@newStringKey": {
    "description": "Description of what this string is for"
  }
}
```

2. **Traducir en `app_es.arb`:**
```json
{
  "newStringKey": "Nueva Cadena"
}
```

3. **Regenerar localizaciones:**
```bash
flutter pub get
flutter gen-l10n
```

4. **Usar en código:**
```dart
final l10n = AppLocalizations.of(context)!;
Text(l10n.newStringKey)
```

### Cómo Agregar un Nuevo Idioma

1. **Crear nuevo archivo `.arb`:**
   - Copiar `app_en.arb` a `app_fr.arb` (ejemplo: francés)
   - Cambiar `"@@locale": "en"` a `"@@locale": "fr"`
   - Traducir todos los valores

2. **Agregar a `supportedLocales` en `main.dart`:**
```dart
supportedLocales: const [
  Locale('en'),
  Locale('es'),
  Locale('fr'), // Nuevo idioma
],
```

3. **Regenerar localizaciones:**
```bash
flutter pub get
flutter gen-l10n
```

### Convenciones de Nomenclatura

- **Claves:** camelCase descriptivo
- **Ejemplos:**
  - `pokemonComparator` (no `pokemon_comparator`)
  - `addPokemon` (no `add_pokemon`)
  - `baseStats` (no `base_stats`)

- **Grupos:** Usar objetos anidados para agrupar
  - `stats.hp`, `stats.attack`, etc.

---

## ⚠️ Consideraciones Importantes

### 1. Fallback de Idioma
- Si un texto no está traducido, usar el template (inglés)
- Verificar que todos los `.arb` tengan las mismas claves

### 2. Datos de la API
- PokeAPI puede no tener todos los datos en todos los idiomas
- Implementar fallback: si no existe en el idioma seleccionado, usar inglés

### 3. Nombres de Pokémons
- Los nombres oficiales en español pueden diferir de los nombres en inglés
- Considerar usar nombres traducidos de la API cuando estén disponibles

### 4. Formato de Números y Fechas
- Usar `intl` package para formatear números según locale
- Ejemplo: `NumberFormat.currency(locale: locale.languageCode)`

### 5. RTL (Right-to-Left)
- Si se agregan idiomas RTL (árabe, hebreo), considerar soporte
- Flutter lo maneja automáticamente con `GlobalWidgetsLocalizations`

---

## 🧪 Testing

### Checklist de Testing:

- [ ] Cambiar idioma y verificar que todos los textos se actualizan
- [ ] Verificar que los datos de la API se muestran en el idioma correcto
- [ ] Probar con idiomas que no tienen todas las traducciones (fallback)
- [ ] Verificar persistencia de preferencia de idioma
- [ ] Probar cambio de idioma sin reiniciar la app
- [ ] Verificar que los números y fechas se formatean correctamente

---

## 📊 Estado Actual vs. Después

### Antes:
```dart
Text('Comparador de Pokémons')
Text('Agregar Pokémon')
Text('Este pokémon ya está en el comparador')
```

### Después:
```dart
Text(AppLocalizations.of(context)!.pokemonComparator)
Text(AppLocalizations.of(context)!.addPokemon)
Text(AppLocalizations.of(context)!.pokemonAlreadyInComparator)
```

---

## 🚀 Próximos Pasos

1. **Decidir cuándo implementar:**
   - Ahora: Implementar completo
   - Después: Usar este documento como guía

2. **Si se implementa ahora:**
   - Seguir el orden de implementación
   - Comenzar con Fase 1 y 2
   - Migrar textos gradualmente

3. **Si se implementa después:**
   - Mantener este documento actualizado
   - Agregar nuevos textos hardcodeados a la checklist
   - Implementar cuando haya tiempo disponible

---

**Última actualización:** 2026
