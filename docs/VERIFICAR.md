# Verificar una release

## Qué se comprueba y quién lo hace

| Paso | Quién | Qué |
|---|---|---|
| 1 | el comando del README | la huella SHA-256 del programa de arranque, descargado a un directorio solo de root, antes de ejecutarlo |
| 2 | programa de arranque (ya como root) | la firma de `gandy-mcp-VERSIÓN.release` con `ssh-keygen -Y verify`, contra la clave Ed25519 fijada en él (espacio de nombres `gandy-mcp-release`) |
| 3 | programa de arranque | que el texto firmado nombre exactamente la versión pedida y solo dos ficheros: el paquete y el lanzador |
| 4 | programa de arranque | tamaño exacto, longitud recibida y SHA-256 de cada fichero; solo HTTPS, también en las redirecciones |
| 5 | lanzador de la release | la huella del paquete y la de su manifiesto, fijadas en él, y cada fichero del manifiesto |
| 6 | instalador | se ejecuta desde la copia verificada `/root/gandy-mcp-VERSIÓN` |

**El programa de arranque es lo único que se ejecuta como root antes de verificar la release.** Por eso su huella va en el
comando y debe compararse por un canal independiente. Nada de la release se ejecuta antes de los pasos 2 a 5.

## Canal de confianza independiente

La huella del programa de arranque y la de la clave de firma se publican en este repositorio. Quien controle la cuenta de GitHub
puede cambiar a la vez una release y esta página. Por eso el propietario de la distribución las publica **también** fuera de
GitHub, y la instalación debe compararlas con esa copia.

Canal oficial independiente: [huellas.gandywilliam.dev](https://huellas.gandywilliam.dev/)
([huellas.txt](https://huellas.gandywilliam.dev/huellas.txt)). Antes de ejecutar cualquier programa descargado, comprueba que
coinciden las huellas del programa de arranque y de la clave de firma; si no coinciden, no instales y avisa mediante el informe privado de vulnerabilidades del repositorio.

**Huellas vigentes:**
- **Programa de arranque:** `0c194d490983924a362265f97c7d137b69a62577556029107a55245d00f7ebc3`.
- **Clave de firma:** `SHA256:FRDd1JPAobhFqHjNfWvwXTbT+g6TK08TQ24KOTAz8z8`; su clave pública, en [`gandy-mcp-release.pub`](../gandy-mcp-release.pub).

## Verificar sin instalar

Sin `sudo`, sin instalar nada:

```
d=$(mktemp -d) && curl -fsSLo "$d/b.py" https://github.com/1546329G/gandy-mcp/releases/download/bootstrap-1/gandy-mcp-bootstrap.py \
  && echo "0c194d490983924a362265f97c7d137b69a62577556029107a55245d00f7ebc3  $d/b.py" | sha256sum -c --quiet - && python3 -I "$d/b.py" 1.0.0 --verify; rm -rf "$d"
```

## Verificar a mano, sin el programa de arranque

Con los ficheros de la release descargados en un directorio:

```
printf 'gandy-mcp-release namespaces="gandy-mcp-release" %s\n' "$(cut -d' ' -f1,2 gandy-mcp-release.pub)" > firmantes
ssh-keygen -Y verify -f firmantes -I gandy-mcp-release -n gandy-mcp-release -s gandy-mcp-1.0.0.release.sig < gandy-mcp-1.0.0.release
cat gandy-mcp-1.0.0.release      # versión, commit, y tamaño y SHA-256 de los dos ficheros
sha256sum gandy-mcp-1.0.0.tgz gandy-mcp-instalar.py
```

- **Firma:** debe decir «Good "gandy-mcp-release" signature».
- **Huellas:** deben coincidir con las líneas `file` del texto firmado.

**Release `1.0.0`:**

| Fichero | SHA-256 |
|---|---|
| `gandy-mcp-1.0.0.release` (texto firmado) | `b0aad86d96970f331b5cf004facbbe4f765fd7e5da8b0ab4097e1de0f09436a6` |
| `gandy-mcp-1.0.0.tgz` | `f5d065f3df37814a2b65b5f088aec74d96caff78126edb49d83721faead6ece3` |
| `gandy-mcp-instalar.py` | `5084770b6122d4b47495293a637d1304fd251a801872cd0e47db736c19043d7f` |

Commit de origen: `3c544e67a126dc868e58c7a2fd8e79cb2492723c`.
