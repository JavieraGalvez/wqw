# Base de Datos y Persistencia — Electromechanics Ingeniería SpA

Documentación técnica de la capa de persistencia local (**SQLite / Room**) en la aplicación móvil Android y la base de datos relacional remota (**PostgreSQL** con **Spring Data JPA**, **Docker** y entorno de pruebas en **AWS**) para los microservicios del sistema **Electromechanics Móvil** (MVP académico).

> **Aviso de alcance y privacidad:** Este proyecto corresponde a un prototipo funcional (MVP) en entorno de pruebas/simulación para validación académica y no contempla despliegue comercial productivo. En cumplimiento de la normativa vigente de protección de datos personales, toda la información de prueba utilizada es ficticia y anonimizada.

---

## 1. Roles y Responsabilidades

* **Técnico en Terreno / Aportes en BD y Backend-Móvil:** Participación en el diseño y validación de entidades locales/remotas, flujos de marcación de jornada con GPS, consulta y actualización de estado de órdenes de trabajo y registro de actividades/evidencias.
* **Supervisor de Operaciones / Aportes en BD y Backend-Móvil:** Participación en el modelado de datos para creación y asignación de órdenes de trabajo, seguimiento de estados, auditoría de jornadas/ubicaciones y coordinación de integración entre servicios.

---

## 2. Arquitectura de Persistencia

El sistema emplea una **estrategia híbrida de persistencia**:

1. **Persistencia Local en Android (SQLite mediante Room):** Almacena sesión y credenciales locales de prueba (`UsuarioEntity`) junto con soporte local de entidades (`OrdenTrabajoEntity`, `ActividadEntity`, `RegistroJornadaEntity`) en la base de datos `Myapp_database.db`, favoreciendo la operación en terreno y la continuidad ante intermitencias de red.
2. **Persistencia Remota en Microservicios (PostgreSQL + Spring Data JPA):** Gestiona los datos operativos compartidos entre los perfiles de **Supervisor** y **Técnico** a través de microservicios (`ordenes` / `ms-ordenes-trabajo` y `ms-jornadas-gps`), ejecutados en contenedores **Docker** (entorno local y/o instancia **EC2 en AWS** para pruebas).

---

## 3. Modelo de Datos y Entidades

### Base de Datos Local (Room — `Myapp_database.db`)
* **`users` (`UsuarioEntity`):** Gestión de usuarios de prueba, credenciales y rol operativo en SQLite local para inicio y cierre de sesión.
* **`ordenes_trabajo` (`OrdenTrabajoEntity`):** Órdenes de trabajo asociadas a usuario/técnico, cliente, dirección, descripción, fecha y estado.
* **`ActividadEntity`:** Registro de avances técnicos, estado actual, observaciones y ubicación vinculada a la actividad u orden.
* **`registro_jornada` (`RegistroJornadaEntity`):** Marcas de jornada (`fecha`, `horaEntrada`, `horaSalida`, `usuarioId`).

### Base de Datos Relacional Remota (PostgreSQL)
* **`ORDENES_TRABAJO`:** Almacena órdenes creadas y administradas por el Supervisor (`id`, `cliente`, `direccion`, `descripcion`, `rutTecnico`, `estado`, `fechaCreacion`) y consultadas/actualizadas por el Técnico (`"Por hacer"`, `"En proceso"`, `"Terminado"`, `"Rechazado"` / estados operativos equivalentes).
* **`UBICACIONES_GPS` / Jornadas:** Registra marcas de entrada y salida y coordenadas/ubicación GPS por RUT (`rut`, `latitud`, `longitud`, `direccion`, `fechaHora`).

> **Nota de seguridad:** Las credenciales de la base de datos (`DB_USER`, `DB_PASSWORD`, puertos, URLs o secretos) se gestionan mediante variables de entorno (`.env` en entorno local, excluido mediante `.gitignore`, o variables de entorno en Docker / AWS) y **nunca** se suben al repositorio.

---

## 4. Configuración y Ejecución con Docker / PostgreSQL

### Requisitos previos
* **Docker** y **Docker Compose** instalados.
* Variables de entorno configuradas según el entorno de ejecución (local o instancia de prueba).

### Variables de entorno (`.env` local — no versionado)
Crea un archivo `.env` en la raíz del proyecto backend (asegurándote de que esté incluido en `.gitignore`):

```env
DB_USER=postgres
DB_PASSWORD=tu_password_de_prueba
DB_NAME=electromechanics_db
DB_PORT=5432
```
### Levantamiento de servicios
1. Verifica que el archivo `.env` exista en la raíz del módulo correspondiente y no esté rastreado por Git.
2. Levanta los contenedores con Docker Compose desde la carpeta del servicio/proyecto:
   ```bash
   docker compose up -d --build

3. Comprueba el estado de los contenedores y los logs del servicio antes de realizar pruebas desde la aplicación móvil:
   ```bash
   docker compose ps
   docker compose logs -f
