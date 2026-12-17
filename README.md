# Pokédex Móvil — Material 3 y Material You

Práctica de Interfaces Móviles para una aplicación Pokédex en Android Studio utilizando Kotlin y Jetpack Compose, aplicando Material 3, Material You, arquitectura MVVM + Repository, filtrado reactivo por búsqueda y tipo elemental, y caché local con expiración (TTL).

---

## 1. Investigación y Arquitectura

### 1.1 Requerimientos funcionales y de interfaz
Catálogo y presentación visual: Visualización en cuadrícula de tarjetas (`#001` Bulbasaur, `#004` Charmander, `#007` Squirtle, `#025` Pikachu, etc.) con número, nombre, tipos y estados claros de carga, error o sin resultados.
Sistema de diseño adaptable: Soporte a temas claro y oscuro, colores dinámicos Material You (`dynamicLightColorScheme` / `dynamicDarkColorScheme` en Android 12+ / `API 31+`) y esquema de respaldo de alto contraste.
Búsqueda y filtrado: Barra de búsqueda reactiva por nombre o número de Pokédex (con o sin `#` o ceros iniciales) y selector desplegable (`Spinner` / `ExposedDropdownMenu`) llenado dinámicamente con los tipos elementales disponibles.
Caché local y sincronización: Estrategia Cache-First con TTL para mostrar datos locales de inmediato, soportar consulta sin conexión y refrescar contra el servidor solo cuando se solicita o caduca la vigencia.

### 1.2 Arquitectura en capas (MVVM + Repository)

```text
+-------------------------------------------------------------------+
|                        CAPA DE PRESENTACIÓN                       |
|   MainActivity -> PokedexScreen -> SearchAndTypeFilterBar / Grid  |
|                (Jetpack Compose + Material 3 / Material You)      |
+---------------------------------+---------------------------------+
                                  | StateFlow<PokedexUiState>
                                  v
+-------------------------------------------------------------------+
|                         CAPA DE ESTADO                            |
|                        PokedexViewModel                           |
|   - Filtrado por nombre o #ID normalizado                         |
|   - Llenado dinámico del selector de tipos sin duplicados         |
+---------------------------------+---------------------------------+
                                  | Suspend / Flow
                                  v
+-------------------------------------------------------------------+
|                          CAPA DE DATOS                            |
|                       PokemonRepository                           |
|        +------------------------+------------------------+        |
|        v                                                 v        |
|  PokemonCacheStore                                PokeApiService  |
|  (Caché local + TTL)                             (API Remota)     |
+-------------------------------------------------------------------+
```

### 1.3 Estructura de archivos del proyecto

```text
app/src/main/java/com/luis/pokedexm3/
├── MainActivity.kt
├── data/
│   ├── cache/
│   │   └── PokemonCacheStore.kt
│   ├── model/
│   │   └── PokemonItem.kt
│   └── repository/
│       └── PokemonRepository.kt
├── viewmodel/
│   └── PokedexViewModel.kt
└── ui/
    ├── components/
    │   └── SearchAndTypeFilterBar.kt
    ├── screens/
    │   └── PokedexScreen.kt
    └── theme/
        └── Theme.kt
```

---

## 2. Bocetos, Wireframes y Mockups

| Boceto (Sketch) | Esquema Estructural (Wireframe) | Maquetado Visual (Mockup M3) |
| :---: | :---: | :---: |
| ![Boceto Pokédex](docs/design/01-sketch-pokedex.png) | ![Wireframe Pokédex](docs/design/02-wireframe-pokedex.png) | ![Mockup Material 3](docs/design/03-mockup-material3.png) |

Boceto (Sketch): Definición inicial de cabecera, campo de búsqueda, selector desplegable y cuadrícula de dos columnas.
Wireframe: Estructura en escala de grises para validar proporciones, márgenes y jerarquía antes del color.
Mockup (Material 3 y Material You): Aplicación de superficies elevadas, esquinas redondeadas y paleta dinámica adaptable.

---

## 3. Tres Propuestas de Mejora Resueltas

### 3.1 Mejora a la Interfaz (Material 3, Material You y Estados de UI)
Problema: Los esquemas fijos no aprovechan la paleta del sistema en Android 12+ y las búsquedas sin coincidencias carecen de acciones rápidas.
Solución: Integración de `dynamicLightColorScheme` y `dynamicDarkColorScheme` en `API 31+` con respaldo de alto contraste, conmutador de tema claro/oscuro, indicador de origen (`Caché local` / `Servidor actualizado`) y estado vacío con botón para restablecer filtros.

### 3.2 Filtrado de Búsquedas y Llenado Dinámico del Spinner
Problema: Las búsquedas literales dificultan encontrar Pokémon por nombre parcial o número (`25`, `025`, `#025`), y las opciones del selector pueden repetirse o desfasarse respecto a los datos cargados.
Solución: Normalización de texto (`trim().lowercase().removePrefix("#")`), coincidencia por nombre o ID numérico y llenado automático del selector (`ExposedDropdownMenu`) con `"Todos"` seguido de los tipos únicos y ordenados alfabéticamente del catálogo.

### 3.3 Caché Local y Actualización Controlada desde el Servidor
Problema: Consultar la red en cada apertura o cambio de estado genera esperas innecesarias y deja la interfaz sin datos si falla la conexión.
Solución: Implementación de `PokemonCacheStore` con tiempo de vida (`TTL`) y `PokemonRepository` bajo estrategia Cache-First: sirve primero la caché vigente, actualiza desde el servidor al forzar sincronización o expirar el `TTL`, y mantiene la última caché conocida como respaldo ante errores.

---

## 4. Código Fuente Completo (Android Studio — Kotlin / Compose)

### `PokemonItem.kt`
```kotlin
package com.luis.pokedexm3.data.model

data class PokemonItem(
    val id: Int,
    val name: String,
    val types: List<String>,
    val hp: Int,
    val attack: Int,
    val defense: Int,
    val imageUrl: String
) {
    val formattedId: String
        get() = "#${id.toString().padStart(3, '0')}"
}
```

### `PokemonCacheStore.kt`
```kotlin
package com.luis.pokedexm3.data.cache

import com.luis.pokedexm3.data.model.PokemonItem

class PokemonCacheStore(
    private val ttlMillis: Long = 15 * 60 * 1000L
) {
    private var cachedItems: List<PokemonItem> = emptyList()
    private var lastUpdatedMillis: Long = 0L

    fun getValidCache(nowMillis: Long = System.currentTimeMillis()): List<PokemonItem>? {
        if (cachedItems.isEmpty()) return null
        val isExpired = (nowMillis - lastUpdatedMillis) > ttlMillis
        return if (isExpired) null else cachedItems
    }

    fun getLastKnownCache(): List<PokemonItem> = cachedItems

    fun getLastSyncTimestamp(): Long = lastUpdatedMillis

    fun save(items: List<PokemonItem>, nowMillis: Long = System.currentTimeMillis()) {
        cachedItems = items
        lastUpdatedMillis = nowMillis
    }
}
```

### `PokemonRepository.kt`
```kotlin
package com.luis.pokedexm3.data.repository

import com.luis.pokedexm3.data.cache.PokemonCacheStore
import com.luis.pokedexm3.data.model.PokemonItem

data class SyncResult(
    val items: List<PokemonItem>,
    val fromCache: Boolean,
    val lastUpdatedMillis: Long
)

class PokemonRepository(
    private val cacheStore: PokemonCacheStore,
    private val remoteFetcher: suspend () -> List<PokemonItem>
) {
    suspend fun getPokemonList(forceRefresh: Boolean = false): SyncResult {
        val now = System.currentTimeMillis()
        if (!forceRefresh) {
            cacheStore.getValidCache(now)?.let { validData ->
                return SyncResult(
                    items = validData,
                    fromCache = true,
                    lastUpdatedMillis = cacheStore.getLastSyncTimestamp()
                )
            }
        }

        return try {
            val freshData = remoteFetcher()
            cacheStore.save(freshData, now)
            SyncResult(
                items = freshData,
                fromCache = false,
                lastUpdatedMillis = now
            )
        } catch (e: Exception) {
            val fallback = cacheStore.getLastKnownCache()
            if (fallback.isNotEmpty()) {
                SyncResult(
                    items = fallback,
                    fromCache = true,
                    lastUpdatedMillis = cacheStore.getLastSyncTimestamp()
                )
            } else {
                throw e
            }
        }
    }
}
```

### `PokedexViewModel.kt`
```kotlin
package com.luis.pokedexm3.viewmodel

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.luis.pokedexm3.data.model.PokemonItem
import com.luis.pokedexm3.data.repository.PokemonRepository
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch

data class PokedexUiState(
    val isLoading: Boolean = false,
    val allItems: List<PokemonItem> = emptyList(),
    val filteredItems: List<PokemonItem> = emptyList(),
    val availableTypes: List<String> = listOf("Todos"),
    val searchQuery: String = "",
    val selectedType: String = "Todos",
    val isFromCache: Boolean = false,
    val lastSyncMillis: Long = 0L,
    val errorMessage: String? = null
)

class PokedexViewModel(
    private val repository: PokemonRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(PokedexUiState())
    val uiState: StateFlow<PokedexUiState> = _uiState.asStateFlow()

    init {
        loadPokedex(forceRefresh = false)
    }

    fun loadPokedex(forceRefresh: Boolean) {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, errorMessage = null) }
            try {
                val result = repository.getPokemonList(forceRefresh = forceRefresh)
                val dynamicTypes = buildList {
                    add("Todos")
                    addAll(
                        result.items
                            .flatMap { it.types }
                            .map { it.trim() }
                            .filter { it.isNotEmpty() }
                            .distinct()
                            .sorted()
                    )
                }
                _uiState.update { state ->
                    val validSelectedType = if (state.selectedType in dynamicTypes) {
                        state.selectedType
                    } else {
                        "Todos"
                    }
                    state.copy(
                        isLoading = false,
                        allItems = result.items,
                        availableTypes = dynamicTypes,
                        selectedType = validSelectedType,
                        filteredItems = applyFilters(
                            items = result.items,
                            query = state.searchQuery,
                            selectedType = validSelectedType
                        ),
                        isFromCache = result.fromCache,
                        lastSyncMillis = result.lastUpdatedMillis
                    )
                }
            } catch (e: Exception) {
                _uiState.update {
                    it.copy(
                        isLoading = false,
                        errorMessage = "No se pudieron cargar los datos. Verifica tu conexión."
                    )
                }
            }
        }
    }

    fun onSearchQueryChanged(newQuery: String) {
        _uiState.update { state ->
            state.copy(
                searchQuery = newQuery,
                filteredItems = applyFilters(state.allItems, newQuery, state.selectedType)
            )
        }
    }

    fun onTypeSelected(type: String) {
        _uiState.update { state ->
            state.copy(
                selectedType = type,
                filteredItems = applyFilters(state.allItems, state.searchQuery, type)
            )
        }
    }

    fun clearFilters() {
        _uiState.update { state ->
            state.copy(
                searchQuery = "",
                selectedType = "Todos",
                filteredItems = state.allItems
            )
        }
    }

    private fun applyFilters(
        items: List<PokemonItem>,
        query: String,
        selectedType: String
    ): List<PokemonItem> {
        val cleanQuery = query.trim().lowercase().removePrefix("#")
        val numericQuery = cleanQuery.toIntOrNull()

        return items.filter { pokemon ->
            val matchesType = selectedType == "Todos" ||
                pokemon.types.any { it.equals(selectedType, ignoreCase = true) }

            val matchesQuery = cleanQuery.isEmpty() ||
                pokemon.name.lowercase().contains(cleanQuery) ||
                pokemon.formattedId.lowercase().contains(cleanQuery) ||
                (numericQuery != null && pokemon.id == numericQuery)

            matchesType && matchesQuery
        }
    }
}
```

### `Theme.kt`
```kotlin
package com.luis.pokedexm3.ui.theme

import android.os.Build
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.dynamicDarkColorScheme
import androidx.compose.material3.dynamicLightColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext

private val FallbackLightColors = lightColorScheme(
    primary = Color(0xFF006D3B),
    onPrimary = Color(0xFFFFFFFF),
    primaryContainer = Color(0xFF96F7B8),
    onPrimaryContainer = Color(0xFF00210E),
    background = Color(0xFFFAFAFA),
    onBackground = Color(0xFF111111),
    surface = Color(0xFFFFFFFF),
    onSurface = Color(0xFF111111)
)

private val FallbackDarkColors = darkColorScheme(
    primary = Color(0xFF79DA9E),
    onPrimary = Color(0xFF00391C),
    primaryContainer = Color(0xFF00522B),
    onPrimaryContainer = Color(0xFF96F7B8),
    background = Color(0xFF0D0F0E),
    onBackground = Color(0xFFF2F5F3),
    surface = Color(0xFF141816),
    onSurface = Color(0xFFF2F5F3)
)

@Composable
fun PokedexM3Theme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val context = LocalContext.current
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> FallbackDarkColors
        else -> FallbackLightColors
    }

    MaterialTheme(
        colorScheme = colorScheme,
        content = content
    )
}
```

### `SearchAndTypeFilterBar.kt`
```kotlin
package com.luis.pokedexm3.ui.components

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.DropdownMenuItem
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.ExposedDropdownMenuBox
import androidx.compose.material3.ExposedDropdownMenuDefaults
import androidx.compose.material3.MenuAnchorType
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SearchAndTypeFilterBar(
    query: String,
    onQueryChange: (String) -> Unit,
    types: List<String>,
    selectedType: String,
    onTypeSelected: (String) -> Unit,
    onClearFilters: () -> Unit,
    modifier: Modifier = Modifier
) {
    var expanded by remember { mutableStateOf(false) }

    Column(
        modifier = modifier
            .fillMaxWidth()
            .padding(horizontal = 16.dp, vertical = 8.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        OutlinedTextField(
            value = query,
            onValueChange = onQueryChange,
            modifier = Modifier.fillMaxWidth(),
            singleLine = true,
            shape = RoundedCornerShape(28.dp),
            label = { Text("Buscar por nombre o #ID") }
        )

        Row(
            modifier = Modifier.fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            ExposedDropdownMenuBox(
                expanded = expanded,
                onExpandedChange = { expanded = !expanded },
                modifier = Modifier.weight(1f)
            ) {
                OutlinedTextField(
                    value = selectedType,
                    onValueChange = {},
                    readOnly = true,
                    label = { Text("Tipo elemental") },
                    trailingIcon = {
                        ExposedDropdownMenuDefaults.TrailingIcon(expanded = expanded)
                    },
                    modifier = Modifier
                        .menuAnchor(MenuAnchorType.PrimaryNotEditable, enabled = true)
                        .fillMaxWidth()
                )
                ExposedDropdownMenu(
                    expanded = expanded,
                    onDismissRequest = { expanded = false }
                ) {
                    types.forEach { option ->
                        DropdownMenuItem(
                            text = { Text(option) },
                            onClick = {
                                onTypeSelected(option)
                                expanded = false
                            }
                        )
                    }
                }
            }

            TextButton(onClick = onClearFilters) {
                Text("Limpiar")
            }
        }
    }
}
```

### `PokedexScreen.kt`
```kotlin
package com.luis.pokedexm3.ui.screens

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.grid.GridCells
import androidx.compose.foundation.lazy.grid.LazyVerticalGrid
import androidx.compose.foundation.lazy.grid.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Button
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.ElevatedCard
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.SuggestionChip
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import com.luis.pokedexm3.data.model.PokemonItem
import com.luis.pokedexm3.ui.components.SearchAndTypeFilterBar
import com.luis.pokedexm3.viewmodel.PokedexViewModel

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun PokedexScreen(
    viewModel: PokedexViewModel,
    onToggleTheme: () -> Unit
) {
    val state by viewModel.uiState.collectAsState()

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Pokédex") },
                actions = {
                    TextButton(onClick = { viewModel.loadPokedex(forceRefresh = true) }) {
                        Text("Sincronizar")
                    }
                    TextButton(onClick = onToggleTheme) {
                        Text("Tema")
                    }
                }
            )
        }
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
        ) {
            SearchAndTypeFilterBar(
                query = state.searchQuery,
                onQueryChange = viewModel::onSearchQueryChanged,
                types = state.availableTypes,
                selectedType = state.selectedType,
                onTypeSelected = viewModel::onTypeSelected,
                onClearFilters = viewModel::clearFilters
            )

            val sourceLabel = if (state.isFromCache) "Origen: Caché local" else "Origen: Servidor actualizado"
            Text(
                text = "$sourceLabel • Resultados: ${state.filteredItems.size}",
                style = MaterialTheme.typography.labelMedium,
                color = MaterialTheme.colorScheme.onSurfaceVariant,
                modifier = Modifier.padding(horizontal = 16.dp, vertical = 4.dp)
            )

            when {
                state.isLoading -> {
                    Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                        CircularProgressIndicator()
                    }
                }
                state.errorMessage != null -> {
                    Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                        Column(horizontalAlignment = Alignment.CenterHorizontally) {
                            Text(state.errorMessage ?: "Error desconocido")
                            Button(onClick = { viewModel.loadPokedex(forceRefresh = true) }) {
                                Text("Reintentar")
                            }
                        }
                    }
                }
                state.filteredItems.isEmpty() -> {
                    Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                        Column(horizontalAlignment = Alignment.CenterHorizontally) {
                            Text("No se encontraron Pokémon con esos filtros")
                            Button(onClick = viewModel::clearFilters) {
                                Text("Restablecer filtros")
                            }
                        }
                    }
                }
                else -> {
                    LazyVerticalGrid(
                        columns = GridCells.Fixed(2),
                        contentPadding = PaddingValues(16.dp),
                        horizontalArrangement = Arrangement.spacedBy(12.dp),
                        verticalArrangement = Arrangement.spacedBy(12.dp),
                        modifier = Modifier.fillMaxSize()
                    ) {
                        items(state.filteredItems, key = { it.id }) { pokemon ->
                            PokemonGridCard(pokemon = pokemon)
                        }
                    }
                }
            }
        }
    }
}

@Composable
private fun PokemonGridCard(pokemon: PokemonItem) {
    ElevatedCard(
        shape = RoundedCornerShape(16.dp),
        colors = CardDefaults.elevatedCardColors(
            containerColor = MaterialTheme.colorScheme.surfaceContainerLow
        ),
        modifier = Modifier.fillMaxWidth()
    ) {
        Column(
            modifier = Modifier.padding(12.dp),
            verticalArrangement = Arrangement.spacedBy(6.dp)
        ) {
            Text(
                text = pokemon.formattedId,
                style = MaterialTheme.typography.labelSmall,
                color = MaterialTheme.colorScheme.primary
            )
            Text(
                text = pokemon.name,
                style = MaterialTheme.typography.titleMedium,
                fontWeight = FontWeight.SemiBold
            )
            pokemon.types.forEach { type ->
                SuggestionChip(
                    onClick = {},
                    label = { Text(type) }
                )
            }
        }
    }
}
```

### `MainActivity.kt`
```kotlin
package com.luis.pokedexm3

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import com.luis.pokedexm3.data.cache.PokemonCacheStore
import com.luis.pokedexm3.data.model.PokemonItem
import com.luis.pokedexm3.data.repository.PokemonRepository
import com.luis.pokedexm3.ui.screens.PokedexScreen
import com.luis.pokedexm3.ui.theme.PokedexM3Theme
import com.luis.pokedexm3.viewmodel.PokedexViewModel

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val samplePokemon = listOf(
            PokemonItem(1, "Bulbasaur", listOf("Planta", "Veneno"), 45, 49, 49, ""),
            PokemonItem(4, "Charmander", listOf("Fuego"), 39, 52, 43, ""),
            PokemonItem(7, "Squirtle", listOf("Agua"), 44, 48, 65, ""),
            PokemonItem(25, "Pikachu", listOf("Eléctrico"), 35, 55, 40, "")
        )

        val repository = PokemonRepository(
            cacheStore = PokemonCacheStore(),
            remoteFetcher = { samplePokemon }
        )
        val viewModel = PokedexViewModel(repository = repository)

        setContent {
            var darkTheme by remember { mutableStateOf(false) }

            PokedexM3Theme(darkTheme = darkTheme, dynamicColor = true) {
                PokedexScreen(
                    viewModel = viewModel,
                    onToggleTheme = { darkTheme = !darkTheme }
                )
            }
        }
    }
}
```

---

## 5. Vistas de Emulador / Dispositivo Real

| Modo Claro (Material You) | Filtro por Tipo (Spinner) | Modo Oscuro y Caché Local |
| :---: | :---: | :---: |
| ![Modo Claro](docs/screenshots/01-emulator-light.png) | ![Filtro Tipo](docs/screenshots/02-emulator-filter.png) | ![Modo Oscuro](docs/screenshots/03-emulator-dark.png) |

---
