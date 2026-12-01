
## Índice de figuras

| Figura | Archivo | Caso de uso | Tipo | Sección |
|---|---|---|---|---|
| 6 | `fig-06-robustez-cu01.puml` | CU-01 (incluye CU-04) | Robustez | 4.2 |
| 7 | `fig-07-secuencia-cu01.puml` | CU-01 (incluye CU-04) | Secuencia | 4.2 |
| 8 | `fig-08-robustez-cu09.puml` | CU-09 | Robustez | 4.3 |
| 9 | `fig-09-secuencia-cu09-obtencion.puml` | CU-09 (1/3) | Secuencia | 4.3 |
| 10 | `fig-10-secuencia-cu09-consolidacion.puml` | CU-09 (2/3) | Secuencia | 4.3 |
| 11 | `fig-11-secuencia-cu09-manual-asincrona.puml` | CU-09 (3/3, FA-04) | Secuencia | 4.3 |
| 12 | `fig-12-robustez-cu10.puml` | CU-10 (extiende CU-09) | Robustez | 4.4 |
| 13 | `fig-13-secuencia-cu10.puml` | CU-10 | Secuencia | 4.4 |
| 14 | `fig-14-robustez-cu02.puml` | CU-02 | Robustez | 4.5 |
| 15 | `fig-15-secuencia-cu02.puml` | CU-02 | Secuencia | 4.5 |
| 16 | `fig-16-robustez-cu04.puml` | CU-04 | Robustez | 4.6 |
| 17 | `fig-17-secuencia-cu04.puml` | CU-04 | Secuencia | 4.6 |
| 18 | `fig-18-robustez-cu05.puml` | CU-05 | Robustez | 4.7 |
| 19 | `fig-19-secuencia-cu05.puml` | CU-05 | Secuencia | 4.7 |
| 20 | `fig-20-robustez-cu08.puml` | CU-08 | Robustez | 4.8 |
| 21 | `fig-21-secuencia-cu08.puml` | CU-08 | Secuencia | 4.8 |
| 22 | `fig-22-robustez-cu11.puml` | CU-11 | Robustez | 4.9 |
| 23 | `fig-23-secuencia-cu11.puml` | CU-11 | Secuencia | 4.9 |
| 24 | `fig-24-clases-entidades.puml` | Todos | Clases (solo entidades) | 4.10 |

---

## 4.1 Criterios de la vista

La vista de procesos describe cómo colaboran, en tiempo de ejecución, las vistas, los controles y las entidades de la sección 3 en los ocho casos de uso activos (CU-01, CU-02, CU-04, CU-05, CU-08, CU-09, CU-10 y CU-11). Para cada caso se presenta un diagrama de robustez y uno o más diagramas de secuencia. Se usa el vocabulario de la sección 1.9 y las 17 entidades del modelo lógico (sección 3.3).

| Decisión | Cómo se aplica |
|---|---|
| Entrada por un borde | El Temporizador no habla con el control: entra por `Planificador`. El administrador entra por `PanelAdministracion`. Redmine, Excel online y el servidor de correo solo se tocan mediante adaptadores. |
| CU-10 «extend» CU-09 | En robustez es una dependencia «extend» entre controles; en secuencia es un fragmento `opt` en el punto de extensión «información válida consolidada». CU-10 también arranca solo, por el Planificador. |
| Mensajes asíncronos | Dos: el encolado de la sincronización manual (FA-04, Figura 11) y el envío del correo de alertas (Figura 13). Se dibujan con punta abierta (`->>`). |
| Solo entidades en el dominio | Las 17 clases de la sección 3. No existen `Avance` ni `RegistroSincronizacion`. Vistas, controles y adaptadores no son clases del dominio. |
| Controles por caso de uso | No hay controles por herramienta (no existe `ControlRedmine`). Las herramientas se acceden solo mediante adaptadores. |
| Dos instancias de `ControlIntegracion` | La misma clase corre en la api (atiende la solicitud manual: autoriza, registra y encola) y en el worker (ejecuta la sincronización). |

### Notación

- **Robustez:** actor → borde → control → entidad. Las entidades no se enlazan entre sí ni con los bordes. Un control solo se une a otro control con «include» o «extend».
- **Secuencia:** `->` mensaje síncrono · `->>` mensaje asíncrono · `-->` respuesta · `->x` fallo o falta de respuesta. Los fragmentos `alt`, `opt` y `loop` llevan el identificador del flujo alternativo o excepción de la especificación (FA-xx, E-xx).

### Bordes y controles de la vista

| Elemento | Tipo | Casos de uso | Responsabilidad |
|---|---|---|---|
| `VistaPanorama` | Borde | CU-01 | Pantalla del panorama: período, estado general, indicadores y filtros. |
| `VistaDetalleProyecto` | Borde | CU-02 | Detalle de un proyecto y sus variantes de consulta. |
| `VistaIndicadores` | Borde | CU-04 | Panel de indicadores de avance. |
| `VistaAlertas` | Borde | CU-05 | Lista y detalle de alertas. |
| `VistaComparacion` | Borde | CU-08 | Comparación de proyectos en un período. |
| `PanelAdministracion` | Borde | CU-09, CU-11 | Sincronización manual y revisión de sincronizaciones. |
| `Planificador` | Borde | CU-09, CU-10 | Recibe al Temporizador y toma los trabajos de la cola (BullMQ sobre Redis). |
| `AdaptadorRedmine` | Borde | CU-09 | Consulta la API REST de Redmine. |
| `AdaptadorExcel` | Borde | CU-09 | Consulta Excel online por Microsoft Graph. |
| `AdaptadorCorreo` | Borde | CU-10 | Envía correo al servidor SMTP institucional. |
| `ControlConsultaPanorama` | Control | CU-01 | Orquesta el panorama y el filtrado. |
| `ControlDetalleProyecto` | Control | CU-02 | Orquesta el detalle y sus variantes. |
| `ControlIndicadoresAvance` | Control | CU-04 (incluido por CU-01) | Calcula y presenta indicadores, alertas, origen y fecha. |
| `ControlRevisionAlertas` | Control | CU-05 | Consulta de alertas activas y su detalle. |
| `ControlComparacionProyectos` | Control | CU-08 | Compara indicadores de varios proyectos. |
| `ControlIntegracion` | Control | CU-09 | Sincroniza, valida, relaciona y consolida; habilita la extensión de CU-10. |
| `ControlAlertasDesviaciones` | Control | CU-10 | Evalúa reglas, registra alertas y notifica. |
| `ControlRevisionSincronizacion` | Control | CU-11 | Historial, resultado por fuente e incidencias. |

---

## 4.2 CU-01 · Consultar panorama de proyectos (incluye CU-04)

**Qué se modela.** La Jefa de Desarrollo o la Alta dirección eligen un período, ven el estado general de los proyectos, los indicadores con su origen y fecha, y filtran el panorama. El control consulta el perfil de usuario para mostrar solo los proyectos autorizados (RF-07).

**Lectura de la Figura 6 (robustez).** El actor entra por `VistaPanorama`, que habla solo con `ControlConsultaPanorama`. Este usa `PerfilUsuario`, `Proyecto` y `Hito`, y delega los indicadores en `ControlIndicadoresAvance` mediante «include» (CU-04). Este segundo control usa `Indicador`, `ValorIndicador`, `Alerta`, `FuenteInformacion` y `ReferenciaOrigen`.

**Lectura de la Figura 7 (secuencia).**
- Pasos 1 a 3: se verifican los permisos y se muestran los períodos disponibles.
- Paso 4: se recuperan los proyectos del período. E-01 (falla del servicio) termina el caso sin mostrar datos restringidos; FA-01 (sin proyectos) permite elegir otro período.
- Paso 6: solo si hay proyectos se ejecuta CU-04. Si falta información, `ValorIndicador` marca el estado «no disponible» y se muestra «No disponible», sin inventar una cifra. FA-02 muestra la fecha real de actualización cuando una fuente está desactualizada.
- Pasos 7 y 8: el filtrado devuelve los proyectos coincidentes; FA-03 informa cuando no hay resultados.

### Figura 6 · Robustez CU-01 — `fig-06-robustez-cu01.puml`

```plantuml
@startuml fig-06-robustez-cu01
title Figura 6 · Diagrama de robustez · CU-01 Consultar panorama de proyectos (incluye CU-04)
left to right direction
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

actor "Jefa de Desarrollo /\nAlta dirección" as U
boundary VistaPanorama as V
control ControlConsultaPanorama as CCP
control "ControlIndicadoresAvance\n(CU-04)" as CIA
entity PerfilUsuario as EPU
entity Proyecto as EPR
entity Hito as EHI
entity Indicador as EIN
entity ValorIndicador as EVI
entity Alerta as EAL
entity FuenteInformacion as EFI
entity ReferenciaOrigen as ERO

U --> V : solicitar panorama,\nelegir período y filtrar
V --> CCP
CCP ..> CIA : «include»
CCP --> EPU
CCP --> EPR
CCP --> EHI
CIA --> EIN
CIA --> EVI
CIA --> EAL
CIA --> EFI
CIA --> ERO
@enduml
```

### Figura 7 · Secuencia CU-01 — `fig-07-secuencia-cu01.puml`

```plantuml
@startuml fig-07-secuencia-cu01
title Figura 7 · Diagrama de secuencia · CU-01 Consultar panorama de proyectos (incluye CU-04)
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 8

actor "Jefa de Desarrollo /\nAlta dirección" as U
boundary VistaPanorama
control ControlConsultaPanorama as CCP
control "ControlIndicadoresAvance\n(CU-04)" as CIA
entity PerfilUsuario
entity Proyecto
entity Hito
entity Indicador
entity ValorIndicador
entity Alerta
entity FuenteInformacion
entity ReferenciaOrigen

== Selección del período (pasos 1 a 3) ==
U -> VistaPanorama : solicitarPanorama()
VistaPanorama -> CCP : consultarPanorama(usuario)
CCP -> PerfilUsuario : verificarPermisos(usuario)
PerfilUsuario --> CCP : perfil y alcance
CCP --> VistaPanorama : períodos disponibles
VistaPanorama --> U : muestra los períodos
U -> VistaPanorama : seleccionarPeriodo(periodo)
VistaPanorama -> CCP : obtenerProyectos(periodo)

== Estado general (paso 4) ==
CCP -> Proyecto : listarPorPeriodo(periodo, perfil)
alt E-01 · falla del servicio
  Proyecto ->x CCP : error de recuperación
  CCP --> VistaPanorama : consulta no completada
  VistaPanorama --> U : "No fue posible completar la consulta"
  note right of CCP : Termina el caso de uso.\nNo se muestran datos restringidos\nni se alteran los registros.
else FA-01 · sin proyectos en el período
  Proyecto --> CCP : lista vacía
  CCP --> VistaPanorama : sin resultados
  VistaPanorama --> U : "No se encontraron resultados"
  note right of CCP : El usuario vuelve a elegir\nel período (paso 3).
else hay proyectos
  Proyecto --> CCP : proyectos del período
  CCP -> Hito : listarPorProyecto(proyectos)
  Hito --> CCP : hitos
  CCP --> VistaPanorama : estado general
  VistaPanorama --> U : muestra el estado general

  == Indicadores · CU-04 «include» (paso 6) ==
  CCP -> CIA : «include» calcularIndicadores(proyectos, periodo)
  CIA -> Indicador : obtenerDefiniciones()
  Indicador --> CIA : definiciones
  CIA -> ValorIndicador : calcularValores(proyectos, periodo)
  ValorIndicador --> CIA : valores y estadoCalculo
  note right of ValorIndicador : Si faltan datos, estadoCalculo = «no disponible»\ny se muestra «No disponible», sin cifra inventada.
  CIA -> Alerta : listarActivas(proyectos)
  Alerta --> CIA : alertas activas
  CIA -> FuenteInformacion : obtenerOrigenYFecha()
  FuenteInformacion --> CIA : fuentes y última actualización
  CIA -> ReferenciaOrigen : listarPorRegistros(proyectos)
  ReferenciaOrigen --> CIA : origen de cada registro
  CIA --> CCP : indicadores, alertas, origen y fecha
  alt FA-02 · alguna fuente desactualizada
    CCP --> VistaPanorama : indicadores disponibles + fecha real de actualización
  else fuentes al día
    CCP --> VistaPanorama : indicadores, alertas, origen y fecha
  end
  VistaPanorama --> U : muestra indicadores, alertas, origen y fecha

  == Filtrado (pasos 7 y 8) ==
  U -> VistaPanorama : seleccionarFiltro(estado | responsable)
  VistaPanorama -> CCP : filtrarProyectos(criterio)
  CCP -> Proyecto : filtrar(periodo, criterio, perfil)
  alt FA-03 · ningún proyecto coincide
    Proyecto --> CCP : lista vacía
    CCP --> VistaPanorama : sin resultados
    VistaPanorama --> U : "No hay resultados"
    note right of CCP : El usuario vuelve al paso 7.
  else hay coincidencias
    Proyecto --> CCP : proyectos filtrados
    CCP --> VistaPanorama : panorama actualizado
    VistaPanorama --> U : muestra los proyectos filtrados
  end
end
@enduml
```

---

## 4.3 CU-09 · Sincronizar fuentes de información

**Qué se modela.** El Temporizador, o el administrador de forma manual, inicia la obtención de datos de Redmine y Excel online. El sistema valida, relaciona solo lo verificable, guarda lo confiable, registra el resultado por fuente y, si hay información válida, extiende el flujo con CU-10. Se presenta en cuatro figuras: robustez y tres secuencias consecutivas (9, 10 y 11).

**Lectura de la Figura 8 (robustez).** El Temporizador entra por `Planificador` y el administrador por `PanelAdministracion`; ambos llegan a `ControlIntegracion`. Redmine y Excel online solo se alcanzan mediante `AdaptadorRedmine` y `AdaptadorExcel`. `ControlIntegracion` usa diez entidades, entre ellas `PerfilUsuario` (autorización de la sincronización manual) y `ReferenciaOrigen` (tratamiento de la ambigüedad). La dependencia «extend» hacia `ControlAlertasDesviaciones` modela que CU-10 extiende CU-09.

**Lectura de la Figura 9 (inicio y obtención).**
- Paso 1: inicio programado; se comprueba que no haya otra ejecución incompatible en curso.
- Pasos 2 a 5: se consulta cada fuente. FA-01 (Redmine no responde) y FA-02 (Excel online no responde) registran el resultado de la fuente como fallida, abren una incidencia y conservan la última versión válida. FA-05 (estructura incompatible) registra los registros observados y conserva la versión anterior del Excel.
- E-01: si ninguna fuente entrega datos, la sincronización termina como fallida y no se habilita CU-10.

**Lectura de la Figura 10 (consolidación y extensión).**
- Paso 6: se validan los registros y se relacionan solo los de correspondencia verificable. FA-03 (coincidencias ambiguas) los deja sin asociar y los registra como incidencia.
- Se guardan proyectos, iniciativas, requerimientos y seguimientos, se registran las referencias de origen, se actualiza la fecha de la fuente y se cierra la sincronización como exitosa o parcial.
- Paso 7: en el punto de extensión «información válida consolidada», si la evaluación está habilitada, se activa CU-10. CU-10 comprueba en su paso 3 si esa versión ya fue evaluada con las mismas reglas.

**Lectura de la Figura 11 (FA-04, mensaje asíncrono).** El administrador solicita la sincronización manual desde el panel. La api verifica la autorización y que no haya otra ejecución en curso, registra la solicitud y **encola** el trabajo (BullMQ sobre Redis); sin esperar la ejecución, responde «sincronización en curso». El worker toma el trabajo y ejecuta CU-09 desde el paso 2.

**Por qué es asíncrono y qué pasa si una fuente no responde.**
- Con 200 registros la sincronización puede tardar hasta 5 minutos (requisito de interoperabilidad de CU-09), mientras que la consulta debe responder en unos 3 segundos (RNF-04). Por eso la api solo valida, registra y encola; la ejecución ocurre en el worker.
- Si Redmine o Excel online no responden, la respuesta inicial al administrador no cambia: el worker registra la incidencia, conserva la última versión válida y deja la sincronización como parcial o fallida. El administrador lo revisa después en CU-11.
- Si el worker no está disponible, el trabajo permanece en la cola y la solicitud queda como «en curso» hasta que se tome.

### Figura 8 · Robustez CU-09 — `fig-08-robustez-cu09.puml`

```plantuml
@startuml fig-08-robustez-cu09
title Figura 8 · Diagrama de robustez · CU-09 Sincronizar fuentes de información
left to right direction
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

actor Temporizador as T
actor "Administrador de\nla plataforma" as ADM
actor Redmine as RM
actor "Excel online" as EX
boundary Planificador as PL
boundary PanelAdministracion as PA
boundary AdaptadorRedmine as AR
boundary AdaptadorExcel as AE
control ControlIntegracion as CI
control "ControlAlertasDesviaciones\n(CU-10)" as CA
entity PerfilUsuario as EPU
entity FuenteInformacion as EFI
entity Sincronizacion as ESI
entity ResultadoFuente as ERF
entity IncidenciaSincronizacion as EIS
entity Proyecto as EPR
entity Iniciativa as EIN
entity Requerimiento as ERQ
entity SeguimientoSemanal as ESS
entity ReferenciaOrigen as ERO

T --> PL : sincronización\nprogramada
ADM --> PA : solicitar\nsincronización manual
PL --> CI
PA --> CI
CI --> AR
CI --> AE
AR --> RM : obtener datos
AE --> EX : obtener datos
CI ..> CA : «extend» (CU-10 extiende CU-09)\nsi hay información válida consolidada
CI --> EPU
CI --> EFI
CI --> ESI
CI --> ERF
CI --> EIS
CI --> EPR
CI --> EIN
CI --> ERQ
CI --> ESS
CI --> ERO
@enduml
```

### Figura 9 · Secuencia CU-09 (1/3), inicio y obtención — `fig-09-secuencia-cu09-obtencion.puml`

```plantuml
@startuml fig-09-secuencia-cu09-obtencion
title Figura 9 · Secuencia · CU-09 Sincronizar fuentes (1/3) · Inicio programado y obtención de datos
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 8

actor Temporizador
boundary Planificador
control ControlIntegracion as CI
boundary AdaptadorRedmine as AR
actor Redmine as RM
boundary AdaptadorExcel as AE
actor "Excel online" as EX
entity FuenteInformacion as FI
entity Sincronizacion as SI
entity ResultadoFuente as RF
entity IncidenciaSincronizacion as IS

== Inicio programado (paso 1) ==
Temporizador -> Planificador : disparar sincronización programada
Planificador -> CI : iniciarSincronizacion(tipo = programada)
CI -> SI : iniciar(programada)
note right of SI : Valida que no haya otra ejecución\nincompatible en curso (precondición 3).
SI --> CI : sincronización en curso
CI -> FI : obtenerConfiguracion(fuentes)
FI --> CI : configuración de acceso

== Redmine (pasos 2 y 3) ==
CI -> AR : obtenerDatos()
AR -> RM : solicitar proyectos, iniciativas y requerimientos
alt Redmine responde
  RM --> AR : registros
  AR --> CI : datosRedmine
else FA-01 · Redmine no responde
  RM ->x AR : sin respuesta (timeout)
  AR --> CI : errorFuente(Redmine)
  CI -> RF : registrar(Redmine, fallida, 0, 0)
  CI -> IS : registrar(fuenteSinRespuesta, "Redmine no respondió")
  note right of CI : Se conserva la última versión válida de Redmine.\nContinúa con Excel online.
end

== Excel online (pasos 4 y 5) ==
CI -> AE : obtenerDatos()
AE -> EX : solicitar seguimiento semanal
alt Excel online responde con estructura válida
  EX --> AE : registros complementarios
  AE --> CI : datosExcel
else FA-02 · Excel online no responde
  EX ->x AE : sin respuesta (timeout)
  AE --> CI : errorFuente(Excel online)
  CI -> RF : registrar(Excel online, fallida, 0, 0)
  CI -> IS : registrar(fuenteSinRespuesta, "Excel online no respondió")
  note right of CI : Se conserva la última versión válida de Excel.\nContinúa con los datos de Redmine (parcial).
else FA-05 · estructura incompatible
  EX --> AE : registros
  AE --> CI : estructuraIncompatible(columnasFaltantes)
  CI -> RF : registrar(Excel online, disponible, 0, cantidadObservados)
  CI -> IS : registrar(estructuraIncompatible, columnasFaltantes)
  note right of CI : Se conserva la versión válida anterior del Excel.\nLa sincronización se registrará como parcial.
end

== Resultado de la obtención ==
alt E-01 · Redmine y Excel online no disponibles
  CI -> SI : registrarResultado(fallida, "ambas fuentes sin respuesta")
  note right of CI : Se conserva la última información válida.\nNo se actualizan registros y NO se activa CU-10.
  CI --> Planificador : sincronización fallida
else al menos una fuente entregó datos
  ref over CI, SI : Consolidación y punto de extensión (Figura 10)
end
@enduml
```

### Figura 10 · Secuencia CU-09 (2/3), consolidación y punto de extensión — `fig-10-secuencia-cu09-consolidacion.puml`

```plantuml
@startuml fig-10-secuencia-cu09-consolidacion
title Figura 10 · Secuencia · CU-09 Sincronizar fuentes (2/3) · Consolidación y punto de extensión
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 8

control ControlIntegracion as CI
entity ResultadoFuente as RF
entity IncidenciaSincronizacion as IS
entity ReferenciaOrigen as RO
entity Proyecto
entity Iniciativa
entity Requerimiento
entity SeguimientoSemanal as SS
entity FuenteInformacion as FI
entity Sincronizacion as SI
control "ControlAlertasDesviaciones\n(CU-10)" as CA

== Validación y correspondencia (paso 6) ==
CI -> CI : validarRegistros()
CI -> CI : relacionarPorReglas()
note right of CI : Solo se relaciona lo que tiene\ncorrespondencia verificable.
CI -> RF : registrar(fuente, estadoConsulta, cantidadValidos, cantidadObservados)
opt FA-03 · coincidencias ambiguas
  CI -> RO : registrarReferencias(ambiguos, estado = ambigua)
  CI -> IS : registrar(registroAmbiguo, descripcion)
  note right of CI : No se relacionan automáticamente.\nContinúa con los demás registros válidos.
end

== Guardado de lo confiable ==
CI -> Proyecto : guardarConsolidados(proyectos)
CI -> Iniciativa : guardarConsolidadas(iniciativas)
CI -> Requerimiento : guardarConsolidados(requerimientos)
CI -> SS : guardarSeguimientos(seguimientos)
CI -> RO : registrarReferencias(confiables, estado = confirmada)
CI -> FI : actualizarFecha(fuente, fechaActualizacion)
CI -> SI : registrarResultado(exitosa | parcial, observacion)

== Punto de extensión «información válida consolidada» (paso 7) ==
opt hay información válida consolidada y la evaluación está habilitada
  CI -> CA : «extend» evaluarAlertas(versionDatos)
  ref over CA : CU-10 Generar alertas por desviaciones (Figura 13, FA-01)
  note right of CA : CU-10 comprueba en su paso 3 si esa versión\nya fue evaluada con las mismas reglas (FA-02: omitida).
end
@enduml
```

### Figura 11 · Secuencia CU-09 (3/3), FA-04 sincronización manual asíncrona — `fig-11-secuencia-cu09-manual-asincrona.puml`

```plantuml
@startuml fig-11-secuencia-cu09-manual-asincrona
title Figura 11 · Secuencia · CU-09 Sincronizar fuentes (3/3) · FA-04 Sincronización manual (mensaje asíncrono)
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 12

actor "Administrador de\nla plataforma" as ADM
boundary PanelAdministracion as PA
control ControlIntegracion as CI
entity PerfilUsuario as PU
entity Sincronizacion as SI
boundary Planificador as PL

== Solicitud (FA-04, paso 1) ==
ADM -> PA : solicitarSincronizacionManual()
PA -> CI : solicitarSincronizacionManual(usuario)
CI -> PU : verificarAutorizacion(usuario, "sincronizar")
alt sin autorización
  PU --> CI : denegado
  CI --> PA : acceso denegado
  PA --> ADM : "No está autorizado"
else autorizado
  PU --> CI : autorizado
  CI -> SI : hayEnCurso()
  alt ya hay una ejecución en curso
    SI --> CI : sí
    CI --> PA : solicitud rechazada
    PA --> ADM : "Ya hay una sincronización en curso"
  else no hay ejecución en curso
    SI --> CI : no
    CI -> SI : iniciar(manual)
    note right of SI : Queda registrada la solicitud\ny el estado «en curso».
    CI ->> PL : encolarSincronizacion(idSincronizacion)
    note over CI, PL : MENSAJE ASÍNCRONO: ControlIntegracion no espera\nla ejecución; sigue de inmediato con la respuesta.
    CI --> PA : sincronización en curso
    PA --> ADM : "Sincronización en curso"
    note over PL : Segundo plano: el Planificador toma\nel trabajo de la cola cuando puede.
    PL -> CI : ejecutarSincronizacion(idSincronizacion)
    ref over CI, PL : CU-09 desde el paso 2 (Figuras 9 y 10)
  end
end
note over ADM : Más tarde, el administrador consulta el resultado (CU-11).\nSi una fuente falló, queda como incidencia; no se avisa en la respuesta inicial.
@enduml
```

---

## 4.4 CU-10 · Generar alertas por desviaciones (extiende CU-09)

**Qué se modela.** El sistema evalúa los proyectos e hitos de la última información consolidada válida con las reglas de alerta vigentes, registra alertas sin duplicarlas y notifica por correo al responsable. Se activa de dos formas: por el Temporizador (a través del `Planificador`) o por la extensión de CU-09.

**Lectura de la Figura 12 (robustez).** `Planificador` y `ControlIntegracion` (CU-09) llegan a `ControlAlertasDesviaciones`; este usa `Sincronizacion`, `Proyecto`, `Hito`, `ReglaAlerta`, `RegistroEvaluacion`, `Alerta` y `Notificacion`. El correo sale por `AdaptadorCorreo` hacia el servidor SMTP institucional.

**Lectura de la Figura 13 (secuencia).**
- Paso 1: inicio programado o FA-01 (extensión de CU-09).
- Paso 2: recuperación de proyectos, hitos y reglas. E-01 (no se puede recuperar) registra la evaluación como fallida y termina sin alertas nuevas; las anteriores se conservan.
- Paso 3: FA-02 (la versión ya fue evaluada con las mismas reglas) registra la evaluación como omitida y termina.
- Pasos 4 a 7: FA-03 cuenta como «no evaluable» al proyecto sin datos suficientes; FA-04 (ninguna condición) no crea alertas; FA-05 (alerta activa existente) la conserva sin crear otra ni volver a notificar.
- Paso 8: se crea una `Notificacion` por alerta nueva y se envía el correo.

**Mensaje asíncrono: el correo.** `ControlAlertasDesviaciones` encarga el envío a `AdaptadorCorreo` y no espera la entrega; el resultado vuelve como mensaje asíncrono y se refleja en `Notificacion` (enviada o fallida). Si el servidor SMTP no responde (FA-06), la alerta permanece activa y visible en el dashboard: una falla del correo no revierte ni oculta la alerta.

### Figura 12 · Robustez CU-10 — `fig-12-robustez-cu10.puml`

```plantuml
@startuml fig-12-robustez-cu10
title Figura 12 · Diagrama de robustez · CU-10 Generar alertas por desviaciones (extiende CU-09)
left to right direction
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

actor Temporizador as T
actor "Servidor de correo\n(SMTP)" as SM
boundary Planificador as PL
boundary AdaptadorCorreo as AC
control "ControlIntegracion\n(CU-09)" as CI
control ControlAlertasDesviaciones as CA
entity Sincronizacion as ESI
entity Proyecto as EPR
entity Hito as EHI
entity ReglaAlerta as ERA
entity RegistroEvaluacion as ERE
entity Alerta as EAL
entity Notificacion as ENO

T --> PL : evaluación\nprogramada
PL --> CA
CI --> CA : activa en el punto de extensión\n«información válida consolidada»\n(«extend»: CU-10 extiende CU-09)
CA --> AC
AC --> SM : enviar correo
CA --> ESI
CA --> EPR
CA --> EHI
CA --> ERA
CA --> ERE
CA --> EAL
CA --> ENO
@enduml
```

### Figura 13 · Secuencia CU-10 — `fig-13-secuencia-cu10.puml`

```plantuml
@startuml fig-13-secuencia-cu10
title Figura 13 · Diagrama de secuencia · CU-10 Generar alertas por desviaciones (extiende CU-09)
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 8

actor Temporizador
boundary Planificador
control "ControlIntegracion\n(CU-09)" as CI
control ControlAlertasDesviaciones as CA
entity Sincronizacion as SI
entity Proyecto
entity Hito
entity ReglaAlerta as RA
entity RegistroEvaluacion as RE
entity Alerta
entity Notificacion as NO
boundary AdaptadorCorreo as AC
actor "Servidor de correo\n(SMTP)" as SM

== Inicio de la evaluación (paso 1) ==
alt evaluación programada (flujo principal)
  Temporizador -> Planificador : disparar evaluación programada
  Planificador -> CA : evaluarAlertas()
else FA-01 · activada por la extensión de CU-09
  CI -> CA : «extend» evaluarAlertas(versionDatos)
  note right of CA : Comienza directamente en el paso 2\ncon la información recién consolidada.
end

== Recuperación (paso 2) ==
CA -> SI : obtenerUltimaValida()
SI --> CA : versionDatos
CA -> Proyecto : listarPorVersion(versionDatos)
CA -> Hito : listarPorProyecto(proyectos)
CA -> RA : obtenerVigentes()
alt E-01 · no se puede recuperar la información
  Proyecto ->x CA : error de recuperación
  CA -> RE : registrar(fallida, causa)
  note right of CA : Termina sin generar alertas nuevas.\nSe conservan las alertas anteriores.
else información recuperada
  Proyecto --> CA : proyectos
  Hito --> CA : hitos
  RA --> CA : reglas vigentes

  == Versión ya evaluada (paso 3) ==
  CA -> RE : existeEvaluacion(versionDatos, reglas)
  alt FA-02 · misma versión con las mismas reglas
    RE --> CA : sí
    CA -> RE : registrar(omitida, "versión ya evaluada")
    note right of CA : Termina sin crear alertas.
  else versión no evaluada
    RE --> CA : no

    == Verificación de datos (paso 4) ==
    CA -> CA : verificarDatosSuficientes(fechas, estados)
    opt FA-03 · proyecto sin datos suficientes
      note right of CA : Se cuenta como «no evaluable»\ny se continúa con los demás.
    end

    == Aplicación de reglas y registro de alertas (pasos 5 a 7) ==
    CA -> CA : aplicarReglas(proyectos, hitos, reglas)
    loop por cada condición detectada
      CA -> Alerta : existeActiva(proyecto, condicion)
      alt FA-05 · ya existe una alerta activa
        Alerta --> CA : sí
        note right of CA : Se conserva; no se crea otra\nni se vuelve a notificar.
      else alerta nueva
        Alerta --> CA : no
        CA -> Alerta : registrar(proyecto, regla, condicion, fecha)
      end
    end
    note over CA : FA-04: si ninguna condición se detecta, no se crean alertas ni notificaciones.
    CA -> RE : registrar(completada, evaluados, noEvaluables, alertasNuevas)

    == Notificación por correo (paso 8) ==
    loop por cada alerta nueva
      CA -> NO : crear(alerta, destinatario)
      CA ->> AC : enviarCorreo(notificacion)
      note over CA, AC : MENSAJE ASÍNCRONO: la evaluación no espera\nla entrega del correo.
      AC -> SM : enviar mensaje
      alt correo aceptado
        SM --> AC : aceptado
        AC -->> CA : resultadoEnvio(enviada)
        CA -> NO : marcarEnviada(fecha)
      else FA-06 · servidor de correo no disponible o rechaza
        SM ->x AC : sin respuesta o rechazo
        AC -->> CA : resultadoEnvio(fallida)
        CA -> NO : marcarFallida(causa)
        note right of CA : La alerta sigue activa y visible en el dashboard.
      end
    end
  end
end
@enduml
```

---

## 4.5 CU-02 · Consultar detalle de proyecto

**Qué se modela.** El responsable de proyecto elige un proyecto autorizado y consulta su resumen (RF-04, RF-08). Después puede cambiar entre las variantes que antes eran casos separados: iniciativas y requerimientos (RF-09), hitos y plazos (RF-10) y seguimiento semanal (RF-11).

**Lectura de la Figura 14 (robustez).** `VistaDetalleProyecto` → `ControlDetalleProyecto`, que usa ocho entidades: `PerfilUsuario`, `Proyecto`, `Iniciativa`, `Requerimiento`, `Hito`, `SeguimientoSemanal`, `ReferenciaOrigen` y `FuenteInformacion`.

**Lectura de la Figura 15 (secuencia).** Primero se listan los proyectos que el perfil puede consultar y se elige uno. Se muestra el resumen con su origen y fecha de actualización; una falla del servicio o un proyecto fuera del alcance del perfil terminan la consulta con un mensaje. Luego un `loop` permite alternar entre variantes: en iniciativas y requerimientos se muestran también los registros ambiguos sin asociar, y en todas las variantes cada registro conserva su referencia de origen.

### Figura 14 · Robustez CU-02 — `fig-14-robustez-cu02.puml`

```plantuml
@startuml fig-14-robustez-cu02
title Figura 14 · Diagrama de robustez · CU-02 Consultar detalle de proyecto
left to right direction
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

actor "Responsable de proyecto" as RP
boundary VistaDetalleProyecto
control ControlDetalleProyecto
entity PerfilUsuario
entity Proyecto
entity Iniciativa
entity Requerimiento
entity Hito
entity SeguimientoSemanal
entity ReferenciaOrigen
entity FuenteInformacion

RP --> VistaDetalleProyecto
VistaDetalleProyecto --> ControlDetalleProyecto
ControlDetalleProyecto --> PerfilUsuario
ControlDetalleProyecto --> Proyecto
ControlDetalleProyecto --> Iniciativa
ControlDetalleProyecto --> Requerimiento
ControlDetalleProyecto --> Hito
ControlDetalleProyecto --> SeguimientoSemanal
ControlDetalleProyecto --> ReferenciaOrigen
ControlDetalleProyecto --> FuenteInformacion
@enduml
```

### Figura 15 · Secuencia CU-02 — `fig-15-secuencia-cu02.puml`

```plantuml
@startuml fig-15-secuencia-cu02
title Figura 15 · Diagrama de secuencia · CU-02 Consultar detalle de proyecto
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 8

actor "Responsable de proyecto" as RP
boundary VistaDetalleProyecto as V
control ControlDetalleProyecto as C
entity PerfilUsuario as PU
entity Proyecto as P
entity Iniciativa as I
entity Requerimiento as R
entity Hito as H
entity SeguimientoSemanal as S
entity ReferenciaOrigen as RO
entity FuenteInformacion as FI

== Elegir proyecto ==
RP -> V : solicitarDetalle()
V -> C : listarProyectosConsultables()
C -> PU : verificarPermisos(usuario)
PU --> C : perfil
C -> P : listarAutorizados(perfil)
P --> C : proyectos
C --> V : proyectos
V --> RP : lista de proyectos
RP -> V : seleccionarProyecto(proyecto)
V -> C : obtenerDetalle(proyecto)

== Resumen del proyecto (RF-04, RF-08) ==
C -> P : obtenerDetalle(proyecto, perfil)
alt falla del servicio
  P ->x C : error
  C --> V : error
  V --> RP : "No fue posible completar la consulta"
else proyecto fuera del alcance del perfil
  P --> C : sin acceso
  C --> V : acceso denegado
  V --> RP : "No tiene acceso a este proyecto"
else proyecto autorizado
  P --> C : resumen
  C -> FI : obtenerOrigenYFecha()
  FI --> C : origen y fecha de actualización
  C --> V : resumen, origen y fecha
  V --> RP : resumen del proyecto

  == Variantes de consulta ==
  loop mientras el usuario elija otra variante
    alt Iniciativas y requerimientos (RF-09)
      RP -> V : elegirIniciativasYRequerimientos()
      V -> C : consultarIniciativasYRequerimientos(proyecto)
      C -> I : listarPorProyecto(proyecto)
      I --> C : iniciativas
      C -> R : listarPorProyecto(proyecto)
      R --> C : requerimientos
      C -> RO : listarAmbiguas()
      RO --> C : registros sin asociar
      C -> RO : listarPorRegistros(proyectos)
      RO --> C : origen de cada registro
      C --> V : iniciativas, requerimientos y sin asociar
    else Hitos y plazos (RF-10)
      RP -> V : elegirHitos()
      V -> C : consultarHitos(proyecto)
      C -> H : listarPorProyecto(proyectos)
      H --> C : hitos con fecha, estado y cumplimiento
      C --> V : hitos
    else Seguimiento semanal (RF-11)
      RP -> V : elegirSeguimientoSemanal()
      V -> C : consultarSeguimiento(proyecto)
      C -> S : listarPorProyecto(proyecto)
      S --> C : aportes con fecha de corte
      C -> RO : listarPorRegistros(proyectos)
      RO --> C : origen de cada aporte
      C --> V : seguimiento semanal
    end
    V --> RP : variante solicitada (o "sin registros")
  end
end
@enduml
```

---

## 4.6 CU-04 · Consultar indicadores de avance

**Qué se modela.** Presentar los indicadores de avance por proyecto y período, con las alertas activas, el origen de los datos y la fecha de actualización. CU-04 se ejecuta incluido en CU-01 (Figura 7) y también por sí solo desde `VistaIndicadores`.

**Lectura de la Figura 16 (robustez).** `VistaIndicadores` → `ControlIndicadoresAvance`, que usa siete entidades: `PerfilUsuario`, `Proyecto`, `Indicador`, `ValorIndicador`, `Alerta`, `FuenteInformacion` y `ReferenciaOrigen`.

**Lectura de la Figura 17 (secuencia).** Se verifican los permisos, se recuperan los proyectos del período y se calculan los valores con las definiciones de los indicadores. Si los datos son insuficientes, el valor queda como «no disponible» y no se presenta una cifra sin sustento. Cuando CU-01 invoca este caso, el control ya tiene el perfil y los proyectos, por lo que se omiten esos pasos.

### Figura 16 · Robustez CU-04 — `fig-16-robustez-cu04.puml`

```plantuml
@startuml fig-16-robustez-cu04
title Figura 16 · Diagrama de robustez · CU-04 Consultar indicadores de avance
left to right direction
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

actor "Jefa de Desarrollo / Alta dirección" as JD
boundary VistaIndicadores
control ControlIndicadoresAvance
entity PerfilUsuario
entity Proyecto
entity Indicador
entity ValorIndicador
entity Alerta
entity FuenteInformacion
entity ReferenciaOrigen

JD --> VistaIndicadores
VistaIndicadores --> ControlIndicadoresAvance
ControlIndicadoresAvance --> PerfilUsuario
ControlIndicadoresAvance --> Proyecto
ControlIndicadoresAvance --> Indicador
ControlIndicadoresAvance --> ValorIndicador
ControlIndicadoresAvance --> Alerta
ControlIndicadoresAvance --> FuenteInformacion
ControlIndicadoresAvance --> ReferenciaOrigen
@enduml
```

### Figura 17 · Secuencia CU-04 — `fig-17-secuencia-cu04.puml`

```plantuml
@startuml fig-17-secuencia-cu04
title Figura 17 · Diagrama de secuencia · CU-04 Consultar indicadores de avance
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 8

actor "Jefa de Desarrollo / Alta dirección" as JD
boundary VistaIndicadores as V
control ControlIndicadoresAvance as C
entity PerfilUsuario as PU
entity Proyecto as P
entity Indicador as IND
entity ValorIndicador as VI
entity Alerta as A
entity FuenteInformacion as FI
entity ReferenciaOrigen as RO

JD -> V : solicitarIndicadores(periodo)
V -> C : consultarIndicadores(periodo)
note over C
  Cuando lo invoca CU-01 (Figura 7), el perfil y los proyectos
  ya los tiene ControlConsultaPanorama: se omiten la
  verificación de permisos y el listado de proyectos.
end note
C -> PU : verificarPermisos(usuario)
PU --> C : perfil
C -> P : listarPorPeriodo(periodo, perfil)
alt falla del servicio
  P ->x C : error
  C --> V : error
  V --> JD : "No fue posible completar la consulta"
else sin proyectos en el período
  P --> C : lista vacía
  C --> V : sin resultados
  V --> JD : "No se encontraron resultados"
else hay proyectos
  P --> C : proyectos
  C -> IND : obtenerDefiniciones()
  IND --> C : definiciones
  C -> VI : calcularValores(proyectos, periodo)
  alt datos insuficientes
    VI --> C : estadoCalculo "no disponible"
  else datos suficientes
    VI --> C : valores calculados
  end
  C -> A : listarActivas(proyectos)
  A --> C : alertas activas
  C -> FI : obtenerOrigenYFecha()
  FI --> C : origen y fecha de actualización
  C -> RO : listarPorRegistros(proyectos)
  RO --> C : referencias de origen
  C --> V : indicadores, alertas, origen y fecha
  V --> JD : panel de indicadores ("No disponible" donde falten datos)
end
@enduml
```

---

## 4.7 CU-05 · Revisar alertas de retrasos

**Qué se modela.** El responsable de proyecto o la Jefa de Desarrollo consultan las alertas activas de los proyectos que pueden ver y abren el detalle de una alerta (proyecto, condición, regla y fecha de generación).

**Lectura de la Figura 18 (robustez).** `VistaAlertas` → `ControlRevisionAlertas`, que usa `PerfilUsuario`, `Proyecto`, `Alerta` y `FuenteInformacion`.

**Lectura de la Figura 19 (secuencia).** Se listan los proyectos autorizados y sus alertas activas. Una falla del servicio termina la consulta; si no hay alertas se informa «No hay alertas activas»; si las hay, se muestran con su origen y fecha de actualización. Opcionalmente el usuario abre una alerta y obtiene su detalle. CU-05 solo consulta: las alertas las genera CU-10.

### Figura 18 · Robustez CU-05 — `fig-18-robustez-cu05.puml`

```plantuml
@startuml fig-18-robustez-cu05
title Figura 18 · Diagrama de robustez · CU-05 Revisar alertas de retrasos
left to right direction
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

actor "Responsable de proyecto / Jefa de Desarrollo" as RJ
boundary VistaAlertas
control ControlRevisionAlertas
entity PerfilUsuario
entity Proyecto
entity Alerta
entity FuenteInformacion

RJ --> VistaAlertas
VistaAlertas --> ControlRevisionAlertas
ControlRevisionAlertas --> PerfilUsuario
ControlRevisionAlertas --> Proyecto
ControlRevisionAlertas --> Alerta
ControlRevisionAlertas --> FuenteInformacion
@enduml
```

### Figura 19 · Secuencia CU-05 — `fig-19-secuencia-cu05.puml`

```plantuml
@startuml fig-19-secuencia-cu05
title Figura 19 · Diagrama de secuencia · CU-05 Revisar alertas de retrasos
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 8

actor "Responsable de proyecto / Jefa de Desarrollo" as RJ
boundary VistaAlertas as V
control ControlRevisionAlertas as C
entity PerfilUsuario as PU
entity Proyecto as P
entity Alerta as A
entity FuenteInformacion as FI

RJ -> V : solicitarAlertas()
V -> C : consultarAlertas()
C -> PU : verificarPermisos(usuario)
PU --> C : perfil
C -> P : listarAutorizados(perfil)
P --> C : proyectos
C -> A : listarActivas(proyectos)
alt falla del servicio
  A ->x C : error
  C --> V : error
  V --> RJ : "No fue posible completar la consulta"
else no hay alertas activas
  A --> C : lista vacía
  C --> V : sin alertas
  V --> RJ : "No hay alertas activas"
else hay alertas activas
  A --> C : alertas activas
  C -> FI : obtenerOrigenYFecha()
  FI --> C : origen y fecha de actualización
  C --> V : alertas, origen y fecha
  V --> RJ : lista de alertas
  opt el usuario abre una alerta
    RJ -> V : seleccionarAlerta(alerta)
    V -> C : consultarDetalleAlerta(alerta)
    C -> A : obtenerDetalle(alerta)
    A --> C : proyecto, condición, regla y fecha
    C --> V : detalle
    V --> RJ : detalle de la alerta
  end
end
@enduml
```

---

## 4.8 CU-08 · Comparar estado de proyectos

**Qué se modela.** La Jefa de Desarrollo o la Alta dirección eligen un período, seleccionan varios proyectos y comparan sus indicadores en ese mismo período (RF-12).

**Lectura de la Figura 20 (robustez).** `VistaComparacion` → `ControlComparacionProyectos`, que usa `PerfilUsuario`, `Proyecto`, `Indicador`, `ValorIndicador` y `FuenteInformacion`.

**Lectura de la Figura 21 (secuencia).** Tras elegir el período se listan los proyectos autorizados. Si el usuario selecciona menos de dos, el sistema pide «al menos dos proyectos». Con una selección válida se obtienen las definiciones de los indicadores y sus valores por proyecto (o «no disponible») y se muestra la comparación con su origen y fecha de actualización.

### Figura 20 · Robustez CU-08 — `fig-20-robustez-cu08.puml`

```plantuml
@startuml fig-20-robustez-cu08
title Figura 20 · Diagrama de robustez · CU-08 Comparar estado de proyectos
left to right direction
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

actor "Jefa de Desarrollo / Alta dirección" as JD
boundary VistaComparacion
control ControlComparacionProyectos
entity PerfilUsuario
entity Proyecto
entity Indicador
entity ValorIndicador
entity FuenteInformacion

JD --> VistaComparacion
VistaComparacion --> ControlComparacionProyectos
ControlComparacionProyectos --> PerfilUsuario
ControlComparacionProyectos --> Proyecto
ControlComparacionProyectos --> Indicador
ControlComparacionProyectos --> ValorIndicador
ControlComparacionProyectos --> FuenteInformacion
@enduml
```

### Figura 21 · Secuencia CU-08 — `fig-21-secuencia-cu08.puml`

```plantuml
@startuml fig-21-secuencia-cu08
title Figura 21 · Diagrama de secuencia · CU-08 Comparar estado de proyectos
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 8

actor "Jefa de Desarrollo / Alta dirección" as JD
boundary VistaComparacion as V
control ControlComparacionProyectos as C
entity PerfilUsuario as PU
entity Proyecto as P
entity Indicador as IND
entity ValorIndicador as VI
entity FuenteInformacion as FI

JD -> V : solicitarComparacion()
V -> C : iniciarComparacion()
C -> PU : verificarPermisos(usuario)
PU --> C : perfil
C --> V : períodos disponibles
JD -> V : seleccionarPeriodo(periodo)
V -> C : listarProyectos(periodo)
C -> P : listarPorPeriodo(periodo, perfil)
alt falla del servicio
  P ->x C : error
  C --> V : error
  V --> JD : "No fue posible completar la consulta"
else sin proyectos en el período
  P --> C : lista vacía
  C --> V : sin resultados
  V --> JD : "No se encontraron resultados"
else hay proyectos
  P --> C : proyectos
  C --> V : proyectos del período
  JD -> V : seleccionarProyectos(proyectos)
  V -> C : compararProyectos(proyectos, periodo)
  alt menos de dos proyectos seleccionados
    C --> V : selección insuficiente
    V --> JD : "Seleccione al menos dos proyectos"
  else selección válida
    C -> IND : obtenerDefiniciones()
    IND --> C : definiciones
    C -> VI : calcularValores(proyectos, periodo)
    VI --> C : valores o "no disponible" por proyecto
    C -> FI : obtenerOrigenYFecha()
    FI --> C : origen y fecha de actualización
    C --> V : comparación, origen y fecha
    V --> JD : proyectos comparados en el mismo período
  end
end
@enduml
```

---

## 4.9 CU-11 · Revisar problemas de sincronización

**Qué se modela.** El administrador de la plataforma revisa el historial de sincronizaciones, el estado de cada fuente y el detalle de una sincronización: resultado por fuente, incidencias y registros ambiguos o rechazados (RF-13). Es el lugar donde se consulta el resultado de una sincronización manual lanzada de forma asíncrona (Figura 11).

**Lectura de la Figura 22 (robustez).** `PanelAdministracion` → `ControlRevisionSincronizacion`, que usa `PerfilUsuario`, `Sincronizacion`, `ResultadoFuente`, `IncidenciaSincronizacion`, `ReferenciaOrigen` y `FuenteInformacion`.

**Lectura de la Figura 23 (secuencia).** Se verifica la autorización del administrador. Si no está autorizado, se deniega el acceso. Si lo está, se listan las sincronizaciones recientes (con la indicación de si hay una en curso) y la última actualización por fuente. Opcionalmente se abre una sincronización y se muestran sus fechas, el resultado por fuente, las incidencias (fuente sin respuesta, estructura incompatible, registro rechazado) y los registros ambiguos.

### Figura 22 · Robustez CU-11 — `fig-22-robustez-cu11.puml`

```plantuml
@startuml fig-22-robustez-cu11
title Figura 22 · Diagrama de robustez · CU-11 Revisar problemas de sincronización
left to right direction
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

actor "Administrador de la plataforma" as AD
boundary PanelAdministracion
control ControlRevisionSincronizacion
entity PerfilUsuario
entity Sincronizacion
entity ResultadoFuente
entity IncidenciaSincronizacion
entity ReferenciaOrigen
entity FuenteInformacion

AD --> PanelAdministracion
PanelAdministracion --> ControlRevisionSincronizacion
ControlRevisionSincronizacion --> PerfilUsuario
ControlRevisionSincronizacion --> Sincronizacion
ControlRevisionSincronizacion --> ResultadoFuente
ControlRevisionSincronizacion --> IncidenciaSincronizacion
ControlRevisionSincronizacion --> ReferenciaOrigen
ControlRevisionSincronizacion --> FuenteInformacion
@enduml
```

### Figura 23 · Secuencia CU-11 — `fig-23-secuencia-cu11.puml`

```plantuml
@startuml fig-23-secuencia-cu11
title Figura 23 · Diagrama de secuencia · CU-11 Revisar problemas de sincronización
autonumber
hide footbox
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam ParticipantPadding 8

actor "Administrador de la plataforma" as AD
boundary PanelAdministracion as V
control ControlRevisionSincronizacion as C
entity PerfilUsuario as PU
entity Sincronizacion as SY
entity ResultadoFuente as RF
entity IncidenciaSincronizacion as IS
entity ReferenciaOrigen as RO
entity FuenteInformacion as FI

AD -> V : solicitarRevisionSincronizaciones()
V -> C : consultarSincronizaciones()
C -> PU : verificarAutorizacion(usuario, "revisarSincronizaciones")
alt usuario no autorizado
  PU --> C : denegado
  C --> V : acceso denegado
  V --> AD : "No tiene permiso para esta acción"
else usuario autorizado
  PU --> C : autorizado
  C -> SY : listarRecientes()
  alt falla del servicio
    SY ->x C : error
    C --> V : error
    V --> AD : "No fue posible completar la consulta"
  else no hay sincronizaciones registradas
    SY --> C : lista vacía
    C --> V : sin sincronizaciones
    V --> AD : "Aún no hay sincronizaciones"
  else hay sincronizaciones
    SY --> C : sincronizaciones con resultado
    C -> SY : hayEnCurso()
    SY --> C : en curso (sí / no)
    C -> FI : obtenerOrigenYFecha()
    FI --> C : última actualización por fuente
    C --> V : historial y estado de las fuentes
    V --> AD : historial de sincronizaciones

    opt el administrador abre una sincronización
      AD -> V : seleccionarSincronizacion(sincronizacion)
      V -> C : consultarDetalle(sincronizacion)
      C -> SY : obtenerDetalle(sincronizacion)
      SY --> C : fechas, resultado y observación
      C -> RF : listarPorSincronizacion(sincronizacion)
      RF --> C : resultado por fuente
      C -> IS : listarPorResultado(resultados)
      IS --> C : incidencias (fuente sin respuesta, estructura, rechazo)
      C -> RO : listarAmbiguas()
      RO --> C : registros ambiguos o rechazados
      C --> V : detalle e incidencias
      V --> AD : resultado por fuente, incidencias y registros observados
    end
  end
end
@enduml
```

---

## 4.10 Diagrama de clases de dominio con operaciones

**Qué se modela.** Las 17 entidades de la sección 3 con las operaciones que las secuencias de las figuras 7 a 23 les asignan. Solo hay entidades: las vistas, los controles y los adaptadores pertenecen a las vistas de procesos y de desarrollo. Las asociaciones, multiplicidades, composiciones y la restricción `{xor}` de `ReferenciaOrigen` son las de la Figura 3 y no cambian; los atributos se conservan como en el diccionario (3.4) y por eso no se repiten aquí.

**Nota sobre `RegistroEvaluacion.registrar`.** Se invoca con los parámetros que corresponden al resultado: `fallida` y `omitida` envían solo el resultado y la observación; `completada` envía además los contadores (`evaluados`, `noEvaluables`, `alertasNuevas`).

### Figura 24 · Clases (solo entidades) — `fig-24-clases-entidades.puml`

```plantuml
@startuml fig-24-clases-entidades
title Figura 24 · Diagrama de clases actualizado · solo entidades del dominio, con sus operaciones
skinparam backgroundColor white
skinparam shadowing false
skinparam defaultFontName Arial
skinparam classAttributeIconSize 0
skinparam linetype ortho
hide empty members

class Proyecto {
  + listarPorPeriodo(periodo, perfil)
  + filtrar(periodo, criterio, perfil)
  + listarAutorizados(perfil)
  + obtenerDetalle(proyecto, perfil)
  + listarPorVersion(versionDatos)
  + guardarConsolidados(registros)
}
class Iniciativa {
  + listarPorProyecto(proyecto)
  + guardarConsolidadas(registros)
}
class Requerimiento {
  + listarPorProyecto(proyecto)
  + guardarConsolidados(registros)
}
class SeguimientoSemanal {
  + listarPorProyecto(proyecto)
  + guardarSeguimientos(registros)
}
class Hito {
  + listarPorProyecto(proyectos)
}
class Indicador {
  + obtenerDefiniciones()
}
class ValorIndicador {
  + calcularValores(proyectos, periodo)
}
class ReglaAlerta {
  + obtenerVigentes()
}
class Alerta {
  + listarActivas(proyectos)
  + existeActiva(proyecto, condicion)
  + registrar(proyecto, regla, condicion, fecha)
  + obtenerDetalle(alerta)
}
class Notificacion {
  + crear(alerta, destinatario)
  + marcarEnviada(fecha)
  + marcarFallida(causa)
}
class RegistroEvaluacion {
  + existeEvaluacion(versionDatos, reglas)
  + registrar(resultado, observacion, evaluados, noEvaluables, alertasNuevas)
}
class FuenteInformacion {
  + obtenerConfiguracion(fuentes)
  + obtenerOrigenYFecha()
  + actualizarFecha(fuente, fecha)
}
class ReferenciaOrigen {
  + listarPorRegistros(proyectos)
  + listarAmbiguas()
  + registrarReferencias(registros, estado)
}
class Sincronizacion {
  + hayEnCurso()
  + iniciar(tipo)
  + obtenerUltimaValida()
  + registrarResultado(resultado, observacion)
  + listarRecientes()
  + obtenerDetalle(sincronizacion)
}
class ResultadoFuente {
  + registrar(fuente, estadoConsulta, cantidadValidos, cantidadObservados)
  + listarPorSincronizacion(sincronizacion)
}
class IncidenciaSincronizacion {
  + registrar(tipo, descripcion)
  + listarPorResultado(resultados)
}
class PerfilUsuario {
  + verificarPermisos(usuario)
  + verificarAutorizacion(usuario, accion)
}

Sincronizacion "1" *-- "1..*" ResultadoFuente : compone
ResultadoFuente "1" *-- "0..*" IncidenciaSincronizacion : reporta
FuenteInformacion "1" -- "0..*" ResultadoFuente : fue consultada en
Sincronizacion "1" -- "0..*" RegistroEvaluacion : es evaluada en
RegistroEvaluacion "0..*" -- "1..*" ReglaAlerta : aplica
RegistroEvaluacion "1" -- "0..*" Alerta : genera
ReglaAlerta "1" -- "0..*" Alerta : origina
Alerta "1" -- "0..*" Notificacion : se notifica con
Proyecto "1" -- "0..*" Alerta : registra
Proyecto "0..1" -- "0..*" Iniciativa : vinculación propuesta
Proyecto "0..1" -- "0..*" Requerimiento : vinculación propuesta
Proyecto "0..1" -- "0..*" SeguimientoSemanal : seguimiento asociado
Proyecto "1" -- "0..*" Hito : tiene
Proyecto "1" -- "0..*" ValorIndicador : presenta
Indicador "1" -- "0..*" ValorIndicador : define
FuenteInformacion "1" -- "0..*" SeguimientoSemanal : provee
FuenteInformacion "1" -- "0..*" ReferenciaOrigen : identifica origen
ReferenciaOrigen "0..*" -- "0..1" Proyecto : corresponde {xor}
ReferenciaOrigen "0..*" -- "0..1" Iniciativa : corresponde {xor}
ReferenciaOrigen "0..*" -- "0..1" Requerimiento : corresponde {xor}
PerfilUsuario "0..*" -- "0..*" Proyecto : puede consultar

note bottom of ReferenciaOrigen
  {xor}: una referencia confirmada se vincula con
  exactamente UNO entre Proyecto, Iniciativa y
  Requerimiento; si es ambigua o pendiente, con ninguno.
end note
@enduml
```

---

## 4.11 Trazabilidad: caso de uso → diagramas → entidades

| Caso de uso | Robustez | Secuencia | Entidades que usa |
|---|---|---|---|
| CU-01 (incluye CU-04) | Figura 6 | Figura 7 | PerfilUsuario, Proyecto, Hito, Indicador, ValorIndicador, Alerta, FuenteInformacion, ReferenciaOrigen |
| CU-02 | Figura 14 | Figura 15 | PerfilUsuario, Proyecto, Iniciativa, Requerimiento, Hito, SeguimientoSemanal, ReferenciaOrigen, FuenteInformacion |
| CU-04 | Figura 16 | Figura 17 | PerfilUsuario, Proyecto, Indicador, ValorIndicador, Alerta, FuenteInformacion, ReferenciaOrigen |
| CU-05 | Figura 18 | Figura 19 | PerfilUsuario, Proyecto, Alerta, FuenteInformacion |
| CU-08 | Figura 20 | Figura 21 | PerfilUsuario, Proyecto, Indicador, ValorIndicador, FuenteInformacion |
| CU-09 | Figura 8 | Figuras 9, 10 y 11 | PerfilUsuario, FuenteInformacion, Sincronizacion, ResultadoFuente, IncidenciaSincronizacion, ReferenciaOrigen, Proyecto, Iniciativa, Requerimiento, SeguimientoSemanal |
| CU-10 | Figura 12 | Figura 13 | Sincronizacion, Proyecto, Hito, ReglaAlerta, RegistroEvaluacion, Alerta, Notificacion |
| CU-11 | Figura 22 | Figura 23 | PerfilUsuario, Sincronizacion, ResultadoFuente, IncidenciaSincronizacion, ReferenciaOrigen, FuenteInformacion |

### Operaciones nuevas por entidad

| Entidad | Operación | Figuras (secuencia) |
|---|---|---|
| PerfilUsuario | `verificarPermisos(usuario)` | 7, 15, 17, 19, 21 |
| | `verificarAutorizacion(usuario, accion)` | 11, 23 |
| Proyecto | `listarPorPeriodo(periodo, perfil)` | 7, 17, 21 |
| | `filtrar(periodo, criterio, perfil)` | 7 |
| | `listarAutorizados(perfil)` | 15, 19 |
| | `obtenerDetalle(proyecto, perfil)` | 15 |
| | `listarPorVersion(versionDatos)` | 13 |
| | `guardarConsolidados(registros)` | 10 |
| Iniciativa | `listarPorProyecto(proyecto)` | 15 |
| | `guardarConsolidadas(registros)` | 10 |
| Requerimiento | `listarPorProyecto(proyecto)` | 15 |
| | `guardarConsolidados(registros)` | 10 |
| SeguimientoSemanal | `listarPorProyecto(proyecto)` | 15 |
| | `guardarSeguimientos(registros)` | 10 |
| Hito | `listarPorProyecto(proyectos)` | 7, 13, 15 |
| Indicador | `obtenerDefiniciones()` | 7, 17, 21 |
| ValorIndicador | `calcularValores(proyectos, periodo)` | 7, 17, 21 |
| ReglaAlerta | `obtenerVigentes()` | 13 |
| Alerta | `listarActivas(proyectos)` | 7, 17, 19 |
| | `existeActiva(proyecto, condicion)` | 13 |
| | `registrar(proyecto, regla, condicion, fecha)` | 13 |
| | `obtenerDetalle(alerta)` | 19 |
| Notificacion | `crear(alerta, destinatario)` | 13 |
| | `marcarEnviada(fecha)` | 13 |
| | `marcarFallida(causa)` | 13 |
| RegistroEvaluacion | `existeEvaluacion(versionDatos, reglas)` | 13 |
| | `registrar(resultado, observacion, evaluados, noEvaluables, alertasNuevas)` | 13 |
| FuenteInformacion | `obtenerConfiguracion(fuentes)` | 9 |
| | `obtenerOrigenYFecha()` | 7, 15, 17, 19, 21, 23 |
| | `actualizarFecha(fuente, fecha)` | 10 |
| ReferenciaOrigen | `listarPorRegistros(proyectos)` | 7, 15, 17 |
| | `listarAmbiguas()` | 15, 23 |
| | `registrarReferencias(registros, estado)` | 10 |
| Sincronizacion | `hayEnCurso()` | 11, 23 |
| | `iniciar(tipo)` | 9, 11 |
| | `obtenerUltimaValida()` | 13 |
| | `registrarResultado(resultado, observacion)` | 9, 10 |
| | `listarRecientes()` | 23 |
| | `obtenerDetalle(sincronizacion)` | 23 |
| ResultadoFuente | `registrar(fuente, estadoConsulta, cantidadValidos, cantidadObservados)` | 9, 10 |
| | `listarPorSincronizacion(sincronizacion)` | 23 |
| IncidenciaSincronizacion | `registrar(tipo, descripcion)` | 9, 10 |
| | `listarPorResultado(resultados)` | 23 |

### Mensajes asíncronos de la vista

| Mensaje | Origen → destino | Figura | Por qué es asíncrono |
|---|---|---|---|
| `encolarSincronizacion(idSincronizacion)` | `ControlIntegracion` (api) → `Planificador` (worker), vía BullMQ sobre Redis | 11 | La sincronización puede tardar minutos; la api responde «en curso» sin esperar. |
| `enviarCorreo(notificacion)` y `resultadoEnvio(...)` | `ControlAlertasDesviaciones` ↔ `AdaptadorCorreo` | 13 | La evaluación no debe esperar la entrega; una falla del SMTP no oculta la alerta. |

---
