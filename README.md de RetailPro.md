# RetailPro | Análisis de ventas con SQL

## Descripción
RetailPro es un proyecto académico de análisis de datos comerciales. Su pregunta de negocio es: **¿por qué los ingresos de 2026 son un 20 % inferiores a los de 2025 para el mismo período?**

Los scripts disponibles constituyen una práctica de modelado relacional y consultas SQL. **Importante:** los datos de ejemplo cargados en `ventas_tech_db.sql` corresponden a marzo de 2024; por lo tanto, no permiten por sí solos explicar la variación entre 2025 y 2026.

## Herramientas
- **Microsoft SQL Server (T-SQL):** lenguaje y motor para los que se escribieron los scripts.
- **SQL Server Management Studio (SSMS):** opción para ejecutar y revisar las consultas, si se dispone de SQL Server.
- **GitHub:** repositorio para almacenar y documentar los archivos.
- **Microsoft Copilot:** apoyo para revisar documentación e interpretar resultados, con validación manual.

## Archivos principales
- `ventas_tech_db.sql`: crea la base `Ventas_Tech_DB`, define cuatro tablas (`categorias`, `clientes`, `productos`, `ventas`), carga datos de ejemplo y ejecuta consultas de validación.
- `m4_consultas_negocio.sql`: contiene consultas de resumen mensual, ranking de productos, clientes recurrentes y comparación de facturación mensual con el promedio.

> Las rutas y nombres anteriores corresponden a los archivos de trabajo. Verificar que ambos estén publicados en este repositorio; si se guardan en carpetas, actualizar sus rutas aquí.

## Cómo ejecutar los scripts SQL
1. Contar con una instancia de **Microsoft SQL Server** y una herramienta para ejecutar T-SQL, por ejemplo SSMS.
2. Abrir `ventas_tech_db.sql` y ejecutar el script completo. Este crea la base `Ventas_Tech_DB`, las tablas y los registros de prueba.
3. Comprobar las consultas de validación al final del script: deben mostrar **4 categorías, 5 clientes, 6 productos y 10 ventas**.
4. Abrir y ejecutar `m4_consultas_negocio.sql` sobre `Ventas_Tech_DB`.
5. Revisar los resultados. Con los datos incluidos, el resumen mensual muestra **marzo: 6.444,00 de facturación, 10 registros de ventas y 644,40 de ticket promedio**; el producto 1 lidera el ranking con **3.600,00**.

**Precaución:** `ventas_tech_db.sql` incluye instrucciones `DROP TABLE IF EXISTS`; al volver a ejecutarlo elimina y recrea las tablas indicadas. Utilizarlo solamente en un entorno de práctica o sobre una base cuyos datos puedan reemplazarse.

## Alcance y limitaciones
- El resumen mensual agrupa por número de mes (`MONTH(fecha_venta)`), sin distinguir años. Para comparar años diferentes, es necesario incluir el año en el agrupamiento.
- El campo `cantidad_pedidos` de la consulta cuenta registros de la tabla `ventas`; no se dispone de una tabla independiente de pedidos.
- El ranking muestra los cinco productos con mayor facturación, no necesariamente los más vendidos en unidades.
- Los datos cargados son de ejemplo y no permiten comprobar la caída de ingresos entre 2025 y 2026.

## Próximos pasos
Incorporar datos comparables de 2025 y 2026, ajustar la agregación por año y mes y validar las conclusiones antes de recomendar acciones comerciales.
