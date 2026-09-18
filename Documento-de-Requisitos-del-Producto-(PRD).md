| Campo | Detalle |
| :--- | :--- |
| **Proyecto** | Sistema de Predicción de Demanda Turística y Precios Dinámicos |
| **Estado** | `Planificación` |
| **Tecnologías** | Python (Pandas, Prophet), Open-Meteo API, Power BI, Visual Studio Code + Jupyter Notebook|

---

## 1. Visión General

En la industria del turismo, la toma de decisiones sobre fijación de tarifas suele basarse en la intuición o en comparaciones empíricas con respecto al año anterior. Este proyecto plantea una solución impulsada por datos.

Se construirá un sistema analítico integral que examine el **historial de afluencia turística**, factores **meteorológicos** y el **calendario de feriados nacionales** para pronosticar la afluencia futura de visitantes. A partir de estas predicciones, la plataforma generará recomendaciones automatizadas sobre el ajuste porcentual de precios (alza en alta demanda y reducción en temporada baja).

> [!NOTE]
> El objetivo final es transformar datos históricos desestructurados en una herramienta interactiva de soporte a la decisión empresarial.

---

## 2. Objetivos del Proyecto

| Enfoque | Objetivo Principal | Resultado Esperado |
| :--- | :--- | :--- |
| **Analítico** | Pronóstico de Afluencia | Estimar la cantidad de visitantes diarios/mensuales a un sitio turístico peruano específico. |
| **Comercial** | Tarificación Dinámica | Recomendar un ajuste porcentual de precios (*Dynamic Pricing*) ante picos o descensos de demanda. |
| **Profesional** | Demostración Técnica | Evidenciar ante reclutadores el dominio del ciclo de vida del dato (*ETL, Predictive Analytics & Dashboarding*). |

---

## 3. Público Objetivo

### 👥 Perfiles de Usuario

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          PÚBLICO OBJETIVO                               │
├───────────────────────────────┬─────────────────────────────────────────┤
│ 🏢 Usuarios Finales           │ 🎯 Usuarios de Portafolio               │
│ • Gerentes de hoteles locales │ • Líderes de Datos & Reclutadores       │
│ • Operadores de tours         │ • Evaluadores de competencias analíticas│
│ • Autoridades de turismo      │ • Decision makers de tecnología         │
└───────────────────────────────┴─────────────────────────────────────────┘
```

1. **Usuarios Finales (Entorno Real):**
   * Gerentes de hospedajes locales, operadores turísticos y autoridades regionales.
   * **Necesidad:** Planificación operativa de capacidad (personal, insumos, logística) y optimización de ingresos.

2. **Usuarios del Portafolio (Entorno Profesional):**
   * Reclutadores, *Tech Leads* y Gerentes de Analítica.
   * **Objetivo:** Evaluar la capacidad técnica del equipo para resolver problemas de negocio reales mediante ingeniería y ciencia de datos.

---

## 4. Origen y Arquitectura de Datos

### 📥 Fuentes de Información

| Fuente | Origen / Herramienta | Descripción / Aporte al Modelo |
| :--- | :--- | :--- |
| **La Historia** | MINCETUR (`CSV`) | Registros históricos de llegada de visitantes a sitios turísticos en Perú. |
| **El Clima** | Open-Meteo API | Histórico meteorológico (temperatura y precipitación) del sitio turístico. |
| **Fechas Clave** | Librería `holidays` (Python) | Marcación automática de feriados nacionales peruanos para capturar anomalías. |

### 🔄 Flujo de Trabajo (Data Pipeline)

```mermaid
flowchart LR
    A[(MINCETUR CSV)] --> D[Limpieza y Unión\nPandas]
    B[Open-Meteo API] --> D
    C[Feriados Perú\n'holidays'] --> D
    D --> E[Modelo Predictivo\nMeta Prophet]
    E --> F[Regla de Negocio\nPrecios Dinámicos]
    F --> G[Dashboard Ejecutivo\nPower BI]
```

> [!TIP]
> El cruce entre el factor clima, días festivos y el registro histórico permite mitigar el sesgo estacional y elevar la precisión del modelo predictivo.

---

## 5. Criterios de Éxito

- [ ] **Integración de Datos:** Código en Python funcional que unifique los datos del MINCETUR con la API del clima sin inconsistencias ni vacíos.
- [ ] **Capacidad Predictiva:** Modelo Prophet capaz de proyectar la curva de tendencia para los próximos meses con un margen de error admisible.
- [ ] **Visualización Interactiva:** Panel en Power BI interactivo y comprensible que muestre sugerencias claras de precios dinámicos para la toma de decisiones.

---

## 6. Fases de Desarrollo (Hoja de Ruta)

| Fase | Hito / Descripción | Entregable Clave | Herramientas |
| :---: | :--- | :--- | :--- |
| **1** | **Data Preparation**<br>Selección de sitio (ej. Machu Picchu/Paracas), extracción vía API Open-Meteo, limpieza y unión en Pandas. | Archivo dataset limpio (.csv) | `Python`, `Pandas`, `Open-Meteo` |
| **2** | **Modelado Predictivo**<br>Configuración de Prophet incorporando el calendario de feriados. Entrenamiento y proyecciones futuras. | Tabla de predicciones de demanda | `Prophet`, `Python` |
| **3** | **Reglas de Negocio**<br>Implementación de la lógica de tarificación dinámica (ej. +20% demanda $\rightarrow$ +10% precio). | Algoritmo / Columna de precios | `Python` / `DAX` |
| **4** | **Dashboard Exec**<br>Diseño de panel ejecutivo en Power BI con tendencias, tarjetas KPI y filtros interactivos. | Archivo `.pbix` interactivo | `Power BI` |
| **5** | **Documentación**<br>Redacción de guía de instalación, arquitectura y capturas del producto en el archivo `README.md`. | Repositorio documentado | `Markdown`, `GitHub` |

> [!IMPORTANT]
> **Enfoque Iterativo:** Se priorizará un sitio turístico único en la primera entrega para garantizar un Producto Mínimo Viable (MVP) sólido antes de escalar a múltiples regiones.