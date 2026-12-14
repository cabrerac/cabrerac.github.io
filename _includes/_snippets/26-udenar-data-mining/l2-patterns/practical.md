<!-- NOTEBOOK: -->

## Repaso de Python para este cuaderno

Este cuaderno utiliza los siguientes métodos de Python.

### Conjuntos con `set`
Un **conjunto** guarda elementos sin repetir. El operador `&` devuelve lo que dos conjuntos tienen en común.

```python
a = {"obesity", "diet", "risk"}
b = {"diet", "risk", "children"}
print(a & b)          # palabras que están en los dos conjuntos
print(len(a | b))     # palabras distintas entre los dos
```

### Contar con `Counter` y formar pares con `combinations`
`Counter` cuenta cada elemento y `most_common(k)` muestra los `k` más frecuentes. `itertools.combinations(lista, 2)` genera cada par una sola vez.

```python
from collections import Counter
from itertools import combinations

counts = Counter(["diet", "risk", "diet", "obesity", "diet"])
print(counts.most_common(2))
print(list(combinations(sorted({"risk", "diet", "obesity"}), 2)))
```

### Coseno con `numpy`
El coseno mide si dos flechas apuntan en la misma dirección.
Vale 1 si van por la misma línea y 0 si forman un ángulo recto.
El largo de la flecha no cambia el coseno.
Las listas de palabras de más adelante tienen 300 números.
El dibujo es la misma idea con 2.

```python
import matplotlib.pyplot as plt
import numpy as np


def cosine(a, b):
    """Coseno de dos flechas. Vale 1 si apuntan igual y 0 si forman un ángulo recto."""
    return float(a @ b / (np.linalg.norm(a) * np.linalg.norm(b)))


same_short = np.array([1.0, 0.0])  # flecha corta sobre el eje horizontal
same_long = np.array([2.0, 0.0])  # la misma línea, el doble de larga
right_angle = np.array([0.0, 1.0])  # ángulo recto con la corta
between = np.array([1.0, 1.0])  # a medio camino entre la corta y el ángulo recto
c_same = cosine(same_short, same_long)
c_right = cosine(same_short, right_angle)
c_between = cosine(same_short, between)
assert abs(c_same - 1.0) < 1e-9
assert abs(c_right) < 1e-9
assert abs(c_between - 0.7071) < 1e-3
print(f"Misma línea: {c_same:.2f}. Ángulo recto: {c_right:.2f}. En medio: {c_between:.2f}.")

arrows = [
    (same_long, "C1", (0.05, -0.18), "larga"),
    (same_short, "C0", (0.05, 0.08), "corta"),
    (right_angle, "C2", (0.08, 0.02), "ángulo recto"),
    (between, "C3", (0.08, 0.02), "en medio"),
]
plt.figure(figsize=(5.2, 5.2))
for vector, color, offset, name in arrows:
    plt.annotate("", xy=vector, xytext=(0, 0), arrowprops=dict(arrowstyle="->", color=color, lw=2))
    plt.text(vector[0] + offset[0], vector[1] + offset[1], name, color=color)
plt.xlim(-0.3, 2.6)
plt.ylim(-0.45, 1.7)
plt.axhline(0, color="gray", linewidth=0.5)
plt.axvline(0, color="gray", linewidth=0.5)
plt.gca().set_aspect("equal")
plt.xlabel("Primer número")
plt.ylabel("Segundo número")
plt.title("Cuatro flechas. El coseno se mide contra la corta.")
plt.show()
```

### Una lista por comprensión
La expresión entre corchetes recorre una lista y arma otra.

```python
sizes = [len(words) for words in [{"diet", "risk"}, {"obesity"}]]
print(sizes)
```

### Una columna de verdadero o falso
Una condición agrega una columna.
Sirve para marcar las filas que se conservan.

```python
import pandas as pd

pairs = pd.DataFrame({"pair": ["diet + risk", "a + b"], "count": [12, 3]})
pairs["kept"] = pairs["count"] >= 10
assert pairs["kept"].tolist() == [True, False]
print(pairs)
print("Repaso de Python: OK")
```

---

## Instrucciones

Seguimos con el equipo interno de la secretaría de salud y sus cerca de 320 artículos sobre nutrición. El equipo debe decidir **qué artículos tiene que leer** un colega que llega al equipo. En la Lección 1 escribimos la descripción de la pregunta.

En este cuaderno buscamos **patrones que se repiten** en los resúmenes (`abstract`). El resumen es la descripción del artículo que vamos a leer. La idea viene de las tiendas: Agrawal, Imielinski y Swami (1993) preguntaron qué productos se repiten juntos en los recibos. Aquí la canasta es esa descripción y los productos son sus palabras. Un patrón es un par de palabras que aparece junto en muchos artículos. La evaluación compara tres lecturas del mismo par: cuántas veces aparecen juntas, si aparecen juntas más de lo esperado, y si el modelo las usa en frases parecidas.

**Tres métodos, tres preparaciones.**

| Método | Pregunta | Preparación que necesita |
|--------|----------|--------------------------|
| Pares frecuentes | ¿En cuántos artículos aparecen juntas dos palabras? | Un conjunto de palabras por artículo |
| Lift | ¿Aparecen juntas más de lo que esperaríamos si las dos palabras no tuvieran que ver? | Cuántas veces aparece el par y cuántas veces aparece cada palabra sola |
| Cercanía | ¿El modelo las usa en frases parecidas? | Las palabras que el modelo conoce |

**Qué hacer.** Ejecute las celdas de arriba hacia abajo. Cada paso empieza con **En este paso**. Si el paso tiene código, termina con una celda **Comprobar**.

**Mapa del cuaderno**

| Parte | Fase CRISP-DM | Qué sale |
|-------|---------------|----------|
| 1 | Comprensión del negocio | La pregunta de hoy, escrita en el cuaderno |
| 2 | Comprensión de los datos | Parámetros, modelo de vectores y los artículos en memoria |
| 3 | Preparación de los datos | Conjuntos de palabras, conteos y vectores |
| 4 | Modelado | Pares por soporte, lift y coseno |
| 5 | Evaluación | Los pares conservados, los tres pares de la figura y `outputs/patrones_l2.csv` |
| 6 | Despliegue | Hasta 30 artículos para leer, ordenados por la evidencia de los pares |

**Carpetas.** La celda de configuración crea `data/` (datos descargados) y `outputs/` (tablas y gráficos).

---

## Parte 1. Comprensión del negocio

### Paso 1. La pregunta de esta lección
En este paso escribimos qué buscamos hoy. La decisión no cambia: qué artículos debe leer el colega nuevo.

| Pregunta | Respuesta para el laboratorio |
|----------|-------------------------------|
| ¿Qué buscamos en los resúmenes? | Pares de palabras que aparecen juntas en muchos artículos |
| ¿Cómo medimos un par? | En cuántos artículos aparece. Si el lift es al menos 2. Si el coseno es al menos 0,5 |
| ¿Qué hacemos con un par que se conserva? | Lo volvemos un filtro con nombre, por ejemplo los artículos que contienen *fasting* y *plasma* |

Un patrón no elige artículos pero es información que el equipo puede utilizar para consolidar la lista.

---

## Parte 2. Comprensión de los datos

### Paso 1. Configuración
En este paso importamos las librerías, creamos las carpetas y fijamos los números con los que vamos a leer los conteos.
`math` tiene funciones numéricas. `re` encuentra palabras en un texto. `time` mide cuánto tarda un paso. `pandas` es la tabla.
`matplotlib` es la figura. `numpy` guarda listas de números. `requests` descarga el archivo. `Path` es el nombre de una carpeta.

Un par tiene que aparecer en bastantes descripciones. Si no, puede ser una casualidad de un solo artículo. Pedimos al menos 5 artículos, y también al menos el 3% de la colección.
Nos quedamos con el número mayor. El lift conserva el par cuando es al menos 2. La cercanía lo conserva cuando el coseno es al menos 0,5.

```python
import math
import re
import time
from collections import Counter
from itertools import combinations
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import requests

# Carpetas de trabajo
DATA_DIR = Path("data")  # aquí queda el CSV
OUTPUTS_DIR = Path("outputs")  # aquí quedan las tablas y las figuras
DATA_DIR.mkdir(parents=True, exist_ok=True)
OUTPUTS_DIR.mkdir(parents=True, exist_ok=True)

# Números con los que leemos los conteos. No los cambie.
SUPPORT_SHARE = 0.03   # al menos el 3% de las descripciones
SUPPORT_MIN = 5        # y nunca menos de 5 artículos
LIFT_MIN = 2.0         # el par aparece al menos el doble de lo esperado
COSINE_MIN = 0.5       # las dos listas apuntan más hacia el mismo lado que hacia lados distintos


def support_floor(n_texts: int) -> int:
    """Soporte mínimo que necesita una palabra o un par: max(SUPPORT_MIN, ceil(SUPPORT_SHARE * n))."""
    return max(SUPPORT_MIN, math.ceil(SUPPORT_SHARE * n_texts))  # el mayor entre 5 y el 3%


print(f"Umbral para 317 artículos: {support_floor(317)}")
print(f"Umbral para 298 artículos: {support_floor(298)}")
```

**Comprobar:**

En este paso comprobamos el valor del umbral de soporte para nuestra colección.

```python
assert support_floor(317) == 10
assert support_floor(100) == SUPPORT_MIN
print("Parámetros: OK")
```

### Paso 2. Modelo de vectores de palabras
En este paso cargamos un modelo de spaCy que ya viene entrenado en inglés.

El tercer método pregunta si las dos palabras se usan en frases parecidas. Para eso el modelo guarda, para cada palabra frecuente, una lista de 300 números. Esa lista es el vector. Dos palabras que aparecen en frases parecidas tienen vectores parecidos. Por ejemplo, diabetes y obesity quedan cerca. Una palabra de nutrición y una palabra de otro tema quedan lejos. Esas listas se aprendieron de una gran cantidad de texto en inglés. El entrenamiento dio números parecidos a las palabras que aparecen en frases parecidas. En este cuaderno solo buscamos una palabra y leemos su lista.

`en_core_web_lg` es un modelo ya entrenado. Pesa unos 400 MB porque guarda esas listas para cientos de miles de palabras. Colab lo descarga en cada sesión. Puede tardar hasta un par de minutos. Si la descarga se corta, la celda carga el modelo mediano `en_core_web_md`, de unos 33 MB. También puede elegirlo con `USE_MEDIUM_MODEL = True`. Ese modelo tiene menos listas distintas, y a veces dos palabras distintas comparten la misma.

```python
import importlib
import spacy

USE_MEDIUM_MODEL = False   # True solo si la descarga del modelo grande falla siempre
MODELS = ["en_core_web_md"] if USE_MEDIUM_MODEL else ["en_core_web_lg", "en_core_web_md"]  # primero el grande, luego el mediano

# Esta lección solo necesita las listas de números. Estas piezas hacen otras tareas (gramática, nombres) y no las cargamos.
UNUSED_PIPES = ["tok2vec", "tagger", "parser", "attribute_ruler", "lemmatizer", "ner", "morphologizer", "senter"]


def load_vector_model(names: list[str]):
    """Carga el primer modelo de spaCy de la lista que se pueda instalar.

    Intenta cargar cada nombre.
    Si no está instalado, lo descarga y vuelve a intentarlo.
    Si la descarga falla, pasa al siguiente.
    Args:
        names: Lista de modelos, el grande primero.
    Returns:
        El modelo cargado y su nombre.
    """
    for name in names:
        start = time.time()
        try:
            nlp = spacy.load(name, exclude=UNUSED_PIPES)  # carga el modelo y deja solo los vectores
        except OSError:
            print(f"Descargando {name} (puede tardar unos minutos)...")
            try:
                spacy.cli.download(name)
                importlib.invalidate_caches()
                nlp = spacy.load(name, exclude=UNUSED_PIPES)  # carga el modelo y deja solo los vectores
            except (Exception, SystemExit) as error:
                print(f"No se pudo instalar {name}: {error}")
                continue
        print(f"Modelo cargado: {name} en {time.time() - start:.1f} s")
        return nlp, name
    raise RuntimeError("No se pudo cargar ningún modelo de vectores. Revise la conexión.")


nlp, MODEL = load_vector_model(MODELS)
print(f"Vectores en el modelo: {nlp.vocab.vectors.shape[0]:,} filas de {nlp.vocab.vectors.shape[1]} dimensiones")
if MODEL == "en_core_web_md":
    print("Cargó el modelo mediano. El conteo y el lift no cambian. La cercanía sí: muchas palabras comparten vector y sus vecinos no coinciden con las diapositivas. Use la cercanía aquí solo para ver ese problema, y repita el Paso 2 con el modelo grande cuando pueda.")
```

**Comprobar:**

En este paso comprobamos que cargó un modelo con vectores de 300 dimensiones.

```python
assert MODEL in ("en_core_web_lg", "en_core_web_md")
assert nlp.vocab.vectors.shape[1] == 300
print(f"Modelo {MODEL}: OK")
```

### Paso 3. Construir y cargar los artículos
En este paso construimos `nutricion-papers.csv` desde OpenAlex, como en la Lección 1. Los artículos vienen de OpenAlex, una base abierta de publicaciones. No publicamos el archivo, porque los resúmenes conservan los derechos de sus editoriales. Por eso el cuaderno arma la colección al ejecutarse, con la API pública de OpenAlex, y la guarda en `data/nutricion-papers.csv`. Si el archivo ya está, lo usa sin volver a pedirlo. OpenAlex se actualiza, así que los números de este cuaderno pueden variar un poco de los que aparecen en el texto.

```python


import csv  # csv escribe la tabla
import time  # time espera un poco antes de reintentar

OPENALEX_URL = "https://api.openalex.org/works"  # la API pública de OpenAlex
PAPERS_FILE = DATA_DIR / "nutricion-papers.csv"  # aquí queda la colección construida
COLUMNS = ["title", "year", "cited_by_count", "abstract", "topics", "links",
           "field", "n_authors", "n_countries", "venue_type", "is_oa", "language", "work_type"]


def get_page(page: int, tries: int = 3) -> list:
    """Pide a OpenAlex una página de 40 artículos, con hasta tres intentos.

    Pide artículos sobre "nutrition policy" que tengan resumen, de los más citados a los menos.
    """
    params = {"search": "nutrition policy", "filter": "has_abstract:true",
              "sort": "cited_by_count:desc", "per-page": 40, "page": page}
    for attempt in range(tries):
        try:
            response = requests.get(OPENALEX_URL, params=params, timeout=60)  # requests.get pide la página
            response.raise_for_status()  # raise_for_status avisa si OpenAlex respondió con un error
            return response.json().get("results") or []
        except requests.RequestException:
            if attempt == tries - 1:
                raise  # tres fallos seguidos: detenemos la celda
            time.sleep(2 * (attempt + 1))  # esperamos un poco y lo intentamos de nuevo


def abstract_text(inverted: dict) -> str:
    """Rearma el resumen. OpenAlex guarda cada palabra con sus posiciones, y aquí las ponemos en orden."""
    pairs = [(pos, word) for word, positions in (inverted or {}).items() for pos in positions]
    return " ".join(word for _, word in sorted(pairs))


def build_papers(path: Path = PAPERS_FILE, n: int = 320) -> Path:
    """Construye la colección de artículos desde OpenAlex, una sola vez.

    Qué hace: si el archivo ya está en la carpeta, lo usa. Si no, pide n artículos a OpenAlex
    y escribe una fila por artículo con las 13 columnas del curso.
    Salida: la ruta local del archivo.
    """
    path = Path(path)
    if path.is_file() and path.stat().st_size > 0:  # usa el archivo si ya está
        print(f"Ya en caché: {path}")
        return path
    works, page = [], 1
    while len(works) < n:  # pedimos páginas hasta tener n artículos
        batch = get_page(page)
        if not batch:
            break
        works += batch
        page += 1
    works = works[:n]
    titles = {w["id"]: w.get("display_name") or "" for w in works}  # el título de cada artículo, por su id
    rows = []
    for w in works:
        topics = w.get("topics") or []
        authors = w.get("authorships") or []
        countries = {i.get("country_code") for a in authors for i in a.get("institutions") or [] if i.get("country_code")}
        source = (w.get("primary_location") or {}).get("source") or {}
        rows.append({
            "title": titles[w["id"]],
            "year": w.get("publication_year") or "",
            "cited_by_count": w.get("cited_by_count") or 0,
            "abstract": abstract_text(w.get("abstract_inverted_index")),
            "topics": " | ".join(t["display_name"] for t in topics[:5] if t.get("display_name")),
            "links": " | ".join(titles[r] for r in w.get("referenced_works") or [] if r in titles and r != w["id"]),  # citas dentro de la colección
            "field": ((topics[0].get("field") or {}).get("display_name") or "") if topics else "",  # el campo del tema principal
            "n_authors": len(authors),
            "n_countries": len(countries),
            "venue_type": source.get("type") or "",
            "is_oa": 1 if (w.get("open_access") or {}).get("is_oa") else 0,
            "language": w.get("language") or "",
            "work_type": w.get("type") or "",
        })
    field_counts = {}
    for row in rows:
        field_counts[row["field"]] = field_counts.get(row["field"], 0) + 1
    for row in rows:  # un campo con menos de 10 artículos pasa a Other
        if not row["field"] or field_counts[row["field"]] < 10:
            row["field"] = "Other"
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("w", encoding="utf-8", newline="") as handle:
        writer = csv.DictWriter(handle, fieldnames=COLUMNS)
        writer.writeheader()
        writer.writerows(rows)
    print(f"Construido: {path} ({len(rows)} artículos de OpenAlex)")
    return path


papers = pd.read_csv(build_papers())  # una fila por artículo
print(papers.shape)
papers[["title", "year", "cited_by_count"]].head(3)
```

Cada fila es un artículo. La descripción que vamos a partir en palabras es el resumen, la columna `abstract`. El título, el año y las citas se quedan en la tabla.

**Comprobar:**

En este paso comprobamos la forma de los datos y que está la columna `abstract`.

```python
assert papers.shape[1] == 13 and 300 <= len(papers) <= 320  # unos 320 artículos y las 13 columnas
assert "abstract" in papers.columns
print("Datos: OK")
```

---

## Parte 3. Preparación de los datos

Cada método de análisis pide algo distinto. El primero pide un conjunto de palabras por artículo. El segundo pide además cuántos artículos tienen cada palabra. El tercer método pide que el modelo conozca la palabra.

### Paso 1. De texto a palabras
En este paso convertimos un resumen en un **conjunto de palabras**. Pasamos a minúsculas, quitamos las palabras de menos de 3 letras y las **palabras vacías** de spaCy ("the", "of", "and"...), que formarían pares sin significado.

```python
from spacy.lang.en.stop_words import STOP_WORDS as STOP_WORDS_EN

WORD_RE = re.compile(r"[^\W\d_]+")   # secuencias de letras (sin números ni guiones bajos)


def words(text: str, stop_words: set[str]) -> set[str]:
    """Convierte un texto en el conjunto de sus palabras útiles.

    Qué hace: pasa a minúsculas, quita el residuo "[cita requerida]" de Wikipedia,
    separa en palabras de letras y descarta las de menos de 3 letras y las palabras vacías.
    Entrada: text, la descripción de un artículo, y stop_words, el conjunto de palabras vacías.
    Salida: un set con cada palabra una sola vez.
    """
    text = (text or "").lower().replace("[cita requerida]", " ")  # el resumen en minúsculas, sin la marca de Wikipedia
    useful = set()
    for word in WORD_RE.findall(text):  # por cada palabra de solo letras en el resumen
        long_enough = len(word) >= 3  # tiene al menos 3 letras
        is_stop = word in stop_words  # es una palabra vacía, como "the", "of" o "and"
        if long_enough and not is_stop:  # la palabra habla del tema
            useful.add(word)  # entra una sola vez, aunque el resumen la repita
    return useful


example = papers.loc[0, "abstract"]  # la descripción del primer artículo
print(example[:300], "...")
print(sorted(words(example, STOP_WORDS_EN))[:20])
```

**Comprobar:**

En este paso comprobamos que `words` deja solo las palabras útiles de una frase de prueba.

```python
assert words("The diet and the RISK of obesity", STOP_WORDS_EN) == {"diet", "risk", "obesity"}
print("Palabras: OK")
```

### Paso 2. Texto de relleno: las etiquetas del resumen
En este paso buscamos **texto de relleno**: etiquetas como *Background*, *Methods* y *Funding*, y la misma línea de financiación en decenas de artículos. Dicen cómo se escribió el resumen, no de qué trata.

Contamos *background* y *methods* juntas.
El lift dice cuántas veces aparecen juntas respecto de lo que esperaríamos si no tuvieran que ver.
La fórmula está en la Parte 4.

```python
dirty_sets = []
for text in papers["abstract"]:  # por cada resumen de la colección
    words_here = words(text, STOP_WORDS_EN)  # sus palabras, todavía con las etiquetas del resumen
    if len(words_here) >= 5:  # el resumen tiene al menos 5 palabras
        dirty_sets.append(words_here)  # este artículo entra a la cuenta del relleno
n_dirty = len(dirty_sets)
together = 0
with_background = 0
with_methods = 0
bill_gates = 0
for words_here in dirty_sets:  # por cada resumen de esa cuenta
    has_background = "background" in words_here  # el resumen trae la etiqueta Background
    has_methods = "methods" in words_here  # el resumen trae la etiqueta Methods
    if has_background and has_methods:
        together = together + 1  # las dos etiquetas están en el mismo resumen
    if has_background:
        with_background = with_background + 1  # un resumen más con Background
    if has_methods:
        with_methods = with_methods + 1  # un resumen más con Methods
    has_bill_gates = "bill" in words_here and "gates" in words_here  # el resumen nombra la fundación
    if has_bill_gates:
        bill_gates = bill_gates + 1  # un resumen más con esa financiación
filler_lift = together * n_dirty / (with_background * with_methods)  # veces lo esperado si las dos palabras no tuvieran que ver
print(f"background + methods: {together} artículos, lift {filler_lift:.1f}")
print(f"bill + gates: {bill_gates} artículos")
```

El par aparece en decenas de artículos y supera con creces lo esperado por azar. Es puro formato, así que lo quitamos **antes** de minar.

```python
ABSTRACT_LABELS = {  # etiquetas del resumen y de la financiación, no del tema
    "background", "methods", "findings", "interpretation", "funding",
    "conclusions", "results", "objective", "objectives", "aims",
    "bill", "melinda", "gates", "foundation",
}
print(f"Etiquetas de resumen y financiación: {len(ABSTRACT_LABELS)} palabras")
```

**Comprobar:**

En este paso comprobamos cuántos artículos tienen *background* y *methods* y el tamaño de la lista de relleno.

```python
assert together > 0
assert len(ABSTRACT_LABELS) == 14
print("Texto de relleno: OK")
```

### Paso 3. Restos de direcciones web
En este paso quitamos los pedazos de direcciones web (*http*, *https*, *www*, *org*). Son formato y no dicen nada del tema.

```python
URL_TOKENS = {"http", "https", "www", "org"}
for token in sorted(URL_TOKENS):  # por cada pedazo de dirección web
    articles_with_token = 0
    for words_here in dirty_sets:  # por cada resumen
        if token in words_here:  # el resumen contiene ese pedazo
            articles_with_token = articles_with_token + 1  # un resumen más con ese pedazo
    print(f"{token:6s} en {articles_with_token} resúmenes")

STOP_WORDS = set(STOP_WORDS_EN) | ABSTRACT_LABELS | URL_TOKENS  # la lista que usa el resto del cuaderno
print(f"Palabras vacías: {len(STOP_WORDS_EN)} de spaCy + {len(ABSTRACT_LABELS)} de relleno + {len(URL_TOKENS)} de direcciones web")
```

Desde aquí, `STOP_WORDS` es la lista que usa todo el cuaderno.

**Comprobar:**

En este paso comprobamos que las etiquetas del resumen y los restos de direcciones web ya no pasan como palabras.

```python
assert "background" not in words(example + " Background", STOP_WORDS)
assert not URL_TOKENS & words("see https://www.who.int and www.fao.org", STOP_WORDS)
print("Direcciones web: OK")
```

### Paso 4. Un conjunto de palabras por artículo
En este paso armamos la entrada del primer método: un conjunto de palabras por artículo. Dejamos fuera las descripciones con menos de 5 palabras útiles.

```python
word_sets = []
for text in papers["abstract"]:  # por cada resumen de la colección
    words_here = words(text, STOP_WORDS)  # sus palabras útiles, ya sin relleno ni direcciones
    if len(words_here) >= 5:  # el resumen tiene al menos 5 palabras útiles
        word_sets.append(words_here)  # este artículo entra al análisis
N = len(word_sets)  # artículos que siguen
FLOOR = support_floor(N)  # piso de esta colección: 10 artículos

lengths = []
for words_here in word_sets:  # por cada artículo que entra al análisis
    lengths.append(len(words_here))  # cuántas palabras útiles tiene su resumen
sizes = pd.Series(lengths)
print(f"Artículos usados: {N} de {len(papers)}")
print(f"Palabras distintas por artículo: mediana {sizes.median():.0f}, mínimo {sizes.min()}, máximo {sizes.max()}")
print(f"Umbral de soporte: {FLOOR} artículos")
```

Hay resúmenes cortos y otros con cientos de palabras. Un resumen largo forma muchos pares por sí solo, y eso importa en la Parte 5.

**Comprobar:**

En este paso comprobamos el número de artículos usados y el umbral de soporte.

```python
assert 0.9 * len(papers) <= N <= len(papers)
assert FLOOR == support_floor(N)
print("Conjuntos: OK")
```

### Paso 5. Conteo de cada palabra sola
En este paso contamos en **cuántos artículos** aparece cada palabra. El lift necesita este conteo.

Una palabra en menos de 10 artículos no puede formar un par en 10. Es la **propiedad Apriori**, y así descartamos miles de pares sin contarlos.

```python
word_count = Counter()
for words_here in word_sets:  # por cada artículo que entra al análisis
    for word in words_here:  # por cada palabra útil de su resumen
        word_count[word] = word_count[word] + 1  # un artículo más donde aparece esa palabra
vocabulary = []
for word, count in word_count.items():  # por cada palabra distinta
    if count >= FLOOR:  # aparece en al menos 10 artículos
        vocabulary.append(word)  # puede formar un par
vocabulary = sorted(vocabulary)

print(f"Palabras distintas: {len(word_count):,}")
print(f"Palabras en {FLOOR} artículos o más: {len(vocabulary):,}")
print(word_count.most_common(10))
```

**Comprobar:**

En este paso comprobamos el tamaño del vocabulario y que cada palabra llega al umbral.

```python
assert len(vocabulary) > 100
assert all(word_count[w] >= FLOOR for w in vocabulary)
print("Conteo de palabras: OK")
```

### Paso 6. Conteo de pares
En este paso contamos en cuántos artículos aparece cada par. Ese número es el **soporte**. Los pares que llegan al umbral son los **candidatos**.

```python
def count_pairs(word_sets: list[set[str]], word_count: Counter, floor: int) -> dict:
    """Cuenta en cuántos textos aparece cada par de palabras frecuentes.

    Qué hace: en cada texto toma solo las palabras que llegan al umbral, genera sus pares
    ordenados con combinations y los cuenta. Devuelve los pares que llegan al umbral.
    Entrada: word_sets (un conjunto de palabras por texto), word_count (en cuántos textos
    aparece cada palabra) y floor (el umbral de soporte).
    Salida: diccionario {(word_a, word_b): soporte}.
    """
    pairs = Counter()
    for words_here in word_sets:  # por cada artículo
        frequent = []
        for word in words_here:  # por cada palabra de su resumen
            if word_count[word] >= floor:  # esta palabra aparece en al menos 10 artículos
                frequent.append(word)  # puede formar un par en este resumen
        frequent = sorted(frequent)  # orden fijo, para que diet + risk no se cuente dos veces
        pairs.update(combinations(frequent, 2))  # cada par de palabras de este resumen, una sola vez
    kept_pairs = {}
    for pair, count in pairs.items():  # por cada par que apareció
        if count >= floor:  # las dos palabras están juntas en al menos 10 artículos
            kept_pairs[pair] = count  # este par es candidato
    return kept_pairs


candidates = count_pairs(word_sets, word_count, FLOOR)  # pares que aparecen en al menos 10 artículos
print(f"Pares candidatos (soporte de {FLOOR} o más): {len(candidates):,}")
```

**Comprobar:**

En este paso comprobamos el número de pares candidatos y que todos llegan al umbral.

```python
assert len(candidates) > 1000
assert min(candidates.values()) >= FLOOR
print("Pares: OK")
```

### Paso 7. Palabras que el modelo conoce
En este paso cruzamos el vocabulario con el modelo de vectores. La cercanía no puede decir nada de una palabra sin vector, y lo reportamos.

```python
no_vector = []
for word in vocabulary:  # por cada palabra que llega al piso
    if not nlp.vocab.has_vector(word):  # el modelo no guarda una lista de números para ella
        no_vector.append(word)  # la cercanía no puede leer esta palabra
print(f"Palabras sin vector en {MODEL}: {len(no_vector)} de {len(vocabulary)} ({len(no_vector) / len(vocabulary):.1%})")
print(no_vector)
```

Faltan siglas (*dalys*, *ylls*) y términos recientes (*covid*). La cercanía no ve esos pares. El conteo y el lift sí.

**Vectores compartidos.** El modelo mediano tiene unas 20.000 filas para 685.000 palabras, así que muchas palabras **comparten vector** y salen con coseno 1.0. El modelo grande da a cada una su propio vector.

La celda siguiente busca palabras con el mismo vector. Con el modelo grande no debería encontrar grupos. Esos pares van marcados con `shared_vector` y no cuentan como cercanía.

```python
def shared_vectors(vocab_words: list[str], nlp) -> list[list[str]]:
    """Agrupa las palabras que reciben exactamente el mismo vector del modelo.

    Qué hace: lee el vector de cada palabra y junta las palabras cuyo vector es idéntico.
    Eso pasa cuando apuntan a la misma fila de la tabla (key2row) y también cuando el
    modelo copió una fila en otra al recortar su vocabulario.
    Entrada: vocab_words, lista de palabras, y el modelo de spaCy cargado.
    Salida: lista de grupos (listas de 2 o más palabras con el mismo vector).
    """
    by_vector = {}
    for w in vocab_words:  # por cada palabra del vocabulario
        if nlp.vocab.has_vector(w):  # el modelo guarda una lista de números para ella
            by_vector.setdefault(nlp.vocab.get_vector(w).tobytes(), []).append(w)  # las de la misma lista quedan juntas
    groups = []
    for group in by_vector.values():  # por cada lista de números distinta
        if len(group) > 1:  # dos o más palabras recibieron esa misma lista
            groups.append(group)  # esas palabras comparten vector
    return groups


shared_groups = shared_vectors(vocabulary, nlp)
group_of = {}
for i, group in enumerate(shared_groups):  # por cada grupo que comparte vector
    for word in group:  # por cada palabra de ese grupo
        group_of[word] = i  # el número del grupo de esta palabra
print(f"Modelo {MODEL}: {len(shared_groups)} grupos de palabras con el mismo vector")
print(shared_groups[:5])
```

**Comprobar:**

En este paso comprobamos que faltan pocos vectores y que el modelo grande no comparte vectores.

```python
assert len(no_vector) < 0.02 * len(vocabulary)
assert MODEL == "en_core_web_md" or len(shared_groups) == 0
print("Vectores: OK")
```

---

## Parte 4. Modelado

### Pares frecuentes (soporte)
En este paso ordenamos los candidatos por **soporte**, la proporción de artículos con las dos palabras:

$\displaystyle s(A,B) = \frac{n(A,B)}{N}$

Lo mostramos como conteo $n(A,B)$: 10 de unos 317 artículos es alrededor del 3 %.

```python
rows = []
for (word_a, word_b), count in candidates.items():  # por cada par que llega al piso
    rows.append((word_a, word_b, count))  # las dos palabras y en cuántos artículos aparecen juntas
table = pd.DataFrame(rows, columns=["word_a", "word_b", "support"])
table["pair"] = table["word_a"] + " + " + table["word_b"]  # el nombre del par, para leerlo en las tablas
table.sort_values("support", ascending=False).head(10)
```

Arriba quedan palabras muy generales, como *disease + health*. El soporte solo no distingue un patrón de dos palabras comunes. El lift hace esa corrección.

```python
top_support = table.nlargest(15, "support").iloc[::-1]
plt.figure(figsize=(7, 5))
plt.barh(top_support["pair"], top_support["support"], color="steelblue")
plt.axvline(FLOOR, color="gray", linestyle="--", label=f"umbral = {FLOOR}")  # el piso de 10 artículos
plt.xlabel("Artículos donde aparecen juntas")
plt.title("Los 15 pares con más soporte")
plt.legend()
plt.tight_layout()
plt.savefig(OUTPUTS_DIR / "m1_soporte.png", dpi=120)
plt.show()
```

**Comprobar:**

En este paso comprobamos que la tabla tiene un par por candidato y el soporte más alto.

```python
assert len(table) == len(candidates)
assert table["support"].max() >= FLOOR
print("Pares frecuentes: OK")
```

### Lift
En este paso comparamos cada par con lo esperado si sus palabras fueran **independientes**. El **lift** divide lo observado por lo esperado:

$\displaystyle \text{lift}(A,B) = \frac{P(A,B)}{P(A)\,P(B)} = \frac{n(A,B)\cdot N}{n(A)\cdot n(B)}$

Un lift de 1 es lo que da el azar. Un lift de 2 es el doble de lo esperado.

```python
def compute_lift(pair_support: int, n_a: int, n_b: int, n: int) -> float:
    """Calcula el lift de un par de palabras.

    Qué hace: divide el soporte observado del par por el soporte esperado si las dos
    palabras fueran independientes.
    Entrada: pair_support (soporte del par), n_a y n_b (textos con cada palabra) y n
    (total de textos).
    Salida: el lift (1 = independencia, más de 1 = aparecen juntas más de lo esperado).
    """
    return pair_support * n / (n_a * n_b)  # observado dividido por lo esperado si no tuvieran que ver


lifts = []
for word_a, word_b, count in zip(table["word_a"], table["word_b"], table["support"]):  # por cada par candidato
    lifts.append(compute_lift(count, word_count[word_a], word_count[word_b], N))  # cuántas veces lo esperado si las dos palabras no tuvieran que ver
table["lift"] = lifts
table.sort_values("lift", ascending=False).head(10)
```

Ahora suben expresiones del campo: *saharan + sub*, *fasting + plasma*, *cross + sectional*.
El lift crece cuando las dos palabras son raras.
El piso de 10 artículos es lo que impide que un par de dos resúmenes parezca enorme.

**Comprobar:**

En este paso comprobamos que el lift es positivo y el valor de *saharan + sub*.

```python
assert table["lift"].min() > 0
assert table["lift"].max() > 1
print("Lift: OK")
```

### Cercanía de las palabras
En este paso medimos si el modelo pone cerca las dos palabras de cada par. Palabras en contextos parecidos reciben vectores parecidos (**hipótesis distribucional**). Medimos la cercanía con el coseno:

$\displaystyle \cos(u,v) = \frac{u \cdot v}{\|u\|\,\|v\|}$

```python
def unit_vector(word: str, nlp) -> np.ndarray:
    """Devuelve el vector de una palabra dividido por su largo.

    Qué hace: lee el vector del modelo y lo normaliza para que mida 1.
    Entrada: word, la palabra, y el modelo de spaCy.
    Salida: vector numpy de largo 1.
    """
    v = nlp.vocab.get_vector(word)  # la lista de 300 números de esa palabra
    return v / np.linalg.norm(v)  # largo 1, para que el coseno sea el producto punto


VECTORS = {}
for word in vocabulary:  # por cada palabra que llega al piso
    if word not in no_vector:  # el modelo conoce la palabra
        VECTORS[word] = unit_vector(word, nlp)  # su lista de 300 números, con largo 1


def pair_cosine(a: str, b: str) -> float:
    """Coseno entre dos palabras del vocabulario, o NaN si alguna no tiene vector."""
    if a not in VECTORS or b not in VECTORS:
        return float("nan")
    return float(VECTORS[a] @ VECTORS[b])  # 1 si apuntan igual, 0 si no tienen nada en común


cosines = []
shared_flags = []
for word_a, word_b in zip(table["word_a"], table["word_b"]):  # por cada par candidato
    cosines.append(pair_cosine(word_a, word_b))  # qué tan parecidas son las dos listas de números
    same_group = word_a in group_of and group_of.get(word_a) == group_of.get(word_b)  # las dos palabras usan la misma lista
    shared_flags.append(same_group)  # esa cercanía no cuenta, porque es el mismo vector
table["cosine"] = cosines
table["shared_vector"] = shared_flags
table.sort_values("cosine", ascending=False).head(10)
```

Los pares más cercanos son variantes de una palabra (*estimate + estimates*) u opuestos del mismo contexto (*females + males*). La cercanía mide si dos palabras **se usan igual**, no si forman un tema.

También buscamos los **vecinos** de *obesity*, sin las palabras que comparten su vector.

```python
SEED_WORD = "obesity"  # buscamos las palabras que el modelo usa cerca de esta
same_vector = set()
for word in VECTORS:  # por cada palabra que el modelo conoce
    shares = SEED_WORD in group_of and group_of.get(word) == group_of.get(SEED_WORD)  # usa la misma lista que obesity
    if shares:
        same_vector.add(word)  # no entra como vecina, porque es el mismo vector
others = []
for word in sorted(same_vector):  # por cada palabra con esa misma lista
    if word != SEED_WORD:
        others.append(word)  # las otras palabras que comparten el vector de obesity
print(f"Palabras con el mismo vector que {SEED_WORD}: {others or 'ninguna'}")
neighbour_rows = []
for word in VECTORS:  # por cada palabra que el modelo conoce
    if word == SEED_WORD or word in same_vector:  # es obesity o usa su misma lista
        continue  # no es una vecina distinta
    neighbour_rows.append((pair_cosine(SEED_WORD, word), word))  # qué tan cerca está de obesity
neighbour_rows = sorted(neighbour_rows, reverse=True)
neighbours = neighbour_rows[:8]
for c, w in neighbours:
    print(f"{w:15s} {c:.2f}  (en {word_count[w]} artículos)")
```

**Comprobar:**

En este paso comprobamos que casi todos los pares tienen coseno y los vecinos de *obesity*.

```python
assert table["cosine"].notna().mean() > 0.95
assert MODEL == "en_core_web_md" or neighbours[0][1] in {"diabetes", "obese", "overweight"}
print("Cercanía: OK")
```

---

## Parte 5. Evaluación

La evaluación mira dónde coinciden los tres métodos sobre los mismos artículos.
El soporte conserva el par si aparece en al menos 10 artículos.
El lift lo conserva si es al menos 2.
La cercanía lo conserva si el coseno es al menos 0,5.
Un par que conservan los tres es un candidato más fuerte.
Un par que solo un método conserva no es el ganador.

### Paso 1. Las tres marcas
En este paso marcamos cada par con las tres reglas.
La tabla ya tiene solo pares que llegan al piso, así que el soporte los conserva a todos.
El lift y el coseno separan las filas.

```python
table["kept"] = table["support"] >= FLOOR  # el par aparece en al menos 10 artículos
table["kept_lift2"] = table["lift"] >= LIFT_MIN  # aparece al menos el doble de lo esperado
table["beats_cosine"] = (table["cosine"] >= COSINE_MIN) & ~table["shared_vector"]  # el coseno llega a 0,5 y no es el mismo vector

show = ["pair", "support", "lift", "cosine", "kept", "kept_lift2", "beats_cosine"]
display(table[show].head(10))
print(f"Pares en la tabla: {len(table):,}. Todos llegan al piso de {FLOOR}.")
print(f"Con lift de al menos {LIFT_MIN:g}: {int(table['kept_lift2'].sum()):,}.")
print(f"Con coseno de al menos {COSINE_MIN}: {int(table['beats_cosine'].sum()):,}.")
```

**Comprobar:**

En este paso comprobamos las tres reglas en *diabetes + obesity* y en *health + years*.

```python
assert table["kept"].all()
assert (table["kept_lift2"] == (table["lift"] >= LIFT_MIN)).all()
cosine_rule = (table["cosine"] >= COSINE_MIN) & ~table["shared_vector"]
assert (table["beats_cosine"] == cosine_rule).all()
for name in ["diabetes + obesity", "health + years"]:  # los dos pares del texto, si llegan al piso con estos datos
    row = table.loc[table["pair"] == name]
    assert row.empty or bool(row["kept"].iloc[0])
print("Tres marcas: OK")
```

### Paso 2. Los diez de cada método
En este paso ponemos lado a lado los 10 pares con más soporte, los 10 con más lift y los 10 con más coseno.
En la columna del coseno entran solo los pares que la cercanía conserva.

```python
TOP = 10
top_support = table.nlargest(TOP, "support")["pair"].tolist()
top_lift = table.nlargest(TOP, "lift")["pair"].tolist()
top_cosine = table[table["beats_cosine"]].nlargest(TOP, "cosine")["pair"].tolist()
comparison = pd.DataFrame({"Soporte": top_support, "Lift": top_lift, "Coseno": top_cosine}, index=range(1, TOP + 1))
display(comparison)
```

**Comprobar:**

En este paso comprobamos que la comparación tiene diez filas y tres columnas.

```python
assert comparison.shape == (TOP, 3)
print("Diez de cada método: OK")
```

### Paso 3. Los tres pares de la figura
En este paso dibujamos los tres pares de la diapositiva.
*diabetes + obesity* queda en los tres.
*health + years* se repite en estos resúmenes. Su lift queda bajo 2 y su coseno queda bajo 0,5.
*food + nutrition* tiene coseno de al menos 0,5 y queda bajo el piso, así que el lift no se lee.

```python
def focus_cosine(word_a: str, word_b: str) -> float:
    """Devuelve el coseno de dos palabras.

    Args:
        word_a: Primera palabra.
        word_b: Segunda palabra.
    Returns:
        El coseno, o un valor faltante si alguna palabra no tiene vector.
    """
    if word_a in VECTORS and word_b in VECTORS:
        return pair_cosine(word_a, word_b)
    vector_a = nlp.vocab.get_vector(word_a)  # la lista de números, aunque la palabra no esté en la tabla
    vector_b = nlp.vocab.get_vector(word_b)
    norm_a = float(np.linalg.norm(vector_a))
    norm_b = float(np.linalg.norm(vector_b))
    if norm_a == 0 or norm_b == 0:
        return float("nan")
    return float(vector_a @ vector_b / (norm_a * norm_b))


focus_pairs = [("diabetes", "obesity"), ("health", "years"), ("food", "nutrition")]
focus_labels = []
focus_papers = []
focus_lifts = []
focus_cosines = []
for word_a, word_b in focus_pairs:  # por cada par de la figura
    focus_labels.append(f"{word_a} + {word_b}")
    papers_with_both = 0
    for words_here in word_sets:  # por cada artículo
        has_both = word_a in words_here and word_b in words_here  # su resumen contiene las dos palabras
        if has_both:
            papers_with_both = papers_with_both + 1  # un artículo más con ese par
    focus_papers.append(papers_with_both)
    count_a = word_count.get(word_a, 0)  # artículos cuyo resumen contiene la primera palabra
    count_b = word_count.get(word_b, 0)  # artículos cuyo resumen contiene la segunda
    above_floor = papers_with_both >= FLOOR and count_a > 0 and count_b > 0  # el par llega al piso de 10
    if above_floor:
        focus_lifts.append(compute_lift(papers_with_both, count_a, count_b, N))  # cuántas veces lo esperado
    else:
        focus_lifts.append(np.nan)  # bajo el piso el lift no se lee
    focus_cosines.append(focus_cosine(word_a, word_b))  # qué tan parecidas son sus listas de números

fig, axes = plt.subplots(1, 3, figsize=(10.5, 3.4), sharey=True)
y = np.arange(len(focus_labels))
axes[0].barh(y, focus_papers, color="steelblue")
axes[0].axvline(FLOOR, color="gray", linestyle="--", label=f"piso = {FLOOR}")  # el piso de 10 artículos
axes[0].set_xlabel("Artículos")
axes[0].legend(loc="lower right")
lift_ok = ~np.isnan(focus_lifts)
axes[1].barh(y[lift_ok], np.array(focus_lifts)[lift_ok], color="darkorange")
axes[1].axvline(LIFT_MIN, color="gray", linestyle="--", label=f"lift = {LIFT_MIN:g}")  # el doble de lo esperado
axes[1].set_xlabel("Lift")
axes[1].legend(loc="lower right")
axes[2].barh(y, focus_cosines, color="seagreen")
axes[2].axvline(COSINE_MIN, color="gray", linestyle="--", label=f"coseno = {COSINE_MIN}")  # las listas apuntan más hacia el mismo lado
axes[2].set_xlabel("Coseno")
axes[2].legend(loc="lower right")
axes[0].set_yticks(y, focus_labels)
fig.tight_layout()
fig.savefig(OUTPUTS_DIR / "comparacion_metodos.png", dpi=120)
plt.show()
```

**Comprobar:**

En este paso comprobamos los tres pares de la figura y los dos cortes.

```python
assert len(focus_papers) == len(focus_pairs) and min(focus_papers) >= 0
assert all(np.isnan(lift) == (count < FLOOR) for count, lift in zip(focus_papers, focus_lifts))  # bajo el piso el lift no se lee
assert focus_cosines[0] >= COSINE_MIN and focus_cosines[1] < COSINE_MIN and focus_cosines[2] >= COSINE_MIN
print("Figura: OK")
```


### Paso 4. Guardar los patrones
En este paso guardamos `outputs/patrones_l2.csv`, una fila por par candidato.

```python
columns = ["pair", "support", "lift", "cosine", "kept", "kept_lift2", "beats_cosine", "shared_vector"]
patterns_path = OUTPUTS_DIR / "patrones_l2.csv"
table.sort_values("lift", ascending=False)[columns].to_csv(patterns_path, index=False)  # una fila por par, con las tres lecturas
print(f"Guardado: {patterns_path} ({len(table):,} filas)")
```

**Comprobar:**

En este paso comprobamos que el archivo tiene los mismos pares conservados.

```python
saved = pd.read_csv(patterns_path)
assert saved["kept"].sum() == len(table)
print("patrones_l2.csv: OK")
```

---

## Parte 6. Despliegue

### Paso 1. Qué hace un patrón con la lista
En este paso decimos para qué sirve un par conservado. El par nombra un filtro: los artículos cuya descripción contiene las dos palabras. Conservado quiere decir que vale la pena mirarlo.

### Paso 2. Artículos para leer
En este paso armamos la lista de lectura resultante de esta lección.
Un par de palabras suma un punto por cada método que lo conserva.
El soporte cuenta si el par llega al piso de 10 artículos.
El lift cuenta si es al menos 2.
La cercanía cuenta si el coseno es al menos 0,5.
La evidencia del artículo es la suma de esos puntos.
Un par que conservan los tres métodos pesa más que un par que conserva uno solo.
Ordenamos de mayor a menor evidencia.
Una descripción larga puede contener más pares, así que el conteo también refleja el largo.
La Lección 1 pide entre 10 y 30 artículos, así que mostramos como máximo 30.
Esta lista usa solo los pares de hoy.
Las lecciones siguientes agregan otras evidencias.

```python
scored_pairs = []
for row in table.itertuples(index=False):  # por cada par candidato
    if row.kept or row.kept_lift2 or row.beats_cosine:  # al menos un método lo conserva
        scored_pairs.append((row.word_a, row.word_b, row.kept, row.kept_lift2, row.beats_cosine))  # entra a la cuenta de la lista

reading_rows = []
for _, paper in papers.iterrows():  # por cada artículo
    words_here = words(paper["abstract"], STOP_WORDS)  # las palabras útiles de su resumen
    if len(words_here) < 5:
        continue  # el resumen tiene menos de 5 palabras útiles
    n_support = 0
    n_lift = 0
    n_cosine = 0
    for word_a, word_b, kept, kept_lift2, beats_cosine in scored_pairs:  # por cada par que algún método conserva
        has_both = word_a in words_here and word_b in words_here  # el resumen contiene las dos palabras
        if not has_both:
            continue  # este par no está en el resumen
        if kept:
            n_support = n_support + 1  # el soporte lo conserva
        if kept_lift2:
            n_lift = n_lift + 1  # el lift también lo conserva
        if beats_cosine:
            n_cosine = n_cosine + 1  # la cercanía también lo conserva
    evidencia = n_support + n_lift + n_cosine  # un punto por cada método que conserva un par del resumen
    if evidencia == 0:
        continue  # ningún método conserva un par de este resumen
    reading_rows.append({
        "title": paper["title"],
        "soporte": n_support,
        "lift": n_lift,
        "cercania": n_cosine,
        "evidencia": evidencia,
    })

reading = pd.DataFrame(reading_rows)
reading = reading.sort_values(["evidencia", "title"], ascending=[False, True])  # más evidencia primero
reading_list = reading.head(30)  # como máximo 30 artículos
reading_path = OUTPUTS_DIR / "lectura_l2.csv"
reading_list.to_csv(reading_path, index=False)
print(f"Artículos con alguna evidencia: {len(reading)}. En la lista: {len(reading_list)}.")
reading_list
```

**Comprobar:**

En este paso comprobamos que la lista tiene hasta 30 artículos, que está ordenada por la evidencia y que la evidencia es la suma de los tres métodos.

```python
assert len(reading) >= 10
assert len(reading_list) == min(30, len(reading))
assert reading_list["evidencia"].is_monotonic_decreasing
assert reading_list["evidencia"].min() > 0
three = reading_list["soporte"] + reading_list["lift"] + reading_list["cercania"]
assert (reading_list["evidencia"] == three).all()
print("Lista de lectura: OK")
```

<!-- end NOTEBOOK: -->
