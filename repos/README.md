# repos/

Cada archivo `.txt` de esta carpeta lista los repositorios de GitHub que el script sigue
(`scripts/update_payloads.py`). Uno por línea:

```
https://github.com/owner/repo
```

> Este catálogo existe para **complementar al oficial**, así que solo añades payloads que
> **no estén ya** en `payloads_v2.json` del oficial. Antes de añadir uno, comprueba que su
> `name` no aparezca ahí (ver la sección "Qué meter en el catálogo" del README principal).

(los nombres `owner/repo` sin URL también valen)

Reglas:

- El archivo suele llamarse `owner__repo.txt`, uno por repo seguido.
- **Elegir archivos concretos de la release:** pon `#` al final y patrones separados por comas.
  `*` equivale a cualquier texto (suele ser la versión). Sin `#`, el script usa el **primer**
  archivo `.elf`/`.bin` de la release.
  ```
  https://github.com/owner/repo#tool_*.elf,helper.elf
  ```
- **Archivos dentro de un .zip:** `patron-del-zip/archivo`
  ```
  https://github.com/owner/repo#fan-target*.zip/fan_target_70c.elf
  ```
  Como el Payload Manager solo descarga por URL, el script extrae esos archivos y los sube a una
  release propia de este repo (tag `extracted-payloads`).
- **Orden:** `order.json` guarda el orden del catálogo y la fecha de alta; los repos que no estén
  ahí van al final.
- **Quitar un payload:** borra la línea (o el archivo). El catálogo deja de servirlo.
