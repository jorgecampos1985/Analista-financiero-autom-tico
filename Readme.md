# Analista Financiero Autónomo para Ecopetrol

Proyecto final del curso **Arquitecturas Agénticas para Text & Web Analytics**.  
El sistema implementa un **Analista Financiero Autónomo** para Ecopetrol, combinando:

- Web scraping de noticias (Infobae y La República).
- Procesamiento de Lenguaje Natural (spaCy + pysentimiento).
- Análisis de estados financieros oficiales (archivo Excel Septiembre 2025).
- Recomendación automatizada de inversión.

El diseño sigue el patrón agéntico **Coordinador** (Coordinator Pattern) descrito en la guía de Google Cloud para sistemas agentic.

---

## 1. Arquitectura del Sistema

### 1.1. Agentes

- `WebScraperAgent`  
  - Obtiene noticias relacionadas con Ecopetrol desde:
    - Infobae Colombia
    - La República – sección Ecopetrol
  - Si no encuentra noticias, genera noticias “dummy” para mantener el flujo.

- `NlpAgent`  
  - Usa **spaCy (es_core_news_md)** para NER (ORG, PERSON, LOC, GPE).
  - Usa **pysentimiento** para análisis de sentimiento (NEG, NEU, POS).
  - Devuelve:
    - etiqueta de sentimiento,
    - score numérico,
    - probabilidades,
    - entidades detectadas,
    - resumen agregado del sentimiento.

- `FinancialAgentEcopetrolSept2025`  
  - Lee el archivo `Estados financieros Septiembre 2025.xlsx`.
  - Extrae:
    - ingresos_operacionales
    - utilidad_neta
    - activos_totales
    - pasivos_totales
    - patrimonio
  - Calcula:
    - margen_neto
    - ROA
    - ROE
    - endeudamiento

- `ReportAgent`  
  - Integra resultados de NLP + finanzas.
  - Genera un texto de recomendación de inversión (ej. *comprar*, *mantener*, *vender*).

- `CoordinatorAgent`  
  - Orquesta todo el flujo:
    1. Llama al `WebScraperAgent`.
    2. Envía las noticias al `NlpAgent`.
    3. Ejecuta el `FinancialAgentEcopetrolSept2025`.
    4. Entrega todo al `ReportAgent`.
    5. Devuelve un diccionario estructurado con todos los resultados.

---

### 1.2. Diagrama de Arquitectura (Mermaid)

> GitHub renderiza Mermaid directamente.  

```mermaid
flowchart TD
    U[Usuario / Streamlit] --> C[CoordinatorAgent]

    C --> WS[WebScraperAgent<br/>Infobae + La República]
    C --> NLP[NlpAgent<br/>spaCy + pysentimiento]
    C --> FIN[FinancialAgent<br/>Estados financieros 2025]
    C --> REP[ReportAgent<br/>Recomendación de inversión]

    WS -->|artículos| NLP
    NLP -->|análisis NLP| REP
    FIN -->|ratios financieros| REP
    REP -->|informe final| U

2. Justificación del patrón de diseño elegido

Se eligió el Patrón Coordinador (Coordinator Pattern) por las siguientes razones:

Orquestación clara del flujo
El CoordinatorAgent actúa como “director de orquesta”. El usuario solo interactúa con este agente, y él se encarga de llamar a los demás en el orden correcto (scraping → NLP → finanzas → reporte).

Bajo acoplamiento entre agentes
El WebScraperAgent no sabe nada sobre estados financieros, el FinancialAgent no sabe nada de scraping, etc. Cada agente resuelve su tarea y el coordinador se ocupa de integrarlas.

Escalabilidad y extensibilidad
Si en el futuro se desea añadir:

un MarketDataAgent (precios de la acción EC),

un RiskAgent (volatilidad, beta),
solo es necesario:

crear el nuevo agente,

actualizar el CoordinatorAgent para incluirlo.

Adecuación al problema
Otros patrones agénticos, como el Router o el Secuencial / Dinámico, son más adecuados cuando:

Router: hay muchas rutas posibles y el problema es decidir quién atiende la consulta.

Dinámico: el grafo de agentes cambia en tiempo real.

En este proyecto, el flujo es bien definido y relativamente estable: siempre queremos combinar noticias + NLP + finanzas. Por eso el patrón Coordinador es el más sencillo, claro y fácil de mantener.

3. Instalación
3.1. Requisitos previos

Python 3.9+

Git

3.2. Clonar el repositorio
git clone https://github.com/USUARIO/analista-financiero-autonomo-ecopetrol.git
cd analista-financiero-autonomo-ecopetrol

3.3. Crear entorno virtual
python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows

3.4. Instalar dependencias
pip install -r requirements.txt

3.5. Descargar modelo de spaCy
python -m spacy download es_core_news_md

4. Ejecución
4.1. Ejecución por consola (modo script)

El archivo src/main.py ejecuta el flujo completo del Coordinador:

python -m src.main


Salida esperada:

Resumen de noticias analizadas.

Resumen de sentimiento (proporción NEG / NEU / POS).

Tabla de indicadores financieros.

Recomendación de inversión generada por el ReportAgent.

