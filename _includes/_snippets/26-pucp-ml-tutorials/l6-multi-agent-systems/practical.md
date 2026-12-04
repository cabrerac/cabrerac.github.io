<!-- NOTEBOOK: -->

Este cuaderno sigue el orden de la sesión. Primero leemos el catálogo de sismos del curso y armamos una tabla por zona. Después cuatro agentes revisan esa tabla con un modelo del proxy de Cambridge. Los armamos dos veces. La primera con LangGraph solo. La segunda con LangGraph y DOAgent, donde cada mensaje queda como un registro. Al final leemos esos registros y comparamos qué preguntas responde cada versión.

Ejecute las celdas de arriba hacia abajo. En cada **Comprobar**, confirme el mensaje `OK` antes de seguir.

La clave del proxy se lee de un secreto de Colab y no se escribe en el archivo. Si faltan la clave o la dirección, las llamadas al servicio se omiten. Cada agente usa entonces una respuesta ya guardada, y todas las celdas corren igual.

---

## Instalación

Colab ya trae `pandas`. La celda agrega `langgraph` para el grafo de agentes, `openai` para hablar con el proxy y `doagent` desde GitHub, en su rama principal.

```python
%pip install -q langgraph openai git+https://github.com/cabrerac/doagent.git
```

## Importaciones

En el siguiente bloque importamos las librerías que usaremos a lo largo del cuaderno.

```python
import operator  # une los diccionarios que devuelven los nodos
import re  # busca cifras dentro de un texto
from pathlib import Path  # rutas de los archivos de salida
from typing import Annotated, TypedDict  # forma del estado del grafo

import pandas as pd  # la tabla del catálogo
from IPython.display import Image, display  # muestra las figuras del análisis
from langchain_core.messages import AIMessage, HumanMessage  # mensajes de LangGraph
from langchain_core.messages import convert_to_openai_messages  # mensajes a diccionarios simples
from langgraph.graph import END, START, MessagesState, StateGraph  # el grafo, su estado y sus extremos
from doagent import Session  # registros, topología y agentes
from doagent.analysis import provenance, traceability  # lectura de los registros después de la corrida
```

---

## Parte A: el catálogo

Usamos el mismo recorte de las sesiones 1 a 5. Son los sismos de magnitud 4,5 o más de 2024 en el Perú, del catálogo del USGS. `pd.read_csv` lee el CSV directamente desde la URL.

```python
PARAMETROS_CURSO = {
    "format": "csv",
    "starttime": "2024-01-01",
    "endtime": "2025-01-01",
    "minmagnitude": "4.5",
    "minlatitude": "-18.5",
    "maxlatitude": "0.2",
    "minlongitude": "-82",
    "maxlongitude": "-68",
}
consulta = "&".join(f"{clave_url}={valor}" for clave_url, valor in PARAMETROS_CURSO.items())  # los parámetros en la URL
USGS_URL_PERU = "https://earthquake.usgs.gov/fdsnws/event/1/query?" + consulta
print(USGS_URL_PERU)
sismos_peru = pd.read_csv(USGS_URL_PERU)  # el servicio responde con el CSV del catálogo
sismos_peru = sismos_peru[sismos_peru["type"] == "earthquake"]  # solo sismos
print("sismos:", len(sismos_peru))
```

### La tabla por zona

Dividimos el país por latitud. El sur queda bajo los 13°S, el centro entre 13°S y 8°S, y el norte sobre los 8°S. Un sismo es superficial si ocurrió a menos de 70 km de profundidad. Las cifras salen de pandas, no del modelo. Los agentes solo las describen, las ordenan y las revisan.

```python
LIMITES = [-90, -13, -8, 90]  # bordes de latitud de las tres zonas
ZONAS = ["sur", "centro", "norte"]
sismos_peru = sismos_peru.assign(
    zona=pd.cut(sismos_peru["latitude"], LIMITES, labels=ZONAS, right=False),  # zona por latitud
    superficial=sismos_peru["depth"] < 70,  # menos de 70 km de profundidad
)
tabla = sismos_peru.groupby("zona", observed=True).agg(
    sismos=("id", "count"),  # sismos por zona
    superficiales=("superficial", "sum"),  # sismos superficiales por zona
    magnitud_max=("mag", "max"),  # el mayor sismo de cada zona
)
tabla_texto = tabla.to_string()  # la misma tabla como texto, para los agentes
print(tabla_texto)
```

**Comprobar:**

```python
assert tabla["sismos"].sum() == len(sismos_peru)  # cada sismo cae en una zona
assert (sismos_peru["mag"] >= 4.5).all()  # el recorte del curso
assert list(tabla.index) == ZONAS  # tres zonas, de sur a norte
print("El catálogo y la tabla por zona. OK")
```

---

## Parte B: el modelo y las respuestas guardadas

Los agentes usan el modelo de la sesión 5 como servicio. Nuestro programa es el cliente: arma un pedido y lee la respuesta. Los pesos siguen en el servidor.

El proxy de Cambridge habla el mismo protocolo que OpenAI. Pegue la raíz en `BASE_URL`. Debe terminar en `/v1`. En Colab, cree un secreto llamado `CAMBRIDGE_LLM_API_KEY` con la clave que se entrega en la sesión.

### La clave

La clave no va en el cuaderno. `leer_clave` la pide al almacén de secretos de Colab. Si esta celda corre fuera de Colab, o el secreto no existe, devuelve None. No imprime la clave.

```python
def leer_clave(nombre):
    """Lee la clave desde los secretos de Colab.

    Args:
        nombre: Nombre del secreto.

    Returns:
        La clave, o None si Colab no tiene ese secreto.
    """
    try:
        from google.colab import userdata  # solo existe dentro de Colab
    except ImportError:
        return None
    try:
        return userdata.get(nombre)  # lee el secreto y no lo muestra
    except Exception:
        return None
```

### El cliente

Con la clave y con `BASE_URL` armamos el cliente. El cliente solo envía mensajes. Los pesos siguen en el servidor. Si falta la clave o la dirección, `client` queda en None y las celdas de abajo no llaman al servidor.

```python
BASE_URL = ""
SECRET_NAME = "CAMBRIDGE_LLM_API_KEY"
clave = leer_clave(SECRET_NAME)
client = None  # sigue None si no hay proxy, y las llamadas de abajo se omiten
if not BASE_URL or not clave:
    print("Sin proxy o sin clave. Las llamadas al modelo de servicio se omiten.")
else:
    from openai import OpenAI

    client = OpenAI(api_key=clave, base_url=BASE_URL)  # el cliente apunta al proxy, no a un modelo local
    print("OK")
```

### Qué modelos ofrece el proxy

El proxy publica los modelos que esta clave puede usar. `listar_modelos` pide esos nombres. No descarga pesos. Si no hay cliente, devuelve una lista vacía.

```python
def listar_modelos(client):
    """Pide al proxy los identificadores de modelo.

    Args:
        client: Cliente apuntando al proxy. None omite la consulta.

    Returns:
        Lista de identificadores. Vacía si no hay cliente.
    """
    if client is None:
        return []
    pagina = client.models.list()  # el servidor responde con los modelos de esta clave
    return sorted(modelo.id for modelo in pagina.data)
```

`listar_modelos` no baja pesos. Pide la lista y la imprime. Copie un nombre en la celda de `MODEL`.

```python
modelos = listar_modelos(client)
if not modelos:
    print("Sin cliente. No hay lista de modelos.")
else:
    for nombre in modelos:
        print(nombre)
    print("OK")
```

Asigne el nombre de uno de los modelos a la variable `MODEL` para que sea utilizado en el resto del cuaderno. Puede cambiar de modelos reasignando esta variable.

```python
MODEL = ""
```

### Prompt

`preguntar` envía una lista de mensajes y devuelve el texto. Es la misma función de la sesión 5.

```python
def preguntar(client, modelo, mensajes):
    """Pide una respuesta al modelo del proxy.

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
    respuesta = client.chat.completions.create(model=modelo, messages=mensajes)  # el servidor corre el modelo
    return respuesta.choices[0].message.content  # el texto, sin los pesos
```

### Las respuestas guardadas

La revisión tiene cinco turnos. El coordinador abre, el analista describe, el ingeniero ordena, el revisor compara y el coordinador cierra. Si el proxy no contesta, cada turno usa una de estas respuestas. Fueron escritas con la tabla del 1 de diciembre de 2026. Si el USGS revisa el catálogo, alguna cifra puede cambiar.

```python
respuestas_guardadas = {
    "coordinador": "Analista, describa la tabla por zona en tres frases. Ingeniero, ordene las zonas norte, centro y sur para revisar primero la instrumentación sísmica de edificios. Revisor, compare cada cifra del ingeniero con la tabla y dé su veredicto.",
    "analista": "El sur tiene 64 sismos, 32 de ellos superficiales, y el mayor del año, de magnitud 7.2. El centro tiene 37 sismos, con 26 superficiales y una magnitud máxima de 6.5. El norte tiene 30 sismos, con 19 superficiales y una magnitud máxima de 6.6.",
    "ingeniero": "1. Sur, por sus 32 sismos superficiales. 2. Centro, por sus 26 sismos superficiales. 3. Norte, por sus 19 sismos superficiales. Este orden sirve para revisar la instrumentación y no aprueba obras ni reforzamientos.",
    "revisor": "Las cifras 32, 26 y 19 coinciden con la columna superficiales de la tabla. VEREDICTO: APROBADO",
    "cierre": "Conviene revisar primero el sur, después el centro y al final el norte. El ingeniero ordenó las zonas por sus sismos superficiales. El revisor comparó esas cifras con la tabla y respondió VEREDICTO: APROBADO.",
}
```

### Una llamada por turno

`llm` recibe el turno y los mensajes. Si hay cliente y `MODEL`, llama a `preguntar`. Si no, devuelve la respuesta guardada de ese turno. Las partes C y D usan esta misma función.

```python
def llm(turno, mensajes):
    """Pide un texto al modelo del proxy, o usa la respuesta guardada.

    Args:
        turno: Paso de la revisión, por ejemplo "analista".
        mensajes: Lista de diccionarios con role y content.

    Returns:
        El texto del modelo, o la respuesta guardada de ese turno.
    """
    if client is None or not MODEL:
        return respuestas_guardadas[turno]  # sin proxy, la respuesta guardada
    texto = preguntar(client, MODEL, mensajes)  # el servidor corre el modelo
    return texto or respuestas_guardadas[turno]  # una respuesta vacía también usa la guardada
```

**Comprobar:**

```python
prueba = llm("analista", [{"role": "user", "content": "Describa la tabla."}])
assert isinstance(prueba, str) and prueba  # siempre hay un texto
if client is None or not MODEL:
    assert prueba == respuestas_guardadas["analista"]  # sin proxy, la guardada
print("El modelo responde, en línea o guardado. OK")
```

---

## Parte C: cuatro agentes con LangGraph

Un agente es un modelo con un rol. Aquí hay cuatro: un coordinador, un analista de datos, un ingeniero estructural y un revisor. LangGraph los une en un grafo. Cada nodo es un turno. El estado del grafo guarda los mensajes, y cada nodo lee todo lo que se dijo antes de hablar.

### Los roles y la tarea

Cada rol es un prompt de sistema. El turno `cierre` es otra vez el coordinador. `TURNOS` fija el orden, el agente de cada turno y a quién le escribe.

```python
TAREA = "¿En qué orden conviene revisar la instrumentación sísmica de edificios en las zonas norte, centro y sur del Perú, según los sismos de magnitud 4,5 o más de 2024?"
ROLES = {
    "coordinador": "Eres el coordinador. Divide la tarea. Pide al analista el resumen, al ingeniero la prioridad y al revisor la revisión. No inventes cifras.",
    "analista": "Eres el analista de datos. Describe la tabla por zona en tres frases. Usa solo cifras de la tabla.",
    "ingeniero": "Eres el ingeniero estructural. Ordena las tres zonas para revisar primero la instrumentación, con una cifra de la tabla por zona. No apruebas obras ni reforzamientos.",
    "revisor": "Eres el revisor. Compara cada cifra del ingeniero con la tabla. Termina con VEREDICTO: APROBADO, VEREDICTO: RECHAZADO o VEREDICTO: NO SE.",
    "cierre": "Eres el coordinador. Escribe una nota de tres frases con el orden de las zonas y el veredicto del revisor. No inventes cifras.",
}
VEREDICTO = re.compile(r"VEREDICTO: (APROBADO|RECHAZADO|NO SE)")  # las tres respuestas del revisor
TURNOS = [  # turno, agente que habla, agentes que reciben el mensaje
    ("coordinador", "coordinador", ["analista", "ingeniero", "revisor"]),
    ("analista", "analista", ["coordinador", "ingeniero"]),
    ("ingeniero", "ingeniero", ["coordinador", "revisor"]),
    ("revisor", "revisor", ["coordinador"]),
    ("cierre", "coordinador", []),
]
```

### Un turno

`hablar` arma el pedido del turno y llama al modelo. El coordinador agrega la tabla de pandas a su mensaje, así las cifras nunca salen del modelo. Si el revisor no da uno de los tres veredictos, se abstiene con `VEREDICTO: NO SE`. La parte D usa esta misma función.

```python
def hablar(turno, contexto, modelo):
    """Escribe el mensaje de un turno.

    Args:
        turno: Paso de la revisión.
        contexto: Texto que el agente puede leer.
        modelo: Función que recibe el turno y los mensajes, como llm.

    Returns:
        El mensaje del turno.
    """
    mensajes = [
        {"role": "system", "content": ROLES[turno]},
        {"role": "user", "content": TAREA + "\n\n" + contexto},
    ]
    texto = modelo(turno, mensajes)  # el modelo escribe el turno
    if turno == "coordinador":
        texto = texto + "\n\nTabla por zona:\n" + tabla_texto  # las cifras vienen de pandas
    if turno == "revisor" and not VEREDICTO.search(texto):
        texto = texto + "\nVEREDICTO: NO SE"  # sin veredicto, el revisor se abstiene
    return texto
```

### El grafo

`armar_grafo` pone los cinco turnos en fila, del inicio al final. Recibe la forma del estado y una función que crea el nodo de cada turno. La parte D usa el mismo grafo con otros nodos.

```python
def armar_grafo(esquema, crear_nodo):
    """Arma el grafo de los cinco turnos.

    Args:
        esquema: Forma del estado del grafo.
        crear_nodo: Función que recibe un turno y devuelve su nodo.

    Returns:
        El grafo compilado, listo para invoke.
    """
    grafo = StateGraph(esquema)  # el estado que comparten los nodos
    anterior = START
    for turno, _, _ in TURNOS:
        grafo.add_node(turno, crear_nodo(turno))  # un nodo por turno
        grafo.add_edge(anterior, turno)  # el turno sigue al anterior
        anterior = turno
    grafo.add_edge(anterior, END)  # el cierre termina la corrida
    return grafo.compile()
```

### Los nodos de LangGraph

Cada nodo pasa los mensajes del estado a diccionarios simples, los junta en un texto y habla. Devuelve su mensaje con el nombre del turno. `MessagesState` lo agrega al final de la lista.

```python
def nodo_langgraph(turno):
    """Crea el nodo de LangGraph de un turno.

    Args:
        turno: Paso de la revisión.

    Returns:
        Una función que recibe el estado y devuelve el mensaje nuevo.
    """
    def nodo(estado):
        historia = convert_to_openai_messages(estado["messages"])  # mensajes de LangChain a diccionarios
        contexto = "\n\n".join(f"{m.get('name', 'tarea')}: {m['content']}" for m in historia)  # todo lo dicho
        texto = hablar(turno, contexto, llm)
        return {"messages": [AIMessage(content=texto, name=turno)]}  # el estado agrega este mensaje

    return nodo


grafo_c = armar_grafo(MessagesState, nodo_langgraph)
estado_c = grafo_c.invoke({"messages": [HumanMessage(content=TAREA)]})  # corre los cinco turnos
for mensaje in estado_c["messages"][1:]:
    print(f"[{mensaje.name}]", mensaje.content, "\n")
```

**Comprobar:**

```python
nombres_c = [mensaje.name for mensaje in estado_c["messages"][1:]]
assert nombres_c == [turno for turno, _, _ in TURNOS]  # cinco turnos, en orden
assert VEREDICTO.search(estado_c["messages"][4].content)  # el revisor da uno de los tres veredictos
print("LangGraph corre los cinco turnos. OK")
```

---

## Parte D: el mismo sistema con LangGraph y DOAgent

Los roles, `hablar` y el grafo son los mismos. Cambia dónde viven los mensajes. Con DOAgent, el estado del grafo ya no los guarda. Cada mensaje es un registro en el almacén de DOAgent, y cada agente lee solo los registros que su topología y los destinatarios le permiten. El grafo solo decide quién habla.

### La topología

En una topología entre pares, cada agente lee a los agentes con los que está enlazado. El analista solo lee al coordinador. El ingeniero lee al coordinador y al analista. El revisor lee a los tres. El coordinador lee también al `entorno`, que le entrega la tarea y la tabla.

```python
VISIBILIDAD = {
    "coordinador": ["entorno", "analista", "ingeniero", "revisor"],
    "analista": ["coordinador"],
    "ingeniero": ["coordinador", "analista"],
    "revisor": ["coordinador", "analista", "ingeniero"],
}
```

### La política de cada agente

DOAgent llama a la política con un pedido. El pedido trae la ronda, los registros que este agente puede leer y la herramienta `llm`. La política habla con `hablar` y devuelve la decisión, el mensaje y sus destinatarios. Un `VEREDICTO: NO SE` queda como abstención.

```python
def politica_rol(params):
    """Crea la política que DOAgent usa para un agente.

    Args:
        params: Parámetros de la política. Esta no usa ninguno.

    Returns:
        Una función que recibe el pedido de DOAgent y devuelve la decisión.
    """
    def decidir(pedido):
        turno, _, destinatarios = TURNOS[pedido["context"]["round"] - 1]  # la ronda dice el turno
        partes = []
        for registro in pedido["inputs"]["records"]:  # solo lo que este agente puede leer
            if registro["kind"] == "message":
                partes.append(registro["actor"] + ": " + registro["payload"]["text"])  # un mensaje recibido
            elif registro["kind"] == "observation":
                partes.append("entorno: " + registro["payload"]["observation"]["tabla"])  # la tabla del entorno
        contexto = "\n\n".join(partes)
        texto = hablar(turno, contexto, pedido["tools"]["llm"])  # DOAgent anota la llamada al modelo
        abstiene = turno == "revisor" and VEREDICTO.search(texto).group(1) == "NO SE"  # el "no sé" del revisor
        return {
            "choice": {"status": "abstain" if abstiene else "act", "action": None if abstiene else turno},
            "message": texto if destinatarios else None,  # el cierre no envía mensaje
            "recipients": destinatarios,
            "explanation": texto,
        }

    return decidir
```

### La sesión y los agentes

`Session.from_config` crea el almacén en archivos bajo `salidas`, con el nivel de registro más completo y la topología de arriba. El entorno es pequeño. Al empezar entrega la tarea y la tabla al coordinador. Después de cada turno registra un estado nuevo. Cada agente recibe `llm` como herramienta.

```python
class Entorno:
    """La revisión como entorno de DOAgent."""

    agents = list(VISIBILIDAD)

    def reset(self, seed=None):
        """Entrega la tarea y la tabla al coordinador."""
        return {"coordinador": {"tarea": TAREA, "tabla": tabla_texto}}

    def step(self, acciones):
        """Registra el estado después de un turno."""
        return {"observations": {}, "rewards": {agente: 0.0 for agente in acciones}, "done": True}


session = Session.from_config({
    "shared_data": {"type": "file"},  # registros en archivos
    "scenario_name": "revision_sismica",
    "output_base": "salidas",
    "run_config": {"logging_level": 2},  # decisiones, razones y procedencia
    "topology": {"mode": "peer_to_peer", "visibility": VISIBILIDAD},
    "policies": {"rol": politica_rol},
    "state_hash_fn": None,  # cada turno deja un estado nuevo, aunque se parezca al anterior
})
entorno = session.wrap_env(Entorno(), env_actor="entorno")  # DOAgent registra lo que entra y sale
agentes = session.create_agents(
    [{"id": agente, "policy": {"name": "rol", "params": {}}, "tools": {"llm": llm}} for agente in VISIBILIDAD],
    goal=TAREA,
)
entorno.reset()  # la tarea y la tabla quedan como registro para el coordinador
print("topología:", session.topology_mode)
print("agentes:", list(agentes))
```

### Los nodos con DOAgent

El nodo ya no arma el contexto. Llama a `decide` con la ronda y nada más. DOAgent busca los registros que ese agente puede leer, llama a la política y guarda la decisión y el mensaje. Después el entorno avanza un paso. El estado del grafo guarda solo la acción de cada agente.

```python
class EstadoDoagent(TypedDict):
    acciones: Annotated[dict, operator.or_]  # cada nodo agrega su acción


def nodo_doagent(turno):
    """Crea el nodo de LangGraph que habla a través de DOAgent.

    Args:
        turno: Paso de la revisión.

    Returns:
        Una función que recibe el estado y devuelve la acción del agente.
    """
    ronda = [t for t, _, _ in TURNOS].index(turno) + 1
    agente = TURNOS[ronda - 1][1]

    def nodo(estado):
        resultado = agentes[agente].decide(round_id=ronda)  # DOAgent entrega solo lo visible y guarda todo
        entorno.step({agente: resultado["action"]})  # el entorno registra el estado después de este turno
        print(f"[{turno}]", resultado["response"]["explanation"], "\n")
        return {"acciones": {agente: resultado["action"]}}

    return nodo


grafo_d = armar_grafo(EstadoDoagent, nodo_doagent)
estado_d = grafo_d.invoke({"acciones": {}})  # el mismo grafo, otros nodos
session.close()  # escribe los registros en los archivos de salidas
```

**Comprobar:**

```python
decisiones = session.inspect("agent_update")
mensajes_d = session.inspect("message")
assert len(decisiones) == len(TURNOS)  # una decisión por turno
assert len(mensajes_d) == len(TURNOS) - 1  # el cierre no envía mensaje
for registro in mensajes_d:
    assert all(registro.actor in VISIBILIDAD[d] for d in registro.audience)  # cada destinatario puede leer al autor
veredicto = VEREDICTO.search(decisiones[3].payload["decision"]["response"]["explanation"])
assert veredicto is not None  # el revisor da uno de los tres veredictos
estado_revisor = decisiones[3].payload["decision"]["response"]["choice"]["status"]
assert (estado_revisor == "abstain") == (veredicto.group(1) == "NO SE")  # NO SE queda como abstención
print("La conversación quedó en los registros. OK")
```

### Verificar al ingeniero

Las cifras del ingeniero salen del modelo. Las buscamos en su mensaje y las comparamos con la tabla. La celda solo imprime, porque la respuesta del modelo cambia de una corrida a otra.

```python
texto_ingeniero = decisiones[2].payload["decision"]["response"]["explanation"]
cifras = {float(c) for c in re.findall(r"\d+(?:\.\d+)?", texto_ingeniero)}  # números del mensaje
en_tabla = {float(v) for v in tabla.to_numpy().ravel()}  # números de la tabla
print("cifras del ingeniero:", sorted(cifras))
print("están en la tabla:", sorted(cifras & en_tabla))
print("no están en la tabla:", sorted(cifras - en_tabla - {1.0, 2.0, 3.0}))  # sin contar la numeración
print("veredicto del revisor:", veredicto.group(0))
```

---

## Parte E: leer los registros

Los registros quedaron en archivos bajo `salidas`. Ahora los leemos sin preguntar nada a los agentes.

### Quién vio qué

Cada decisión guarda los registros que el agente pudo leer en ese momento. Imprimimos el tipo y el autor de las observaciones y los mensajes. La lista completa también trae los pasos del entorno.

```python
TIPOS = ["observation", "message", "agent_update", "outcome", "trace"]  # todos los tipos de registro de esta corrida
leidos = {registro.id: registro for tipo in TIPOS for registro in session.inspect(tipo)}  # cada registro, por id
for registro in decisiones:
    ronda = registro.payload["decision"]["request"]["context"]["round"]
    fuentes = [leidos[f] for f in registro.provenance.get("derived_from", [])]  # lo que DOAgent le mostró
    print(f"ronda {ronda} {registro.actor} leyó:", [f"{f.kind} de {f.actor}" for f in fuentes if f.kind in ("observation", "message")])
```

### Qué puede leer cada agente

`visible_records` aplica la topología y los destinatarios. Imprimimos el autor de cada mensaje que cada agente puede leer al final de la revisión. Cada agente lee también los suyos.

```python
for agente in VISIBILIDAD:
    visibles = session.visible_records(agente, kind="message")  # topología y destinatarios
    print(agente, "puede leer mensajes de:", [registro.actor for registro in visibles])
```

### El árbol de procedencia y el grafo de trazas

`render_chain_tree` sigue la cadena de registros que llevó al resultado final. `build_trace_graph` dibuja cómo avanzó la revisión. Las dos figuras quedan en `salidas`.

```python
provenance.render_chain_tree("last", session.run_id, output_base="salidas", write_output=True)  # por qué este resultado
traceability.build_trace_graph(session.run_id, output_base="salidas", write_output=True)  # cómo avanzó la revisión
carpeta = Path("salidas") / session.run_id / "analysis"
figuras = sorted(carpeta.rglob("*.png"))  # las figuras del análisis
for figura in figuras:
    print(figura)
    display(Image(filename=str(figura)))
```

**Comprobar:**

```python
nombres = {figura.name for figura in figuras}
assert {"provenance_tree.png", "trace_graph.png"} <= nombres  # las dos figuras existen
if clave:
    for archivo in Path("salidas").rglob("*"):
        if archivo.is_file():
            assert clave not in archivo.read_text(encoding="utf-8", errors="ignore")  # la clave no está en ningún registro
print("Los registros explican la revisión. OK")
```

---

## Parte F: qué responde cada versión

Las dos versiones dan la misma revisión. Cambia lo que podemos preguntar después.

| Pregunta | LangGraph | LangGraph y DOAgent |
|---|---|---|
| ¿Quién dijo qué, y en qué orden? | Sí, en el estado | Sí, en los registros |
| ¿Qué mensajes podía leer cada agente? | No. Todos leen todo el estado | Sí, por la topología y los destinatarios |
| ¿Qué registros usó cada decisión? | No | Sí, en la procedencia de cada decisión |
| ¿De dónde sale la respuesta final? | Solo el último mensaje | Sí, en el árbol de procedencia |
| ¿Por qué el modelo escribió esas palabras? | No | No |

### Con LangGraph

El estado final es la lista de mensajes. Dice quién habló y qué dijo. No dice qué leyó cada nodo, porque cada nodo leyó la lista completa.

```python
for m in convert_to_openai_messages(estado_c["messages"])[1:]:  # diccionarios simples
    print(m["name"], "|", m["content"][:60])
print("campos del estado:", list(estado_c))
```

### Con LangGraph y DOAgent

La decisión final del coordinador guarda los registros que leyó, y cada registro guarda su autor y sus destinatarios.

```python
final = decisiones[-1]
for fuente in final.provenance["derived_from"]:
    registro = leidos[fuente]  # el registro que leyó
    if registro.kind not in ("observation", "message"):
        continue  # deja de lado los pasos del entorno
    print(registro.kind, "de", registro.actor, "para", registro.audience, "|", registro.payload.get("text", "")[:60])
```

**Comprobar:**

```python
assert list(estado_c) == ["messages"]  # LangGraph guarda solo los mensajes
assert all(registro.provenance.get("derived_from") for registro in decisiones)  # cada decisión de DOAgent guarda lo que leyó
print("Las dos versiones y lo que responde cada una. OK")
```

<!-- end NOTEBOOK: -->
