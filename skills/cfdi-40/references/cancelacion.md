# Cancelación de CFDI — esquema del SAT 2026 y lógica de implementación

Fuentes: *Esquema de cancelación de CFDI 2026* (SAT), CFF art. 29-A (párrafos 4 y 6), LISR art. 113-G fr. V, RMF 2026 reglas 2.7.1.34, 2.7.1.35, 2.7.5.6 y 3.13.29, y la documentación de los web services de Cancelación, Consulta CFDI, Consulta CFDI Relacionados y Aceptación/Rechazo (sat.gob.mx → Factura electrónica → Material adicional).
> Lo marcado **(verificar)** no viene del esquema del SAT: es práctica de PAC o implementación y debe confirmarse contra el sandbox del PAC.

## 1. Normatividad que gobierna la lógica
| Norma | Qué fija | Efecto en la implementación |
|---|---|---|
| CFF 29-A (reforma 2017) | El receptor es informado de la cancelación y puede aceptarla o rechazarla (disponible desde 01/11/2018) | Dos caminos: sin aceptación / con aceptación |
| CFF 29-A (reforma 2021, vigente 01/01/2022) | Al cancelar se debe indicar el **motivo** | Motivo obligatorio (01–04) |
| CFF 29-A párr. 4 | Cancelación a más tardar en el mes en que se deba presentar la declaración anual de ISR del ejercicio de emisión | Advertir; el SAT lo rechaza (códigos 2xx/3xx del PAC) |
| CFF 29-A párr. 6 | Si el CFDI ampara ingresos, hay que **justificar y soportar documentalmente** el motivo | Guardar bitácora y acuse; no basta el acuse |
| LISR 113-G fr. V | RESICO: cancelar un CFDI **global** solo en el mes en que se generó | Advertencia para RESICO (la regla 3.13.29 habla además de «último día de abril del ejercicio siguiente»: **verificar** cuál aplica) |
| RMF 2.7.1.34 | Proceso de aceptación del receptor | Estado «En espera de aceptación» + seguimiento |
| RMF 2.7.1.35 | Supuestos de cancelación **sin** aceptación | Ver §3 |
| RMF 2.7.5.6 | Nómina 2025 con errores: corregir por única vez, nuevo CFDI a más tardar 28/02/2026 y cancelar los sustituidos | Caso especial de nómina; ventana vencida tras esa fecha |
| RMF 3.13.29 | RESICO cancela globales a más tardar el último día de abril del ejercicio siguiente | Ver LISR 113-G |

## 2. Estatus del CFDI en el proceso
`Vigente` → (`Cancelable sin aceptación` | `Cancelable con aceptación` | `No cancelable`) → `Cancelado`.
- **No cancelable = tiene al menos un documento relacionado vigente.** Hay que cancelar primero los relacionados.
- Al **solicitar** la cancelación de un CFDI sustituido (motivo 01), el vínculo con su sustituto **se rompe automáticamente** y el original pasa a cancelable (sin o con aceptación, según proceda). Por eso el sustituto declarado **no** cuenta como bloqueo.
- Estatus de la solicitud: `En proceso` · `Cancelado sin aceptación` · `Cancelado con aceptación` · `Plazo vencido` (positiva ficta) · `Solicitud rechazada` (el CFDI sigue **Vigente**).

## 3. Cuándo NO se requiere aceptación (regla 2.7.1.35)
Cualquiera de estos supuestos → cancelación sin aceptación del receptor:
1. CFDI por un total **≤ $1,000.00**.
2. CFDI de **nómina**.
3. CFDI de **egreso**.
4. CFDI de **traslado**.
5. Emitidos en «Mis cuentas».
6. CFDI de retenciones e información de pagos.
7. Emitidos por la Federación (derechos, productos y aprovechamientos).
8. CFDI de ingreso expedidos a contribuyentes del RIF.
9. **Dentro de las 24 horas siguientes a la emisión**.
10. Operaciones con el **público en general** (`XAXX010101000`).
11. Recibidos por **residentes en el extranjero**.
12. CFDI emitidos por integrantes del sistema financiero.

**Excepciones (siempre con aceptación aunque encajen arriba):**
- CFDI con **Complemento de Pagos**, sin importar el monto.
- Ingresos/egresos con complemento **Hidrocarburos y Petrolíferos**, e ingresos con **Carta Porte** cuyo `BienesTransp` lleve `15101505`, `15101514` o `15101515`.
- Traslados con **Carta Porte** cuya `ClaveProdServ` sea `15101505`, `15101514` o `15101515`.

> La autoridad es siempre el estatus que devuelve la consulta al SAT (`EsCancelable`). La regla sirve para **anticipar** y explicar al usuario, no para decidir.

## 4. Motivos (c_MotivoCancelacion)
| Clave | Cuándo | Folio de sustitución | Después de cancelar |
|---|---|---|---|
| **01** Comprobante emitido con errores **con relación** | La operación sigue pero requiere cambios de fondo o forma (montos, claves, descripciones) | **Obligatorio** (UUID del CFDI que lo sustituye) | El nuevo CFDI ya existe y lo relaciona |
| **02** Comprobante emitido con errores **sin relación** | Duplicado o no debió emitirse; no hay reemplazo directo (p. ej. RFC del cliente totalmente erróneo) | No lleva | Cancelar **primero**, emitir el correcto **después** |
| **03** **No se llevó a cabo la operación** | La operación se extinguió antes de entregar el bien, prestar el servicio o recibir pago | No lleva | No se emite reemplazo; el folio queda cancelado sin folios asociados |
| **04** Operación nominativa relacionada en **factura global** | Un cliente pide su factura nominativa de una venta ya incluida en la global | No lleva | Cancelar la global → emitir la nominativa → reexpedir la global sin esa venta |

### Orden correcto para el motivo 01 (sustitución)
1. Emitir el CFDI correcto con **TipoRelacion `04`** (sustitución de los CFDI previos) apuntando al UUID erróneo.
2. Cancelar el original con motivo **01** y el UUID del nuevo como folio de sustitución.
3. Resultado: original `Cancelado`, nuevo `Vigente`. Con aceptación y sin respuesta en 3 días hábiles → **positiva ficta** y se cancela.

Validaciones locales útiles: el sustituto existe, está **vigente**, y su `CfdiRelacionados` incluye el UUID cancelado con tipo `04`; si no, el SAT responde **312** (UUID no relacionado de acuerdo al motivo). El motivo **04** solo tiene sentido sobre la **factura global** (receptor `XAXX010101000`).

## 5. Procesos
**Sin aceptación:** consultar estado (`Cancelable sin aceptación`) → solicitar cancelación con motivo → autorizar con CSD o e.firma → validación → el sistema cancela y genera el acuse del emisor.

**Con aceptación:** consultar estado (`Cancelable con aceptación`) → solicitar con motivo y firma → el receptor recibe aviso en **Buzón Tributario** («Recibiste una solicitud de cancelación de factura, consulta tu Buzón Tributario») → el receptor **acepta** (CFDI cancelado + acuse; se puede masivamente) o **rechaza** (CFDI sigue Vigente + acuse de rechazo) → sin respuesta en **3 días hábiles** se cancela por **plazo vencido**.

## 6. Servicios web del SAT
| Servicio | Para qué | Quién lo usa |
|---|---|---|
| Cancelación | Solicitar la cancelación | Emisor (vía PAC) |
| Aceptación / Rechazo | Consultar solicitudes recibidas y aceptarlas o rechazarlas | **Receptor** |
| Consulta de CFDI | Estatus del comprobante y de su cancelación, con **motivo y folio de sustitución** | Cualquiera |
| Consulta de CFDI Relacionados | Documentos relacionados a un CFDI | Solo PAC (UUID + RFC emisor; 2000 existen relacionados, 2001 no) |

## 7. Nota de crédito vs. cancelación
- **Egreso (nota de crédito):** devoluciones, descuentos y bonificaciones (deducibilidad) o restar montos de un ingreso (p. ej. aplicación de anticipos). **No sustituye** la cancelación de un ingreso.
- **Cancelación:** la operación no se realizó, se facturó al cliente equivocado o hay datos incorrectos (monto, RFC, producto o servicio).

## 8. Consulta de estatus y códigos (implementación)
Parámetros de consulta: RFC emisor, RFC receptor, **total** (`1234.560000`, 6 decimales sin comas) y UUID; el SAT compara exacto.
| Campo | Valores |
|---|---|
| `CodigoEstatus` | `S` correcto · `N - 601` expresión impresa no válida (datos de consulta mal: **no se arregla esperando**) · `N - 602` no encontrado (el PAC tiene hasta ~72 h para reportar el timbre) |
| `Estado` | Vigente · Cancelado · No Encontrado |
| `EsCancelable` | Cancelable sin aceptación · Cancelable con aceptación · No cancelable |
| `EstatusCancelacion` | En proceso · Solicitud rechazada · Cancelado sin aceptación · Cancelado con aceptación · Plazo vencido |

Respuesta de la solicitud (PAC): **201** solicitud recibida (**no** es cancelado: hay que consultar) · 202 ya cancelado previamente · 203 UUID no corresponde al emisor · 204 no aplicable para cancelación · 205 UUID no existe · 206 no es del sector primario · 301 XML mal formado · 302 sello mal formado o inválido · 303 sello no corresponde al emisor · 304 certificado revocado o caduco · 305 certificado inválido · 310 uso de e.firma inválido · 311 motivo no válido · 312 UUID no relacionado de acuerdo al motivo.

## 9. Diseño recomendado (patrón optimizado)
1. **Consultar antes de enviar** y después de cualquier corte (reconciliación): nunca reenviar sin saber el estado real.
2. **Estado por UUID**, no por lote: cola → consultando → bloqueado / en proceso / esperando aceptación → cancelado | rechazado | error.
3. **Anticipar la aceptación** con la §3 y decirlo al usuario; la respuesta del SAT manda.
4. **201 ≠ cancelado.** Marcar «en proceso» y seguir consultando.
5. **Guardar el acuse antes** de cambiar el estado final (es el soporte documental, CFF 29-A párr. 6).
6. **Seguimiento** con backoff hasta cubrir los 3 días hábiles del receptor (en OKEA: 168 h = 7 días naturales, que cubre fin de semana y festivos); «No encontrado» se reintenta ~72 h; 601 pasa a error corregible.
7. **Reintentar un rechazo** debe poder enviar otra solicitud aunque el SAT siga mostrando «Solicitud rechazada».
8. **Bloqueo explicado:** si es «No cancelable», listar los relacionados vigentes (tipo, UUID, fecha) para que el usuario sepa qué cancelar primero; el sustituto del motivo 01 no cuenta.
9. **Idempotencia:** huella del layout + índice único parcial por (empresa, UUID) en estados vivos; lease atómico por UUID para el worker.
10. **Efectos colaterales:** cancelar un tipo **P** (o un ingreso PPD con pagos) reabre saldos; avisar al usuario.
11. **Ofrecer nota de crédito** cuando lo que se quiere es una devolución/descuento y no anular la operación.
