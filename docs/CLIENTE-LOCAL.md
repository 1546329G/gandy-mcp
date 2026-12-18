# Conectar un cliente MCP local (sin exponer nada a Internet)

Gandy MCP escucha solo en `127.0.0.1:3042` del servidor. Para usarlo desde tu equipo, sin publicar nada, basta un túnel SSH y un
token. Esto es independiente de la publicación con OAuth para Claude web y ChatGPT, que el asistente ofrece aparte.

## Qué crea la instalación

- **El token «local»:** válido 30 días, en `/root/gandy-observe-local.token` (0600, de root). Nunca se muestra en pantalla. Si ese
  fichero ya existía, el nombre lleva la fecha: la ruta exacta la imprime el asistente.
- **La lista de tokens,** en `/etc/gandy-observe/tokens.json`: guarda solo la huella SHA-256 de cada token, su nombre y su caducidad.
- **Qué puede usar un token:** por defecto, todas las herramientas menos el sandbox de código (`run_code`).

El asistente imprime estos mismos pasos al terminar la instalación.

## 1. Abrir el túnel (desde tu equipo)

```
ssh -N -L 3042:127.0.0.1:3042 USUARIO@SERVIDOR
```

Déjalo abierto mientras uses el cliente. Si el puerto 3042 de tu equipo está ocupado, usa otro local, por ejemplo
`-L 13042:127.0.0.1:3042`, y cambia el puerto en la URL del cliente.

## 2. Copiar el token a tu equipo, sin imprimirlo

En el servidor, deja una copia que pueda leer tu usuario:

```
sudo install -m 600 -o "$USER" /root/gandy-observe-local.token ~/gandy-observe.token
```

En tu equipo, tráela y borra la copia intermedia del servidor:

```
scp USUARIO@SERVIDOR:gandy-observe.token ~/gandy-observe.token && chmod 600 ~/gandy-observe.token
ssh USUARIO@SERVIDOR 'rm ~/gandy-observe.token'
```

No pegues el token en ningún chat, no lo subas a un repositorio y no lo muestres en pantalla.

## 3. Configurar el cliente MCP

| Parámetro | Valor |
|---|---|
| Transporte | Streamable HTTP |
| URL | `http://127.0.0.1:3042/mcp` |
| Cabecera | `Authorization: Bearer <token>` |

- **Esquema exacto:** el servidor acepta `Bearer` con la B mayúscula y un solo espacio, y rechaza cualquier otra forma con
  `401`.
- **Navegadores:** el servidor rechaza peticiones con cabecera `Origin`. El cliente tiene que ser una aplicación, no una página web.
- **Host:** solo acepta `127.0.0.1`, `localhost` o `[::1]`, en cualquier puerto. Por eso hay que llegar por el túnel, no por la IP
  del servidor.

Por ejemplo, con Claude Code:

```
claude mcp add --transport http gandy http://127.0.0.1:3042/mcp --header "Authorization: Bearer $(cat ~/gandy-observe.token)"
```

Así el token se guarda en la configuración del cliente: protege ese fichero como el propio token.

## Comprobar la conexión

Con el túnel abierto, esta orden pide la lista de herramientas sin poner el token en la línea de órdenes:

```
printf 'Authorization: Bearer %s\n' "$(cat ~/gandy-observe.token)" | curl -s -w '\n%{http_code}\n' http://127.0.0.1:3042/mcp \
  -H @- -H 'Content-Type: application/json' -H 'Accept: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

- **`200`** y la lista de herramientas: funciona.
- **`401`:** falta el token, está mal escrito, caducó o se revocó.
- **`403`:** la petición no llegó por el túnel (`Host` inesperado) o lleva `Origin`.
- **Sin respuesta:** el túnel no está abierto, o el servicio no está activo (`sudo gandy-mcp status`).

## Gestionar tokens (en el servidor)

Usa un token por cliente, para poder retirar uno sin afectar a los demás:

| Qué | Orden |
|---|---|
| Ver tokens y caducidades | `sudo gandy-mcp token list` |
| Crear uno (de 1 a 365 días; 30 por defecto) | `sudo gandy-mcp token add portatil --days 30` |
| Limitar sus herramientas | `sudo gandy-mcp token tools portatil --tools host_metrics,list_services` |
| Volver a las de por defecto | `sudo gandy-mcp token tools portatil --reset` |
| Retirarlo | `sudo gandy-mcp token revoke portatil` |

- **Dónde queda un token nuevo:** en `/root/gandy-observe-NOMBRE.token` (0600, de root), o en el fichero que indiques con
  `--out`. Cópialo como en el paso 2.
- **Los cambios se aplican en la siguiente petición,** sin reiniciar nada.
- **Renovar un token caducado:** retíralo y vuelve a crearlo con el mismo nombre. Después, copia el nuevo al cliente.
- **Nombres válidos:** de 1 a 32 caracteres `a-z`, `0-9`, `_` y `-`.
