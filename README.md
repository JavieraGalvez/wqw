# AppMovil-Electromechanics

**Sistema Móvil de Registro de Jornada y Seguimiento de Tareas de Mantención (MVP) — Electromechanics Ingeniería SpA**

* **Repositorio:** https://github.com/JavieraGalvez/AppMovil-Electromechanics.git
* **Tablero Ágil:** https://trello.com/invite/b/6ac69958f1d4046e691fc2c6/ATTI3c9b30e805669fa6aebfe483425e1789B598AF6E/app-movil-electromechanics
* **Estado del proyecto:** MVP completado y consolidado para cierre y defensa técnica (diciembre de 2026).

> **Alcance, entorno de prueba y anonimización:** Este proyecto corresponde a un Producto Mínimo Viable (MVP) desarrollado con fines académicos y demostrativos en un entorno de prueba/simulación (sin despliegue comercial productivo). Todos los usuarios, nombres, RUTs, direcciones, credenciales, coordenadas y registros presentes en el código, capturas o demostraciones corresponden exclusivamente a **datos ficticios de prueba**.

---

## Descripción del Proyecto

Aplicación móvil nativa Android desarrollada para **ELECTROMECHANICS INGENIERÍA SpA** en la asignatura **DSY1105**. Centraliza y ordena el flujo de mantención industrial en terreno, permitiendo operar según perfil (técnico o supervisor), registrar jornadas con ubicación y dirección, consultar y actualizar órdenes de trabajo, completar actividades y adjuntar evidencia fotográfica, reduciendo la dependencia de planillas o registros manuales en papel.

---

## Integrantes del Equipo

* **Marcelo Fernández**
* **Javiera Gálvez**

---

## Funcionalidades Principales

* **Autenticación y Gestión de Sesión:** Flujos de inicio de sesión y registro con validación de datos de prueba, manejo de sesión local y navegación diferenciada según rol operativo o supervisión.
* **Control de Jornada y Geolocalización (GPS):** Registro de entrada y salida de jornada con marca de tiempo, captura de coordenadas GPS y obtención de dirección de referencia (`ObtenerDireccion.kt`).
* **Gestión de Órdenes de Trabajo:** Consulta, creación/asignación, seguimiento y actualización de estados de órdenes de mantención para los perfiles de supervisión y operación en terreno.
* **Registro de Actividades y Evidencia Visual:** Formularios estructurados de avance técnico, observaciones/repuestos y captura o selección de evidencia fotográfica mediante cámara/recursos nativos del dispositivo.
* **Persistencia Local y Consumo Remoto:** Persistencia local con **Room / SQLite** (`Myapp_database.db`) para soporte offline/sesión, integrada con **Retrofit** para el consumo de servicios REST en entorno de prueba.

---

## Herramientas y Tecnologías

* **Lenguaje:** Kotlin
* **Entorno de Desarrollo:** Android Studio
* **Interfaz de Usuario:** Jetpack Compose y Material Design 3
* **Arquitectura:** MVVM (*Model-View-ViewModel*)
* **Persistencia Local:** Room / SQLite (`Myapp_database.db`)
* **Consumo de Servicios Web:** Retrofit (integración con microservicios backend en entorno de prueba/simulación)
* **Control de Versiones y Gestión:** Git / GitHub y Trello
* **Recursos Nativos:** Cámara nativa y geolocalización (GPS)
* **Firma y Empaquetado Release:** Generación de `app-release.apk` mediante almacén de claves (`mykeyApp.jks`) y reglas de retención (`rules.keep`)

---

## Entorno de Prueba y Datos Ficticios

* Las pruebas funcionales, demostraciones en emulador o dispositivo físico y validaciones de flujo se ejecutan sobre un **entorno de prueba** con microservicios y bases de datos de demostración.
* No se utilizan datos reales de clientes, trabajadores ni credenciales productivas; los registros de prueba (como usuarios, RUTs o fichas de servicio) son ficticios y anonimizados.
* Los archivos sensibles o de firma local se resguardan fuera de exposición pública conforme a las reglas de `.gitignore`.

---

## Compilación, Pruebas y Empaquetado Release

### Ejecución y pruebas
1. Abre el proyecto en **Android Studio** y sincroniza Gradle.
2. Ejecuta la app en un emulador o dispositivo físico Android con datos de prueba.
3. Corre las pruebas unitarias e instrumentadas (`app/src/test` y `app/src/androidTest`) para comprobar los flujos principales.

### Generación del APK firmado en modo Release
* La compilación en variante `release` genera `app/release/app-release.apk` utilizando la configuración de firma con `mykeyApp.jks` y las reglas definidas en `app/src/main/keepRules/rules.keep`.
