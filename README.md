# 📊 ConnectaTel — Análisis de Comportamiento de Clientes

## 📌 Descripción del Proyecto

Este proyecto tiene como objetivo analizar el comportamiento de los clientes de una empresa de telecomunicaciones en Latinoamérica (ConnectaTel), utilizando datos de planes, usuarios y uso real del servicio.

A través de técnicas de análisis de datos, limpieza, segmentación y visualización, se busca identificar patrones de consumo, detectar comportamientos atípicos y generar recomendaciones estratégicas para mejorar la oferta comercial y la experiencia del cliente.

---

## 🎯 Objetivos del Análisis

* Comprender cómo los clientes utilizan los servicios (llamadas y mensajes)
* Detectar valores atípicos (outliers) y su impacto en el negocio
* Segmentar clientes por edad y nivel de uso
* Identificar oportunidades para optimizar los planes actuales
* Generar insights accionables para la toma de decisiones

---

## 🗂️ Datasets Utilizados

El análisis se realizó a partir de tres fuentes de datos:

* **plans.csv**
  Información de los planes disponibles (precio, minutos incluidos, GB, costos extra)

* **users_latam.csv**
  Datos de los clientes (edad, ciudad, fecha de registro, plan contratado)

* **usage.csv**
  Registro del uso real (llamadas, mensajes, duración, longitud)

---

## 🛠️ Herramientas y Tecnologías

* Python 🐍
* Pandas
* NumPy
* Seaborn
* Matplotlib
* Jupyter Notebook

---

## 🔄 Flujo del Análisis

1. **Carga y exploración de datos**

   * Revisión de estructura, tipos de datos y primeras observaciones

2. **Limpieza de datos**

   * Manejo de valores nulos
   * Corrección de sentinels (-999, "?")
   * Conversión y validación de fechas

3. **Análisis exploratorio (EDA)**

   * Estadísticas descriptivas
   * Distribuciones de variables clave

4. **Detección de outliers**

   * Uso de boxplots e IQR
   * Identificación de usuarios intensivos

5. **Construcción de variables**

   * Métricas agregadas por usuario:

     * cantidad de mensajes
     * cantidad de llamadas
     * minutos de llamadas

6. **Segmentación de clientes**

   * Por edad:

     * Joven
     * Adulto
     * Adulto Mayor
   * Por uso:

     * Bajo uso
     * Uso medio
     * Alto uso

7. **Visualización**

   * Histogramas
   * Countplots
   * Comparación por tipo de plan

8. **Insights y recomendaciones**

   * Interpretación de resultados
   * Propuestas de mejora para el negocio

---

## 📊 Principales Hallazgos

* La mayoría de los usuarios pertenece al segmento **Adulto**
* Predomina el grupo de **uso medio**, pero existe un segmento importante de **usuarios intensivos**
* Se detectaron **outliers reales**, que representan clientes de alto valor
* El comportamiento de uso varía según el tipo de plan y edad

---

## 💡 Recomendaciones

* Crear **planes premium** para usuarios de alto consumo
* Optimizar los planes actuales para el segmento de uso medio
* Diseñar estrategias diferenciadas por grupo de edad
* Implementar acciones para retener usuarios de alto valor
* Analizar a profundidad los clientes con consumo extremo

---

## ▶️ Cómo ejecutar el proyecto

1. Clona este repositorio:

```bash
git clone https://github.com/tu-usuario/tu-repo.git
```

2. Abre el notebook en Jupyter o Google Colab

3. Asegúrate de tener instaladas las dependencias:

```bash
pip install pandas numpy seaborn matplotlib
```

4. Ejecuta las celdas en orden

---

## 📁 Estructura del Proyecto

```
📦 connectatel-analysis
 ┣ 📂 data
 ┃ ┣ plans.csv
 ┃ ┣ users_latam.csv
 ┃ ┗ usage.csv
 ┣ 📂 notebooks
 ┃ ┗ analysis.ipynb
 ┣ README.md
```

---

## 🚀 Conclusión

Este proyecto demuestra cómo el análisis de datos puede transformar información en decisiones estratégicas.
A través de segmentación y análisis de comportamiento, se identificaron oportunidades claras para mejorar la rentabilidad y experiencia del cliente en ConnectaTel.

---

## 👨‍💻 Autor

Proyecto realizado por: **VALENTIN EMANUEL FIGUEROA ALBAVERA**
Data Analyst en formación | Python | SQL | Análisis de datos

---
