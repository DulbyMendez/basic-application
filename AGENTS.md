# AGENTS.md

Guía de contexto, arquitectura y plan de implementación para agentes de desarrollo que trabajen en este repositorio (**AuthRole Manager**).

> **Nota sobre el paquete:** `com.empresaxy.basicaplications` es un *placeholder* temporal. Antes de publicar o pasar a producción, se debe actualizar `namespace`, `applicationId` (en `app/build.gradle.kts`) y los paquetes en `app/src/`.

---

## Resumen del Proyecto

**AuthRole Manager** es una aplicación móvil Android nativa en **Kotlin + Jetpack Compose** orientada a:

1. **Autenticación Segura:** Flujos de registro (Register) e inicio de sesión (Login).
2. **Control de Acceso Basado en Roles (RBAC):** Definición y asignación de roles (`Admin`, `Manager`, `User`) con permisos granulares.
3. **Dashboard de Gestión de Usuarios:** Directorio centralizado con listado adaptativo, búsqueda y etiquetas (*badges*) codificadas por color según el rol.
4. **Navegación Inferior Adaptativa:** Barra de navegación inferior impulsada por estado con **Jetpack Navigation 3** y **Material 3 Adaptive**.

---

## Stack y Convenciones Técnicas

* **Lenguaje:** Kotlin `2.2.10` (Java Target `11`, KSP `2.3.5`).
* **UI:** Jetpack Compose (BOM `2024.09.00`), Material 3, Material 3 Adaptive (`1.3.+`).
* **Navegación:** Jetpack Navigation 3 (`1.0.1`).
* **Persistencia y Red (ya declarados en `gradle/libs.versions.toml`):** Room `2.7.0`, DataStore Preferences `1.1.7`, Retrofit `2.12.0`, OkHttp `4.10.0`, Moshi `1.15.2`, Kotlinx Serialization `1.9.0`.
* **SDK Android:** `minSdk = 24`, `compileSdk = 37`, `targetSdk = 37` (AGP `9.3.1`, Gradle `9.5.0`).

### Comandos útiles
```bash
# Compilar APK de debug
./gradlew assembleDebug

# Ejecutar pruebas unitarias locales
./gradlew testDebugUnitTest
```

---

## Plan de Implementación (Roadmap)

### 1. AuthSetup (Estado: `IN_PROGRESS`)
Configurar dependencias de autenticación (Firebase Auth o backend propio) e implementar las pantallas de Login y Registro en Compose.
* **Criterios de aceptación:**
  * Proveedor de autenticación integrado y configurado.
  * Pantallas de Login y Register implementadas en Compose.
  * Flujo de registro e inicio de sesión funcional.

### 2. UserManagement (Estado: `PENDING`)
Implementar modelos de datos RBAC y el Dashboard de Gestión de Usuarios.
* **Criterios de aceptación:**
  * Modelos de datos RBAC definidos (`Admin`, `Manager`, `User`).
  * Dashboard con lista adaptativa y búsqueda implementado.
  * Badges codificados por color visibles por cada usuario según su rol.

### 3. NavigationIntegration (Estado: `PENDING`)
Integrar Jetpack Navigation 3 con una barra de navegación inferior (`Bottom Navigation`) impulsada por estado.
* **Criterios de aceptación:**
  * Configuración de Navigation 3 implementada.
  * Barra inferior alternando entre Dashboard y Gestión de Usuarios.
  * El estado de autenticación protege el acceso al Dashboard.

### 4. RunVerify (Estado: `PENDING`)
Compilación y verificación final de estabilidad, navegación y pruebas.
* **Criterios de aceptación:**
  * La app compila y ejecuta sin errores.
  * No hay cierres inesperados durante autenticación o navegación.
  * Todas las pruebas unitarias e instrumentadas pasan.
