# Visión Integral 360

**Dashboard de seguimiento de proyectos para la Cooperativa de Ahorro y Crédito Padre Julián Lorente**

Documento de Arquitectura de Software (DAS) y prototipo · Grupo B
Universidad Técnica Particular de Loja · Carrera de Ingeniería en Ciencias de la Computación
Asignatura: Arquitectura de Software · Período Oct. 2026 – Feb. 2027

---

## Tabla de contenido

1. [El problema](#el-problema)
2. [La solución](#la-solución)
3. [Objetivos](#objetivos)
4. [Alcance y fuentes de datos](#alcance-y-fuentes-de-datos)
5. [Integrantes](#integrantes)
6. [Documentación (DAS)](#documentación-das)
7. [Pila tecnológica](#pila-tecnológica)
8. [Estructura del repositorio](#estructura-del-repositorio)
9. [Cómo ejecutar el prototipo](#cómo-ejecutar-el-prototipo)
10. [Plan de trabajo](#plan-de-trabajo)
11. [Uso de IA](#uso-de-ia)

---

## El problema

La cooperativa tiene su información de proyectos dispersa. Gestiona proyectos, iniciativas y requerimientos en **Redmine**, y mantiene un **Excel online compartido** que se actualiza cada semana con los aportes de las reuniones. Ambas fuentes comparten tres conceptos (proyectos, iniciativas y requerimientos), pero hoy se consultan por separado y se relacionan a mano.

Esto provoca inconsistencias, retrasos en los reportes y dificultad para tomar decisiones con una visión integrada.

**Desafíos:** integración de fuentes heterogéneas, correspondencia entre registros, calidad y vigencia de los datos, permisos de acceso y una definición compartida de indicadores.

## La solución

**Visión Integral 360** es una aplicación web que consulta Redmine y el Excel online en modo solo lectura, normaliza los registros a un modelo común y presenta en un dashboard:

- La vista consolidada de cada proyecto, con sus iniciativas, requerimientos, hitos y seguimiento semanal.
- Indicadores (KPI) de avance calculados automáticamente.
- Alertas por retrasos o desviaciones, con aviso complementario por correo.
- El origen y la fecha de última actualización de cada dato.
- Vistas diferenciadas para la alta dirección y para los responsables de proyecto.

Si una fuente falla, el dashboard conserva y muestra los últimos datos válidos.

## Objetivos

**General.** Diseñar la arquitectura de software de Visión Integral 360 para facilitar el seguimiento de proyectos, iniciativas y requerimientos de la cooperativa mediante indicadores, alertas y vistas por perfil.

**Específicos.**

- **OE-01.** Identificar a los interesados, sus roles y preocupaciones (ISO/IEC/IEEE 42010).
- **OE-02.** Definir cómo se obtienen, normalizan y relacionan los datos de Redmine y Excel.
- **OE-03.** Describir la solución con las vistas del modelo 4+1, con trazabilidad entre requisitos, escenarios y componentes.
- **OE-04.** Priorizar atributos de calidad verificables (interoperabilidad, seguridad y fiabilidad) y justificar las decisiones.
- **OE-05.** Construir un prototipo mínimo que integre al menos dos fuentes (reales autorizadas o simuladas) y muestre KPI y alertas.

## Alcance y fuentes de datos

| Fuente | Qué aporta | Acceso |
|---|---|---|
| Redmine | Proyectos, iniciativas y requerimientos | API REST, clave de solo lectura |
| Excel online | Seguimiento semanal de reuniones | Microsoft Graph API (OAuth 2.0, solo lectura) |
| Servidor SMTP | Envío de alertas por correo | SMTP institucional, puerto 587 |

GitLab y SonarQube forman parte del contexto, pero no se incorporan como fuentes directas en esta etapa. El prototipo no está destinado a producción y puede usar datos simulados.

## Integrantes

| Integrante | Rol |
|---|---|
| Diana Bermeo | Modeladora |
| Camilo Fierro | Revisor |
| Steven Vega | Arquitecto líder |
| Lady Robalino | Documentadora |

**Docente:** Mgtr. Jackson Masache

## Documentación (DAS)

El DAS está en la carpeta `docs/` y sigue el modelo de vistas 4+1:

| Sección | Contenido |
|---|---|
| Historial de cambios | Correcciones aplicadas desde la retroalimentación semanal |
| 1. Propuesta de solución | Contexto, problema, objetivos, alcance, fuentes y requisitos |
| 2. Casos de uso | Actores, diagrama, catálogo, especificaciones y trazabilidad |
| 3. Vista lógica | Diagrama de clases (17 entidades) y diccionario |
| 4. Vista de procesos | Robustez y secuencias (con mensaje asíncrono y flujo de falla) |
| 5. Vista de desarrollo | Paquetes, dependencias y componentes |
| 6. Vista de despliegue | Nodos, artefactos, protocolos y puertos |
| 7. Escenario de punta a punta | Un caso de uso seguido por las cuatro vistas |
| 8. Decisiones, supuestos y riesgos | Decisiones con alternativa descartada |
| Anexos | Repositorio, bitácora de IA, fuentes y escenarios de calidad |

## Pila tecnológica

| Capa | Tecnología |
|---|---|
| Cliente web | React compilado a archivos estáticos, servido por nginx 1.27 |
| Backend | Node.js 22 con Express (API REST `/api/v1` y proceso worker) |
| Base de datos | PostgreSQL 16 |
| Tareas programadas y asíncronas | Redis 7 con BullMQ |
| Infraestructura | Docker en una VM Linux (VM-APP-01); PostgreSQL en VM-DATOS-01 |

## Estructura del repositorio

> Ajustar esta sección a las carpetas reales del repositorio (ver la nota al final).

```text
ArquitecturaDeSoftware/
├── README.md                 Este archivo
├── docs/                     Documentación del proyecto
│   ├── DAS_VisionIntegral360.docx
│   ├── casos-de-uso/
│   ├── logica/
│   ├── procesos/
│   ├── desarrollo/
│   │   ├── vision360-paquetes.dot
│   │   ├── vision360-paquetes.png
│   │   └── seccion5-vista-desarrollo.md
│   └── despliegue/
├── diagramas/                Fuentes de los diagramas (.puml, .mmd, .dot)
├── adr/                      Registros de decisiones de arquitectura
├── bitacoraia/               Bitácora completa de uso de IA
├── src/                      Código del prototipo, una carpeta por paquete
│   ├── presentacion/         Presentación web
│   ├── seguimiento/          Controles de consulta
│   ├── consolidacion/        Sincronización y revisión de sincronizaciones
│   ├── alertas/              Reglas, alertas y notificaciones
│   ├── indicadores/          Indicadores y sus valores
│   ├── nucleo/               Proyecto, iniciativa, requerimiento, hito
│   ├── origen/               Fuentes, sincronizaciones e incidencias
│   ├── seguridad/            Perfiles y permisos
│   ├── integracion/          Solo adaptadores (Redmine, Excel, correo)
│   ├── persistencia/         Acceso a PostgreSQL
│   └── tareas/               Planificador y trabajos en segundo plano
└── prototipo/                Configuración y despliegue del prototipo
```

Cada carpeta de `src/` corresponde a un paquete de la vista de desarrollo (sección 5 del DAS).

## Cómo ejecutar el prototipo

> Pendiente: completar cuando el prototipo esté listo (semana 15).

```bash
# 1. Clonar el repositorio
git clone https://github.com/Steven2610/ArquitecturaDeSoftware.git
cd ArquitecturaDeSoftware

# 2. Configurar las variables de entorno (no subir credenciales al repositorio)
cp .env.example .env

# 3. Levantar los servicios
docker compose up -d
```

Las credenciales de Redmine, Microsoft 365 y SMTP van en variables de entorno o Docker secrets. Nunca se suben al repositorio.

## Plan de trabajo

| Semana | Entregable |
|---|---|
| 3 | Casos de uso y especificaciones |
| 4 | Diagrama y diccionario de clases |
| 5 | Objetos E-B-C y diagramas de secuencia |
| 6 | Vista de desarrollo |
| 7 | Vista de despliegue |
| 8 | Entrega del DAS v1 |
| 9 | Escenarios de atributos de calidad |
| 10–13 | Análisis de estilos: cliente-servidor, capas, N capas y SOA |
| 14 | Microservicios, ADR y pipeline CI/CD |
| 15 | Prototipo con puertos y adaptadores |
| 16 | DAS v2, prototipo y exposición final |

## Uso de IA

El uso de IA se registra en `bitacoraia/` (fecha, modelo, objetivo, prompt, resumen de la respuesta y decisión del equipo). El DAS incluye un resumen por semana en sus anexos.

---

Proyecto académico · Universidad Técnica Particular de Loja · 2026
