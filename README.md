# Análisis de ventas y comportamiento en cafetería (Power BI)

Este proyecto muestra un reporte de Business Intelligence armado en Power BI Desktop a partir de una base sucia de 10.000 transacciones de una cafetería tomada de Kaggle. El trabajo recorre las cuatro etapas habituales de un reporte: limpieza en Power Query, modelado relacional, cálculo de métricas en DAX y diseño visual en dos vistas.

## Demostración interactiva

https://github.com/user-attachments/assets/da86730a-120a-4fc7-88a8-4388616a4504

## Fuente de datos y alcance

- **Dataset original:** [Cafe Sales - Dirty Data for Cleaning Training (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training), una tabla plana de 10.000 filas con campos vacíos, formatos inconsistentes y categorías desconocidas.
- **Tablas adicionales:** para trabajar con un escenario comercial más completo, amplié la base original con tablas de clientes, productos y distribuidores simuladas con apoyo de Claude.
- **Alcance:** como las tablas de clientes y distribuidores son simuladas, los números tienen un fin ilustrativo. El foco está en el proceso técnico de limpieza, el modelado y la presentación de los datos.

## Proceso técnico

### 1. Limpieza y transformación (ETL en Power Query)
- Ajuste de tipos de datos en fechas, precios unitarios, cantidades y totales.
- Comprobación fila por fila de la relación `precio × cantidad = total` para recuperar montos faltantes cuando estaban disponibles los otros dos campos.
- Manejo explícito de nulos y valores desconocidos sin borrar filas a la fuerza, para mantener visible el estado real de los registros.

### 2. Modelado de datos
Pasé de la tabla plana original a un esquema en copo de nieve, separando la tabla de hechos de transacciones y relacionándola con las dimensiones de clientes, productos y distribuidores. Esto permite filtrar con más orden y evita repetir atributos en cada fila de venta.

### 3. Medidas en DAX
- **Indicadores generales:** ingresos totales ($89,10 mil), total de transacciones (10.000), total de clientes (1.200) y promedio de transacciones por cliente (8,33).
- **Perfil y fidelidad:** agrupación de clientes por rangos de edad y porcentaje de afiliación al programa de fidelidad (36,84 %).
- **Control de calidad de datos:** conteo de fechas en blanco (460 registros), operaciones sin método de pago registrado (3,2 mil) y proporción de ventas con locación desconocida (39,61 %).

## Vistas del dashboard

El diseño usa una paleta propia en tonos café y crema, con barra superior para cambiar entre vistas y un botón para restablecer los filtros.

### Página 1: Clientes
Reúne el perfil de compra y la calidad de los registros por cliente:
- El rango de **26 a 35 años** concentra la mayor actividad (3,1 mil transacciones), seguido por el grupo de **18 a 25 años** (2,3 mil).
- Muestra la distribución por programa de fidelidad, métodos de pago y locación de consumo.

![Vista Clientes](Proyecto%20Ventas%20de%20Cafeter%C3%ADa/IMG/pagina_1_clientes.jpeg)

### Página 2: Temporalidad
Revisa el movimiento mensual y trimestral junto con el volumen por producto:
- **Febrero** registra el menor número de operaciones del año (727 transacciones) y **octubre** el punto más alto (838).
- Los trimestres **Q2 y Q4** agrupan la mayor frecuencia de clientes (936 y 927).
- Incluye un tooltip personalizado sobre los productos para consultar el total de ventas de cada artículo al pasar el cursor.

![Vista Temporalidad](Proyecto%20Ventas%20de%20Cafeter%C3%ADa/IMG/pagina_2_temporalidad.jpeg)

![Tooltip de ventas por producto](Proyecto%20Ventas%20de%20Cafeter%C3%ADa/IMG/tooltip_productos.jpeg)

## Mejoras detectadas tras la revisión

Al revisar el tablero final antes de publicarlo, identifiqué tres ajustes visuales para corregir en una próxima versión:
1. Cambiar la agregación del eje X en el gráfico de dispersión de productos de suma a promedio, para mostrar el precio unitario real de cada producto.
2. Ordenar los rangos de edad en secuencia ascendente en el gráfico de barras mediante una columna auxiliar de orden.
3. Diferenciar de forma más explícita en los títulos de las tarjetas de calidad los registros con producto desconocido frente a los registros con fecha en blanco.

## Herramientas utilizadas

- Power BI Desktop (Power Query, modelado de datos, DAX y tema personalizado en JSON)
- Claude (generación de datos sintéticos para las dimensiones de clientes, productos y distribuidores)
