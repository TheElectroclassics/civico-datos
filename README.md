# Radares de Cívico

Datos públicos que usa la app Cívico para actualizar las fotocívicas de la Ciudad de México sin pasar por el App Store.

| Archivo | Qué es |
|---|---|
| `fotocivicas.json` | Los radares, ya limpios y normalizados. |
| `manifest.json` | Fecha de los datos, número de radares y SHA-256 de `fotocivicas.json`. |

La app baja primero `manifest.json` y solo descarga `fotocivicas.json` si su hash cambió. Antes de usarlo revisa el hash, el formato, la cantidad y que todos los radares estén dentro de la CDMX; si algo no cuadra, se queda con los que ya tiene.

**No edites estos archivos a mano.** Se generan juntos con los scripts del repo de la app, y el hash es de los bytes exactos: un cambio de formato rompe la verificación.

## Atribución

Datos: Secretaría de Seguridad Ciudadana (SSC), [Portal de Datos Abiertos de la Ciudad de México](https://datos.cdmx.gob.mx/dataset/fotocivicas), bajo licencia [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es).

Aviso de privacidad de la app: <https://www.angelesq.com/privacidad/#civico>.
