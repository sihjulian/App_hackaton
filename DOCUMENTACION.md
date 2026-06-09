# VetClinica — Sistema de Gestión para Clínicas Veterinarias

**Versión:** 1.0  
**Fecha:** Junio 2026  
**Proyecto:** Hackatón — Módulo Backend y persistencia de datos

---

## 1. Introducción

**VetClinica** es una solución de software integral diseñada para digitalizar la operación diaria de clínicas veterinarias de pequeña y mediana escala. El sistema centraliza la información de clientes, mascotas, agenda médica, historias clínicas, inventario de medicamentos, facturación y pagos en una única plataforma web.

La solución busca reemplazar procesos manuales (agendas en papel, historias dispersas, facturación en hojas de cálculo) por un flujo digital trazable, que mejore la atención al paciente, reduzca errores operativos y facilite la toma de decisiones del negocio.

### 1.1 Problema que resuelve

Las clínicas veterinarias independientes suelen operar con herramientas desconectadas: una agenda física, registros clínicos en archivos sueltos y cobros sin vínculo directo con la consulta realizada. Esto genera:

- Pérdida de historial clínico de las mascotas.
- Doble reserva de citas con el mismo veterinario.
- Facturación inconsistente o sin detalle de servicios.
- Dificultad para recordar fechas de vacunación.
- Falta de reportes sobre ingresos y productividad.

VetClinica unifica estos procesos en un sistema coherente, seguro y escalable.

### 1.2 Alcance de la solución

| Incluido en v1.0 | Fuera de alcance (futuras versiones) |
|------------------|--------------------------------------|
| Gestión de clientes y mascotas | App móvil nativa |
| Agenda y turnos por veterinario | Integración con pasarelas de pago en línea |
| Registro de consultas y prescripciones | Inventario de insumos y alertas de stock |
| Control de vacunas y recordatorios | Telemedicina / videoconsulta |
| Facturación con detalle de líneas | Multi-sede / franquicias |
| Registro de pagos y abonos | Portal de autogestión para dueños |

---

## 2. Objetivos del proyecto

### 2.1 Objetivo general

Desarrollar una plataforma web que permita a las clínicas veterinarias administrar de forma eficiente sus operaciones clínicas y administrativas, mejorando la calidad del servicio al cliente y la trazabilidad de la información médica y financiera.

### 2.2 Objetivos específicos

1. **Centralizar el registro de pacientes:** Permitir que el personal registre y consulte la información de dueños y mascotas desde un único punto, incluyendo historial de consultas y vacunas.

2. **Optimizar la agenda médica:** Ofrecer un módulo de turnos que evite conflictos de horario por veterinario y permita visualizar citas pendientes, atendidas y canceladas.

3. **Digitalizar la historia clínica:** Registrar diagnósticos, tratamientos, observaciones y medicamentos prescritos en cada consulta, vinculados al turno correspondiente.

4. **Automatizar la facturación:** Generar facturas a partir de las consultas realizadas, con desglose de medicamentos y honorarios, y soporte para pagos completos o en abonos.

5. **Facilitar el seguimiento de vacunación:** Llevar control del calendario de vacunas por mascota y habilitar consultas de próximas fechas de refuerzo.

6. **Proveer trazabilidad financiera:** Relacionar cada pago con su factura y método de cobro, permitiendo conciliación y reportes básicos de ingresos.

7. **Garantizar integridad de datos:** Implementar un modelo de datos normalizado con restricciones de integridad referencial que eviten inconsistencias entre módulos.

---

## 3. Stakeholders y roles de usuario

| Rol | Descripción | Principales acciones |
|-----|-------------|----------------------|
| **Administrador** | Dueño o gerente de la clínica | Configuración general, reportes, gestión de veterinarios y catálogos |
| **Recepcionista** | Personal de front desk | Registrar clientes/mascotas, agendar y cancelar turnos, registrar pagos |
| **Veterinario** | Médico veterinario | Atender consultas, registrar diagnóstico, prescribir medicamentos, aplicar vacunas |
| **Cliente (futuro)** | Dueño de la mascota | Consultar citas y recordatorios vía portal web (roadmap) |

---

## 4. Arquitectura de la solución

La solución sigue una arquitectura en capas de tres niveles, desacoplada y orientada a API REST.

```mermaid
flowchart TB
    subgraph presentacion [Capa de presentación]
        WEB[Frontend Web — React / Vue]
    end

    subgraph aplicacion [Capa de aplicación]
        API[API REST — Node.js / Express o Spring Boot]
        AUTH[Autenticación JWT]
    end

    subgraph datos [Capa de datos]
        DB[(MariaDB / MySQL — veterinaria)]
    end

    WEB -->|HTTPS / JSON| API
    API --> AUTH
    API -->|SQL| DB
```

### 4.1 Componentes

| Componente | Tecnología propuesta | Responsabilidad |
|-----------|---------------------|-----------------|
| Frontend | React o Vue.js | Interfaz de usuario, formularios, tablas, calendario |
| Backend API | Node.js + Express o Java Spring Boot | Lógica de negocio, validaciones, endpoints REST |
| Base de datos | MariaDB 10.4+ / MySQL 8+ | Persistencia relacional (InnoDB) |
| Autenticación | JWT + bcrypt | Control de acceso por rol |

### 4.2 Estructura del repositorio

```
hackaton/
├── Backend/
│   ├── veterinaria.sql          # Esquema original (referencia)
│   └── veterinaria_mejorado.sql # Esquema de producción v1.0
├── Frontend/                    # (planificado)
├── DOCUMENTACION.md             # Este documento
└── README.md
```

---

## 5. Módulos funcionales

### 5.1 Módulo de clientes y mascotas

**Descripción:** Gestiona la relación dueño–mascota, base de todo el sistema.

**Funcionalidades:**
- CRUD de clientes (nombre, teléfono, dirección).
- CRUD de mascotas vinculadas a un cliente (especie, raza, fecha de nacimiento).
- Consulta del historial clínico y de vacunas por mascota.

**Reglas de negocio:**
- Una mascota pertenece a un único cliente.
- No se puede eliminar un cliente que tenga mascotas con turnos activos.

---

### 5.2 Módulo de agenda (turnos)

**Descripción:** Planifica las citas entre mascotas y veterinarios.

**Funcionalidades:**
- Crear, editar y cancelar turnos.
- Visualizar agenda diaria/semanal por veterinario.
- Filtrar turnos por estado: pendiente, atendido, cancelado.

**Reglas de negocio:**
- Un veterinario no puede tener dos turnos en el mismo horario (restricción de unicidad).
- Solo los turnos en estado *atendido* pueden generar una consulta clínica.

---

### 5.3 Módulo de consultas clínicas

**Descripción:** Registra la atención médica derivada de un turno.

**Funcionalidades:**
- Registrar diagnóstico, tratamiento y observaciones.
- Asociar uno o más medicamentos con cantidad prescrita.
- Consultar historial de consultas por mascota o veterinario.

**Reglas de negocio:**
- Cada turno genera como máximo una consulta (relación 1:1).
- La fecha y el veterinario se obtienen del turno asociado (sin duplicar datos).

---

### 5.4 Módulo de vacunación

**Descripción:** Controla el esquema de vacunación de cada mascota.

**Funcionalidades:**
- Registrar vacunas aplicadas con fecha de próxima dosis.
- Consultar catálogo de tipos de vacuna.
- Listar mascotas con vacunas próximas a vencer.

**Reglas de negocio:**
- El tipo de vacuna proviene de un catálogo centralizado (`tipo_vacuna`).
- Cada registro de aplicación queda vinculado a una mascota específica.

---

### 5.5 Módulo de facturación y pagos

**Descripción:** Gestiona el ciclo económico posterior a la consulta.

**Funcionalidades:**
- Generar factura vinculada a una consulta.
- Agregar líneas de detalle (medicamentos + honorarios).
- Registrar pagos completos, abonos o saldos restantes.
- Consultar estado de cobro por factura.

**Reglas de negocio:**
- Toda factura debe estar asociada a una consulta y un cliente.
- El total de la factura debe coincidir con la suma de sus líneas de detalle.
- Una factura puede tener múltiples pagos (ej. abono + saldo).

---

### 5.6 Módulo de catálogos

**Descripción:** Tablas de referencia que normalizan valores repetidos.

| Catálogo | Valores iniciales |
|----------|-------------------|
| `estado_turno` | pendiente, atendido, cancelado |
| `metodo_pago` | Efectivo, Tarjeta, Transferencia |
| `tipo_pago` | Pago completo, Abono, Saldo restante |
| `tipo_vacuna` | Parvovirus, Rabia, Triple Felina, Moquillo |
| `medicamento` | Catálogo de productos con precio unitario |

---

## 6. Flujos de proceso principales

### 6.1 Flujo de atención clínica completa

```mermaid
sequenceDiagram
    participant R as Recepcionista
    participant S as Sistema
    participant V as Veterinario

    R->>S: Registrar cliente y mascota
    R->>S: Agendar turno (mascota + veterinario + fecha/hora)
    V->>S: Marcar turno como atendido
    V->>S: Registrar consulta (diagnóstico, tratamiento)
    V->>S: Prescribir medicamentos
    R->>S: Generar factura con detalle
    R->>S: Registrar pago del cliente
```

### 6.2 Flujo de vacunación

1. El veterinario selecciona la mascota.
2. Elige el tipo de vacuna del catálogo.
3. Registra fecha de aplicación y próxima dosis.
4. El sistema permite consultar recordatorios por `fecha_proxima`.

### 6.3 Flujo de pago en abonos

1. Se genera la factura con el total de la consulta.
2. El cliente realiza un abono (50% del total, por ejemplo).
3. El sistema registra el pago como tipo *Abono*.
4. En una fecha posterior, se registra el *Saldo restante*.
5. La suma de pagos debe igualar el total de la factura.

---

## 7. Modelo de datos

### 7.1 Diagrama entidad-relación

```mermaid
erDiagram
    cliente ||--o{ mascota : "posee"
    cliente ||--o{ factura : "recibe"
    mascota ||--o{ turno : "agenda"
    mascota ||--o{ vacuna_aplicada : "recibe"
    veterinario ||--o{ turno : "atiende"
    estado_turno ||--o{ turno : "define"
    turno ||--o| consulta : "genera"
    consulta ||--o{ consulta_medicamento : "prescribe"
    medicamento ||--o{ consulta_medicamento : "usado_en"
    consulta ||--o| factura : "factura"
    factura ||--o{ factura_detalle : "contiene"
    medicamento ||--o{ factura_detalle : "opcional"
    factura ||--o{ pago : "cobrada_con"
    metodo_pago ||--o{ pago : "mediante"
    tipo_pago ||--o{ pago : "clasifica"
    tipo_vacuna ||--o{ vacuna_aplicada : "tipo"
```

### 7.2 Diccionario de tablas

#### Tablas de catálogo

| Tabla | Descripción | Campos clave |
|-------|-------------|--------------|
| `estado_turno` | Estados posibles de un turno | `id_estado_turno`, `nombre` |
| `metodo_pago` | Formas de cobro | `id_metodo_pago`, `nombre` |
| `tipo_pago` | Naturaleza del pago (completo, abono, saldo) | `id_tipo_pago`, `nombre` |
| `tipo_vacuna` | Catálogo de vacunas disponibles | `id_tipo_vacuna`, `nombre`, `descripcion` |

#### Tablas transaccionales

| Tabla | Descripción | Relaciones |
|-------|-------------|------------|
| `cliente` | Dueños de mascotas | → `mascota`, `factura` |
| `veterinario` | Personal médico | → `turno` |
| `mascota` | Pacientes animales | → `cliente`, `turno`, `vacuna_aplicada` |
| `medicamento` | Productos del inventario farmacéutico | → `consulta_medicamento`, `factura_detalle` |
| `turno` | Cita programada | → `mascota`, `veterinario`, `estado_turno` |
| `consulta` | Atención médica realizada | → `turno` (1:1) |
| `consulta_medicamento` | Medicamentos prescritos en consulta | → `consulta`, `medicamento` |
| `vacuna_aplicada` | Historial de vacunación | → `mascota`, `tipo_vacuna` |
| `factura` | Documento de cobro | → `cliente`, `consulta` (1:1) |
| `factura_detalle` | Líneas de la factura | → `factura`, `medicamento` (opcional) |
| `pago` | Movimiento de cobro | → `factura`, `metodo_pago`, `tipo_pago` |

### 7.3 Convenciones del modelo

| Convención | Detalle |
|------------|---------|
| Motor | InnoDB (transacciones y FKs) |
| Charset | `utf8mb4` / `utf8mb4_unicode_ci` |
| Claves primarias | `INT UNSIGNED AUTO_INCREMENT` |
| Auditoría | `created_at`, `updated_at` en tablas principales |
| Integridad | Claves foráneas con `ON DELETE RESTRICT` o `CASCADE` según contexto |
| Dinero | `DECIMAL(10,2)` — nunca tipos de punto flotante |
| Fechas | `DATE` para fechas; `DATETIME` para auditoría |

### 7.4 Índices estratégicos

| Índice | Tabla | Propósito |
|--------|-------|-----------|
| `uk_turno_vet_fecha_hora` | `turno` | Evitar doble reserva |
| `idx_turno_estado_fecha` | `turno` | Listar turnos pendientes por fecha |
| `idx_turno_vet_fecha` | `turno` | Agenda del veterinario |
| `idx_va_fecha_proxima` | `vacuna_aplicada` | Recordatorios de vacunación |
| `idx_factura_fecha` | `factura` | Reportes de ingresos por período |
| `uk_veterinario_correo` | `veterinario` | Unicidad de cuenta por médico |

---

## 8. API REST (diseño propuesto)

Endpoints planificados para la integración frontend–backend:

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/clientes` | Listar clientes |
| `POST` | `/api/clientes` | Crear cliente |
| `GET` | `/api/clientes/:id/mascotas` | Mascotas de un cliente |
| `POST` | `/api/mascotas` | Registrar mascota |
| `GET` | `/api/turnos?fecha=&veterinario=` | Consultar agenda |
| `POST` | `/api/turnos` | Agendar turno |
| `PATCH` | `/api/turnos/:id/estado` | Cambiar estado del turno |
| `POST` | `/api/consultas` | Registrar consulta |
| `POST` | `/api/consultas/:id/medicamentos` | Prescribir medicamentos |
| `GET` | `/api/vacunas/proximas` | Vacunas por vencer |
| `POST` | `/api/facturas` | Generar factura |
| `POST` | `/api/pagos` | Registrar pago |

---

## 9. Requisitos no funcionales

| Categoría | Requisito |
|-----------|-----------|
| **Rendimiento** | Respuesta de API < 500 ms en operaciones CRUD bajo carga moderada |
| **Disponibilidad** | 99% en horario laboral de la clínica |
| **Seguridad** | Autenticación JWT, contraseñas hasheadas, HTTPS obligatorio |
| **Escalabilidad** | Arquitectura stateless; base de datos relacional normalizada |
| **Usabilidad** | Interfaz responsive, operable desde tablet en consultorio |
| **Mantenibilidad** | Código modular, documentación de API (OpenAPI/Swagger) |
| **Portabilidad** | Compatible con MariaDB 10.4+ y MySQL 8+ |

---

## 10. Instalación de la base de datos

### Requisitos previos

- MariaDB 10.4+ o MySQL 8+
- Cliente `mysql` o `mariadb` en línea de comandos

### Pasos

```bash
# Clonar o copiar el proyecto
cd hackaton/Backend

# Ejecutar el script del esquema mejorado
mysql -u root -p < veterinaria_mejorado.sql
```

El script crea la base de datos `veterinaria`, todas las tablas, índices, restricciones y datos de ejemplo.

### Verificación

```sql
USE veterinaria;
SHOW TABLES;
SELECT COUNT(*) AS total_clientes FROM cliente;
SELECT COUNT(*) AS total_turnos FROM turno;
```

---

## 11. Casos de uso de referencia

### CU-01: Agendar cita

| Campo | Valor |
|-------|-------|
| **Actor** | Recepcionista |
| **Precondición** | Cliente y mascota registrados; veterinario activo |
| **Flujo principal** | 1. Buscar mascota → 2. Seleccionar veterinario, fecha y hora → 3. Confirmar turno en estado *pendiente* |
| **Postcondición** | Turno creado; slot bloqueado para ese veterinario |
| **Excepción** | Horario ya ocupado → mensaje de conflicto |

### CU-02: Atender consulta y facturar

| Campo | Valor |
|-------|-------|
| **Actor** | Veterinario + Recepcionista |
| **Precondición** | Turno en estado *pendiente* |
| **Flujo principal** | 1. Veterinario atiende y registra consulta → 2. Prescribe medicamentos → 3. Recepcionista genera factura → 4. Cliente paga |
| **Postcondición** | Turno *atendido*, consulta, factura y pago registrados |

### CU-03: Consultar vacunas próximas

| Campo | Valor |
|-------|-------|
| **Actor** | Veterinario o Recepcionista |
| **Precondición** | Historial de vacunación registrado |
| **Flujo principal** | 1. Acceder al módulo de vacunas → 2. Filtrar por rango de `fecha_proxima` |
| **Postcondición** | Lista de mascotas con refuerzo pendiente |

---

## 12. Roadmap

| Versión | Entregables |
|---------|-------------|
| **v1.0** (actual) | Modelo de datos, script SQL, documentación |
| **v1.1** | API REST con CRUD de clientes, mascotas y turnos |
| **v1.2** | Módulos de consulta, facturación y pagos |
| **v1.3** | Frontend web con agenda visual y dashboard |
| **v2.0** | Autenticación por roles, reportes PDF, notificaciones de vacunas |

---

## 13. Equipo y contexto

Este proyecto se desarrolla en el marco de un **hackatón**, con enfoque en demostrar una solución viable de punta a punta. La base de datos (`veterinaria_mejorado.sql`) constituye la capa de persistencia sobre la cual se construirán el backend API y el frontend web.

### Entregables actuales

- Esquema relacional normalizado y documentado.
- Datos de prueba coherentes con el dominio (clínica veterinaria en Bogotá, Colombia).
- Documentación funcional y técnica del sistema.

---

## 14. Glosario

| Término | Definición |
|---------|------------|
| **Cliente** | Persona dueña de una o más mascotas |
| **Mascota / Paciente** | Animal atendido en la clínica |
| **Turno** | Cita agendada entre una mascota y un veterinario |
| **Consulta** | Registro clínico generado al atender un turno |
| **Factura** | Documento de cobro vinculado a una consulta |
| **Abono** | Pago parcial de una factura |
| **Lookup** | Tabla catálogo de valores de referencia |

---

*Documento generado para el proyecto VetClinica — Sistema de Gestión para Clínicas Veterinarias.*
