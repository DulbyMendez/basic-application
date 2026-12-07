# BasicAplications — AuthRole Manager (Android)

Proyecto base nativo para **Android** desarrollado en **Kotlin** y **Jetpack Compose**, diseñado para implementar **AuthRole Manager**: una aplicación móvil de autenticación, control de acceso basado en roles (RBAC) y gestión de usuarios con interfaz adaptativa Material 3.

> **Estado actual:** Configuración inicial (andamiaje y catálogo completo de dependencias configurados; pantallas de negocio pendientes de implementación).
>
> **Nota importante:** El paquete actual (`com.empresaxy.basicaplications`) es un *placeholder* temporal. Se debe actualizar `namespace`, `applicationId` (en `app/build.gradle.kts`) y la estructura de paquetes antes de publicar o pasar a producción.

---

## De qué trata el proyecto

De acuerdo con la planificación del proyecto (`AuthRole Manager`), el objetivo funcional abarca cuatro módulos principales:

1. **Autenticación Segura:** Flujos de inicio de sesión (Login) y registro de usuarios (Register).
2. **Control de Acceso Basado en Roles (RBAC):** Definición y asignación de roles (`Admin`, `Manager`, `User`) con permisos granulares e indicadores visuales por nivel de acceso.
3. **Panel de Gestión de Usuarios (Dashboard):** Directorio centralizado con búsqueda y tarjetas adaptativas para consultar perfiles y auditar niveles de acceso.
4. **Navegación Inferior Adaptativa:** Barra de navegación persistente impulsada por estado con **Jetpack Navigation 3** y **Material 3 Adaptive**.

Adicionalmente, el módulo `:app` ya cuenta con dependencias preconfiguradas para persistencia local (**Room** y **DataStore**), consumo de APIs REST (**Retrofit + OkHttp + Moshi**), carga de imágenes (**Coil**), cámara (**CameraX**) y ubicación (**Play Services Location**).

---

## Stack Tecnológico Verificado

| Categoría | Tecnología / Librería | Versión / Detalle |
| :--- | :--- | :--- |
| **Lenguaje** | Kotlin | `2.2.10` (KSP `2.3.5`, Java Target `11`) |
| **Build System** | Android Gradle Plugin (AGP) / Gradle | AGP `9.3.1` / Gradle Wrapper `9.5.0` |
| **SDK Android** | `minSdk` / `targetSdk` / `compileSdk` | `24` (Android 7.0) / `37` / `37` |
| **UI & Diseño** | Jetpack Compose + Material 3 + Adaptive | Compose BOM `2024.09.00`, Adaptive `1.3.+` |
| **Navegación** | Jetpack Navigation 3 | `1.0.1` (`navigation3-ui`, `navigation3-runtime`) |
| **Persistencia Local** | Room Database & DataStore Preferences | Room `2.7.0`, DataStore `1.1.7` |
| **Red & Serialización** | Retrofit 2, OkHttp 3, Moshi, Kotlinx Serialization | Retrofit `2.12.0`, OkHttp `4.10.0`, Moshi `1.15.2` |
| **Multimedia & Hardware** | Coil Compose, CameraX, Play Services Location, Accompanist Permissions | Coil `2.7.0`, CameraX `1.5.0`, Location `21.3.0` |
| **Asincronía & Testing** | Kotlin Coroutines, JUnit 4, Espresso, Compose UI Test | Coroutines `1.10.2` |

---

## Estructura del Proyecto

```text
BasicAplications/
├── app/
│   ├── build.gradle.kts                 # Configuración del módulo :app y dependencias
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml      # Manifiesto (permiso INTERNET y MainActivity)
│       │   ├── java/com/empresaxy/basicaplications/
│       │   │   ├── MainActivity.kt      # Punto de entrada actual con Jetpack Compose
│       │   │   └── ui/theme/            # Tema Material 3 (Color.kt, Theme.kt, Type.kt)
│       │   └── res/                     # Recursos XML, drawables e íconos mipmap
│       ├── test/                        # Pruebas unitarias locales (JVM)
│       └── androidTest/                 # Pruebas instrumentadas de UI (Compose / Espresso)
├── gradle/
│   ├── libs.versions.toml               # Catálogo centralizado de versiones (Version Catalog)
│   ├── gradle-daemon-jvm.properties     # Configuración de JVM Toolchain (JDK 25 para el daemon)
│   └── wrapper/                         # Gradle Wrapper (v9.5.0)
├── build.gradle.kts                     # Plugins raíz (AGP, Compose, KSP, Serialization)
├── settings.gradle.kts                  # Repositorios y definición de módulos
└── gradle.properties                    # Propiedades de JVM y Configuration Cache
```

---

## Requisitos Previos

1. **Android Studio** (versión reciente compatible con **AGP 9.3.1** y **Android SDK 37**).
2. **Android SDK Platform 37** instalado desde el *SDK Manager*.
3. **JDK / Gradle Toolchain:** El proyecto incluye `foojay-resolver-convention` y `gradle-daemon-jvm.properties` (Toolchain `25`), por lo que Gradle descargará automáticamente el JDK requerido si no está presente localmente.

---

## Cómo Configurar y Ejecutar

### 1. Abrir en Android Studio
1. Abre **Android Studio** y selecciona **Open**.
2. Selecciona la carpeta raíz `BasicAplications`.
3. Espera a que Android Studio genere `local.properties` automáticamente y complete el **Gradle Sync**.
4. Selecciona un emulador o dispositivo físico (Android 7.0 / API 24 o superior) y presiona **Run (`▶`)**.

### 2. Compilar desde la Terminal

En **macOS / Linux**:
```bash
# Dar permisos de ejecución al wrapper (solo la primera vez)
chmod +x gradlew

# Compilar el APK de desarrollo (debug)
./gradlew assembleDebug

# Ejecutar pruebas unitarias
./gradlew testDebugUnitTest
```

En **Windows (PowerShell)**:
```powershell
.\gradlew.bat assembleDebug
.\gradlew.bat testDebugUnitTest
```

El APK generado quedará disponible en:
`app/build/outputs/apk/debug/app-debug.apk`

---

## Hoja de Ruta (Próximos Pasos)

- [ ] **Autenticación:** Integrar proveedor de autenticación (ej. Firebase Auth o API propia con Retrofit) y construir las pantallas de *Login* y *Registro* en Compose.
- [ ] **Modelos RBAC y Persistencia:** Definir entidades de usuario, roles (`Admin`, `Manager`, `User`) y permisos.
- [ ] **Dashboard de Usuarios:** Implementar listado adaptativo con búsqueda y etiquetas (badges) codificadas por color según rol.
- [ ] **Navegación Principal:** Conectar `MainActivity` con **Jetpack Navigation 3** y barra inferior (`Bottom Navigation`) protegida por estado de sesión.
