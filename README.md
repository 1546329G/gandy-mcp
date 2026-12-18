# Gandy MCP

Observación y diagnóstico de un servidor Linux para Claude y ChatGPT, mediante el Model Context Protocol (MCP).

Gandy MCP lee lo que el propietario autoriza, y nada más:
- métricas del host y de los contenedores;
- estado de servicios y de unidades de systemd;
- redes y comprobaciones de salud HTTP;
- el historial real de cambios;
- opcionalmente, logs y configuraciones con los datos sensibles ocultados;
- un sandbox sin red para ejecutar código.

Cada conexión de Claude o ChatGPT usa OAuth y la aprueba el propietario, herramienta por herramienta.

## Qué pueden hacer Claude y ChatGPT (alcance remoto)

- **Solo leer lo autorizado.** Las herramientas remotas no reinician ni paran servicios, no despliegan, no editan configuraciones,
  no escriben ficheros del servidor y no ejecutan órdenes en el host.
- **Cada conexión recibe solo lo que el propietario le aprueba,** herramienta por herramienta. Los logs, las configuraciones y las
  líneas de log de `fetch` necesitan además el permiso `observe.logs`.
- **La única herramienta que ejecuta algo es `run_code`, y no lo hace en el host.**
  - Crea un contenedor desechable sin red, sin ficheros del servidor y sin privilegios.
  - Tiene límites de memoria, CPU, procesos y tiempo, y se borra al terminar.
  - Solo existe si el propietario activa el sandbox, y solo la usa una conexión aprobada con `observe.exec`.
- **Lo que sí escribe Gandy MCP es su propio estado:** exportaciones, tokens y registro de auditoría, en sus directorios.
- **Instalar, actualizar, aprobar o revocar conexiones** lo hace el propietario en el servidor con `sudo`, nunca un cliente remoto.

Este repositorio solo contiene la distribución: releases firmadas, documentación y licencia.

## Instalar (Ubuntu 22.04 o 24.04)

Un solo comando, como un usuario con `sudo`. Descarga el programa de arranque a un directorio que solo root puede escribir, comprueba
su huella y solo entonces lo ejecuta. Después continúa con el asistente interactivo:

```
sudo sh -c 'umask 077 && d=$(mktemp -d /root/.gandy-mcp-XXXXXX) && curl -fsSLo "$d/b.py" https://github.com/1546329G/gandy-mcp/releases/download/bootstrap-1/gandy-mcp-bootstrap.py && echo "0c194d490983924a362265f97c7d137b69a62577556029107a55245d00f7ebc3  $d/b.py" | sha256sum -c --quiet - && python3 -I "$d/b.py" 1.0.0; s=$?; rm -rf "$d"; exit $s'
```

**Antes de ejecutarlo, compara la huella** `0c194d490983924a362265f97c7d137b69a62577556029107a55245d00f7ebc3` con la que el propietario de esta distribución publica por un canal
que no es GitHub: [huellas.gandywilliam.dev](https://huellas.gandywilliam.dev/) ([texto plano](https://huellas.gandywilliam.dev/huellas.txt)).
Comprueba también la huella de la clave de firma indicada abajo. Si no coinciden, no instales. Consulta [docs/VERIFICAR.md](docs/VERIFICAR.md).

| Huella | Valor |
|---|---|
| Programa de arranque (`gandy-mcp-bootstrap.py`) | `0c194d490983924a362265f97c7d137b69a62577556029107a55245d00f7ebc3` |
| Clave de firma de las releases (Ed25519) | `SHA256:FRDd1JPAobhFqHjNfWvwXTbT+g6TK08TQ24KOTAz8z8` |

- **Qué hace el programa de arranque:** comprueba la firma de la release con esa clave, que lleva fijada; después, el tamaño y la
  huella de cada fichero. Solo entonces arranca el instalador.
- **Si algo no coincide,** se detiene sin cambiar nada.
- **Siguientes pasos:**
  - requisitos, actualización, vuelta atrás y desinstalación: [docs/INSTALAR.md](docs/INSTALAR.md);
  - conectar un cliente MCP desde tu equipo por un túnel SSH, sin exponer nada: [docs/CLIENTE-LOCAL.md](docs/CLIENTE-LOCAL.md);
  - modelo de seguridad: [SECURITY.md](SECURITY.md).

## Licencia

Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)).
