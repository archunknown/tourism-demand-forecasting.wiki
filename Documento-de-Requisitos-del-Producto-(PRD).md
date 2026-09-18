| Campo | Detalle |
| :--- | :--- |
| **Proyecto** | Sistema de Predicción de Demanda Turística y Precios Dinámicos |
| **Estado** | `Planificación` |
| **Entorno** | Python 3.10+ \| VS Code \| Power BI Desktop |

---

## 1. Visión General

En la industria del turismo, la fijación de tarifas suele realizarse con base en la intuición o en comparaciones empíricas con respecto al año anterior. Este proyecto busca transformar esa dinámica mediante un enfoque impulsado por datos.

Se creará un sistema analítico que procese el **historial de afluencia turística**, el **clima histórico** y el **calendario de feriados nacionales** para pronosticar la cantidad futura de visitantes. A partir de estas estimaciones, la herramienta calculará y sugerirá ajustes de precios dinámicos (alzas en picos de demanda y reducciones en temporada baja).

> [!NOTE]
> El valor estratégico radica en convertir datos crudos heterogéneos en recomendaciones automatizadas de tarificación empresarial.

---

## 2. Objetivos del Proyecto

| Enfoque | Objetivo Principal | Resultado Esperado |
| :--- | :--- | :--- |
| **Analítico** | Pronóstico de Afluencia | Estimar la cantidad de visitantes a un sitio turístico peruano utilizando series temporales y variables meteorológicas. |
| **Comercial** | Tarificación Dinámica | Generar una recomendación automatizada de ajuste de precios (*Dynamic Pricing*) ante fluctuaciones de demanda. |
| **Profesional** | Demostración Técnica | Evidenciar el dominio del ciclo de vida completo del dato (*Ingestión, EDA, Feature Engineering, Prophet y Power BI*). |

---

## 3. Público Objetivo

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          PÚBLICO OBJETIVO                               │
├───────────────────────────────┬─────────────────────────────────────────┤
│ 🏢 Usuarios Finales           │ 🎯 Audiencia del Portafolio             │
│ • Gerentes de hoteles locales │ • Reclutadores técnicos                 │
│ • Operadores de tours         │ • Líderes de datos & Tech Leads         │
│ • Planificadores de capacidad │ • Evaluadores de negocio y analítica    │
└───────────────────────────────┴─────────────────────────────────────────┘
```

1. **Usuarios Finales (Entorno Real):**
   * Gerentes de hospedajes locales y operadores turísticos.
   * **Necesidad:** Planificación operativa de capacidad (personal, insumos) y optimización de ingresos (*Revenue Management*).

2. **Audiencia del Portafolio (Entorno Profesional):**
   * Reclutadores técnicos y líderes de datos.
   * **Objetivo:** Demostrar capacidad analítica aplicada a la resolución de problemas de negocio reales con impacto medible.

---

## 4. Stack Tecnológico y Entorno de Trabajo

| Categoría | Herramienta / Librería | Uso / Propósito en el Proyecto |
| :--- | :--- | :--- |
| **IDE / Entorno** | `VS Code` + Extensión `Jupyter` | Desarrollo local de scripts y notebooks interactivos bloque por bloque. |
| **Lenguaje** | `Python 3.10+` | Lenguaje principal para todo el flujo de ingestión, limpieza y modelado. |
| **Control de Versiones** | `Git` & `GitHub` | Control de código fuente local y repositorio público en la nube. |
| **Data Handling** | `pandas` | Carga, limpieza, transformación y unión de datasets (`.csv`). |
| **Motor Predictivo** | `prophet` (by Meta) | Algoritmo de series de tiempo para predicción de demanda con regresores. |
| **API & Clima** | `requests` & `openmeteo-requests` | Extracción de variables climatológicas históricas vía API REST. |
| **Calendario** | `holidays` | Identificación automática de días festivos en Perú. |
| **Visualización** | `Power BI Desktop` | Construcción del dashboard ejecutivo final interactivamente. |

---

## 5. Origen de Datos

| Fuente | Tipo de Acceso / Enlace | Descripción y Contenido |
| :--- | :--- | :--- |
| **MINCETUR (La Historia)** | [Plataforma de Datos Abiertos MINCETUR](https://www.datosabiertos.gob.pe/group/ministerio-de-comercio-exterior-y-turismo) | Archivos CSV con registros históricos de "Visitantes a sitios turísticos" en Perú. |
| **Open-Meteo (El Clima)** | [API Histórica Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api) | API gratuita con historial meteorológico (temperatura y precipitación) por coordenadas. |
| **Feriados (Fechas Clave)** | Librería `holidays` (Python) | Días festivos oficiales de Perú integrados directamente en código. |

> [!TIP]
> Todos los datos utilizados son públicos, gratuitos y no requieren llaves de API pagadas, lo que garantiza la completa reproducibilidad del proyecto en GitHub.

---

## 6. Fases de Desarrollo (Mapa de Ruta de 6 Pasos)

### 🔄 Arquitectura del Data Pipeline

```mermaid
flowchart TD
    A[(MINCETUR CSV)] -->|Fase 1: Ingestión| D[Limpieza y Formato Pandas]
    B[Open-Meteo API] -->|Fase 1: Ingestión| D
    D -->|Fase 2: EDA| E[Análisis Exploratorio & Outliers]
    C[Librería 'holidays'] -->|Fase 3: Feature Eng.| F[Estructura Prophet ds / y]
    E -->|Fase 3: Feature Eng.| F
    F -->|Fase 4: Modelado| G[Motor Predictivo Meta Prophet]
    G -->|Fase 5: Regla Negocio| H[Fórmula Precios Dinámicos]
    H -->|Fase 6: Dashboard| I[Dashboard Ejecutivo Power BI]
```

### 📋 Detalle de las 6 Fases

| Fase | Nombre | Descripción y Actividades Clave | Entregable |
| :---: | :--- | :--- | :--- |
| **1** | **Data Ingestion** | Descarga de CSV MINCETUR para sitio seleccionado (ej. Machu Picchu/Paracas) y extracción de clima vía API Open-Meteo. | Datasets brutos integrados |
| **2** | **EDA** | Análisis exploratorio con `pandas` para identificar estacionalidad, correlación con precipitación y tratamiento de outliers (ej. pandemia 2020). | Insights de tendencias y nulos tratados |
| **3** | **Feature Engineering** | Renombrado estricto a columnas `ds` y `y`, generación de matriz de feriados con `holidays` y fusión de datos climatológicos. | Dataset procesado y formateado |
| **4** | **Modelado con Prophet** | Entrenamiento de Prophet incorporando regresores (clima y festivos). Proyección a 6-12 meses futuros. | Dataset con predicciones (`yhat`) |
| **5** | **Precios Dinámicos** | Aplicación de reglas de negocio en Python (ej. si la demanda es +30% respecto al promedio $\rightarrow$ precio +15%). | Tabla final con precios recomendados |
| **6** | **Dashboard Power BI** | Diseño de panel interactivo con gráfico de serie temporal, tarjetas KPI de precios sugeridos y filtros por temporada. | Archivo ejecutable `.pbix` |

---

## 7. Criterios de Éxito

- [ ] **Ingeniería de Datos Limpia:** Script de Python sin errores para la fusión del dataset del MINCETUR con la API de Open-Meteo.
- [ ] **Modelo Predictivo Calibrado:** Pronóstico con Prophet que capture eficazmente la estacionalidad (picos en verano y fines de semana largos).
- [ ] **Dashboard Ejecutivo Operativo:** Panel en Power BI interactivo que convierta analítica compleja en recomendaciones simples de *"Subir, Bajar o Mantener Precio"*.

> [!IMPORTANT]
> **Definición de Hecho (Definition of Done):** El proyecto se considerará concluido cuando cualquier usuario pueda ejecutar el pipeline de Python desde cero y visualizar los resultados en el archivo de Power BI sin realizar configuraciones adicionales.
