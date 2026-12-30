# Análisis de datos - RappiPlus

Este repositorio contiene el análisis realizado durante el Sprint Final del caso Diagnóstico estratégico integral para RappiPlus.

Trabajé con 3 datasets:\ 
`rappiplus_orders_raw.csv` → cada fila representa un pedido realizado en la plataforma (fecha, pais, precio unitario, cantidad)\
`rappiplus_catalog.csv` → cada fila representa un producto disponible en la plataforma (nombre producto, categoria, proveedor)
`rappiplus_marketing_spend.csv` → cada fila representa una inversión en marketing realizada en un país y canal específico (pais, canal, gasto)

## 📂 Contenido del repositorio

- `notebooks/S12 Estudiante_Proyecto_Final.ipynb`
  → Notebook principal con limpieza, distribuciones, outliers y conclusiones.
- `RappiPlus.pbix`
  → Dashboard de insights con Power BI

## ▶ Cómo abrir el notebook en Google Colab

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `notebooks/S12 Estudiante_Proyecto_Final.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)
4. Abre y descarga `RappiPlus.pbix`

## 🧠 Objetivo del análisis

- Identificar problemas de calidad de datos
- Calcular KPIs con Python
- Construir una análisis de funnel de conversión y una análisis de retención por cohortes con SQL
- Construir una experimentación A/B con Python
- Construir dashboard y comunicar insights
