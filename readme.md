# 📊 Análisis de Datos: Clientes, Ventas y Marketing

## 📝 Descripción del Proyecto

Proyecto de análisis de datos realizado en Google Colaboratory sobre tres conjuntos de datos (`clientes.csv`, `marketing.csv` y `ventas.csv`), abarcando las etapas de recopilación, limpieza, transformación, agregación e integración de datos.

## 💾 Datos Utilizados

* **`clientes.csv`:** Información de clientes (`id_cliente`, `nombre`, `edad`, `ciudad`, `ingresos`).
* **`marketing.csv`:** Campañas promocionales (`id_campanha`, `producto`, `canal`, `costo`, `fecha_inicio`, `fecha_fin`).
* **`ventas.csv`:** Registro de transacciones (`id_venta`, `producto`, `precio`, `cantidad`, `fecha_venta`, `categoria`).

## 🔄 Etapas del Trabajo (Pre-Entrega y Entrega Final)

### Etapa 1: Recopilación y Preparación
1. Carga de los archivos `.csv` en Google Colab como DataFrames de `pandas`.
2. Limpieza de formato en `precio` (eliminación de `$` y conversión a `float`), cálculo de `ventas_totales` (`precio * cantidad`) y agrupación mensual de ventas a partir de `fecha_venta`.
3. Conversión de registros de ventas a una estructura de lista de diccionarios (`to_dict("records")`).
4. Exploración inicial y control de calidad de datos (detección de duplicados y valores nulos en cada tabla).

### Etapa 2: Limpieza, Transformación e Integración
1. Eliminación de registros duplicados en ventas y recorte de espacios en columnas de texto (`.strip()`).
2. Filtrado de productos de alto rendimiento a partir del percentil 75 de `ventas_totales`.
3. Agregación de ventas por categoría de producto (`pivot_table`).
4. Integración de `ventas` y `marketing` mediante `merge` por `producto`.

*(Nota para la entrega final: puedes sumar aquí tus conclusiones finales, visualizaciones y recomendaciones de negocio).*

## 🛠️ Herramientas

* **Python** (`pandas`)
* **Google Colaboratory**

## 📁 Estructura del Proyecto

```text
├── clientes.csv
├── marketing.csv
├── ventas.csv
├── Pre-Entrega_Alberto_Gonzalez_26251.ipynb
└── README.md
```

## ✒️ Autor

* **Alberto Hernán González** - Comisión #26251