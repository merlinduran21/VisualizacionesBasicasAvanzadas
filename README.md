## 📌 Descripción del proyecto

Este proyecto se enfoca en la combinación de **visualizaciones básicas y avanzadas** aplicadas a la base de datos **Superstore** usando **Power BI y Python**.
El objetivo es analizar el desempeño comercial de la empresa entre 2019 y 2020, identificar las variables relacionadas con el beneficio, comparar los tiempos de envío y proyectar las ventas.

El proyecto destaca la **integración de Python en Power BI**, las pruebas estadísticas y la visualización con storytelling.

---

## 🎯 Objetivos del proyecto

- Analizar el desempeño comercial con indicadores y visualizaciones básicas.
- Identificar las variables que más se relacionan con el beneficio.
- Comparar los tiempos de envío entre regiones y categorías.
- Proyectar las ventas de los meses siguientes.

---

## 🗂️ Descripción de los datos

El análisis se basa en la hoja principal del archivo Superstore.

### Orders
- Order ID
- Order Date
- Ship Date
- Segment
- Region
- Category
- Sub-Category
- Sales
- Quantity
- Profit
- DiasEnvio

Los datos representan 5 899 líneas de pedido y 3 002 pedidos registrados entre 2019 y 2020.

---

## 🔎 Análisis realizado

### 📊 Desempeño comercial
- Ventas, beneficio, margen y pedidos únicos.
- Evolución mensual de ventas y ganancias.
- Ganancias por subcategoría y margen por segmento.

### 🐍 Visualizaciones avanzadas en Python
- Mapa de calor con la correlación de Pearson entre ventas, beneficio, cantidad, precio unitario, margen y días de envío.
- Diagrama de cajas de los días de envío por región y categoría, con la prueba de Kruskal-Wallis.
- Pronóstico de ventas de tres meses con el modelo de Holt con tendencia amortiguada.
