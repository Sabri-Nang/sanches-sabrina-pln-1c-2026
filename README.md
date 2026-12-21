# Procesamiento del Lenguaje Natural | NLP & LLMs

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Hugging%20Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**Sabrina Sanches · Tecnicatura Superior en Ciencia de Datos e Inteligencia Artificial · IFTS N.º 24 · 2026**

Portfolio académico del laboratorio de Procesamiento del Lenguaje Natural. Reúne material de cursada, ejercicios, laboratorios y entregas individuales y grupales, con técnicas de adquisición de corpus, análisis lingüístico, representaciones textuales, clasificación y sistemas basados en modelos de lenguaje.

## Trabajos integradores

| Trabajo | Implementación |
| --- | --- |
| [TPI 1 — Adquisición y análisis lingüístico de medios](TPI_1/TPI_1_Adquisicion_y_Analisis_Linguistico_resolucion.ipynb) | Pipeline de adquisición y transcripción de audio con Whisper, procesamiento de textos con spaCy, análisis lingüístico y visualización. Incluye orquestación, dashboard Gradio y exportación de corpus y estadísticas. |
| [TPI 2 — Text Mining y análisis discursivo comparado](TPI_2/TPI_2_Text_Mining_y_Analisis_Discursivo_Comparado.ipynb) | Carga y validación de corpus de La Nación y Página/12, comparación de frecuencias, entidades y bigramas, Bag of Words y TF-IDF, gráficos y análisis de fragmentos. |
| [TP3 — Recuperatorio grupal](Tpi3_text_mining_recuperatorio/TP3_Recuperatorio_Grupal.ipynb) | Auditoría del corpus, análisis con spaCy, comparación de stopwords de spaCy y NLTK, ajuste del pipeline y representaciones sparse para análisis discursivo. |
| [MVP de detección de discurso de odio](010/003%20-%20LAB/hate-speech-tweets/) | Interfaz Gradio que clasifica textos en español mediante un modelo BETO preentrenado y ajustado por terceros. Se presentan puntuaciones del modelo, no una validación de desempeño propia. |

El proyecto final RAG de consulta de manuales de robótica se encuentra en un repositorio independiente: [Asistente RAG de documentación técnica](https://github.com/Sabri-Nang/proyecto_final_rag).

## Flujo de los proyectos de análisis textual

```mermaid
flowchart LR
    A[Textos y audio] --> B[Adquisición y transcripción]
    B --> C[Corpus estructurado]
    C --> D[Validación y preprocesamiento]
    D --> E[Representaciones y observables]
    E --> F[Visualización y análisis]
    F --> G[Interpretación y límites]
```

Los notebooks se organizan por clases; los trabajos integradores contienen sus propios corpus, código y resultados. No constituyen una única aplicación desplegable.

## Organización

| Carpeta | Contenido |
| --- | --- |
| [002](002), [003](003) | Python aplicado a PLN y ejercicios integradores |
| [004](004) | Adquisición de corpus, scraping, transcripción y spaCy |
| [005](005), [006](006) | Preprocesamiento, Bag of Words, TF-IDF y n-gramas |
| [008](008) | Word2Vec, FastText, GloVe y sentence embeddings |
| [009](009) | Clasificación, redes neuronales y transfer learning |
| [010](010) | Transformers, interfaces Gradio y laboratorio de clasificación |
| [011](011), [012](012) | Modelos de lenguaje, bases vectoriales, Ollama y RAG |
| [TPI_1](TPI_1), [TPI_2](TPI_2), [Tpi3_text_mining_recuperatorio](Tpi3_text_mining_recuperatorio) | Entregas integradoras, corpus y evidencias |

## Entorno local

```bash
git clone https://github.com/Sabri-Nang/sanches-sabrina-pln-1c-2026.git
cd sanches-sabrina-pln-1c-2026
python -m venv .venv
```

Activar el entorno con `.venv\Scripts\activate` (Windows) o `source .venv/bin/activate` (Linux/macOS). Para utilizar las dependencias generales de la cursada:

```bash
python -m pip install -r requirements.txt
python -m spacy download es_core_news_sm
python -m spacy download es_core_news_md
jupyter lab
```

Para transcripción de audio se necesitan FFmpeg/ffprobe y los modelos Whisper; para ciertos ejercicios, Playwright, modelos de Hugging Face u Ollama. Los notebooks pueden incluir instalaciones o requisitos particulares (por ejemplo, las dependencias de la unidad [012](012/001%20-%20TEO/)). Utilizar variables de entorno para claves de servicios externos y no almacenar credenciales en Git. Se recomienda ejecutar cada notebook desde su propia carpeta y verificar las rutas de datos.

## Alcance y créditos

Repositorio educativo: incluye consignas y material didáctico de la asignatura, además de las resoluciones académicas y trabajos grupales. Las métricas y conclusiones deben interpretarse en función del corpus y del diseño de cada ejercicio; un modelo de clasificación de texto no sustituye la revisión humana. Los corpus, artículos y audios proceden de fuentes externas: consultar sus derechos de uso antes de redistribuirlos.
