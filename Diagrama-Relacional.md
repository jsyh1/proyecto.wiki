<img width="1000" height="600" alt="DiagramaRelacional" src="https://github.com/user-attachments/assets/35a74268-66c6-4556-b26f-5b4750312b64" />



DROP DATABASE IF EXISTS parqueadero;

CREATE DATABASE parqueadero
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE parqueadero;


-- ============================================================
-- 1. USUARIO
-- ============================================================
CREATE TABLE USUARIO (
    id_usuario INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    documento VARCHAR(20) NOT NULL UNIQUE,
    correo VARCHAR(100) NOT NULL UNIQUE,
    telefono VARCHAR(20),
    password_hash VARCHAR(255) NOT NULL
) ENGINE = InnoDB;


-- ============================================================
-- 2. VEHICULO
-- ============================================================
CREATE TABLE VEHICULO (
    id_vehiculo INT AUTO_INCREMENT PRIMARY KEY,
    id_usuario INT NOT NULL,
    placa VARCHAR(10) NOT NULL UNIQUE,
    marca VARCHAR(30),
    modelo VARCHAR(30),
    color VARCHAR(20)
) ENGINE = InnoDB;


-- ============================================================
-- 3. CENTRO_COMERCIAL
-- ============================================================
CREATE TABLE CENTRO_COMERCIAL (
    id_centro INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(80) NOT NULL,
    direccion VARCHAR(120),
    estado VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- ============================================================
-- 4. COMERCIO
-- ============================================================
CREATE TABLE COMERCIO (
    id_comercio INT AUTO_INCREMENT PRIMARY KEY,
    id_centro INT NOT NULL,
    nombre VARCHAR(80) NOT NULL,
    tipo VARCHAR(40),
    estado VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- ============================================================
-- 5. TARIFA
-- ============================================================
CREATE TABLE TARIFA (
    id_tarifa INT AUTO_INCREMENT PRIMARY KEY,
    id_centro INT NOT NULL,
    valor_hora DECIMAL(10,2) NOT NULL,
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE COMMENT 'NULL si la tarifa sigue vigente',
    estado VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- ============================================================
-- 6. SESION_PARQUEADERO
-- ============================================================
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


-- ============================================================
-- 7. REGISTRO_ACCESO
-- ============================================================
CREATE TABLE REGISTRO_ACCESO (
    id_acceso INT AUTO_INCREMENT PRIMARY KEY,
    id_centro INT NOT NULL,
    id_sesion INT COMMENT 'Opcional: detección sin sesión asociada',
    placa_detectada VARCHAR(10),
    fecha_hora DATETIME NOT NULL,
    tipo_evento VARCHAR(10) NOT NULL,
    resultado_deteccion VARCHAR(20) NOT NULL
) ENGINE = InnoDB;


-- ============================================================
-- 8. QR_BENEFICIO
-- ============================================================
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


-- ============================================================
-- 9. VALIDACION_QR
-- ============================================================
CREATE TABLE VALIDACION_QR (
    id_validacion INT AUTO_INCREMENT PRIMARY KEY,
    id_beneficio INT NOT NULL,
    id_sesion INT NOT NULL,
    fecha_validacion DATETIME NOT NULL,
    resultado VARCHAR(20) NOT NULL,
    horas_aplicadas DECIMAL(5,2)
) ENGINE = InnoDB;


-- ============================================================
-- 10. CUENTA_AHORRO
-- ============================================================
CREATE TABLE CUENTA_AHORRO (
    id_ahorro INT AUTO_INCREMENT PRIMARY KEY,
    id_usuario INT NOT NULL UNIQUE,
    saldo_horas DECIMAL(7,2) NOT NULL DEFAULT 0,
    fecha_actualizacion DATETIME NOT NULL
) ENGINE = InnoDB;


-- ============================================================
-- 11. MOVIMIENTO_AHORRO
-- ============================================================
CREATE TABLE MOVIMIENTO_AHORRO (
    id_movimiento INT AUTO_INCREMENT PRIMARY KEY,
    id_ahorro INT NOT NULL,
    id_sesion INT COMMENT 'Opcional: consumo asociado a una sesión',
    tipo_movimiento VARCHAR(20) NOT NULL,
    horas DECIMAL(5,2) NOT NULL,
    fecha DATETIME NOT NULL
) ENGINE = InnoDB;


-- ============================================================
-- 12. PAGO
-- ============================================================
CREATE TABLE PAGO (
    id_pago INT AUTO_INCREMENT PRIMARY KEY,
    id_sesion INT NOT NULL,
    monto DECIMAL(10,2) NOT NULL,
    fecha_pago DATETIME NOT NULL,
    metodo_pago VARCHAR(30),
    estado VARCHAR(20) NOT NULL,
    referencia_transaccion VARCHAR(80)
) ENGINE = InnoDB;


-- ============================================================
-- RELACIONES Y CLAVES FORANEAS
-- ============================================================

-- Usuario 1:N Vehículos
ALTER TABLE VEHICULO
    ADD CONSTRAINT fk_vehiculo_usuario
    FOREIGN KEY (id_usuario)
    REFERENCES USUARIO (id_usuario);

-- Centro comercial 1:N Comercios
ALTER TABLE COMERCIO
    ADD CONSTRAINT fk_comercio_centro
    FOREIGN KEY (id_centro)
    REFERENCES CENTRO_COMERCIAL (id_centro);

-- Centro comercial 1:N Tarifas
ALTER TABLE TARIFA
    ADD CONSTRAINT fk_tarifa_centro
    FOREIGN KEY (id_centro)
    REFERENCES CENTRO_COMERCIAL (id_centro);

-- Usuario 1:1 Cuenta de ahorro
ALTER TABLE CUENTA_AHORRO
    ADD CONSTRAINT fk_cuenta_ahorro_usuario
    FOREIGN KEY (id_usuario)
    REFERENCES USUARIO (id_usuario);

-- Vehículo 1:N Sesiones
ALTER TABLE SESION_PARQUEADERO
    ADD CONSTRAINT fk_sesion_vehiculo
    FOREIGN KEY (id_vehiculo)
    REFERENCES VEHICULO (id_vehiculo);

-- Centro comercial 1:N Sesiones
ALTER TABLE SESION_PARQUEADERO
    ADD CONSTRAINT fk_sesion_centro
    FOREIGN KEY (id_centro)
    REFERENCES CENTRO_COMERCIAL (id_centro);

-- Tarifa 1:N Sesiones
ALTER TABLE SESION_PARQUEADERO
    ADD CONSTRAINT fk_sesion_tarifa
    FOREIGN KEY (id_tarifa)
    REFERENCES TARIFA (id_tarifa);

-- Centro comercial 1:N Registros de acceso
ALTER TABLE REGISTRO_ACCESO
    ADD CONSTRAINT fk_acceso_centro
    FOREIGN KEY (id_centro)
    REFERENCES CENTRO_COMERCIAL (id_centro);

-- Sesión 1:N Registros de acceso
ALTER TABLE REGISTRO_ACCESO
    ADD CONSTRAINT fk_acceso_sesion
    FOREIGN KEY (id_sesion)
    REFERENCES SESION_PARQUEADERO (id_sesion);

-- Comercio 1:N Beneficios QR
ALTER TABLE QR_BENEFICIO
    ADD CONSTRAINT fk_beneficio_comercio
    FOREIGN KEY (id_comercio)
    REFERENCES COMERCIO (id_comercio);

-- Beneficio QR 1:N Validaciones
ALTER TABLE VALIDACION_QR
    ADD CONSTRAINT fk_validacion_beneficio
    FOREIGN KEY (id_beneficio)
    REFERENCES QR_BENEFICIO (id_beneficio);

-- Sesión 1:N Validaciones QR
ALTER TABLE VALIDACION_QR
    ADD CONSTRAINT fk_validacion_sesion
    FOREIGN KEY (id_sesion)
    REFERENCES SESION_PARQUEADERO (id_sesion);

-- Cuenta de ahorro 1:N Movimientos
ALTER TABLE MOVIMIENTO_AHORRO
    ADD CONSTRAINT fk_movimiento_ahorro
    FOREIGN KEY (id_ahorro)
    REFERENCES CUENTA_AHORRO (id_ahorro);

-- Sesión 1:N Movimientos de ahorro
ALTER TABLE MOVIMIENTO_AHORRO
    ADD CONSTRAINT fk_movimiento_sesion
    FOREIGN KEY (id_sesion)
    REFERENCES SESION_PARQUEADERO (id_sesion);

-- Sesión 1:N Pagos
ALTER TABLE PAGO
    ADD CONSTRAINT fk_pago_sesion
    FOREIGN KEY (id_sesion)
    REFERENCES SESION_PARQUEADERO (id_sesion);


-- ============================================================
-- VALIDACIONES
-- Ejecutar manualmente después de crear la base de datos.
-- ============================================================

USE parqueadero;

-- Listar las tablas
SHOW TABLES;

-- Consultar la estructura de CUENTA_AHORRO
DESCRIBE CUENTA_AHORRO;

-- Consultar todas las claves foráneas
SELECT
    TABLE_NAME,
    COLUMN_NAME,
    CONSTRAINT_NAME,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'parqueadero'
  AND REFERENCED_TABLE_NAME IS NOT NULL
ORDER BY TABLE_NAME, COLUMN_NAME;

