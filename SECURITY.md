# Seguridad

## Informar de una vulnerabilidad

Usa el informe privado de vulnerabilidades de GitHub de este repositorio (pestaña *Security* → *Report a vulnerability*). No
abras un *issue* público. Indica la versión, cómo reproducirlo y su efecto.

## Qué garantiza la distribución

- **Integridad y autenticidad:**
  - una release solo se instala si su texto está firmado con la clave de esta distribución y nombra la versión pedida;
  - el paquete y el lanzador deben coincidir byte a byte con lo firmado ([docs/VERIFICAR.md](docs/VERIFICAR.md));
  - las descargas incompletas, sustituidas, redirigidas a HTTP o demasiado grandes se rechazan sin cambiar nada.
- **Versiones fijadas:** no existe «la última»; el comando nombra la versión.
- **Sin dependencias:** Python 3 y OpenSSH de la distribución; no hay Node.js, npm ni paquetes de terceros.

## Qué no garantiza

- **El canal:** quien controle a la vez la clave de firma y este repositorio puede publicar una versión maliciosa. Por eso las huellas
  se comparan con un canal independiente ([docs/CLAVES.md](docs/CLAVES.md)).
- **El servidor:** que no esté ya comprometido.
- **La ocultación de datos en logs y configuraciones:** oculta credenciales, correos, IP públicas y cookies conocidas, pero no
  nombres, teléfonos ni documentos arbitrarios. Autoriza logs solo de lo que necesites.
- **El sandbox de código:** se ejecuta sin red, sin ficheros del servidor, sin privilegios y con límites. No es una certificación
  de aislamiento.

## Diseño, en breve

- **Privilegios:**
  - el servidor MCP no tiene privilegios y escucha en loopback;
  - el exportador lee Docker y journald con los grupos que necesita;
  - la pasarela OAuth decide por conexión qué herramientas puede usar.
- **Sin escritura:** ninguna herramienta escribe en el servidor, reinicia servicios ni despliega.
- **Logs, configuraciones y `run_code`:** requieren permisos explícitos (`observe.logs`, `observe.exec`), concedidos conexión por
  conexión.
