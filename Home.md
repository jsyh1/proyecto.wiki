# Diseño del modelo entidad-relación (DER)

## 1. Objetivo

Diseñar el modelo entidad-relación de la base de datos para una aplicación de gestión de parqueaderos desarrollada en Java Springboot, con arquitectura MVC e interfaz de escritorio JavaFX/FXML.

El modelo define las entidades, sus atributos, las claves primarias y foráneas, las relaciones y las cardinalidades necesarias para almacenar la información de usuarios, vehículos, centros comerciales, tarifas, sesiones de parqueadero, accesos detectados por cámaras, beneficios QR, ahorro de horas y pagos.

## 2. Alcance del sistema

La aplicación permitirá:

- Registrar usuarios e iniciar sesión.
- Registrar uno o varios vehículos por usuario.
- Gestionar varios centros comerciales y los comercios que funcionan dentro de ellos.
- Registrar las detecciones de placas realizadas por cámaras de acceso.
- Crear sesiones de parqueadero cuando una entrada sea confirmada.
- Consultar la duración de una sesión y calcular su costo según la tarifa aplicable.
- Validar códigos QR emitidos por comercios para conceder beneficios.
- Administrar un saldo de horas gratuitas por usuario y registrar cada abono o consumo.
- Registrar los intentos y resultados de los pagos del parqueadero.

### 2.1. Reglas de negocio asumidas

1. La aplicación puede gestionar varios centros comerciales.
2. Cada centro comercial tiene una tarifa general por hora, con fechas de vigencia para conservar el historial de precios.
3. Cada sesión conserva la referencia de la tarifa que se le aplicó.
4. Un usuario puede registrar varios vehículos.
5. Cada vehículo registrado pertenece a un usuario.
6. Una sesión representa una estancia confirmada de un vehículo en un centro comercial.
7. Las detecciones de las cámaras se almacenan por separado de las sesiones de parqueadero.
8. Los comercios pueden emitir beneficios QR.
9. Cada beneficio QR solo puede consumirse una vez. Los intentos rechazados pueden conservarse como historial, pero no deben consumir el beneficio.
10. Las horas gratuitas se descuentan de las horas facturables de una sesión, de acuerdo con las reglas de cálculo del sistema.
11. Cada usuario tiene una cuenta de ahorro de horas.
12. El historial de movimientos permite auditar cómo se obtiene el saldo de horas.
13. Una sesión puede tener varios intentos de pago o pagos parciales.
14. Las contraseñas se almacenan como hash seguro, nunca como texto plano.
15. Los datos completos de tarjetas bancarias no deben almacenarse en la base de datos de la aplicación; los pagos se procesan mediante un proveedor de pagos seguro.

> **Nota sobre las tarifas:** este modelo asume una tarifa general por hora para cada centro comercial. Si el proyecto requiere tarifas diferentes por tipo de vehículo, día u horario, será necesario ampliar la entidad `TARIFA` y sus reglas.

## 3. Diferencia entre centro comercial y comercio

En este modelo, `CENTRO_COMERCIAL` representa el establecimiento que administra el parqueadero y aplica las tarifas. `COMERCIO` representa una tienda u otro establecimiento dentro del centro comercial que puede emitir beneficios QR.

Esta separación permite que una tienda conceda horas gratuitas u otro beneficio sin confundirla con la entidad que administra el cobro del parqueadero.

## 4. Entidades y atributos

**Convenciones:**

- **PK:** clave primaria; identifica de forma única cada registro.
- **FK:** clave foránea; referencia un registro de otra entidad.
- **UK:** restricción de unicidad; impide duplicados en el atributo indicado.
- Los tipos mostrados son conceptuales. Los tipos SQL concretos dependerán del motor de base de datos elegido.

### 4.1. USUARIO

Representa a la persona que utiliza la aplicación.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_usuario` | PK | Identificador único del usuario. |
| `nombre` | — | Nombre de la persona. |
| `apellido` | — | Apellido de la persona. |
| `documento` | UK | Documento de identidad único. |
| `correo` | UK | Correo utilizado para identificar la cuenta. |
| `telefono` | — | Número de contacto. |
| `password_hash` | — | Hash seguro de la contraseña. |

### 4.2. VEHICULO

Representa un vehículo registrado por un usuario.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_vehiculo` | PK | Identificador único del vehículo. |
| `id_usuario` | FK → `USUARIO.id_usuario` | Usuario al que pertenece el vehículo registrado. |
| `placa` | UK | Placa del vehículo; debe evitar duplicados. |
| `marca` | — | Fabricante del vehículo. |
| `modelo` | — | Modelo del vehículo. |
| `color` | — | Color del vehículo. |

### 4.3. CENTRO_COMERCIAL

Representa un centro comercial que administra un parqueadero.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_centro` | PK | Identificador único del centro comercial. |
| `nombre` | — | Nombre del centro comercial. |
| `direccion` | — | Dirección física. |
| `estado` | — | Estado operativo, por ejemplo, activo o inactivo. |

### 4.4. COMERCIO

Representa una tienda o establecimiento dentro de un centro comercial.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_comercio` | PK | Identificador único del comercio. |
| `id_centro` | FK → `CENTRO_COMERCIAL.id_centro` | Centro comercial al que pertenece. |
| `nombre` | — | Nombre del establecimiento. |
| `tipo` | — | Categoría del establecimiento. |
| `estado` | — | Estado operativo del comercio. |

### 4.5. TARIFA

Define el precio por hora aplicable al parqueadero de un centro comercial durante un periodo.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_tarifa` | PK | Identificador único de la tarifa. |
| `id_centro` | FK → `CENTRO_COMERCIAL.id_centro` | Centro comercial que aplica la tarifa. |
| `valor_hora` | — | Precio por hora. |
| `fecha_inicio` | — | Inicio de la vigencia. |
| `fecha_fin` | — | Fin de la vigencia; puede ser nulo si continúa vigente. |
| `estado` | — | Estado de la tarifa. |

**Regla:** una sesión debe conservar la tarifa aplicada. Los cambios de precio no deben alterar el cálculo histórico de sesiones anteriores.

### 4.6. SESION_PARQUEADERO

Representa una estancia confirmada de un vehículo en un centro comercial.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_sesion` | PK | Identificador único de la sesión. |
| `id_vehiculo` | FK → `VEHICULO.id_vehiculo` | Vehículo estacionado. |
| `id_centro` | FK → `CENTRO_COMERCIAL.id_centro` | Centro comercial donde ocurre la sesión. |
| `id_tarifa` | FK → `TARIFA.id_tarifa` | Tarifa aplicada a la sesión. |
| `fecha_entrada` | — | Fecha y hora de entrada confirmada. |
| `fecha_salida` | — | Fecha y hora de salida; nula mientras la sesión siga abierta. |
| `horas_facturables` | — | Horas o fracción de horas sujetas a cobro, según la regla de redondeo. |
| `horas_gratuitas` | — | Horas gratuitas aplicadas a la sesión. |
| `monto_total` | — | Total calculado para la sesión. |
| `estado` | — | Estado de la sesión, por ejemplo, abierta, pendiente de pago o cerrada. |

**Regla:** el tiempo transcurrido puede calcularse usando la hora actual mientras la sesión esté abierta. No es necesario actualizar un contador en la base de datos cada segundo.

### 4.7. REGISTRO_ACCESO

Almacena los eventos detectados por la cámara de entrada o salida.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_acceso` | PK | Identificador único del evento. |
| `id_centro` | FK → `CENTRO_COMERCIAL.id_centro` | Centro comercial donde se detectó el evento. |
| `id_sesion` | FK opcional → `SESION_PARQUEADERO.id_sesion` | Sesión asociada, si la detección se pudo vincular. |
| `placa_detectada` | — | Texto de la placa reconocido por la cámara. |
| `fecha_hora` | — | Fecha y hora de la detección. |
| `tipo_evento` | — | Entrada o salida detectada. |
| `resultado_deteccion` | — | Resultado del reconocimiento, por ejemplo, reconocido, fallido o pendiente. |

**Regla:** una detección de cámara no equivale automáticamente a una sesión. Puede existir un evento fallido o una placa que no se logre identificar.

### 4.8. QR_BENEFICIO

Define un beneficio emitido por un comercio y representado por un código QR.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_beneficio` | PK | Identificador único del beneficio. |
| `id_comercio` | FK → `COMERCIO.id_comercio` | Comercio que emite el beneficio. |
| `codigo` | UK | Código único asociado al QR. |
| `tipo_beneficio` | — | Tipo de beneficio ofrecido. |
| `horas_otorgadas` | — | Cantidad de horas concedidas, si aplica. |
| `fecha_inicio` | — | Inicio de la vigencia. |
| `fecha_fin` | — | Fin de la vigencia. |
| `estado` | — | Estado del beneficio, por ejemplo, disponible, vencido o desactivado. |

El código QR debe validarse en el sistema. No se debe confiar únicamente en que el dispositivo haya leído un código visualmente válido.

### 4.9. VALIDACION_QR

Registra los intentos de validar un beneficio QR durante una sesión.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_validacion` | PK | Identificador único de la validación. |
| `id_beneficio` | FK → `QR_BENEFICIO.id_beneficio` | Beneficio que se intentó utilizar. |
| `id_sesion` | FK → `SESION_PARQUEADERO.id_sesion` | Sesión en la que se intenta aplicar el beneficio. |
| `fecha_validacion` | — | Fecha y hora del intento. |
| `resultado` | — | Resultado de la validación, por ejemplo, aprobado o rechazado. |
| `horas_aplicadas` | — | Horas realmente concedidas en la sesión. |

**Regla de uso único:** un beneficio solo puede tener una validación aprobada que lo consuma. Los intentos rechazados pueden permanecer en el historial. Esta regla debe reforzarse en la base de datos y mediante una operación transaccional para evitar dos consumos simultáneos.

### 4.10. CUENTA_AHORRO

Representa la cuenta de horas gratuitas de un usuario.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_ahorro` | PK | Identificador único de la cuenta. |
| `id_usuario` | FK + UK → `USUARIO.id_usuario` | Usuario titular; único para garantizar una cuenta por usuario. |
| `saldo_horas` | — | Saldo actual de horas gratuitas. |
| `fecha_actualizacion` | — | Fecha y hora de la última actualización. |

### 4.11. MOVIMIENTO_AHORRO

Registra cada abono o consumo de horas gratuitas.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_movimiento` | PK | Identificador único del movimiento. |
| `id_ahorro` | FK → `CUENTA_AHORRO.id_ahorro` | Cuenta afectada. |
| `id_sesion` | FK opcional → `SESION_PARQUEADERO.id_sesion` | Sesión relacionada con el consumo, si aplica. |
| `tipo_movimiento` | — | Tipo de movimiento, por ejemplo, abono o descuento. |
| `horas` | — | Cantidad de horas del movimiento. |
| `fecha` | — | Fecha y hora del movimiento. |

El saldo permite consultar rápidamente las horas disponibles; los movimientos permiten auditar cómo se obtuvo ese saldo. Cada operación debe actualizar el saldo y registrar el movimiento de forma consistente.

### 4.12. PAGO

Registra los intentos y resultados de los pagos asociados a una sesión.

| Atributo | Clave | Descripción |
|---|---|---|
| `id_pago` | PK | Identificador único del pago. |
| `id_sesion` | FK → `SESION_PARQUEADERO.id_sesion` | Sesión que se está pagando. |
| `monto` | — | Valor del intento o pago. |
| `fecha_pago` | — | Fecha y hora del registro del pago. |
| `metodo_pago` | — | Medio de pago utilizado. |
| `estado` | — | Estado, por ejemplo, pendiente, aprobado o rechazado. |
| `referencia_transaccion` | — | Referencia devuelta por el proveedor de pagos, si aplica. |

Una sesión puede tener varios intentos de pago o pagos parciales. La aplicación debe verificar la confirmación del proveedor antes de considerar un pago aprobado.

## 5. Claves primarias y foráneas

### 5.1. Claves primarias

Cada entidad tiene una clave primaria que identifica de forma única sus registros:

- `USUARIO`: `id_usuario`
- `VEHICULO`: `id_vehiculo`
- `CENTRO_COMERCIAL`: `id_centro`
- `COMERCIO`: `id_comercio`
- `TARIFA`: `id_tarifa`
- `SESION_PARQUEADERO`: `id_sesion`
- `REGISTRO_ACCESO`: `id_acceso`
- `QR_BENEFICIO`: `id_beneficio`
- `VALIDACION_QR`: `id_validacion`
- `CUENTA_AHORRO`: `id_ahorro`
- `MOVIMIENTO_AHORRO`: `id_movimiento`
- `PAGO`: `id_pago`

### 5.2. Claves foráneas

| Entidad de origen | Clave foránea | Entidad referenciada |
|---|---|---|
| `VEHICULO` | `id_usuario` | `USUARIO` |
| `COMERCIO` | `id_centro` | `CENTRO_COMERCIAL` |
| `TARIFA` | `id_centro` | `CENTRO_COMERCIAL` |
| `SESION_PARQUEADERO` | `id_vehiculo` | `VEHICULO` |
| `SESION_PARQUEADERO` | `id_centro` | `CENTRO_COMERCIAL` |
| `SESION_PARQUEADERO` | `id_tarifa` | `TARIFA` |
| `REGISTRO_ACCESO` | `id_centro` | `CENTRO_COMERCIAL` |
| `REGISTRO_ACCESO` | `id_sesion` | `SESION_PARQUEADERO` (opcional) |
| `QR_BENEFICIO` | `id_comercio` | `COMERCIO` |
| `VALIDACION_QR` | `id_beneficio` | `QR_BENEFICIO` |
| `VALIDACION_QR` | `id_sesion` | `SESION_PARQUEADERO` |
| `CUENTA_AHORRO` | `id_usuario` | `USUARIO` |
| `MOVIMIENTO_AHORRO` | `id_ahorro` | `CUENTA_AHORRO` |
| `MOVIMIENTO_AHORRO` | `id_sesion` | `SESION_PARQUEADERO` (opcional) |
| `PAGO` | `id_sesion` | `SESION_PARQUEADERO` |

### 5.3. Restricciones de unicidad recomendadas

- `USUARIO.documento`: único.
- `USUARIO.correo`: único.
- `VEHICULO.placa`: único según la normalización de placas definida para el sistema.
- `QR_BENEFICIO.codigo`: único.
- `CUENTA_AHORRO.id_usuario`: único para garantizar una cuenta por usuario.

Las reglas de uso único de QR y de una sola sesión activa por vehículo requieren restricciones adicionales o lógica transaccional; no quedan garantizadas solamente por declarar una clave foránea.

## 6. Relaciones y cardinalidades

En las cardinalidades siguientes, `1:N` indica una relación de uno a muchos y `1:1` una relación de uno a uno.

| Relación | Cardinalidad | Interpretación |
|---|---|---|
| `USUARIO` — `VEHICULO` | 1:N | Un usuario puede registrar cero o muchos vehículos; cada vehículo registrado pertenece a un usuario. |
| `CENTRO_COMERCIAL` — `COMERCIO` | 1:N | Un centro comercial contiene cero o muchos comercios; cada comercio pertenece a un centro. |
| `CENTRO_COMERCIAL` — `TARIFA` | 1:N | Un centro puede tener distintas tarifas a lo largo del tiempo. |
| `VEHICULO` — `SESION_PARQUEADERO` | 1:N | Un vehículo puede generar muchas sesiones históricas. |
| `CENTRO_COMERCIAL` — `SESION_PARQUEADERO` | 1:N | Un centro puede registrar muchas sesiones. |
| `TARIFA` — `SESION_PARQUEADERO` | 1:N | Una tarifa puede aplicarse a muchas sesiones; cada sesión referencia la tarifa aplicada. |
| `CENTRO_COMERCIAL` — `REGISTRO_ACCESO` | 1:N | Un centro genera muchos eventos de detección. |
| `SESION_PARQUEADERO` — `REGISTRO_ACCESO` | 1:N opcional | Una sesión puede asociarse con eventos de acceso; una detección puede no estar vinculada a una sesión. |
| `COMERCIO` — `QR_BENEFICIO` | 1:N | Un comercio puede emitir muchos beneficios QR. |
| `QR_BENEFICIO` — `VALIDACION_QR` | 1:N | Un beneficio puede tener varios intentos, pero solo una validación aprobada que lo consuma. |
| `SESION_PARQUEADERO` — `VALIDACION_QR` | 1:N | Una sesión puede registrar varios intentos de validación. |
| `USUARIO` — `CUENTA_AHORRO` | 1:1 | Cada usuario tiene una cuenta de ahorro y cada cuenta pertenece a un usuario. |
| `CUENTA_AHORRO` — `MOVIMIENTO_AHORRO` | 1:N | Una cuenta puede tener muchos movimientos. |
| `SESION_PARQUEADERO` — `MOVIMIENTO_AHORRO` | 1:N opcional | Una sesión puede generar movimientos de consumo de horas; también puede no generar ninguno. |
| `SESION_PARQUEADERO` — `PAGO` | 1:N | Una sesión puede tener varios intentos de pago o pagos parciales. |

## 7. Diagrama entidad-relación en Mermaid

El siguiente código representa el modelo lógico propuesto. Puede visualizarse en el editor de Mermaid o incorporarse a una página Markdown que admita diagramas Mermaid.

```mermaid
erDiagram
    USUARIO {
        int id_usuario PK
        string nombre
        string apellido
        string documento UK
        string correo UK
        string telefono
        string password_hash
    }

    VEHICULO {
        int id_vehiculo PK
        int id_usuario FK
        string placa UK
        string marca
        string modelo
        string color
    }

    CENTRO_COMERCIAL {
        int id_centro PK
        string nombre
        string direccion
        string estado
    }

    COMERCIO {
        int id_comercio PK
        int id_centro FK
        string nombre
        string tipo
        string estado
    }

    TARIFA {
        int id_tarifa PK
        int id_centro FK
        decimal valor_hora
        datetime fecha_inicio
        datetime fecha_fin
        string estado
    }

    SESION_PARQUEADERO {
        int id_sesion PK
        int id_vehiculo FK
        int id_centro FK
        int id_tarifa FK
        datetime fecha_entrada
        datetime fecha_salida
        decimal horas_facturables
        decimal horas_gratuitas
        decimal monto_total
        string estado
    }

    REGISTRO_ACCESO {
        int id_acceso PK
        int id_centro FK
        int id_sesion FK
        string placa_detectada
        datetime fecha_hora
        string tipo_evento
        string resultado_deteccion
    }

    QR_BENEFICIO {
        int id_beneficio PK
        int id_comercio FK
        string codigo UK
        string tipo_beneficio
        decimal horas_otorgadas
        datetime fecha_inicio
        datetime fecha_fin
        string estado
    }

    VALIDACION_QR {
        int id_validacion PK
        int id_beneficio FK
        int id_sesion FK
        datetime fecha_validacion
        string resultado
        decimal horas_aplicadas
    }

    CUENTA_AHORRO {
        int id_ahorro PK
        int id_usuario FK,UK
        decimal saldo_horas
        datetime fecha_actualizacion
    }

    MOVIMIENTO_AHORRO {
        int id_movimiento PK
        int id_ahorro FK
        int id_sesion FK
        string tipo_movimiento
        decimal horas
        datetime fecha
    }

    PAGO {
        int id_pago PK
        int id_sesion FK
        decimal monto
        datetime fecha_pago
        string metodo_pago
        string estado
        string referencia_transaccion
    }

    USUARIO ||--o{ VEHICULO : registra
    CENTRO_COMERCIAL ||--o{ COMERCIO : contiene
    CENTRO_COMERCIAL ||--o{ TARIFA : define
    VEHICULO ||--o{ SESION_PARQUEADERO : genera
    CENTRO_COMERCIAL ||--o{ SESION_PARQUEADERO : recibe
    TARIFA ||--o{ SESION_PARQUEADERO : se_aplica
    CENTRO_COMERCIAL ||--o{ REGISTRO_ACCESO : registra
    SESION_PARQUEADERO o|--o{ REGISTRO_ACCESO : se_asocia
    COMERCIO ||--o{ QR_BENEFICIO : emite
    QR_BENEFICIO ||--o{ VALIDACION_QR : registra
    SESION_PARQUEADERO ||--o{ VALIDACION_QR : recibe
    USUARIO ||--|| CUENTA_AHORRO : tiene
    CUENTA_AHORRO ||--o{ MOVIMIENTO_AHORRO : registra
    SESION_PARQUEADERO o|--o{ MOVIMIENTO_AHORRO : origina
    SESION_PARQUEADERO ||--o{ PAGO : registra
```

### 7.1. Interpretación de los símbolos Mermaid

| Símbolo | Significado |
|---|---|
| `||` | Exactamente uno |
| `o|` | Cero o uno |
| `o{` | Cero o muchos |
| `|{` | Uno o muchos |

Por ejemplo:

```mermaid
erDiagram
    USUARIO ||--o{ VEHICULO : registra
```

Indica que un usuario puede tener cero o muchos vehículos y que cada vehículo registrado pertenece a exactamente un usuario.

## 8. Reglas de integridad y validaciones

El DER establece la estructura, pero la implementación debe aplicar reglas de integridad adicionales.

### 8.1. Sesiones de parqueadero

- Impedir que un vehículo tenga más de una sesión activa al mismo tiempo, de acuerdo con la política del sistema.
- Registrar la fecha de entrada al confirmar el acceso.
- Registrar la fecha de salida al completar la estancia.
- Evitar una fecha de salida anterior a la fecha de entrada.
- Conservar la tarifa aplicada a la sesión.
- Definir explícitamente el redondeo del tiempo facturable, por ejemplo, por minuto, por fracción de hora o por hora completa.

### 8.2. Tarifas

- El valor de la tarifa no puede ser negativo.
- La fecha final debe ser posterior a la fecha inicial, cuando exista.
- Las vigencias de tarifas de un mismo centro no deben solaparse si la regla es que solo haya una tarifa vigente.
- El historial no debe modificarse de forma que altere cobros históricos.

### 8.3. Beneficios QR

- Verificar que el código exista, esté vigente y se encuentre habilitado.
- Impedir que un mismo beneficio sea consumido dos veces.
- Registrar intentos rechazados para mantener trazabilidad.
- Aplicar las horas gratuitas solo después de una validación aprobada.
- Usar una operación transaccional para que dos solicitudes simultáneas no consuman el mismo beneficio.

### 8.4. Cuenta y movimientos de ahorro

- El saldo de horas no puede ser negativo.
- Cada abono o consumo debe crear un movimiento.
- Actualizar el saldo y registrar el movimiento en una misma transacción.
- Validar que el consumo no supere las horas disponibles.
- Conservar el historial de movimientos para auditoría.

### 8.5. Pagos

- Registrar los intentos de pago y sus resultados.
- No marcar un pago como aprobado sin confirmación del proveedor.
- Evitar registrar dos veces una misma transacción confirmada.
- No almacenar números completos de tarjeta, códigos de seguridad ni otros datos sensibles de pago.
- Definir cómo se tratan los pagos parciales, los reintentos y los reembolsos si forman parte del alcance.

## 9. Flujo funcional respaldado por el modelo

1. **Registro:** el usuario crea su cuenta y registra uno o varios vehículos.
2. **Detección de entrada:** la cámara genera un `REGISTRO_ACCESO` con la placa detectada.
3. **Confirmación de entrada:** el sistema identifica el vehículo y crea una `SESION_PARQUEADERO`.
4. **Consulta:** la aplicación obtiene la sesión activa, calcula el tiempo transcurrido y muestra la tarifa correspondiente.
5. **Validación de QR:** un comercio presenta un beneficio; el sistema verifica su vigencia y disponibilidad, y registra el resultado en `VALIDACION_QR`.
6. **Aplicación de horas gratuitas:** se registra el consumo en `MOVIMIENTO_AHORRO`, se actualiza `CUENTA_AHORRO` y se reflejan las horas aplicadas a la sesión.
7. **Cálculo del cobro:** se determina el tiempo facturable, se aplican las horas gratuitas y se calcula el monto final.
8. **Pago:** se registra el intento en `PAGO` y se espera la confirmación del proveedor de pagos.
9. **Salida:** se registra la salida y se cierra la sesión de acuerdo con las reglas de negocio.

## 10. Consideraciones de diseño y siguientes pasos

Este documento describe el modelo lógico propuesto; todavía no es un script SQL ni una implementación de las clases Java.

Antes de construir la base de datos se recomienda:

1. Confirmar el motor de base de datos que utilizará el proyecto.
2. Definir las reglas exactas de redondeo de tiempo y cálculo del precio.
3. Definir si los QR siempre conceden horas gratuitas o si habrá otros tipos de descuento.
4. Definir cómo se relaciona una detección de cámara con una sesión confirmada.
5. Revisar si el requisito académico exige un detalle de cobro independiente. Si se necesita auditoría completa de conceptos, tarifas, descuentos e importes, puede añadirse una entidad `DETALLE_COBRO`.
6. Convertir el DER en un modelo relacional y crear el script SQL.
7. Implementar el acceso a datos y la lógica de negocio en Java, manteniendo separadas las responsabilidades del modelo, los DAO/servicios y los controladores JavaFX.

## 11. Conclusión

El modelo separa las responsabilidades principales del sistema: identidad de usuarios y vehículos, administración de centros comerciales y tarifas, control de sesiones, detección de accesos, beneficios QR, ahorro de horas y pagos.

Las claves primarias identifican los registros; las claves foráneas representan las relaciones; y las cardinalidades describen cuántos registros pueden vincularse. Las reglas de integridad complementan el DER y serán necesarias para evitar sesiones duplicadas, consumo repetido de beneficios, saldos inválidos y cobros inconsistentes.

Este modelo constituye una base para continuar con el diseño relacional y la implementación del sistema de parqueaderos en Java MVC con JavaFX/FXML.

