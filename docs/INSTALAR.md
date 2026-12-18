# Instalar, actualizar, volver y desinstalar

## Requisitos

| Requisito | Detalle |
|---|---|
| Sistema | Ubuntu 22.04 o 24.04 (el instalador rechaza cualquier otro) |
| Python | 3.10 o posterior en `/usr/bin/python3` (el de serie en esas versiones) |
| OpenSSH | `ssh-keygen` con `-Y verify` (OpenSSH 8.1 o posterior; paquete `openssh-client`, de serie en Ubuntu Server) |
| Descarga | `curl`, o `wget` (cambia `curl -fsSLo "$d/b.py" URL` por `wget -qO "$d/b.py" URL`) |
| systemd | `systemctl` y `journalctl` |
| Docker | opcional: para observar contenedores y para el sandbox de código |
| Privilegios | `sudo` en una terminal interactiva (el asistente pregunta) |

No hace falta Node.js ni ningún paquete adicional.

**Verificado** (instalación limpia con el asistente, firmas manipuladas, actualización, vuelta y desinstalación):

- Ubuntu 24.04.5 LTS: Python 3.12.3, OpenSSH 9.6p1
- Ubuntu 22.04.5 LTS: Python 3.10.12, OpenSSH 8.9p1

## Instalar

El comando del [README](../README.md). El asistente:
1. detecta los contenedores, las unidades, Docker y el proxy;
2. pregunta qué se puede leer;
3. muestra el plan, instala si se confirma, publica con OAuth si se pide y aprueba las conexiones de Claude y ChatGPT en el mismo
   flujo.

Repetir el comando en un servidor ya instalado no cambia nada.

**Qué queda en el servidor:**
- el código, en `/opt/gandy-observe/releases/VERSIÓN`;
- la copia verificada de la release, en `/root/gandy-mcp-VERSIÓN` (solo root);
- la orden `gandy-mcp`, para el propietario (`sudo gandy-mcp status`).
- el token «local» para conectar un cliente MCP desde tu equipo por un túnel SSH: [CLIENTE-LOCAL.md](CLIENTE-LOCAL.md).

## Actualizar

Primero, un respaldo: `/etc/gandy-observe` y `/var/lib/gandy-observe-gateway`, copiados a un directorio solo de root. Después, el
mismo comando con la versión nueva y `install` al final. Por ejemplo, cambia `python3 -I "$d/b.py" 1.0.0` por:

```
python3 -I "$d/b.py" 1.0.1 install
```

- **Se conservan:** la configuración, las conexiones OAuth y sus tokens.
- **Se reinician:** solo las unidades de Gandy MCP, durante unos segundos.
- **Ojo:** una ejecución del sandbox en curso se corta.

## Volver a la versión anterior

- **Con red:** el mismo comando con la versión anterior y `install`.
- **Sin red,** desde la copia verificada que dejó la instalación anterior:

  ```
  sudo python3 -I -B /root/gandy-mcp-VERSIÓN_ANTERIOR/gandy-observe/install_observe.py install
  ```

## Desinstalar

```
sudo gandy-mcp uninstall
```

Quita las unidades, el código, la configuración, el estado, las exportaciones, los tokens, las cuentas y la orden `gandy-mcp`.

**Quedan, para que decidas tú:**
- las copias `/root/gandy-mcp-VERSIÓN`;
- la ruta del proxy que copió el asistente, si la aceptaste;
- los ficheros de token que copiaste fuera;
- los conectores en Claude y ChatGPT.
