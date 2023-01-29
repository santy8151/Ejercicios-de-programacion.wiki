-- Crear tabla
CREATE TABLE clientes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(50),
  edad INT,
  correo VARCHAR(100)
);

-- Agregar registros a la tabla
INSERT INTO clientes (nombre, edad, correo)
VALUES
  ("Juan", 25, "juan@ejemplo.com"),
  ("María", 30, "maria@ejemplo.com"),
  ("Pedro", 35, "pedro@ejemplo.com");

-- Consultar registros en la tabla
SELECT * FROM clientes