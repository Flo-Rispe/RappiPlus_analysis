# Análisis de datos - RappiPlus

Este repositorio contiene el análisis realizado durante el Sprint Final del caso Diagnóstico estratégico integral para RappiPlus.

Los datasets `rappiplus_orders_raw.csv`, `rappiplus_catalog.csv` y `rappiplus_marketing_spend.csv` incluyen órdenes de clientes con valores faltantes, sentinels, outliers y problemas de calidad.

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
