# SMTP — Sistema de Monitoreo del Transporte Paceño

Aplicación móvil Android desarrollada bajo la metodología **DevOps** para el seguimiento en tiempo real de unidades del transporte público tradicional en **La Paz, Bolivia** (minibuses, micros y trufis), consulta de rutas y horarios estimados de llegada (ETA), reporte de incidentes, supervisión municipal y administración del sistema[cite: 1].

## Perfiles y funcionalidades principales

* **Pasajero:** visualización de unidades activas en tiempo real sobre el mapa de La Paz, rutas por calles (con ruta recomendada resaltada), búsqueda por origen y destino, paradas ordenadas, tarifa oficial, ETA, ficha de la unidad, reporte de incidentes (con soporte sin conexión y cola automática al reconectar) e historial de reportes[cite: 1].
* **Chofer:** visualización de la unidad asignada, inicio y fin de recorrido mediante servicio en primer plano con modos de GPS (**Eco** cada 15 s, **Normal** cada 5 s y **Preciso** cada 3 s), notificación persistente con acción de detener y mapa con seguimiento de la unidad[cite: 1].
* **Alcaldía:** supervisión en mapa con filtro por línea, registro de unidades y rutas oficiales, gestión de reportes ciudadanos (con nota obligatoria al resolver), registro y control de infracciones y estadísticas operativas[cite: 1].
* **Administrador:** gestión de cuentas de usuario, asignación de roles y suspensión inmediata de sesiones activas, asignación de unidades a choferes, edición y eliminación controlada de rutas y unidades, indicadores de estado y registro de eventos/auditoría[cite: 1].

## Arquitectura y stack tecnológico

El proyecto sigue una arquitectura **MVVM** con patrón **Repository**, inyección de dependencias con **Koin** y una capa de **Dominio** con reglas de negocio puras probables sin emulador[cite: 1].

* **Lenguaje y UI:** Kotlin 2.4, Jetpack Compose (BOM 2026.02), Material 3, Navigation Compose 2.8 (`minSdk 24`, `compileSdk 37`)[cite: 1].
* **Arquitectura y asincronía:** `ViewModel`, `StateFlow`, corrutinas y Koin 4.1[cite: 1].
* **Backend y monitoreo:** Firebase (BoM 35.2) con Authentication, Cloud Firestore, Crashlytics y Analytics[cite: 1].
* **Mapas, rutas y ubicación:** OSMDroid 6.1.20, OSMBonusPack 6.9.0 (OSRM), teselas MapTiler Dark y Google Play Services Location (`FusedLocationProvider`)[cite: 1].
* **Pruebas y CI/CD:** JUnit 4.13 (80 pruebas unitarias en 20 clases), Gradle 9.6 / AGP 9.5 y GitHub Actions[cite: 1].

## Estructura del repositorio

```text
SMTPmonitoreo/
├── .github/workflows/
│   ├── android-ci.yml          # Compila y ejecuta pruebas unitarias en PRs y develop
│   └── release.yml             # Genera el APK firmado al publicar etiquetas v*
├── app/
│   ├── build.gradle.kts        # BuildConfig (DEMO_MODE, MAPTILER_KEY) y firma de release
│   ├── google-services.json
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── keepRules/rules.keep
│       │   ├── res/
│       │   └── java/com/example/smtpmonitoreo/
│       │       ├── SmtpApp.kt, MainActivity.kt
│       │       ├── di/         # Koin (AppModule)
│       │       ├── domain/     # Reglas de negocio puras
│       │       ├── data/       # model, repository, tracking, routing, network, monitoring, demo
│       │       └── ui/         # auth, components, dashboard, map, navigation, theme
│       ├── test/               # Pruebas unitarias (JUnit)
│       └── androidTest/        # Pruebas instrumentadas
├── gradle/libs.versions.toml
├── build.gradle.kts, settings.gradle.kts
├── local.properties            # Local (no versionado): MAPTILER_KEY
└── keystore.properties         # Local (no versionado): firma de lanzamiento
```[cite: 1]

## Configuración local

1. Clona el repositorio y abre el proyecto en **Android Studio**[cite: 1].
2. Coloca tu archivo `google-services.json` en `app/`[cite: 1].
3. Crea o edita `local.properties` en la raíz del proyecto y agrega tu clave de MapTiler:

```properties
MAPTILER_KEY=tu_clave_de_maptiler
```[cite: 1]

4. Para compilaciones de lanzamiento (`release`) locales, configura `keystore.properties` (excluido por `.gitignore` junto con `local.properties` y archivos `.jks`)[cite: 1].
5. Ejecuta las pruebas unitarias desde consola o Android Studio:

```bash
./gradlew testDebugUnitTest
```[cite: 1]

## Flujo DevOps y versiones

* **Git Flow:** ramas protegidas `main` (liberaciones) y `develop` (integración), con ramas cortas `feature/*`, `fix/*`, `chore/*`, `refactor/*` y `hotfix/*`[cite: 1].
* **Cronograma:** 6 sprints del **19 de octubre al 28 de noviembre de 2026**, con **13 versiones** integradas (`v1.1` a `v2.4`) y **6 liberaciones** en `main` (`v1.3`, `v1.6`, `v1.8`, `v2.1`, `v2.3` y `v2.4`)[cite: 1].
* **CI/CD:** cada Pull Request ejecuta compilación y pruebas automáticas en GitHub Actions; las etiquetas `v*` disparan la compilación del APK firmado (`release.yml`) y su publicación en GitHub Releases[cite: 1].

## Equipo de desarrollo

* **Israel Fernando Pérez Ramírez** — Líder y planificación (`Planificar`, `Liberar`)[cite: 1]
* **Luis Ernesto Barrionuevo Aparicio** — Desarrollador Android: pasajero, chofer y mapa (`Codificar`)[cite: 1]
* **Franck Coddy Casas Quisbert** — Desarrollador Android: alcaldía y administrador (`Codificar`)[cite: 1]
* **Laura Valeria Mamani Cerezo** — DevOps y backend (`Construir`, `Desplegar`, `Operar`)[cite: 1]
* **Jose Luis Quispe Callisaya** — QA y monitoreo (`Probar`, `Monitorear`)[cite: 1]

## Contexto académico

Proyecto desarrollado para la materia **Sistemas Móviles II** de la **Carrera de Informática** en la **Universidad Mayor de San Andrés (UMSA)**, bajo la guía del Dr. Juan Marcos Miranda Nina Ph.D[cite: 1].
