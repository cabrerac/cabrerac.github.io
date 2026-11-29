<!-- NOTEBOOK: -->

Este cuaderno llama a un modelo alojado en el proxy de Cambridge. El proxy habla el mismo protocolo que OpenAI. La clave se lee de un secreto de Colab y no se escribe en el archivo.

Ejecute las celdas de arriba hacia abajo. En cada **Comprobar**, confirme el mensaje `OK` antes de seguir.

Si la clave o la dirección del proxy faltan, la recuperación de notas sigue funcionando. La llamada al modelo se omite.

---

## Instalación

```python
%pip install -q openai
```

## Proxy

Pegue la raíz del proxy en `BASE_URL`. Debe terminar en `/v1`. En Colab, cree un secreto llamado `CAMBRIDGE_LLM_API_KEY` con la clave que se entrega en la sesión. No imprima la clave.

Después de ver la lista de modelos, copie un nombre en `MODEL` y vuelva a ejecutar desde la celda del prompt.

```python
BASE_URL = ""
MODEL = ""
SECRET_NAME = "CAMBRIDGE_LLM_API_KEY"


def leer_clave(nombre):
    """Lee la clave desde los secretos de Colab.

    Args:
        nombre: Nombre del secreto.

    Returns:
        La clave, o None si Colab no tiene ese secreto.
    """
    try:
        from google.colab import userdata
    except ImportError:
        return None
    try:
        return userdata.get(nombre)
    except Exception:
        return None


clave = leer_clave(SECRET_NAME)
client = None
if not BASE_URL or not clave:
    print("Sin proxy o sin clave. Las llamadas al modelo se omiten.")
else:
    from openai import OpenAI

    client = OpenAI(api_key=clave, base_url=BASE_URL)
    print("OK")
```

## Modelos

El proxy publica los modelos que esta clave puede usar. Copie uno de los nombres impresos en `MODEL`.

```python
def listar_modelos(client):
    """Imprime los identificadores que ofrece el proxy.

    Args:
        client: Cliente apuntando al proxy. None omite la consulta.

    Returns:
        Lista de identificadores. Vacía si no hay cliente.
    """
    if client is None:
        return []
    pagina = client.models.list()
    return sorted(modelo.id for modelo in pagina.data)


modelos = listar_modelos(client)
if not modelos:
    print("Sin cliente. No hay lista de modelos.")
else:
    for nombre in modelos:
        print(nombre)
    print("OK")
```

## Prompt

La pregunta es de ingeniería civil. La primera llamada no da ejemplos. La segunda pide una sola palabra.

```python
def preguntar(client, modelo, mensajes):
    """Pide una respuesta al modelo.

    Args:
        client: Cliente apuntando al proxy. None omite la llamada.
        modelo: Identificador copiado de la lista.
        mensajes: Lista de diccionarios con role y content.

    Returns:
        El texto de la respuesta, o None si no hubo llamada.
    """
    if client is None or not modelo:
        print("Llamada omitida. Falta el cliente o MODEL.")
        return None
    respuesta = client.chat.completions.create(model=modelo, messages=mensajes)
    return respuesta.choices[0].message.content


pregunta = "La inspeccion visual sustituye un ensayo normado?"
cero = preguntar(
    client,
    MODEL,
    [{"role": "user", "content": pregunta}],
)
print(cero)
```

```python
con_formato = (
    "Responde solo SI, NO o NO SE.\n"
    "Pregunta: La inspeccion visual sustituye un ensayo normado?"
)
print(preguntar(client, MODEL, [{"role": "user", "content": con_formato}]))
```

## Recuperación

Las notas son el único material aprobado. La recuperación cuenta palabras compartidas. No es una base vectorial.

```python
notas = [
    "La inspeccion visual no sustituye ensayos normados.",
    "Los sensores acelerometricos requieren calibracion periodica.",
    "Un modelo predictivo no aprueba por si solo un reforzamiento estructural.",
]


def recuperar(consulta, notas, k=2):
    """Devuelve las notas que comparten más palabras con la consulta.

    Args:
        consulta: Texto de la pregunta.
        notas: Lista de textos aprobados.
        k: Cuantas notas devolver.

    Returns:
        Las k notas con mayor solapamiento. Un empate sigue el orden de la lista.
    """
    palabras = set(consulta.lower().split())
    ordenadas = sorted(
        notas,
        key=lambda nota: len(palabras & set(nota.lower().split())),
        reverse=True,
    )
    return ordenadas[:k]


aciertos = recuperar("calibracion de sensores", notas)
for nota in aciertos:
    print(nota)
if len(aciertos) == 2:
    print("OK")
```

La generación solo puede usar las notas recuperadas. Si no están, la respuesta debe decir que no sabe.

```python
contexto = "\n".join(f"- {nota}" for nota in aciertos)
pedido = (
    "Responde solo con las notas. Si no alcanzan, di NO SE.\n"
    f"Notas:\n{contexto}\n"
    "Pregunta: con que frecuencia se calibran los sensores acelerometricos?"
)
respuesta = preguntar(client, MODEL, [{"role": "user", "content": pedido}])
if respuesta is None:
    print("Llamada omitida. Responda solo con estas notas:")
    print(contexto)
else:
    print(respuesta)
```

### Ticket de salida

Elija prompt, recuperación o fine-tuning para una viñeta de obra. Nombre un riesgo de mal uso y una mitigación. El fine-tuning no se entrena en este cuaderno.

<!-- end NOTEBOOK: -->
