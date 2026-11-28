# Clave de firma: custodia, rotación y revocación

- **Una sola clave Ed25519,** exclusiva de esta distribución, bajo el control del propietario.
  - Firma el texto de cada release con `ssh-keygen -Y sign -n gandy-mcp-release`.
  - Nunca está en GitHub, en un servidor ni en un servicio de terceros.
  - Tiene una copia cifrada fuera de línea.
- **El programa de arranque** lleva fijada la clave pública. Cambiar de clave exige un programa de arranque nuevo, con su propia
  release (`bootstrap-2`, …) y huellas nuevas, publicadas en este repositorio y por el canal independiente.

## Rotación planificada

1. **Clave nueva:** el propietario genera la nueva y la custodia igual que la anterior.
2. **Programa de arranque nuevo** con la clave nueva, en la release `bootstrap-N+1`.
3. **Publicación:** su huella y la de la clave, aquí y por el canal independiente.
4. **Releases siguientes:** se firman solo con la clave nueva.
5. **Releases anteriores:** siguen verificables con el programa de arranque anterior y no se cambian.

## Compromiso de la clave

1. **Aviso** en este repositorio y por el canal independiente: la clave y el programa de arranque afectados dejan de usarse.
2. **Rotación** como en la sección anterior.
3. **Revisión** de las releases firmadas desde el posible compromiso.

**Límite:** el programa de arranque antiguo sigue aceptando la clave antigua.
- **Ya instalado:** no le afecta.
- **Una instalación nueva con el programa de arranque antiguo:** podría aceptar una versión maliciosa firmada con la clave
  comprometida, aunque la versión esté fijada (una versión con el mismo número, firmada otra vez, también pasaría).
- **Defensa:** comparar las huellas con el canal independiente antes de cada instalación.
