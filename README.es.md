[English](README.md) | **Español**

# opengym-discord-presence

Muestra tu entrenamiento en vivo de [openGym](https://gitlab.com/DuarteSantos28/opengym) como
una tarjeta de Rich Presence de Discord: la rutina en la que estás, cuántas series llevas, la
posición en la sesión, un temporizador en marcha y la imagen del ejercicio.

```
Playing openGym
  Tren superior
  20/25 sets · 4/4
  ──────────────────────── 41:04
```

Un solo archivo Python, sin dependencias más allá de `pypresence`.

## Cómo funciona (y por qué corre donde corre)

Discord solo acepta presence de un cliente de Discord con la sesión de **tu** cuenta en la
**misma máquina**, a través de un socket local (`$XDG_RUNTIME_DIR/discord-ipc-0`). Un teléfono
o un servidor no pueden poner la actividad de una persona, y usar un token de usuario contra el
gateway es un self-bot (baneable). Así que este script tiene que correr junto a un cliente de
Discord — tu escritorio, o un cliente headless en un servidor — y leer el entrenamiento por la
API HTTP de openGym.

openGym tiene esto que leer porque la app web manda un heartbeat mientras hay un entrenamiento
abierto: `POST /api/activity` cada 20 s con el nombre de la rutina, las series hechas y la
posición en la sesión. La API lo guarda **solo en memoria** (TTL de 70 s, más 45 s de gracia
cuando la app pasa a segundo plano), que es justo la granularidad que quiere una tarjeta de
presence. El entrenamiento en curso nunca se escribe a disco, así que este es el único lugar
donde existe.

## Requisitos

- Python 3.8+ y `pip install pypresence`
- Un cliente de Discord corriendo y con sesión iniciada en la misma máquina
- openGym alcanzable por HTTP desde esa máquina, y una cuenta de **admin** (ver abajo)

## 1. Conectar a openGym

El único endpoint que expone entrenamientos en vivo es `GET /api/admin/users` — la lista
"training now" del dashboard de admin. No hay endpoint público ni propio, así que el script
tiene que autenticarse como admin. Lo hace con la clave de firma de la propia instancia,
`data/secret`, de la misma manera en que la API emite su cookie de sesión (HMAC-SHA256 sobre
`uid:expiry:version:c`).

Tres valores, todos dentro de tu directorio de datos de openGym (el volumen montado en `/data`
en el contenedor de la API — `./data` si usaste el compose incluido):

| Valor | Cómo conseguirlo |
|---|---|
| `uid` | `ls data/state-*.json` (el id está en el nombre del archivo), o `jq -r '.users[].id' data/db.json` |
| `secret` | `cat data/secret` |
| `sv` | `jq -r '.users[] \| select(.id=="<uid>") \| .sv // 0' data/db.json` |

Dentro de Docker:

```bash
docker compose exec api cat /data/secret
docker compose exec api ls /data
```

Trata `data/secret` como una contraseña de root: quien la tenga puede actuar como cualquier
cuenta de la instancia. Deja el archivo de configuración con modo `600`. Rotarla (`rm
data/secret` y reiniciar la API) cierra la sesión de todos e invalida el script hasta que pegues
el valor nuevo — lo mismo pasa si alguna vez presionas *sign out everywhere*, que incrementa el
`sv` de la cuenta.

Si prefieres no entregar la clave, la alternativa es parchear la API para exponer
`GET /api/activity` para el usuario con sesión iniciada — un cambio que tendrías que reaplicar
en cada upgrade.

## 2. Conectar a Discord

1. <https://discord.com/developers/applications> → **New Application** → nómbrala `openGym`
   (este texto es el que aparece en la tarjeta: "Playing openGym").
2. **General Information** → copia el **Application ID** → ese es `client_id`.
3. **Rich Presence → Art Assets** → sube un logo con la clave `opengym`. Esa clave es `asset`,
   y es solo la imagen de reserva: siempre que el script pueda resolver el ejercicio, la
   tarjeta muestra la imagen del ejercicio en su lugar.

Sin bot, sin token, sin invite: esto es un cliente de rich presence común.

## 3. Configurar

Copia `config.example.json` junto al script como `config.json`, o ponlo en cualquier lado y
apunta con `--config /path/config.json` (o `OG_CONFIG`):

```bash
install -m 600 config.example.json config.json
$EDITOR config.json
```

```json
{
  "url": "http://127.0.0.1:31180",
  "public_url": "",
  "uid": "YOUR_OPEN_GYM_UID",
  "secret": "PASTE_DATA_SECRET",
  "sv": 0,
  "client_id": "YOUR_DISCORD_APPLICATION_ID",
  "asset": "opengym",
  "poll": 20
}
```

| Clave | Requerido | Por defecto | Significado |
|---|---|---|---|
| `url` | sí | `http://127.0.0.1:31180` | Desde dónde esta máquina alcanza openGym (el contenedor web; hace proxy de `/api`) |
| `public_url` | no | `url` | La misma app en una URL **alcanzable desde internet** — Discord descarga la imagen del ejercicio desde sus propios servidores. Déjalo vacío en una instancia privada y la tarjeta usa `asset` |
| `uid` | sí | — | Tu id de usuario de openGym. Solo se muestra el entrenamiento en vivo de este usuario: la actividad de cualquier otra cuenta de la instancia se ignora |
| `sv` | no | `0` | El `sv` de tu usuario en `db.json` |
| `secret` | sí | — | Contenido de `data/secret` |
| `client_id` | sí | — | Application ID de Discord |
| `asset` | no | `opengym` | Clave del asset para la imagen de reserva |
| `poll` | no | `20` | Segundos entre polls (el cliente late cada 20 s, una fila expira a los 70 s) |

Cada clave también puede venir de una variable de entorno (`OG_URL`, `OG_PUBLIC`, `OG_UID`,
`OG_SECRET`, `OG_SV`, `DISCORD_CLIENT_ID`, `DISCORD_ASSET`, `POLL`) — útil en contenedores.
Los valores de `config.json` ganan sobre el entorno.

La imagen necesita `public_url`: el proxy de imágenes de Discord la descarga desde **sus**
servidores, así que una dirección de LAN, VPN o Tailscale se ve como un cuadro vacío. Cualquier
reverse proxy, túnel o hostname público sirve.

## 4. Probar

```bash
pip install pypresence
./opengym-discord-presence.py --selftest    # parsing/grouping only, no network
./opengym-discord-presence.py --once        # what it would send, no Discord
```

`--once` ejercita el login, el JSON y el texto de la tarjeta de una vez: imprime el payload o
`nada en curso`. Si eso funciona pero nada aparece en tu perfil, el problema está del lado de
Discord, no de openGym.

Empieza un entrenamiento en la app y córrelo sin flags — la tarjeta aparece dentro de un poll y
se limpia sola unos ~20 s después de terminar.

## 5. Desplegar como servicio

El script tiene que correr como el usuario dueño del socket IPC de Discord:

```bash
sudo install -m 755 opengym-discord-presence.py /usr/local/bin/
sudo install -m 600 config.example.json /etc/opengym-presence.json   # then edit it
sudo install -m 644 opengym-discord-presence.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now opengym-discord-presence
journalctl -u opengym-discord-presence -f
```

Ajusta la unit antes de habilitarla: `ExecStart` (ruta del script y `--config`), `User` y
`XDG_RUNTIME_DIR` (el runtime dir del usuario que corre Discord — `/run/user/1000` para el
primer usuario, `/run/user/0` para root). ¿No hay sesión de escritorio en esa máquina? Mira
[docs/headless-discord.md](docs/headless-discord.md) para correr el cliente de Discord en un
display virtual (~500 MB de RAM).

Docker en su lugar: el contenedor necesita tanto el cliente de Discord como este script — es
un solo proceso hablándole a un socket Unix, así que no se gana nada separándolos.

## Despliegue con un agente

Escrito para que un agente de IA (o una persona con apuro) pueda desplegarlo sin leer el resto.
Es ordenado e idempotente; solo el paso marcado **[HUMAN]** necesita un navegador y un login.

### Entradas — pedir todas en un solo mensaje

| Entrada | De dónde sale |
|---|---|
| Application ID de Discord (`client_id`) | paso **[HUMAN]** 1 abajo |
| URL de openGym (`url`) | alcanzable **desde la máquina que corre Discord**, p. ej. `http://127.0.0.1:31180` |
| Directorio `data` de openGym | el volumen `/data` del contenedor de la API (`./data` en el compose incluido) |
| URL pública para las imágenes de los ejercicios (`public_url`) | opcional: cualquier URL de la misma app alcanzable desde internet. Vacío = logo de la app |

`uid`, `secret` y `sv` **no** se piden — el agente los lee del directorio de datos (paso 3)
para que la clave nunca viaje por un chat.

### Runbook

Todo corre en la máquina donde el cliente de Discord tiene la sesión iniciada — no en el
servidor de openGym, salvo que ambos sean el mismo host.

```bash
# 0. Preflight. Both must pass before anything else.
python3 -V && (python3 -c 'import pypresence' 2>/dev/null || pip install pypresence)
ls -l "${XDG_RUNTIME_DIR:-/run/user/$(id -u)}/discord-ipc-0"
```

Sin socket = el cliente de Discord no está corriendo o es de otro usuario: frena y arregla eso
primero (mira [docs/headless-discord.md](docs/headless-discord.md) si el host no tiene
escritorio). `XDG_RUNTIME_DIR` tiene que ser el runtime dir de ese mismo usuario —
`/run/user/1000` para el primer usuario, `/run/user/0` para root.

```bash
# 1. [HUMAN] Create the Discord application `openGym`, copy its Application ID and upload
#    a logo with the asset key `opengym` (the fallback image). Ask only for the Application ID.

# 2. Install the script (re-running is safe; it overwrites).
sudo install -m 755 opengym-discord-presence.py /usr/local/bin/
./opengym-discord-presence.py --selftest    # parsing/grouping check, no network

# 3. Build the config from the data directory. Nothing secret is printed, and the file is
#    created 600 in one shot. Point DATA at the openGym data dir and CLIENT at the app id;
#    set PUBLIC only if the app is reachable from the internet (needed for the pictures).
sudo DATA=/path/to/opengym/data CLIENT=YOUR_APP_ID PUBLIC='' python3 - <<'PY'
import json, os, pathlib
data = pathlib.Path(os.environ["DATA"])
db = json.loads((data / "db.json").read_text())
uid = db["users"][0]["id"]              # adjust if the instance has several users
cfg = {
    "url": os.environ.get("OG_URL") or "http://127.0.0.1:31180",
    "public_url": os.environ.get("PUBLIC", ""),
    "uid": uid,
    "secret": (data / "secret").read_text().strip(),
    "sv": next((u.get("sv") or 0 for u in db["users"] if u["id"] == uid), 0),
    "client_id": os.environ["CLIENT"],
    "asset": "opengym",
    "poll": 20,
}
p = pathlib.Path("/etc/opengym-presence.json")
p.write_text(json.dumps(cfg, indent=2))
p.chmod(0o600)
print("wrote", p, "for uid", uid, "sv", cfg["sv"])
PY
sudo stat -c '%a %n' /etc/opengym-presence.json    # must print 600

# 4. Verify the data source BEFORE starting the service. "nada en curso" is a PASS (the
#    URL and the admin session work; nobody is training). A payload means a workout is live.
opengym-discord-presence.py --config /etc/opengym-presence.json --once

# 5. Install and start the unit, then confirm the IPC handshake.
sudo install -m 644 opengym-discord-presence.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now opengym-discord-presence
sleep 10; systemctl is-active opengym-discord-presence
journalctl -u opengym-discord-presence -n 20 --no-pager -o cat | grep -i 'conectado a Discord'
```

Edita `ExecStart`, `User` y `XDG_RUNTIME_DIR` en la unit si las rutas difieren de las por
defecto. Agrega `Requires=discord-headless.service` cuando Discord mismo sea una unit.

```bash
# 6. Prove it end to end: open a workout in the openGym app and leave the workout screen in
#    front. Within 20 s the heartbeat exists and the card is set.
opengym-discord-presence.py --config /etc/opengym-presence.json --once   # now prints a payload
```

La tarjeta solo existe **mientras hay un entrenamiento abierto**: la app late cada 20 s, el
servidor guarda la fila 70 s en memoria, y 45 s después de que el teléfono pase a segundo plano
se descarta. Así que un perfil en blanco entre series, o justo después de terminar, es
comportamiento correcto. La tarjeta se ve en el popout de perfil de Discord dentro de un poll;
sin display en ese host no hay forma headless de leerla — pregúntale al dueño, o revisa el
payload con `--once`.

### Reglas del agente

- **Nunca** imprimas `secret` (es la clave de firma de la instancia: quien la tenga puede actuar
  como cualquier cuenta). Arma el archivo con el script de arriba y nunca lo leas de vuelta a
  stdout.
- `HTTPError 401` → `secret`, `uid` o `sv` desactualizado. El `sv` se mueve cuando el usuario
  toca *sign out everywhere*; el `secret` se mueve si fue rotado. Reconstruye la config (paso 3).
- `HTTPError 403` → ese `uid` no es admin.
- La tarjeta desapareció **sin error en el log**, el servicio en `RUNNING` y `--once` devolviendo
  un payload: la conexión IPC de Discord quedó vieja — Discord sigue aceptando `SET_ACTIVITY`
  por un socket muerto y no publica nada. Fix: reiniciar solo este servicio; rehandshakes.
  El script además rota la conexión cada hora por su cuenta.
- Las imágenes necesitan `public_url` alcanzable desde internet: el proxy de Discord descarga la
  imagen desde **sus** servidores, así que una URL de LAN/VPN/Tailscale se ve como un cuadro
  vacío. Sin ella la tarjeta cae al asset `opengym`, que no es un fallo.
- Cuadro vacío en lugar de una imagen con `public_url` configurado → ese ejercicio no tiene
  `/exercise-media/still/<id>.webp` en esta versión de openGym.
- No reinicies ni relogees Discord para arreglar una tarjeta; los scripts de presence se
  reconectan solos (`Restart=always` tras un crash).
- Desinstalar: `systemctl disable --now opengym-discord-presence`, y después borrar
  `/usr/local/bin/opengym-discord-presence.py`, la unit y `/etc/opengym-presence.json`.

## Solución de problemas

| Síntoma | Causa |
|---|---|
| `falta configurar: ...` | `uid`, `secret` o `client_id` vacío — fíjate qué archivo de config leyó (`--config`) |
| `HTTPError 401` | `secret`, `uid` o `sv` incorrecto — el servidor firma las sesiones con su propia clave |
| `HTTPError 403` | ese usuario no es admin |
| `ConnectionRefusedError` | Discord no está corriendo, o `XDG_RUNTIME_DIR` apunta al runtime dir de otro usuario |
| `User logged out` (error 1000) | Discord perdió la sesión — mira la pantalla del cliente e inicia sesión de nuevo |
| La tarjeta nunca aparece pero `--once` imprime un payload | Lado de Discord: ¿el cliente está levantado, está el socket (`ls /run/user/$(id -u)/discord-ipc-0`)? |
| El servicio entra en loop de restarts con `status=203/EXEC` | El script no es ejecutable: `chmod 755` |
| La imagen es un cuadro vacío | `public_url` no es alcanzable desde internet, o ese ejercicio no tiene still |
| La imagen es el logo de la app | La rutina no fue encontrada por nombre en tu estado (renombrada a mitad de entrenamiento, sesión ad-hoc) |
| La tarjeta desaparece a mitad de serie | La pantalla del teléfono estaba apagada, o la app quedó en segundo plano pasado los 45 s de gracia |
| La tarjeta no muestra temporizador | La sesión empezó hace más de 4 h (un entrenamiento dejado abierto de noche) |

Chequeos útiles:

```bash
journalctl -u opengym-discord-presence -n 20 --no-pager -o cat
ls -l /run/user/$(id -u)/discord-ipc-0        # no socket = Discord isn't up
curl -s "$OG_URL/api/health"                  # {"ok":true,...}
```

## Limitaciones

- El temporizador cuenta desde el inicio del entrenamiento; openGym no sabe cuándo va a
  terminar, así que no hay barra de progreso.
- `exIdx`/`exTotal` cuenta **grupos**, no ejercicios: un superset es un grupo. Por eso la
  tarjeta muestra un `4/4` pelado — el heartbeat no trae nombres de ejercicios.
- La imagen es el **still** del ejercicio (`/exercise-media/still/<id>.webp`), no el clip
  animado: Discord solo renderiza imágenes estáticas, y el clip es un `.mp4`.
- En un superset la tarjeta muestra el primer ejercicio del grupo, porque el heartbeat dice
  qué grupo, no qué miembro de él.
- Discord no tiene un tipo de actividad "training", así que la etiqueta es **Playing openGym**.
- Un entrenamiento en curso existe solo mientras la app está aberta y lateando. Nada se reporta
  desde un teléfono bloqueado por más de 45 s.
- Una tarjeta por app de Discord; si corres esto junto a otra presence, Discord muestra la más
  reciente.

## Licencia

MIT
