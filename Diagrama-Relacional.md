<img width="1000" height="600" alt="DiagramaRelacional" src="https://github.com/user-attachments/assets/35a74268-66c6-4556-b26f-5b4750312b64" />


<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Base de datos — Sistema de parqueadero</span></h1><h2><span>1. Descripción</span></h2><p><span>La base de datos </span><code><span>parqueadero</span></code><span> permite gestionar usuarios, vehículos, centros comerciales, comercios, tarifas de estacionamiento, sesiones de parqueo, detecciones de placas, beneficios mediante códigos QR, horas de ahorro y pagos.</span></p><p><span>El modelo está implementado en MySQL y utiliza claves primarias, claves foráneas y restricciones de unicidad para mantener la integridad de los datos.</span></p><h2><span>2. Modelo de datos</span></h2><p><span>La base de datos contiene las siguientes entidades:</span></p>
Entidad | Descripción
-- | --
USUARIO | Información personal y credenciales de acceso.
VEHICULO | Vehículos registrados por los usuarios.
CENTRO_COMERCIAL | Centros comerciales donde opera el sistema.
COMERCIO | Comercios asociados a cada centro comercial.
TARIFA | Tarifas por hora y periodos de vigencia.
SESION_PARQUEADERO | Registro de entradas, salidas y cobros de estacionamiento.
REGISTRO_ACCESO | Eventos de detección de placas.
QR_BENEFICIO | Beneficios generados por los comercios.
VALIDACION_QR | Validaciones de beneficios asociados a sesiones.
CUENTA_AHORRO | Saldo de horas gratuitas de cada usuario.
MOVIMIENTO_AHORRO | Historial de movimientos de horas gratuitas.
PAGO | Pagos asociados a sesiones de estacionamiento.

<h2><span>3. Relaciones principales</span></h2><ul><li><p><span>Un usuario puede registrar varios vehículos.</span></p></li><li><p><span>Un usuario puede tener una cuenta de ahorro de horas.</span></p></li><li><p><span>Un centro comercial puede tener varios comercios y tarifas.</span></p></li><li><p><span>Un vehículo puede tener varias sesiones de parqueadero.</span></p></li><li><p><span>Cada sesión está asociada a un vehículo, un centro comercial y una tarifa.</span></p></li><li><p><span>Una sesión puede tener varios registros de acceso, validaciones QR, movimientos de ahorro y pagos.</span></p></li><li><p><span>Un comercio puede generar varios beneficios QR.</span></p></li><li><p><span>Una cuenta de ahorro puede registrar varios movimientos.</span></p></li></ul><h2><span>4. Script SQL</span></h2><p><span>El siguiente script crea la base de datos, las tablas y sus relaciones.</span></p><p><strong><span>Importante:</span></strong><span> el script elimina la base de datos existente antes de crearla nuevamente. Ejecutarlo puede borrar todos sus datos.</span></p><p><span>Guarda este contenido también en el archivo </span><code><span>docs/database/schema.sql</span></code><span> del repositorio para mantener el esquema documentado y versionado.</span></p><pre><code><span>DROP DATABASE IF EXISTS parqueadero;

CREATE DATABASE parqueadero
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE parqueadero;


-- 1. USUARIO
CREATE TABLE USUARIO (
    id_usuario INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    documento VARCHAR(20) NOT NULL UNIQUE,
    correo VARCHAR(100) NOT NULL UNIQUE,
    telefono VARCHAR(20),
    password_hash VARCHAR(255) NOT NULL
) ENGINE = InnoDB;


-- 2. VEHICULO
CREATE TABLE VEHICULO (
    id_vehiculo INT AUTO_INCREMENT PRIMARY KEY,
    id_usuario INT NOT NULL,
    placa VARCHAR(10) NOT NULL UNIQUE,
    marca VARCHAR(30),
    modelo VARCHAR(30),
    color VARCHAR(20)
) ENGINE = InnoDB;


-- 3. CENTRO_COMERCIAL
CREATE TABLE CENTRO_COMERCIAL (
    id_centro INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(80) NOT NULL,
    direccion VARCHAR(120),
    estado VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- 4. COMERCIO
CREATE TABLE COMERCIO (
    id_comercio INT AUTO_INCREMENT PRIMARY KEY,
    id_centro INT NOT NULL,
    nombre VARCHAR(80) NOT NULL,
    tipo VARCHAR(40),
    estado VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- 5. TARIFA
CREATE TABLE TARIFA (
    id_tarifa INT AUTO_INCREMENT PRIMARY KEY,
    id_centro INT NOT NULL,
    valor_hora DECIMAL(10,2) NOT NULL,
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE COMMENT 'NULL si la tarifa sigue vigente',
    estado VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- 6. SESION_PARQUEADERO
CREATE TABLE SESION_PARQUEADERO (
    id_sesion INT AUTO_INCREMENT PRIMARY KEY,
    id_vehiculo INT NOT NULL,
    id_centro INT NOT NULL,
    id_tarifa INT NOT NULL,
    fecha_entrada DATETIME NOT NULL,
    fecha_salida DATETIME COMMENT 'NULL mientras la sesión siga abierta',
    horas_facturables DECIMAL(5,2),
    horas_gratuitas DECIMAL(5,2),
    monto_total DECIMAL(10,2),
    estado VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- 7. REGISTRO_ACCESO
CREATE TABLE REGISTRO_ACCESO (
    id_acceso INT AUTO_INCREMENT PRIMARY KEY,
    id_centro INT NOT NULL,
    id_sesion INT COMMENT 'Opcional: detección sin sesión asociada',
    placa_detectada VARCHAR(10),
    fecha_hora DATETIME NOT NULL,
    tipo_evento VARCHAR(10) NOT NULL,
    resultado_deteccion VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- 8. QR_BENEFICIO
CREATE TABLE QR_BENEFICIO (
    id_beneficio INT AUTO_INCREMENT PRIMARY KEY,
    id_comercio INT NOT NULL,
    codigo VARCHAR(60) NOT NULL UNIQUE,
    tipo_beneficio VARCHAR(40) NOT NULL,
    horas_otorgadas DECIMAL(5,2),
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE NOT NULL,
    estado VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- 9. VALIDACION_QR
CREATE TABLE VALIDACION_QR (
    id_validacion INT AUTO_INCREMENT PRIMARY KEY,
    id_beneficio INT NOT NULL,
    id_sesion INT NOT NULL,
    fecha_validacion DATETIME NOT NULL,
    resultado VARCHAR(20) NOT NULL,
    horas_aplicadas DECIMAL(5,2)
) ENGINE = InnoDB;


-- 10. CUENTA_AHORRO
CREATE TABLE CUENTA_AHORRO (
    id_ahorro INT AUTO_INCREMENT PRIMARY KEY,
    id_usuario INT NOT NULL UNIQUE,
    saldo_horas DECIMAL(7,2) NOT NULL DEFAULT 0,
    fecha_actualizacion DATETIME NOT NULL
) ENGINE = InnoDB;


-- 11. MOVIMIENTO_AHORRO
CREATE TABLE MOVIMIENTO_AHORRO (
    id_movimiento INT AUTO_INCREMENT PRIMARY KEY,
    id_ahorro INT NOT NULL,
    id_sesion INT COMMENT 'Opcional: consumo asociado a una sesión',
    tipo_movimiento VARCHAR(20) NOT NULL,
    horas DECIMAL(5,2) NOT NULL,
    fecha DATETIME NOT NULL
) ENGINE = InnoDB;


-- 12. PAGO
CREATE TABLE PAGO (
    id_pago INT AUTO_INCREMENT PRIMARY KEY,
    id_sesion INT NOT NULL,
    monto DECIMAL(10,2) NOT NULL,
    fecha_pago DATETIME NOT NULL,
    metodo_pago VARCHAR(30),
    estado VARCHAR(20) NOT NULL,
    referencia_transaccion VARCHAR(80)
) ENGINE = InnoDB;


-- RELACIONES Y CLAVES FORANEAS

ALTER TABLE VEHICULO
    ADD CONSTRAINT fk_vehiculo_usuario
    FOREIGN KEY (id_usuario)
    REFERENCES USUARIO (id_usuario);

ALTER TABLE COMERCIO
    ADD CONSTRAINT fk_comercio_centro
    FOREIGN KEY (id_centro)
    REFERENCES CENTRO_COMERCIAL (id_centro);

ALTER TABLE TARIFA
    ADD CONSTRAINT fk_tarifa_centro
    FOREIGN KEY (id_centro)
    REFERENCES CENTRO_COMERCIAL (id_centro);

ALTER TABLE CUENTA_AHORRO
    ADD CONSTRAINT fk_cuenta_ahorro_usuario
    FOREIGN KEY (id_usuario)
    REFERENCES USUARIO (id_usuario);

ALTER TABLE SESION_PARQUEADERO
    ADD CONSTRAINT fk_sesion_vehiculo
    FOREIGN KEY (id_vehiculo)
    REFERENCES VEHICULO (id_vehiculo);

ALTER TABLE SESION_PARQUEADERO
    ADD CONSTRAINT fk_sesion_centro
    FOREIGN KEY (id_centro)
    REFERENCES CENTRO_COMERCIAL (id_centro);

ALTER TABLE SESION_PARQUEADERO
    ADD CONSTRAINT fk_sesion_tarifa
    FOREIGN KEY (id_tarifa)
    REFERENCES TARIFA (id_tarifa);

ALTER TABLE REGISTRO_ACCESO
    ADD CONSTRAINT fk_acceso_centro
    FOREIGN KEY (id_centro)
    REFERENCES CENTRO_COMERCIAL (id_centro);

ALTER TABLE REGISTRO_ACCESO
    ADD CONSTRAINT fk_acceso_sesion
    FOREIGN KEY (id_sesion)
    REFERENCES SESION_PARQUEADERO (id_sesion);

ALTER TABLE QR_BENEFICIO
    ADD CONSTRAINT fk_beneficio_comercio
    FOREIGN KEY (id_comercio)
    REFERENCES COMERCIO (id_comercio);

ALTER TABLE VALIDACION_QR
    ADD CONSTRAINT fk_validacion_beneficio
    FOREIGN KEY (id_beneficio)
    REFERENCES QR_BENEFICIO (id_beneficio);

ALTER TABLE VALIDACION_QR
    ADD CONSTRAINT fk_validacion_sesion
    FOREIGN KEY (id_sesion)
    REFERENCES SESION_PARQUEADERO (id_sesion);

ALTER TABLE MOVIMIENTO_AHORRO
    ADD CONSTRAINT fk_movimiento_ahorro
    FOREIGN KEY (id_ahorro)
    REFERENCES CUENTA_AHORRO (id_ahorro);

ALTER TABLE MOVIMIENTO_AHORRO
    ADD CONSTRAINT fk_movimiento_sesion
    FOREIGN KEY (id_sesion)
    REFERENCES SESION_PARQUEADERO (id_sesion);

ALTER TABLE PAGO
    ADD CONSTRAINT fk_pago_sesion
    FOREIGN KEY (id_sesion)
    REFERENCES SESION_PARQUEADERO (id_sesion);


-- VALIDACIONES

SHOW TABLES;

DESCRIBE CUENTA_AHORRO;

SELECT
    TABLE_NAME,
    COLUMN_NAME,
    CONSTRAINT_NAME,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'parqueadero'
  AND REFERENCED_TABLE_NAME IS NOT NULL
ORDER BY TABLE_NAME, COLUMN_NAME;</span></code></pre><h2><span>5. Consideraciones</span></h2><ul><li><p><span>Las claves primarias utilizan </span><code><span>AUTO_INCREMENT</span></code><span>.</span></p></li><li><p><span>Las relaciones se implementan mediante claves foráneas.</span></p></li><li><p><span>Los campos de placa, documento, correo y código QR tienen restricciones </span><code><span>UNIQUE</span></code><span>.</span></p></li><li><p><code><span>fecha_salida</span></code><span> puede ser </span><code><span>NULL</span></code><span> mientras una sesión está abierta.</span></p></li><li><p><code><span>id_sesion</span></code><span> puede ser </span><code><span>NULL</span></code><span> en los registros de acceso y movimientos de ahorro.</span></p></li><li><p><span>La regla de uso único de un beneficio QR debe reforzarse en la lógica de negocio o mediante restricciones adicionales.</span></p></li></ul><h2><span>6. Validación</span></h2><p><span>Después de ejecutar el script en MySQL, comprueba que las doce tablas existan y que las claves foráneas se hayan creado correctamente.</span></p><p><span>La estructura de la base de datos debe mantenerse sincronizada con el diagrama entidad-relación y con el archivo SQL del repositorio.</span></p></body></html><!--EndFragment-->
</body>
</html>