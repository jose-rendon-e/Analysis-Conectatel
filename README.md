# 📡 ConnectaTel · Análisis del comportamiento de clientes

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-EDA-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualización-4C8BBE)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen)

> Análisis de datos de una telco latinoamericana para entender **cómo usan sus clientes los planes**, detectar **patrones atípicos**, crear **segmentos** y proponer **mejoras comerciales**.

---

## 🎯 Objetivo

Evaluar el comportamiento de los clientes de **ConnectaTel** con información registrada hasta **2024** para:

- 🧹 Diagnosticar y limpiar la calidad de los datos.
- 📊 Construir un **perfil estadístico** de los clientes.
- 🔎 Detectar **comportamientos atípicos** (outliers).
- 🧩 Crear **segmentos** por edad y nivel de uso.
- 💡 Sugerir estrategias de **retención** y mejoras en los **planes**.

---

## 🗂️ Datasets

| Archivo | Descripción | Columnas clave |
|---|---|---|
| `plans.csv` | Planes vigentes | Precio, minutos incluidos, GB incluidos, costo por extra |
| `users_latam.csv` | Clientes | `user_id`, `age`, `city`, `reg_date`, `plan`, `churn_date` |
| `usage.csv` | Uso real de servicios | `id`, `user_id`, `date`, `type` (`call` / `text`), `duration`, `length` |

---

## 🧭 Metodología

El notebook sigue un flujo reproducible de ocho pasos:

1. **Carga y exploración**: revisión de estructura, tipos de datos y dimensiones.
2. **Calidad de datos**: nulos, valores inválidos (sentinels) y fechas fuera de rango.
3. **Limpieza básica**: imputación de sentinels, marcado de fechas imposibles y validación de nulos (MAR / ausencias estructurales).
4. **Agregación por usuario**: conteo de mensajes, llamadas y minutos, unidos al perfil de cliente.
5. **Visualización de distribuciones**: histogramas por plan para edad, mensajes, llamadas y minutos.
6. **Detección de outliers**: boxplots y límites con el método **IQR**.
7. **Segmentación**: grupos de *uso* (Bajo, Medio, Alto) y de *edad* (Joven, Adulto, Adulto Mayor).
8. **Insight ejecutivo**: conclusiones y recomendaciones para stakeholders.

---

## 🔧 Principales hallazgos

### Calidad de datos

- **Edad**: 55 registros con valor `-999` (sentinel) → reemplazados por la mediana.
- **Ciudad**: 96 registros con `?` → transformados a nulos; además, cerca del 11.7 % de las ciudades venía vacío.
- **Fechas de registro**: se detectaron registros con año **2026**, fuera del periodo de análisis → marcados como nulos.
- **Nulos estructurales**: `duration` en mensajes y `length` en llamadas no son faltantes reales, sino ausencias propias del tipo de registro → se conservaron sin imputar.

### Comportamiento de clientes

- 👥 **Edad**: el plan Básico tiene una distribución relativamente uniforme; el Premium concentra clientes entre los 25 y 50 años y muestra un repunte en el rango de 75 a 80 años.
- 💬 **Mensajes y llamadas**: ambos planes siguen patrones similares, con distribuciones sesgadas a la derecha y concentración entre 3 y 8 eventos.
- ⏱️ **Duración de llamadas**: la mayoría son cortas (0–30 min). Los clientes Premium presentan llamadas ligeramente más largas.
- 🚨 **Outliers**: se conservan por ser comportamientos plausibles, pero los **minutos de llamada** concentran la mayor cantidad de valores atípicos (máximo de ~156 min) y ameritan revisión adicional.

---

## 💡 Recomendaciones de negocio

| Segmento | Oportunidad | Acción sugerida |
|---|---|---|
| 🟢 Bajo uso | Clientes con consumo limitado | Planes económicos y flexibles, especialmente para jóvenes |
| 🟡 Uso medio | Base estable y fiel | Plan intermedio equilibrado en mensajes y minutos |
| 🔴 Alto uso | Mayor potencial de ingresos | Fortalecer Premium con más minutos y beneficios |
| 📈 Migración | Clientes medios con potencial | Beneficios personalizados para pasar a Premium |
| 📦 Consumo extra | Usuarios que superan sus límites | Paquetes adicionales de minutos y mensajes |

---

## 🛠️ Tecnologías

- **Python** · **pandas** y **NumPy** para manipulación de datos
- **Seaborn** y **Matplotlib** para visualización
- **Jupyter Notebook** / **Google Colab** como entorno de trabajo

---

## 📁 Estructura del repositorio

```text
connectatel-analysis/
├── notebooks/
│   └── S7_Version-Estudiante-Project-ConnectaTel.ipynb
├── datasets/              # (opcional) archivos CSV del proyecto
│   ├── plans.csv
│   ├── users_latam.csv
│   └── usage.csv
└── README.md
```

---

## 🚀 Cómo ejecutar el proyecto

### Opción 1: Google Colab (recomendada)

1. Abre el notebook desde GitHub y haz clic en **Open in Colab**, o súbelo directamente a [Colab](https://colab.research.google.com/).
2. Carga los archivos CSV en `/datasets/` dentro del entorno de Colab (o ajusta las rutas en la celda de carga).
3. Ejecuta las celdas en orden: **Runtime → Run all**.

### Opción 2: Local con Jupyter

```bash
# 1. Clona el repositorio
git clone https://github.com/TU_USUARIO/connectatel-analysis.git
cd connectatel-analysis

# 2. Crea un entorno virtual e instala dependencias
python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install pandas numpy seaborn matplotlib jupyter

# 3. Abre el notebook
jupyter notebook notebooks/S7_Version-Estudiante-Project-ConnectaTel.ipynb
```

> ⚠️ **Nota:** las rutas del notebook apuntan a `/datasets/`. Si ejecutas localmente, cambia las rutas a `datasets/` relativo al proyecto.

---

## 🔁 Guía de reproducción

1. Verifica que los tres CSV estén disponibles con los nombres indicados.
2. Ejecuta el notebook completo; no debe generar errores.
3. Revisa los histogramas, boxplots y countplots generados en los pasos 5 a 7.
4. Consulta la sección **Análisis ejecutivo** para ver las conclusiones finales.

---

## 👩‍💻 Autor

**Tu Nombre** · Analista de datos en formación
🔗 [LinkedIn](https://linkedin.com/in/TU_PERFIL) · ✉️ tu.correo@ejemplo.com

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consulta el archivo [`LICENSE`](LICENSE) para más detalles.

---

⭐ Si te resultó útil, ¡deja una estrella en el repositorio!
