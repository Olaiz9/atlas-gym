<div align="center">

# Atlas Gym — Sistema Integral de Gestión para Gimnasios
### *Caso de Estudio y Arquitectura de Software (Full Stack en Producción)*

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

<p align="center">
  <b>Plataforma web Full Stack comercializada y en operación real para la administración de socios, control de asistencias offline-first, gestión de caja y seguimiento de entrenamientos.</b>
</p>

</div>

> **Nota sobre el código fuente:** Este repositorio presenta la arquitectura, decisiones de ingeniería y vistas funcionales del sistema a modo de *showcase* técnico. Los repositorios con el código fuente de producción se mantienen **privados** por tratarse de un producto comercial entregado y operativo en un cliente real.

---

## Tabla de Contenidos
1. [Descripción General](#descripción-general)
2. [Vistas del Sistema](#vistas-del-sistema)
3. [Arquitectura del Sistema](#arquitectura-del-sistema)
4. [Stack Tecnológico](#stack-tecnológico)
5. [Módulos y Decisiones de Ingeniería](#módulos-y-decisiones-de-ingeniería)
6. [Calidad, Testing y Operación](#calidad-testing-y-operación)
7. [Equipo de Desarrollo](#equipo-de-desarrollo)

---

## Descripción General

**Atlas Gym** nace para resolver la operación integral de un gimnasio real reemplazando planillas manuales y controles fragmentados por una plataforma unificada accesible desde escritorio, dispositivos móviles y una terminal de autogestión en recepción.

El sistema articula tres entornos sincronizados sobre una misma API transaccional:
* **Panel Administrativo:** Gestión de padrón de socios, cobros, señas, arqueo de caja diario, configuración de planes, avisos y monitoreo en vivo de ingresos.
* **Tótem de Recepción (Check-In):** Interfaz de autogestión por DNI diseñada para operar de forma continua incluso durante microcortes o caídas temporales de internet.
* **Portal del Alumno (Mobile-First / PWA):** Consulta de estado de cuota, datos de transferencia, avisos del gimnasio, rutinas asignadas, registro de series por sesión y videoteca de técnica de ejercicios.

---

## Vistas del Sistema

*Nota: Todas las capturas corresponden a un entorno de demostración con datos ficticios.*

### 1. Panel Administrativo (Escritorio)

<p align="center">
  <img src="assets/01-dashboard-inicio.png" alt="Dashboard Principal - Hoy en Atlas" width="96%"/>
  <br/>
  <sub><b>Resumen operativo diario:</b> indicadores en tiempo real, estado de sala, cobranzas del día y recordatorios directos por WhatsApp.</sub>
</p>

<p align="center">
  <img src="assets/02-padron-alumnos.png" alt="Gestión de Padrón de Alumnos" width="48%"/>
  <img src="assets/03-finanzas-y-caja.png" alt="Finanzas, Movimientos y Arqueo de Caja" width="48%"/>
  <br/>
  <sub><b>Izquierda:</b> Padrón de socios con filtros por estado de cuota e importación/exportación CSV. <b>Derecha:</b> Caja diaria y arqueo desglosado por medio de pago.</sub>
</p>

<p align="center">
  <img src="assets/04-sala-y-asistencias.png" alt="Monitoreo de Sala y Concurrencia" width="96%"/>
  <br/>
  <sub><b>Control de sala en vivo:</b> seguimiento de socios entrenando, alertas de límite semanal por plan y distribución de concurrencia por franja horaria.</sub>
</p>

---

### 2. Terminal Kiosco / Tótem de Recepción

<p align="center">
  <img src="assets/05-totem-ingreso.png" alt="Tótem de Autogestión de Asistencias" width="90%"/>
  <br/>
  <sub><b>Tótem de ingreso por DNI:</b> interfaz táctil y por teclado físico con soporte offline-first, sincronización idempotente y monitoreo de estado de vinculación.</sub>
</p>

---

### 3. Experiencia Mobile-First / Portal del Alumno (PWA)

<p align="center">
  <img src="assets/06-mobile-login-pwa.jpg" alt="Acceso Mobile e Instalación PWA" width="31%"/>
  <img src="assets/07-mobile-portal-alumno.jpg" alt="Inicio del Portal del Alumno" width="31%"/>
  <img src="assets/08-mobile-rutina-series.jpg" alt="Ejecución de Rutina y Registro de Series" width="31%"/>
  <br/>
  <sub><b>Portal del socio en dispositivos móviles:</b> acceso instalable como PWA, seguimiento semanal de asistencias y estado de cuota, y ejecución guiada de rutina con registro de cargas/series y temporizador de descanso.</sub>
</p>

---

## Arquitectura del Sistema

La solución adopta una arquitectura cliente-servidor desacoplada y completamente contenerizada. El frontend en Next.js actúa además como *reverse proxy* interno (`/backend-api/*`) hacia la API de Spring Boot dentro de la red privada de contenedores, evitando problemas de CORS y manteniendo el puerto de aplicación backend aislado del exterior.

```mermaid
flowchart LR
    subgraph Clientes["Entornos Cliente"]
        Admin["Panel Admin (Web / Mobile)"]
        Alumno["Portal Alumno (PWA / Mobile)"]
        Totem["Tótem Check-In (Cache + Cola Offline)"]
    end

    subgraph Edge["Borde y Red"]
        CF["Cloudflare Tunnel / HTTPS"]
        Caddy["Caddy 2 Reverse Proxy"]
    end

    subgraph App["Red Interna Docker Compose"]
        Next["Frontend Next.js 16 (App Router + Proxy Server-Side)"]
        Spring["Backend Spring Boot 3.4 (Spring Security + JWT)"]
        DB[("MySQL 8.0 (Esquema gestionado con Flyway)")]
    end

    Admin --> CF
    Alumno --> CF
    Totem --> CF
    CF --> Caddy
    Caddy --> Next
    Next -->|"Red interna HTTP"| Spring
    Spring -->|"JPA / Hibernate"| DB
```

---

## Stack Tecnológico

| Capa | Tecnologías e Implementación |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 3.4, Spring Web REST, Spring Data JPA (Hibernate 6), Bean Validation, Lombok |
| **Seguridad** | Spring Security 6, autenticación stateless con JWT (JJWT HMAC-SHA256), BCrypt, *rate limiting* de login y autenticación dedicada de tótem |
| **Base de Datos** | MySQL 8.0 (`utf8mb4`, zona horaria `America/Argentina/Buenos_Aires`), migraciones versionadas estrictas con **Flyway 10** (`ddl-auto=validate` en producción) |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript 5.7, Tailwind CSS 4, componentes accesibles con Base UI / shadcn |
| **Infraestructura** | Docker, Docker Compose, Caddy 2 Reverse Proxy, soporte para Cloudflare Tunnel (`cloudflared`), scripts automatizados de backup y restauración de MySQL |
| **Testing & QA** | JUnit 5, Spring Security Test, **Testcontainers** (instancias reales de MySQL), cobertura con JaCoCo, Vitest, React Testing Library y **Playwright** (E2E) |

---

## Módulos y Decisiones de Ingeniería

### 1. Tótem de Ingreso Resiliente (Offline-First)
* **Continuidad operativa:** En la recepción de un gimnasio, un corte de red no puede frenar la fila de ingreso. La tablet mantiene en caché local el padrón activo y encola cada ingreso en un *outbox* persistente cuando no hay conexión.
* **Sincronización idempotente:** Al restablecerse la red, el cliente sincroniza el lote pendiente identificando cada evento con un UUID (`clientEventId`), garantizando que reintentos de red nunca dupliquen asistencias en MySQL.
* **Monitoreo por Heartbeat:** La terminal emite latidos periódicos al servidor; el panel de administración alerta visualmente si el tótem pasa a estado `SIN_SENAL` dentro del horario comercial.
* **Control no bloqueante de límite semanal:** Valida automáticamente los días consumidos en la semana ISO según el plan contratado y emite alertas visuales en recepción sin trabar físicamente la puerta.

### 2. Caja Real, Cobranzas e Integridad Transaccional
* **Ciclo de vida de cuotas:** Cálculo determinístico de estados (`AL_DIA`, `PENDIENTE`, `MOROSO`, `INACTIVO`) con soporte para pagos de múltiples meses adelantados e imputación ordenada de deuda atrasada.
* **Pagos parciales y prevención de doble cobro:** Soporte para señas (`EstadoPago.PARCIAL`) con completado de saldo en un clic, aplicando bloqueo pesimista a nivel de fila en base de datos para impedir condiciones de carrera si dos administradores operan simultáneamente.
* **Auditoría financiera sin borrado físico:** Ningún movimiento de caja se elimina físicamente (`DELETE`); las anulaciones registran usuario responsable, marca temporal y motivo obligatorio, impactando de forma trazable en el **arqueo diario** desglosado por medio de pago (`Efectivo`, `Transferencia`, `Tarjeta`) y por cobrador.

### 3. Gestión de Padrón y Migración Día Cero
* **Concurrencia optimista:** Control de versiones de entidad (`HTTP 409 Conflict`) para evitar sobrescrituras silenciosas cuando dos usuarios editan la ficha del mismo socio.
* **Importación masiva con simulación (*Dry-Run*):** Motor de carga inicial por CSV tolerante a variaciones de formato, con modo `?simular=true` que prevalida errores e inconsistencias antes de impactar la base transaccional.
* **Comunicación en 1 clic:** Integración directa con WhatsApp (`wa.me`) con normalización automática de numeración móvil argentina (`+54 9`, depuración de prefijos `0` y `15`) para envío de credenciales de alta y recordatorios de vencimiento.

### 4. Entrenamiento, Rutinas y Videoteca
* **Planificación y seguimiento:** Estructuración de rutinas por objetivo y días de entrenamiento, con registro histórico de sesiones, series, repeticiones y cargas utilizadas por el alumno, acompañado de temporizador de descanso sonoro.
* **Catálogo localizado:** Base propia de ejercicios en español con búsqueda por sinónimos habituales de gimnasio y biblioteca de videos cortos de técnica clasificados por grupo muscular.

---

## Calidad, Testing y Operación

* **Esquema gobernado por migraciones:** Prohibición explícita de generación automática de tablas en producción (`ddl-auto=validate`); toda evolución del modelo relacional pasa por scripts SQL versionados en Flyway (`V1` a `V8`).
* **Pruebas sobre motor real:** Además de pruebas unitarias rápidas en memoria, el backend valida consultas nativas, bloqueos e integridad sobre contenedores efímeros de **MySQL 8.0 con Testcontainers**, mientras que los flujos críticos de interfaz se verifican de punta a punta con **Playwright**.
* **Resguardo de datos:** Scripts automatizados en Shell y PowerShell para ejecución programada de backups consistentes y restauración verificada del contenedor MySQL.

---

## Equipo de Desarrollo

Sistema diseñado, desarrollado y puesto en producción de forma conjunta por:

* **Bruno Olaiz** ([@Olaiz9](https://github.com/Olaiz9))
* **Lucas Vicino**
* **Augusto Rojas**
