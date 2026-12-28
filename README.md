<div align="center">

# SIGRU-LP

### Sistema de Gestión de Reportes Urbanos de La Paz

Plataforma web para el registro, geolocalización,
priorización y seguimiento de incidencias urbanas.

![Status](https://img.shields.io/badge/Estado-En%20desarrollo-blue)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

</div>

---

## Descripción

SIGRU-LP es una plataforma web orientada a facilitar el
registro y seguimiento de incidencias urbanas en el municipio
de La Paz, Bolivia.

El sistema permitirá a los ciudadanos reportar problemas
relacionados con la infraestructura y los servicios públicos,
adjuntar evidencia fotográfica y consultar el estado de sus
reportes.

Asimismo, proporcionará un panel de gestión para revisar,
clasificar y priorizar las incidencias mediante criterios
ponderados e información geoespacial.

> Proyecto independiente de desarrollo de software y
> portafolio profesional. No constituye una plataforma
> oficial del Gobierno Autónomo Municipal de La Paz.

## Funcionalidades previstas

### Portal ciudadano

- Registro y autenticación de usuarios.
- Registro de incidencias urbanas.
- Selección de ubicación mediante mapas interactivos.
- Incorporación de evidencia fotográfica.
- Consulta y seguimiento de reportes propios.

### Panel de gestión

- Administración de incidencias.
- Búsqueda y filtrado de reportes.
- Actualización de estados.
- Registro de observaciones.
- Historial de cambios.
- Priorización automática de incidencias.
- Visualización geográfica.

### Administración

- Gestión de usuarios.
- Administración de roles y permisos.
- Supervisión general de la plataforma.

## Categorías de incidencias

| Categoría | Ejemplo |
|---|---|
| Alumbrado público | Luminarias fuera de funcionamiento |
| Residuos sólidos | Acumulación irregular de basura |
| Infraestructura vial | Baches y deterioro de vías |
| Drenaje e inundaciones | Alcantarillas obstruidas |

## Tecnologías previstas

| Componente | Tecnologías |
|---|---|
| Backend | Java 21, Spring Boot, Maven |
| Frontend | React, TypeScript, Vite |
| Estilos | Tailwind CSS, CSS |
| Persistencia | Spring Data JPA, JdbcClient |
| Base de datos | PostgreSQL 17, PostGIS |
| Migraciones | Flyway |
| Seguridad | Spring Security, JWT, Argon2id |
| Almacenamiento | Cloudflare R2 |
| Cartografía | Leaflet, OpenStreetMap |
| Pruebas | JUnit, Mockito, Testcontainers |
| Documentación API | OpenAPI, Swagger UI |
| Infraestructura | Podman, Compose, Nginx |
| Control de versiones | Git, GitHub |
| Gestión del proyecto | GitHub Projects |

## Arquitectura propuesta

El sistema utilizará una arquitectura cliente-servidor
con un backend monolítico organizado en tres capas.

```mermaid
flowchart TD
    A["React + TypeScript"] -->|REST API| B

    subgraph Backend["Java + Spring Boot"]
        B["Controllers"]
        C["Services"]
        D["Repositories"]
        B --> C
        C --> D
    end

    D --> E[("PostgreSQL + PostGIS")]
    C --> F["Cloudflare R2"]
    A --> G["Leaflet + OpenStreetMap"]
```

### Capas del backend

- **Presentación:** recepción y respuesta de solicitudes HTTP.
- **Negocio:** procesamiento de reglas y operaciones.
- **Persistencia:** acceso y gestión de los datos.

## Estructura del repositorio

```text
sigru-lp/
├── backend/
├── frontend/
├── infrastructure/
│   ├── compose/
│   └── nginx/
├── docs/
│   ├── architecture/
│   ├── database/
│   ├── decisions/
│   ├── sprints/
│   └── testing/
├── .env.example
├── .gitignore
└── README.md
```

## Seguridad

El desarrollo contempla las siguientes medidas:

- Autenticación y autorización basada en roles.
- Almacenamiento seguro de contraseñas mediante Argon2id.
- Identificadores internos BIGINT y públicos UUID.
- Consultas SQL parametrizadas.
- Validación de datos de entrada.
- Control de acceso a recursos individuales.
- Almacenamiento privado de evidencias fotográficas.
- Gestión de credenciales mediante variables de entorno.
- Registro de operaciones relevantes.

## Estado del proyecto

El proyecto se encuentra en la etapa inicial de desarrollo
del Producto Mínimo Viable (MVP).

| Sprint | Objetivo | Estado |
|---|---|---|
| 01 | Fundación y registro de ciudadanos | En progreso |
| 02 | Autenticación y autorización | Pendiente |
| 03 | Registro de incidencias | Pendiente |
| 04 | Evidencias y consulta de reportes | Pendiente |
| 05 | Gestión de incidencias | Pendiente |
| 06 | Historial y observaciones | Pendiente |
| 07 | Visualización geográfica | Pendiente |
| 08 | Priorización y entrega del MVP | Pendiente |

## Configuración inicial

### Clonar el repositorio

```bash
git clone https://github.com/Quadena2/sigru-lp.git
cd sigru-lp
```

### Preparar las variables de entorno

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Linux:

```bash
cp .env.example .env
```

Configurar las variables necesarias en el archivo `.env`.

> El archivo `.env` contiene configuración local y no debe
> incorporarse al control de versiones.

Las instrucciones de ejecución del backend, frontend y
base de datos se incorporarán durante los siguientes
incrementos del proyecto.

## Metodología de desarrollo

El proyecto adopta prácticas de Scrum adaptadas al desarrollo
individual, mediante Sprints de dos semanas.

La planificación y el seguimiento de las tareas se realizan
mediante GitHub Projects.

## Documentación

La documentación técnica se actualizará progresivamente.

- [Arquitectura](docs/architecture/)
- [Base de datos](docs/database/)
- [Decisiones técnicas](docs/decisions/)
- [Sprints](docs/sprints/)
- [Pruebas](docs/testing/)

## Autor

**Quadena2**

Estudiante de Licenciatura en Informática
de la Universidad Mayor de San Andrés (UMSA).

[GitHub](https://github.com/Quadena2)