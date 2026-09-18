# 📄 Documento de Requisitos del Producto (PRD)

| Parámetro | Detalle |
| :--- | :--- |
| **Proyecto** | Sistema de Predicción de Demanda Turística y Precios Dinámicos |
| **Estado** | 🟡 Planificación |
| **Autores** | Adrián T | Kaylens T

---

## 1. Visión General (¿De qué trata el proyecto?)

En la industria del turismo, los hoteles y agencias suelen fijar sus precios basándose en la intuición o mirando el año anterior. Este proyecto busca cambiar eso mediante el uso de datos. 

Crearemos un sistema que analice el **historial de turistas**, el **clima** y el **calendario de feriados** para "predecir" cuánta gente visitará un lugar en el futuro. Con base en esa predicción, el sistema sugerirá si los precios deben subir (mucha demanda) o bajar (poca demanda).

---

## 2. Objetivos del Proyecto (¿Qué queremos lograr?)

* 📊 **Objetivo Analítico:** Pronosticar la cantidad de visitantes diarios/mensuales a un sitio turístico peruano específico.
* 💰 **Objetivo Comercial (Ficticio):** Recomendar un ajuste porcentual de precios (*"Precio Dinámico"*) basado en si el modelo detecta un pico de demanda o una temporada baja.
* 💼 **Objetivo Profesional (Portafolio):** Demostrar a los reclutadores el dominio del ciclo completo de los datos: extracción, limpieza, modelado predictivo (`Prophet`) y visualización ejecutiva (`Power BI`).

---

## 3. Público Objetivo (¿Quién usaría esto en la vida real?)

* 🏨 **Usuarios Finales:** Gerentes de hoteles locales, operadores de tours o autoridades de turismo que necesitan planificar su capacidad (personal, recursos) y optimizar sus ganancias.
* 🎯 **Usuarios Reales del Portafolio:** Líderes de datos y reclutadores buscando analistas que entiendan cómo los datos resuelven problemas de negocio.

---

## 4. Origen y Arquitectura de Datos (¿De dónde sacamos la materia prima?)

Para que el modelo entienda el comportamiento de los turistas, cruzaremos **3 fuentes de información**:

1. 📜 **La Historia (MINCETUR):** Archivos CSV de la *"Llegada de visitantes a sitios turísticos"*. Nos dirá cuántas personas fueron a un lugar específico en el pasado.
2. 🌤️ **El Clima (Open-Meteo API):** Usaremos un pequeño código para descargar la temperatura y lluvia histórica de ese lugar. El clima afecta fuertemente las decisiones de viaje.
3. 🗓️ **Las Fechas Clave (Librería `holidays`):** Una herramienta de Python que marca automáticamente los días feriados en Perú, ya que estos días generan "picos" anormales de visitas.

### 🔄 Flujo de Trabajo

```
Fuentes de datos ➔ Limpieza y unión en Python (Pandas) ➔ Predicción (Prophet) ➔ Visualización (Power BI)
```

---

## 5. Criterios de Éxito (¿Cuándo decimos "Terminamos"?)

El proyecto estará finalizado exitosamente cuando:

- [ ] Tengamos un código en Python que junte el CSV del MINCETUR con los datos del clima sin errores.
- [ ] El modelo Prophet logre dibujar una curva de predicción para los próximos meses con un margen de error aceptable (no buscamos la perfección, sino la tendencia).
- [ ] El panel de Power BI sea interactivo, limpio y muestre claramente la recomendación de "Precios Dinámicos" a un tomador de decisiones.

---

## 6. Fases del Desarrollo (Nuestro mapa de ruta)

### 📌 Fase 1: Recolección y Limpieza (Data Preparation)
* Descargar el archivo CSV del MINCETUR, elegir un solo sitio turístico (ej. Machu Picchu o Paracas) para no complicar el primer modelo, y limpiar los datos usando **Pandas**.
* Conectar la API de Open-Meteo con Python para obtener el clima histórico de ese lugar específico.
* Unir ambas tablas en un solo archivo "limpio".

### 🔮 Fase 2: El Cerebro Predictivo (Modelado con Prophet)
* Usar la librería **Prophet** de Meta. Le daremos nuestro archivo limpio y la lista de feriados.
* Entrenar al modelo para que aprenda los patrones (ej. *"en julio y con sol, viene más gente"*).
* Generar una tabla final que contenga el pasado y la predicción del futuro.

### ⚙️ Fase 3: La Regla del Negocio (Precios Dinámicos)
* Crear una fórmula sencilla en Python o Power BI. Por ejemplo: *Si la predicción dice que vendrá un 20% más de gente que el promedio, sugerir un aumento de precio del 10%.*

### 📊 Fase 4: Presentación Visual (Dashboarding)
* Importar la tabla final a **Power BI**.
* Crear gráficos limpios: una línea de tiempo con la predicción, tarjetas con los precios sugeridos y filtros interactivos.

### 📝 Fase 5: Documentación Final
* Redactar el `README` del repositorio explicando cómo instalar el proyecto y mostrando pantallazos del Power BI final.
