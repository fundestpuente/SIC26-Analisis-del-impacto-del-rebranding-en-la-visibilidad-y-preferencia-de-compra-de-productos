# Análisis del comportamiento bursátil tras el rebranding de Dunkin'
**Comparación de la acción DNKN antes y después del cambio de nombre**

**Curso:** Samsung Innovation Campus – Módulo de Python (Ecuador 2026)  
**Sección:** EC...


---

## Integrantes del grupo
- John López 
- Jared Gonzalez
- Jose Gaviño
- Timothy Molina
- Pablo Domínguez

---

## Descripción del proyecto
Proyecto grupal que describe si el comportamiento bursátil de **Dunkin' Brands (DNKN)** coincidió con el rebranding de **Dunkin' Donuts → Dunkin'**, anunciado el **25 de septiembre de 2018** y oficial desde el **1 de enero de 2019**. La comparación es descriptiva: no demuestra que el cambio de nombre causara los movimientos observados ni mide ventas, visibilidad o preferencia de compra.

**Datos:**
- `data/DNKN.csv`: histórico diario de la acción (Open, High, Low, Close, Adj Close y Volume) del 27-jul-2011 al 1-abr-2020. Es el dataset que analiza el notebook.
- `data/Starbucks Dataset.csv`: datos de la acción de Starbucks, utilizados como referencia comparativa en las visualizaciones.

**Flujo del análisis:**
1. Contexto e hipótesis de investigación (H1).
2. Descripción y carga del dataset con tipos de datos explícitos.
3. Revisión de la calidad de los datos.
4. Creación de variables secundarias (retorno diario, Base 100, media móvil de 200 días, distancia a la MA200, drawdown, monto operado, días al alza y periodo).
5. Tabla comparativa **Antes vs Después** del rebranding.
6. Visualizaciones de precio, rendimiento, volatilidad, volumen y comparación con Starbucks, incluido un semáforo descriptivo Antes/Después.

**Criterios del análisis:**
- Se excluyen los datos desde el 20-feb-2020 para quitar el efecto de la caída por el COVID.
- Los retornos y las medias móviles usan **Adj Close** (precio ajustado por dividendos).
- El volumen del día de la salida a bolsa (27-jul-2011) es un valor atípico y se excluye al analizar el volumen.

---

## Instrucciones de instalación y ejecución

### Requisitos
- **Python 3.13+**
- **Librerías:** incluidas en `requirements.txt`
- **Jupyter Notebook** o **VS Code** con la extensión de Jupyter

---

### Pasos de ejecución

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

## Estructura del código
En la raíz se encuentran el notebook principal, las dependencias, la configuración de Git y este README. La carpeta `data` contiene los archivos CSV de Dunkin' y Starbucks.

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

## Herramientas implementadas
- **Lenguaje:** Python 3.13+
- **Librerías principales:** `pandas, numpy, matplotlib, seaborn, scipy`
- **Otras herramientas:** `Jupyter Notebook / VS Code, Git + GitHub`

---

## Alcance del proyecto
El proyecto sirve como ejemplo de análisis de datos aplicado a un caso de negocio y describe cómo variaron el rendimiento, la volatilidad, la tendencia y el volumen de DNKN antes y después del rebranding. La comparación con Starbucks aporta contexto, pero no representa al mercado completo. Los datos no permiten medir visibilidad o preferencia de compra ni atribuir causalidad al cambio de nombre.
