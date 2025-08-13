# Telecom_X

## 📌 Descripción
Este proyecto analiza datos de la empresa **TelecomX** en Latinoamérica, usando Python y pandas.  
Se obtiene la información desde un archivo JSON alojado en GitHub, se transforma a un DataFrame y se generan visualizaciones.

## 📦 Instalación
  No se requiere instalación local ya que el proyecto está desarrollado en **Google Colab**.  
  Solo necesitas:
  1. Tener una cuenta de Google.
  2. Abrir el notebook en Google Colab.

## 🔄 Pasos

1. **Extracción**
    Se obtiene la información de TelecomX desde un archivo JSON alojado en GitHub.  
    Para ello, se utiliza la librería `requests` para descargar los datos y `pandas` para procesarlos posteriormente.

3. **Transformación**  
   - Se normalizan los datos con `pandas.json_normalize`.
   - Se ajustan nombres de columnas y se explora la estructura (`df.info()`, `df.describe()`).
   - Se limpian y formatean campos para análisis.

4. **Visualización**  
   - Se generan gráficos exploratorios (barras, tortas, etc.).
   - Cada visualización se encapsula en funciones que guardan las imágenes en formato `.png`.
