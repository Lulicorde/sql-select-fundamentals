# SQL SELECT Fundamentals

Este repositorio contiene consultas SQL básicas realizadas sobre la tabla `sales` de TechStore. El objetivo de la práctica es aprender a seleccionar datos específicos y utilizar alias para presentar información de manera clara.

## ¿Por qué es mala práctica usar SELECT * en producción?

Utilizar `SELECT *` significa traer todas las columnas de una tabla, incluso aquellas que no necesitamos.

Esto puede generar problemas de rendimiento porque la base de datos tiene que procesar y devolver más información. En tablas grandes, esto puede hacer que las consultas sean más lentas y consuman más recursos.

También puede generar problemas de mantenibilidad. Si en el futuro se agregan nuevas columnas a la tabla, una consulta con `SELECT *` también las traerá automáticamente, aunque no sean necesarias.

Además, puede representar un problema de seguridad si la tabla contiene información sensible que el usuario no necesita consultar.

Por ejemplo, si el equipo de finanzas solamente necesita `customer_id`, `product_id` y `total_amount`, es mejor escribir:

```sql
SELECT customer_id,
       product_id,
       total_amount
FROM sales;
