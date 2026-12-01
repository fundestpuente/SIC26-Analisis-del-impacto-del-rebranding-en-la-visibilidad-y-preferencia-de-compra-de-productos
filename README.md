# Análisis del impacto del rebranding en la visibilidad y preferencia de compra de productos  
**El caso de Dunkin' Donuts → Dunkin' y su efecto en la acción DNKN**

**Curso:** Samsung Innovation Campus – Módulo de Python (Ecuador 2026)  
**Sección:** EC...


---

## 👥 Integrantes del Grupo
- John López 
- Jared Gonzalez
- Jose Gaviño
- Timothy Molina
- Pablo backyardigans

---

## 📝 Descripción del Proyecto
Proyecto grupal que analiza, con un enfoque de estudio de eventos, si el rebranding de **Dunkin' Donuts → Dunkin'** (anunciado el **25 de septiembre de 2018** y oficial desde el **1 de enero de 2019**) ayudó a la acción de la empresa (símbolo bursátil **DNKN**).

**Datos:**
- `data/DNKN.csv`: histórico diario de la acción (Open, High, Low, Close, Adj Close y Volume) del 27-jul-2011 al 1-abr-2020. Es el dataset que analiza el notebook.
- `data/Starbucks Dataset.csv`: mismo esquema, todavía no se usa en el notebook.

**Flujo del análisis:**
1. Contexto e hipótesis de investigación (H1).
2. Descripción y carga del dataset con tipos de datos explícitos.
3. Revisión de la calidad de los datos.
4. Creación de variables secundarias (retorno diario, Base 100, media móvil de 200 días, distancia a la MA200, drawdown, monto operado, días al alza y periodo).
5. Tabla comparativa **Antes vs Después** del rebranding.
6. Visualizaciones.

**Criterios del análisis:**
- Se excluyen los datos desde el 20-feb-2020 para quitar el efecto de la caída por el COVID.
- Los retornos y las medias móviles usan **Adj Close** (precio ajustado por dividendos).
- El volumen del día de la salida a bolsa (27-jul-2011) es un valor atípico y se excluye al analizar el volumen.

---

## ⚙️ Instrucciones de Instalación y Ejecución

### Requisitos
- **Python 3.13+**
- **Librerías:** incluidas en `requirements.txt`
- **Jupyter Notebook** o **VS Code** con la extensión de Jupyter

---

### 🪜 Pasos de Ejecución

1. **Clonar el repositorio o ubicarte en la carpeta del proyecto:**
   ```bash
   git clone https://github.com/fundestpuente/SIC26-Analisis-del-impacto-del-rebranding-en-la-visibilidad-y-preferencia-de-compra-de-productos.git
   cd SIC26-Analisis-del-impacto-del-rebranding-en-la-visibilidad-y-preferencia-de-compra-de-productos
   ```

2. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
      ```

3. **Abrir el notebook principal:**
   ```bash
   jupyter notebook main.ipynb
      ```
   o directamente desde VS Code con la extensión de Jupyter.

   Ejecutar las celdas en orden, de arriba hacia abajo, desde la raíz del repositorio (las rutas a los datos son relativas).

---

## 📂 Estructura del Código (sugerida)
```
SIC26-Analisis-del-impacto-del-rebranding-en-la-visibilidad-y-preferencia-de-compra-de-productos/
│
├── data/                       # Archivos de datos
│   ├── DNKN.csv
│   └── Starbucks Dataset.csv
│
├── main.ipynb                  # Notebook principal del proyecto
├── requirements.txt            # Dependencias del entorno
├── .gitignore
└── README.md

```

---

## ✅ Herramientas Implementadas
- **Lenguaje:** Python 3.13+
- **Librerías principales:** `pandas, numpy, matplotlib, seaborn, scipy`
- **Otras herramientas:** `Jupyter Notebook / VS Code, Git + GitHub`

---

## 🌱 Impacto del Proyecto
El proyecto permite evaluar con datos si una decisión de marca, como un cambio de nombre, coincide con cambios en el comportamiento de la acción de la empresa. Compara el antes y el después del rebranding en rendimiento, volatilidad, tendencia, caídas y monto operado, y sirve como ejemplo práctico de análisis de datos con Python aplicado a un caso real de negocio.
