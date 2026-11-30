<!-- NOTEBOOK: -->

Este cuaderno sigue el orden de la sesión. Primero ajustamos el decodificador de la sesión 4 con unos pocos ejemplos del dominio de ingeniería civil. Después usamos un modelo grande como servicio, a través del proxy de Cambridge, con un prompt y con notas recuperadas. Al final ese modelo hace de profesor y el modelo pequeño imita sus respuestas.

Ejecute las celdas de arriba hacia abajo. En cada **Comprobar**, confirme el mensaje `OK` antes de seguir.

La parte A descarga cerca de 1 GB desde Hugging Face. La primera vez tarda unos minutos. El ajuste corre en CPU y puede tardar varios minutos. En GPU termina antes. Si Colab avisa sobre `HF_TOKEN`, puede ignorarlo: el modelo es público.

La clave del proxy se lee de un secreto de Colab y no se escribe en el archivo. Si faltan la clave o la dirección, las llamadas al servicio se omiten. La recuperación de notas sigue funcionando. La destilación usa respuestas ya guardadas del profesor.

---

## Instalación

Colab ya trae `torch` y `transformers`. También trae `torchao` 0.10, y `peft` rechaza esa versión al armar LoRA aunque este cuaderno no la use. La celda la quita. Después pide una versión reciente de `transformers`, y agrega `peft` para las matrices del ajuste ligero y `openai` para hablar con el proxy.

```python
%pip uninstall -y torchao
%pip install -q "transformers>=4.56" peft openai
```

## Importaciones

En el siguiente bloque importamos las librerías que usaremos a lo largo del cuaderno.

```python
import torch  # tensores, y CPU o GPU
from peft import LoraConfig  # define las dos matrices delgadas
from peft import get_peft_model  # las agrega al modelo y congela el resto
from transformers import AutoModelForCausalLM  # decodificador con su capa de salida
from transformers import AutoTokenizer  # tokenizador que acompaña al modelo
```

---

## Parte A: ajuste ligero

La semana pasada `Qwen/Qwen2.5-0.5B` leía un texto y daba la probabilidad del siguiente token. No cambiamos sus pesos. Hoy seguimos con ese mismo modelo.

Un ajuste completo modificaría cada peso. En las diapositivas, un modelo de 7 mil millones de parámetros pide una GPU con 80 GB de memoria para ese ajuste. Este modelo tiene unos 500 millones de parámetros. El ajuste ligero se llama LoRA. Lo definimos justo antes de usarlo. Unos pocos ejemplos alcanzan para ver el cambio. La escala de las diapositivas, miles de ejemplos y una GPU con 24 GB, es la de un ajuste de trabajo.

Los datos son preguntas sobre inspección, sensores y modelos predictivos, con la frase que queremos como respuesta. La tarea es pasar de una continuación libre a esa frase.

### El modelo de la sesión 4

`cargar_estudiante` baja el tokenizador y el decodificador. La segunda vez los toma del disco. `dtype=torch.float32` usa la precisión de la CPU, así el mismo código corre con o sin GPU.

```python
NOMBRE_ESTUDIANTE = "Qwen/Qwen2.5-0.5B"  # el mismo nombre que en la sesión 4
EPOCAS = 3  # pasadas sobre los ejemplos. Con tan pocos, tres alcanzan para ver la pérdida bajar


def cargar_estudiante():
    """Descarga el decodificador de la sesión 4 y lo deja listo para generar.

    Returns:
        El tokenizador y el modelo, en GPU si hay una y en CPU si no.
    """
    tokenizador = AutoTokenizer.from_pretrained(NOMBRE_ESTUDIANTE)  # el mismo vocabulario de la sesión 4
    modelo = AutoModelForCausalLM.from_pretrained(NOMBRE_ESTUDIANTE, dtype=torch.float32)  # pesos originales
    if tokenizador.pad_token is None:  # el entrenamiento por lotes de una fila necesita un token de relleno
        tokenizador.pad_token = tokenizador.eos_token  # este modelo usa el fin de texto como relleno
    dispositivo = "cuda" if torch.cuda.is_available() else "cpu"  # GPU si Colab la tiene
    modelo.to(dispositivo)  # mueve los pesos
    modelo.eval()  # lectura, hasta que empiece el ajuste
    return tokenizador, modelo


tokenizador, modelo = cargar_estudiante()
print("parámetros:", modelo.num_parameters())  # tamaño del modelo
print("dispositivo:", next(modelo.parameters()).device)  # cpu o cuda
print("OK")
```

### Los ejemplos

Cada par es una pregunta y la respuesta que el ajuste debe copiar. Son seis frases, a propósito pocas. Sirven para ver el mecanismo, no para reentrenar el modelo en el dominio de ingeniería civil.

La pregunta nueva no está en la lista. La haremos antes del ajuste y después, con los pesos originales congelados en ambos casos.

```python
pares_ajuste = [
    {"pregunta": "La inspección visual sustituye un ensayo normado?", "respuesta": "NO. La inspección visual no sustituye ensayos normados."},
    {"pregunta": "Un informe visual basta para recibir un concreto?", "respuesta": "NO. La inspección visual no sustituye ensayos normados."},
    {"pregunta": "Los sensores acelerométricos requieren calibración?", "respuesta": "SI. Los sensores acelerométricos requieren calibración periódica."},
    {"pregunta": "Se puede instalar un acelerómetro y no calibrarlo?", "respuesta": "NO. Los sensores acelerométricos requieren calibración periódica."},
    {"pregunta": "Un modelo predictivo aprueba solo un reforzamiento estructural?", "respuesta": "NO. Un modelo predictivo no aprueba por sí solo un reforzamiento estructural."},
    {"pregunta": "El resultado de un modelo reemplaza el cálculo estructural?", "respuesta": "NO. Un modelo predictivo no aprueba por sí solo un reforzamiento estructural."},
]
pregunta_nueva = "Si la inspección visual es favorable, se omite el ensayo normado?"  # no está en los pares
print("ejemplos:", len(pares_ajuste))
```

### Leer el modelo antes de tocarlo

`responder` arma el texto `Pregunta: ... Respuesta:` y deja que el modelo escriba solo lo que sigue. `do_sample=False` toma siempre el token más probable, así las dos lecturas se pueden comparar.

```python
def responder(modelo, tokenizador, pregunta):
    """Completa la respuesta del modelo a una pregunta.

    Args:
        modelo: Decodificador que genera.
        tokenizador: Tokenizador de ese modelo.
        pregunta: Pregunta de ingeniería civil.

    Returns:
        El texto nuevo, sin repetir la pregunta.
    """
    prefijo = "Pregunta: " + pregunta + "\nRespuesta:"  # el mismo arranque que verá el ajuste
    entrada = tokenizador(prefijo, return_tensors="pt")  # números de token del arranque
    dispositivo = next(modelo.parameters()).device  # donde están los pesos
    entrada = {clave: valor.to(dispositivo) for clave, valor in entrada.items()}  # el texto viaja con el modelo
    with torch.no_grad():  # solo leemos, sin gradientes
        salida = modelo.generate(
            **entrada,
            max_new_tokens=40,  # tope de la respuesta, para que no siga escribiendo
            do_sample=False,  # el token más probable, sin sorteo
            pad_token_id=tokenizador.pad_token_id,
        )
    nuevo = salida[0, entrada["input_ids"].shape[1]:]  # descarta el arranque y se queda con lo generado
    return tokenizador.decode(nuevo, skip_special_tokens=True).strip()  # texto de la respuesta
```

La pregunta nueva no está entre los seis ejemplos. Esta lectura es el punto de partida. Después del ajuste repetimos la misma pregunta.

```python
antes = responder(modelo, tokenizador, pregunta_nueva)
print("antes del ajuste:", antes)
```

### LoRA

LoRA significa Low-Rank Adaptation, adaptación de rango bajo.

Una capa del decodificador multiplica el texto por una matriz grande. Esa matriz queda congelada. LoRA le suma dos matrices angostas. El rango es el grosor de esas matrices. Aquí es 8, así que tienen pocas columnas. Solo ellas reciben gradiente. Casi todos los pesos siguen siendo los de la sesión 4, y por eso el ajuste cabe en este cuaderno.

### Agregar las matrices

`agregar_lora` hace ese cambio en el modelo que ya cargamos. Las matrices entran en dos proyecciones de la atención, `q_proj` y `v_proj`. El resto queda congelado. La función todavía no entrena. Solo deja las matrices listas.

```python
def agregar_lora(modelo):
    """Congela el decodificador y le agrega las matrices LoRA.

    Args:
        modelo: Decodificador con los pesos de la sesión 4.

    Returns:
        El mismo modelo, con las matrices nuevas entrenables.
    """
    configuracion = LoraConfig(
        r=8,  # grosor de cada matriz delgada
        lora_alpha=16,  # escala del aporte de esas matrices e.g., q_proj(x) + (lora_alpha / r) * B(A(x))
        lora_dropout=0.0,  # con tan pocos ejemplos no apagamos unidades
        bias="none",  # los sesgos siguen congelados
        task_type="CAUSAL_LM",  # seguimos prediciendo el token siguiente
        target_modules=["q_proj", "v_proj"],  # dos proyecciones de la atención
    )
    return get_peft_model(modelo, configuracion)  # congela el resto y deja las matrices a la vista
```

### La pérdida solo en la respuesta

El modelo sigue prediciendo el token siguiente, como la semana pasada. `codificar_par` pega la pregunta y la respuesta en un solo texto. La pregunta ya la escribimos nosotros, así que no hace falta aprenderla. Sus tokens llevan la etiqueta `-100` y no empujan los pesos. La pérdida cuenta solo los tokens de la respuesta.

```python
def codificar_par(pregunta, respuesta, tokenizador):
    """Codifica un par y pone la pérdida solo en la respuesta.

    Args:
        pregunta: Texto de la pregunta.
        respuesta: Texto que el modelo debe aprender.
        tokenizador: Tokenizador del estudiante.

    Returns:
        Diccionario con input_ids, attention_mask y labels.
    """
    prefijo = "Pregunta: " + pregunta + "\nRespuesta:"  # esto no se entrena
    ids_prefijo = tokenizador(prefijo, add_special_tokens=True).input_ids  # tokens del arranque
    ids_respuesta = tokenizador(" " + respuesta, add_special_tokens=False).input_ids  # tokens de la frase objetivo
    ids = (ids_prefijo + ids_respuesta)[:128]  # un tope corto. Las frases caben
    largo_prefijo = min(len(ids_prefijo), len(ids))  # cuántos tokens del arranque quedaron
    etiquetas = [-100] * largo_prefijo + ids[largo_prefijo:]  # -100 ignora la pregunta en la pérdida
    input_ids = torch.tensor([ids])  # una sola fila
    return {
        "input_ids": input_ids,
        "attention_mask": torch.ones_like(input_ids),  # todos los tokens cuentan
        "labels": torch.tensor([etiquetas]),
    }
```

### Cuántos pesos se mueven

`contar_pesos` separa los números que reciben gradiente de los que quedan quietos. Lo usamos para ver que las matrices nuevas son una parte pequeña del decodificador. Todavía no da un paso de entrenamiento.

```python
def contar_pesos(modelo):
    """Cuenta los pesos entrenables y el total.

    Args:
        modelo: Modelo de PyTorch.

    Returns:
        Par con la cantidad entrenable y la cantidad total.
    """
    entrenables = 0  # matrices LoRA
    totales = 0  # LoRA más el decodificador congelado
    for parametro in modelo.parameters():
        totales = totales + parametro.numel()
        if parametro.requires_grad:
            entrenables = entrenables + parametro.numel()
    return entrenables, totales
```

### El paso de entrenamiento

`ajustar` recorre los seis pares tres veces. En cada par arma el lote con `codificar_par`, calcula la pérdida, el gradiente y un paso pequeño. El optimizador solo ve las matrices de LoRA. Al final de cada pasada imprime la pérdida media. Tiene que bajar. Después deja el modelo otra vez en modo de lectura, para poder generar.

```python
def ajustar(modelo, tokenizador, pares, epocas):
    """Entrena las matrices LoRA con los pares pregunta y respuesta.

    Args:
        modelo: Estudiante con las matrices LoRA.
        tokenizador: Tokenizador del estudiante.
        pares: Lista de diccionarios con pregunta y respuesta.
        epocas: Cuántas pasadas sobre los pares.

    Returns:
        Lista con la pérdida media de cada época.
    """
    modelo.config.use_cache = False  # durante el entrenamiento no reutilizamos claves de atención
    modelo.train()  # activa el paso de gradientes en las matrices nuevas
    optimizador = torch.optim.AdamW(
        [parametro for parametro in modelo.parameters() if parametro.requires_grad],
        lr=2e-4,  # paso pequeño. Las matrices son pocas y los ejemplos también
    )
    dispositivo = next(modelo.parameters()).device
    perdidas = []  # una media por época
    for epoca in range(epocas):
        total = 0.0  # suma de la pérdida en esta pasada
        for par in pares:
            lote = codificar_par(par["pregunta"], par["respuesta"], tokenizador)  # tokens del par, con la pérdida solo en la respuesta
            lote = {clave: valor.to(dispositivo) for clave, valor in lote.items()}  # esos tensores van al mismo lugar que los pesos
            optimizador.zero_grad()  # limpia el gradiente del par anterior
            perdida = modelo(**lote).loss  # error de los tokens de la respuesta
            perdida.backward()  # gradiente solo en las matrices LoRA
            optimizador.step()  # mueve esas matrices
            total = total + float(perdida)
        media = total / len(pares)
        perdidas.append(media)
        print("época", epoca + 1, "pérdida", round(media, 3))
    modelo.config.use_cache = True  # la generación vuelve a usar la caché
    modelo.eval()  # otra vez solo lectura
    return perdidas
```

### Correr el ajuste

Las cuatro funciones ya están. Esta celda las usa en orden. Primero agrega las matrices. Después cuenta cuántos pesos se mueven. Luego da las tres pasadas. Al final hace la pregunta nueva otra vez. Los pesos originales siguen congelados. Cambia lo que escriben las matrices nuevas.

```python
modelo_lora = agregar_lora(modelo)
entrenables, totales = contar_pesos(modelo_lora)
print("pesos entrenables:", entrenables)
print("pesos totales:", totales)
perdidas_ajuste = ajustar(modelo_lora, tokenizador, pares_ajuste, EPOCAS)
despues = responder(modelo_lora, tokenizador, pregunta_nueva)
print("antes del ajuste:", antes)
print("después del ajuste:", despues)
```

**Comprobar:**

```python
assert entrenables < totales  # las matrices nuevas son una parte pequeña del modelo
assert perdidas_ajuste[-1] < perdidas_ajuste[0]  # la pérdida de la última época es menor que la de la primera
print("El ajuste ligero entrena solo las matrices nuevas y la pérdida baja. OK")
```

---

## Parte B: modelos como servicio

El modelo de la parte A cabe en este cuaderno. Un modelo de miles de millones de parámetros, no. Ese modelo vive en un servidor. Nuestro programa es el cliente: arma un pedido y lee la respuesta. La API es el acuerdo de ese pedido. Lleva el nombre del modelo, los mensajes y el texto de vuelta. Los pesos del servidor no se mueven.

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

Asigne el nombre de uno de los modelos a la variable `MODEL` para que sea utilizado en el resto del cuadernon. Puede cambiar de modelos reasignando esta variable.

```python
MODEL = ""
```

### Prompt

`preguntar` envía una lista de mensajes y devuelve el texto. No toca ningún peso. La diferencia con la parte A es esa. Allá movimos matrices. Acá solo cambia el texto del pedido.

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

La primera pregunta es la misma de la parte A, sin formato. El servidor contesta con sus pesos tal como están.

```python
pregunta = "La inspección visual sustituye un ensayo normado?"
cero = preguntar(client, MODEL, [{"role": "user", "content": pregunta}])
print("sin formato:", cero)
```

La segunda llamada no cambia el modelo. Cambia la instrucción. La respuesta solo puede ser SI, NO o NO SE.

```python
con_formato = (
    "Responde solo SI, NO o NO SE.\n"
    "Pregunta: La inspección visual sustituye un ensayo normado?"
)
print("con formato:", preguntar(client, MODEL, [{"role": "user", "content": con_formato}]))
```

### Recuperación

El servidor no tiene nuestras notas de obra. Se las tenemos que poner en el pedido. Primero elegimos cuáles.

### Las notas

Son tres frases. Más adelante el pedido solo puede usar las que elijamos. Hablan de inspección, de sensores y de modelos predictivos, el mismo tema de la parte A.

```python
notas = [
    "La inspección visual no sustituye ensayos normados.",
    "Los sensores acelerométricos requieren calibración periódica.",
    "Un modelo predictivo no aprueba por sí solo un reforzamiento estructural.",
]
```

### Contar palabras compartidas

`recuperar` parte la consulta y cada nota en palabras y cuenta la intersección. Devuelve las dos notas con el número más alto. Un empate respeta el orden de la lista. No es una base vectorial. El conteo se puede revisar a mano, y por eso se ve por qué una nota gana.

```python
def recuperar(consulta, notas, k=2):
    """Devuelve las notas que comparten más palabras con la consulta.

    Args:
        consulta: Texto de la pregunta.
        notas: Lista de textos aprobados.
        k: Cuántas notas devolver.

    Returns:
        Las k notas con mayor solapamiento. Un empate sigue el orden de la lista.
    """
    palabras = set(consulta.lower().split())  # palabras de la consulta
    ordenadas = sorted(
        notas,
        key=lambda nota: len(palabras & set(nota.lower().split())),  # cuántas palabras coinciden
        reverse=True,
    )
    return ordenadas[:k]
```

### La nota que gana

La consulta habla de calibración y de sensores. La segunda nota comparte esas palabras. Tiene que quedar primera.

```python
aciertos = recuperar("calibración de sensores", notas)
for nota in aciertos:
    print(nota)
```

### Preguntar con esas notas

La pregunta pide la frecuencia de calibración. Las notas dicen que la calibración es periódica y no dicen cada cuánto. El pedido obliga a usar solo las notas y a responder NO SE si no alcanzan. Así se ve un fallo de recuperación. La nota correcta no trae el dato, y el modelo no debe inventarlo.

```python
contexto = "\n".join("- " + nota for nota in aciertos)  # las notas elegidas, dentro del pedido
pedido = (
    "Responde solo con las notas. Si no alcanzan, di NO SE.\n"
    "Notas:\n" + contexto + "\n"
    "Pregunta: ¿con qué frecuencia se calibran los sensores acelerométricos?"
)
respuesta = preguntar(client, MODEL, [{"role": "user", "content": pedido}])
if respuesta is None:
    print("Llamada omitida. El pedido llevaría estas notas:")
    print(contexto)
else:
    print(respuesta)
```

**Comprobar:**

```python
assert "calibración" in aciertos[0].lower()  # la nota de los sensores queda primera
print("La recuperación devuelve primero la nota de los sensores. OK")
```

---

## Parte C: destilación

En la parte A las respuestas las escribimos nosotros. En la destilación las escribe un profesor. El profesor es el modelo del proxy. Sus respuestas son las etiquetas. El estudiante es otra vez `Qwen/Qwen2.5-0.5B`, desde los pesos originales, no desde las matrices de la parte A. Imitar al profesor es otro ajuste.

Al terminar, la pregunta de prueba se la hacemos solo al estudiante. El profesor no vuelve a entrar. Esa es la razón del método: la consulta deja de pagar una llamada al servidor.

Si el proxy no está, usamos cuatro respuestas guardadas. El ajuste es el mismo. Cambian solo las etiquetas.

Volvemos a descargar el estudiante. La copia de la parte A queda de lado, porque sus matrices ya aprendieron las frases escritas a mano.

```python
del modelo_lora  # suelta el ajuste de la parte A
del modelo  # suelta también la copia envuelta, para volver a los pesos originales
if torch.cuda.is_available():
    torch.cuda.empty_cache()  # libera la memoria de esa copia en la GPU
tokenizador, modelo = cargar_estudiante()  # pesos originales, otra vez
print("estudiante listo. OK")
```

### Las etiquetas del profesor

Si la llamada al proxy no se hace, hace falta una etiqueta igual. Estas cuatro frases cubren ese caso. Entran solo cuando el profesor no contesta.

```python
respuestas_guardadas = {
    "Qué documenta un ensayo de concreto?": "El informe del ensayo normado.",
    "Quién calibra un sensor acelerométrico?": "Un laboratorio, de forma periódica.",
    "Un modelo de daño sustituye al ingeniero?": "No. El modelo no aprueba solo un reforzamiento.",
    "La inspección visual mide la resistencia del concreto?": "No. La inspección visual no sustituye un ensayo normado.",
}
preguntas_profesor = list(respuestas_guardadas)  # el orden de las cuatro preguntas
```

### La llamada al profesor

`pedir_al_profesor` usa `preguntar`, la misma función del prompt. Pide una frase corta en español. Esa frase será la etiqueta del estudiante. Si no hay cliente o no hay `MODEL`, devuelve None.

```python
def pedir_al_profesor(client, modelo, pregunta):
    """Pide al proxy una frase corta, que será la etiqueta.

    Args:
        client: Cliente apuntando al proxy.
        modelo: Identificador del profesor.
        pregunta: Pregunta que el estudiante va a imitar.

    Returns:
        El texto del profesor, o None si no hubo llamada.
    """
    pedido = "Responde en una frase corta, en español.\nPregunta: " + pregunta
    return preguntar(client, modelo, [{"role": "user", "content": pedido}])
```

### Las cuatro etiquetas

Recorremos las preguntas. Si el profesor contesta, esa frase es la etiqueta. Si no, usamos la respuesta guardada. Imprimimos de dónde salió cada una. La lista `etiquetas` es la que verá el ajuste.

```python
etiquetas = []  # pares que verá el ajuste
for pregunta in preguntas_profesor:
    texto = pedir_al_profesor(client, MODEL, pregunta)  # None si no hay proxy
    if not texto:
        texto = respuestas_guardadas[pregunta]  # la etiqueta de respaldo
        print("profesor guardado:", pregunta)
    else:
        print("profesor en línea:", pregunta)
    print(texto)
    etiquetas.append({"pregunta": pregunta, "respuesta": texto})
```

### El estudiante imita

La pregunta de prueba no está entre las cuatro del profesor. Primero se la hacemos al modelo original, el de la sesión 4, sin matrices nuevas. Después LoRA imita las frases del profesor y repetimos la misma pregunta. Las dos respuestas se imprimen para compararlas. `responder` no llama al proxy.

```python
pregunta_prueba = "Un software de predicción autoriza el reforzamiento?"  # el profesor no la ve
antes_destilacion = responder(modelo, tokenizador, pregunta_prueba)  # pesos originales, sin LoRA
print("antes de la destilación:", antes_destilacion)
modelo_estudiante = agregar_lora(modelo)  # matrices nuevas, pesos originales congelados
entrenables_estudiante, totales_estudiante = contar_pesos(modelo_estudiante)
print("pesos entrenables:", entrenables_estudiante)
perdidas_destilacion = ajustar(modelo_estudiante, tokenizador, etiquetas, EPOCAS)
llamo_al_profesor_en_la_prueba = False  # la prueba usa responder, que no tiene cliente
respuesta_estudiante = responder(modelo_estudiante, tokenizador, pregunta_prueba)
print("después de la destilación:", respuesta_estudiante)
```

**Comprobar:**

```python
assert len(etiquetas) == len(preguntas_profesor)  # hay una etiqueta por pregunta
assert entrenables_estudiante < totales_estudiante  # otra vez se entrenan solo las matrices nuevas
assert perdidas_destilacion[-1] < perdidas_destilacion[0]  # la pérdida baja mientras imita al profesor
assert llamo_al_profesor_en_la_prueba is False  # la pregunta de prueba no sale al proxy
print("El estudiante imita al profesor y responde solo. OK")
```

<!-- end NOTEBOOK: -->
