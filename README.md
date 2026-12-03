# 🛡️ TimeReal-WAF: WAF sobre un flujo de eventos en tiempo real

Simulación de un **Web Application Firewall (WAF)** que procesa un **flujo de eventos** de usuarios (stream) y detecta ataques de **fuerza bruta** en el inicio de sesión: si un usuario intenta hacer login demasiadas veces en una ventana de tiempo, lo **banea** y bloquea todas sus acciones siguientes.

> 🇬🇧 *Simulation of a Web Application Firewall that processes a real-time stream of user events and bans users who attempt too many logins within a sliding time window (brute-force detection).*

## ⚙️ Cómo funciona

```
EventProducer (generador con yield)  ──►  WAF.process_event()  ──►  OK / LOGIN / BANEADO / BLOQUEADO
```

- **`EventProducer`** genera eventos uno a uno con `yield`, como si llegaran en streaming. Cada evento lleva marca de tiempo, usuario, acción (`view`, `click`, `login`, `purchase`), dispositivo e IP. Para simular un ataque, un usuario (id 42) intenta hacer login de forma repetida.
- **`WAF`** aplica una **ventana deslizante** por usuario:
  - Guarda los intentos de login de cada usuario y descarta los que quedan fuera de la ventana (por defecto **5 segundos**).
  - Si supera el máximo (por defecto **3 intentos**), añade el usuario a la lista de baneados.
  - A partir de ahí, cualquier acción de un usuario baneado queda **bloqueada**.

## 📋 Ejemplo de salida

Fragmento de una ejecución real:

```
[08:43:37.397] [LOGIN] Intento de login del usuario 42 (Intento 3/3)
[08:43:38.606] [LOGIN] Intento de login del usuario 42 (Intento 3/3)
[08:43:40.177] [BANEADO] El usuario 42 ha sido baneado. Intentos: 4 en 5s.
[08:43:41.769] [LOGIN] Intento de login del usuario 3 (Intento 1/3)
[08:43:42.323] [OK] Usuario 5 realizó 'purchase'
...
[08:43:56.099] [BLOQUEADO] Intento de acción 'login' por usuario 42 (BANEADO)

Usuarios baneados: [42]
```

## 🧰 Tecnologías

Python · Generadores (`yield`) · `collections.defaultdict` · `datetime` · Jupyter Notebook

## ▶️ Cómo ejecutarlo

Abre `Streaming_WAF (1).ipynb` en Jupyter o en Google Colab y ejecuta la celda. Los eventos son aleatorios, así que cada ejecución da una salida distinta. Puedes cambiar los parámetros en `WAF(max_logins=3, window_seconds=5)` y `start_stream(total_events=30)`.

## 👩‍💻 Autora

**Elena Hermoso Silva**: [LinkedIn](https://www.linkedin.com/in/elena-hermoso-silva-252bab366/) · [GitHub](https://github.com/elenahermososilva-cyber)

Actividad del Máster de FP en Inteligencia Artificial y Big Data (CPIFP Alan Turing, Málaga).
