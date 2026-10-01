# Análisis de Mortalidad por Enfermedades Respiratorias

Análisis descriptivo y exploratorio de datos sobre muertes por enfermedades respiratorias en México. El proyecto incluye análisis estadístico, visualizaciones con matplotlib y seaborn, y estudio de variables demográficas, costos de atención y factores de riesgo.

## 📊 Descripción

Este proyecto realiza un análisis descriptivo completo de un dataset sobre enfermedades respiratorias, incluyendo:

- **Análisis estadístico descriptivo**: Medidas de tendencia central, dispersión y distribución
- **Visualizaciones**: Histogramas, boxplots, heatmaps, gráficos de barras y gráficos de pie
- **Análisis de variables cualitativas y cuantitativas**
- **Estudio de factores de riesgo**: Exposición a tabaco, aire, químicos, polvo y clima
- **Análisis de costos**: Costos de consulta y gastos mensuales en medicamentos
- **Análisis demográfico**: Distribución por estado, sexo, edad y tipo de paciente

## 🛠️ Tecnologías Utilizadas

- **Python 3.x**
- **Pandas**: Manipulación y análisis de datos
- **Matplotlib**: Visualización de datos
- **Seaborn**: Visualizaciones estadísticas avanzadas

## 📦 Instalación

1. Clona este repositorio:
```bash
git clone https://github.com/gtoledo1916-arch/analisis-mortalidad-enfermedades-respiratorias.git
cd analisis-mortalidad-enfermedades-respiratorias
```

2. Instala las dependencias:
```bash
pip install pandas matplotlib seaborn jupyter
```

## 🚀 Uso

1. Abre el notebook en Jupyter:
```bash
jupyter notebook Analisis_Descriptivo.ipynb
```

2. Asegúrate de tener el archivo CSV `Muertes por enfermedades respiratorias .csv` en el mismo directorio que el notebook.

3. Ejecuta las celdas del notebook para generar los análisis y visualizaciones.

## 📁 Estructura del Proyecto

```
.
├── Analisis_Descriptivo.ipynb    # Notebook principal con el análisis
├── README.md                      # Este archivo
├── requirements.txt               # Dependencias del proyecto
└── graficas/                      # Directorio con las visualizaciones generadas
    ├── heatmap_frecuencias.png
    ├── boxplot_edad_estado_sexo.png
    ├── pie_tipos_pacientes.png
    └── ...
```

## 📈 Variables Analizadas

### Variables Cuantitativas
- `afecta_sueno`: Impacto en el sueño (1-5)
- `dif_respirar`: Dificultad para respirar (1-4)
- `cal_atencion`: Calidad de atención (1-4)
- `satisf_atencion`: Satisfacción con la atención (1-4)
- `imp_prevencion`: Importancia de la prevención (1-10)
- `preocupacion`: Nivel de preocupación (2-10)
- `dif_tratamiento`: Dificultad en el tratamiento (1-5)
- `disposicion_pago`: Disposición a pagar (100-3000)
- `satisfaccion`: Satisfacción general (5-10)

### Variables Cualitativas
- `fecha`, `sexo`, `tipo_paciente`, `edad`
- `estado`, `municipio`, `seguro_social`
- `dist_hospital`, `fumador`
- `exp_tabaco`, `exp_aire`, `exp_quimicos`, `exp_polvo`, `exp_clima`
- `duracion_sintomas`, `conoce_fallecido`
- `uso_mascarilla`, `dif_costos`
- `costo_consulta`, `gasto_mensual`

## 📊 Visualizaciones Generadas

El notebook genera múltiples visualizaciones que se guardan en el directorio `graficas/`:

- Histogramas de variables cuantitativas
- Boxplots de dispersión
- Heatmaps de frecuencias
- Gráficos de barras apiladas
- Gráficos de pie
- Análisis de distribución por estado y sexo

## 👤 Autor

**Ing. Gerardo Jafet Toledo Cañaveral**

## 📝 Licencia

Este proyecto está disponible para uso educativo y de investigación.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o un pull request para cualquier mejora.
