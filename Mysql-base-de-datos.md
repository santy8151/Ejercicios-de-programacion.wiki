-- Crear base de datos
CREATE DATABASE banco;

-- Usar base de datos
USE banco;

-- Crear tabla de cuentas
CREATE TABLE cuentas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  numero_cuenta VARCHAR(20),
  titular VARCHAR(50),
  saldo DECIMAL(10, 2)
);

-- Crear tabla de transacciones
CREATE TABLE transacciones (
  id INT AUTO_INCREMENT PRIMARY KEY,
  cuenta_id INT,
  tipo VARCHAR(10),
  monto DECIMAL(10, 2),
  fecha DATE
);

-- Agregar registros a la tabla de cuentas
INSERT INTO cuentas (numero_cuenta, titular, saldo)
VALUES
  ("123456", "Juan", 1000.00),
  ("234567", "María", 2000.00),
  ("345678", "Pedro", 1500.00);

-- Agregar registros a la tabla de transacciones
INSERT INTO transacciones (cuenta_id, tipo, monto, fecha)
VALUES
  (1, "deposito", 500.00, "2022-01-01"),
  (2, "retiro", 200.00, "2022-02-01"),
  (3, "deposito", 100.00, "2022-03-01");

-- Consultar registros en la tabla de cuentas
SELECT * FROM cuentas;

-- Consultar registros en la tabla de transacciones
SELECT * FROM transacciones;