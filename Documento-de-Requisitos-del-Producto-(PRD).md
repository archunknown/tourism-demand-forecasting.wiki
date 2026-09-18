| Campo | Detalle |
| :--- | :--- |
| **Proyecto** | Sistema de Predicción de Demanda Turística y Precios Dinámicos |
| **Estado** | `Planificación` |
| **Entorno** | Python 3.10+ \| VS Code \| Power BI Desktop |

---

## 1. Visión General

En la industria del turismo, la fijación de tarifas suele realizarse con base en la intuición o en comparaciones empíricas con respecto al año anterior. Este proyecto busca transformar esa dinámica mediante un enfoque impulsado por datos.

Se creará un sistema analítico que unifique el **historial de afluencia turística interna**, el **turismo emisivo** y el **turismo receptivo**, complementado con el **clima histórico** y el **calendario de feriados nacionales** para pronosticar la cantidad futura de visitantes. A partir de estas estimaciones, la herramienta calculará y sugerirá ajustes de precios dinámicos (alzas en picos de demanda y reducciones en temporada baja).

> [!NOTE]
> El valor estratégico radica en convertir datos crudos heterogéneos de múltiples fuentes gubernamentales en recomendaciones automatizadas de tarificación empresarial.

---

## 2. Objetivos del Proyecto

| Enfoque | Objetivo Principal | Resultado Esperado |
| :--- | :--- | :--- |
| **Analítico** | Pronóstico de Afluencia | Estimar la cantidad de visitantes consolidados a un sitio o región turística peruana usando series temporales y variables climáticas. |
| **Comercial** | Tarificación Dinámica | Generar una recomendación automatizada de ajuste de precios (*Dynamic Pricing*) ante fluctuaciones de demanda. |
| **Profesional** | Demostración Técnica | Evidenciar el dominio del ciclo de vida completo del dato (*Ingestión multifuente, EDA, Feature Engineering, Prophet y Power BI*). |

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
   * Gerentes de hospedajes locales, operadores turísticos y agencias de viajes.
   * **Necesidad:** Planificación operativa de capacidad (personal, insumos, inventarios) y optimización de ingresos (*Revenue Management*).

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
| **Data Handling** | `pandas` | Carga, limpieza, transformación y consolidación de datasets multifuente (`.csv`). |
| **Motor Predictivo** | `prophet` (by Meta) | Algoritmo de series de tiempo para predicción de demanda con regresores. |
| **API & Clima** | `requests` & `openmeteo-requests` | Extracción de variables climatológicas históricas vía API REST. |
| **Calendario** | `holidays` | Identificación automática de días festivos en Perú. |
| **Visualización** | `Power BI Desktop` | Construcción del dashboard ejecutivo final interactivamente. |

---

## 5. Origen de Datos

Para capturar la demanda turística de forma holística, el proyecto unifica tres datasets oficiales del MINCETUR con datos climatológicos históricos:

| Fuente / Componente | Enlace Directo de Origen | Descripción y Aporte al Modelo |
| :--- | :--- | :--- |
| **Visitantes a sitios turísticos** | [Dataset MINCETUR - Sitios Turísticos](https://www.datosabiertos.gob.pe/dataset/visitantes-sitios-tur%C3%ADsticos-del-per%C3%BA-ministerio-de-comercio-exterior-y-turismo-mincetur) | Registros históricos de llegada de visitantes a sitios turísticos específicos en Perú. |
| **Turismo Emisivo** | [Dataset MINCETUR - Turismo Emisivo](https://www.datosabiertos.gob.pe/dataset/turismo-emisivo-en-el-per%C3%BA-ministerio-de-comercio-exterior-y-turismo-mincetur-0) | Registro de salidas de residentes peruanos al exterior (flujos de egreso). |
| **Turismo Receptivo** | [Dataset MINCETUR - Turismo Receptivo](https://www.datosabiertos.gob.pe/dataset/turismo-receptivo-en-el-per%C3%BA-ministerio-de-comercio-exterior-y-turismo-mincetur) | Registro de ingreso de visitantes internacionales al territorio peruano. |
| **El Clima (Open-Meteo)** | [API Histórica Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api) | API gratuita con historial meteorológico (temperatura y precipitación) por coordenadas. |
| **Fechas Clave (Feriados)** | Librería `holidays` (Python) | Marcación automática de días festivos oficiales en Perú. |

> [!TIP]
> **Consolidación Multifuente:** El cruce de los datos de turismo interno (sitios), receptivo (extranjeros) y emisivo (peruanos saliendo) permite calcular el volumen total consolidado de demanda real en la región antes de cruzarlo con el clima de Open-Meteo.

---

## 6. Fases de Desarrollo (Mapa de Ruta de 6 Pasos)

### 🔄 Arquitectura del Data Pipeline

```mermaid
flowchart TD
    A1[(Visitantes a Sitios MINCETUR)] -->|Fase 1: Ingestión Multifuente| D[Consolidación y Limpieza\nPandas]
    A2[(Turismo Emisivo MINCETUR)] -->|Fase 1: Ingestión Multifuente| D
    A3[(Turismo Receptivo MINCETUR)] -->|Fase 1: Ingestión Multifuente| D
    B[Open-Meteo API] -->|Fase 1: Ingestión Clima| D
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
| **1** | **Data Ingestion & Cleaning** | Descarga e integración de las 3 matrices de datos abiertas de MINCETUR (*Sitios turísticos*, *Turismo emisivo* y *Turismo receptivo*). Unificación de datos para consolidar la demanda total regional y extracción del clima histórico vía API Open-Meteo. | Dataset consolidado limpio (.csv) |
| **2** | **EDA** | Análisis exploratorio con `pandas` para evaluar patrones de demanda, correlación con precipitación/temperatura y tratamiento de outliers (ej. impacto pandemia 2020). | Insights de tendencias y nulos tratados |
| **3** | **Feature Engineering** | Renombrado estricto a columnas `ds` y `y`, generación de matriz de feriados peruanos con `holidays` y cruce con variables climatológicas. | Dataset formateado para Prophet |
| **4** | **Modelado con Prophet** | Entrenamiento de Prophet incorporando regresores (clima y festivos). Proyección a 6-12 meses futuros con intervalos de confianza. | Tabla de predicciones (`yhat`) |
| **5** | **Precios Dinámicos** | Implementación en Python de la regla de negocio de precios dinámicos según desvío frente al promedio histórico (ej. +30% demanda $\rightarrow$ +15% precio). | Dataset final con sugerencia tarifaria |
| **6** | **Dashboard Power BI** | Diseño de panel interactivo ejecutivo en Power BI con tendencias históricas vs. pronóstico, tarjetas KPI de precios sugeridos y filtros. | Archivo ejecutable `.pbix` |

---

## 7. Criterios de Éxito

- [ ] **Consolidación Multifuente Limpia:** Script de Python ejecutable sin errores que unifique las 3 fuentes de MINCETUR y los datos climáticos de Open-Meteo.
- [ ] **Modelo Predictivo Calibrado:** Pronóstico con Prophet que capture eficazmente la estacionalidad (picos en verano, festivos y variaciones por clima).
- [ ] **Dashboard Ejecutivo Operativo:** Panel interactivo en Power BI que traduce el modelo en recomendaciones simples de *"Subir, Bajar o Mantener Precio"*.

> [!IMPORTANT]
> **Definición de Hecho (Definition of Done):** El proyecto se considerará concluido cuando cualquier usuario pueda ejecutar el pipeline de Python desde cero y visualizar los resultados en el archivo de Power BI sin realizar configuraciones adicionales.
