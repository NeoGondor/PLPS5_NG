# NeoGondor PS5 Payloads

Catálogo personal de payloads para PS5, auto-actualizado. Se usa como **fuente externa**
dentro de **PS5 Payload Manager** (PS5AutoPayloadTool).

La idea es **complementar el catálogo oficial**
(`https://itsplk.github.io/ps5-payloads-mirror/payloads_v2.json`) con payloads que
**no aparecen ahí**: los que te gustan y faltan en la lista oficial. Por eso este
repo solo incluye payloads que el oficial no trae.

A diferencia de un catálogo hecho a mano, aquí no editas las URLs ni las versiones:
listas los repos que quieres seguir en `repos/` y un GitHub Action regenera
`payloads.json` automáticamente cada 6 horas.

> Basado en el diseño de [`rfarkv/ps5-personal-payloads-catalog`](https://github.com/rfarkv/ps5-personal-payloads-catalog).

## Cómo funciona

```
repos/*.txt  ──►  GitHub Action (cada 6 h / al push)  ──►  payloads.json  ──►  GitHub Pages  ──►  app
(qué seguir)          (corre scripts/update_payloads.py)   (catálogo vivo)     (lo servido)      (fuente externa)
```

1. **`repos/*.txt`** — qué repos seguir. Uno por archivo.
2. **GitHub Action** (`.github/workflows/update.yml`) — cada 6 horas (y en cada push)
   corre el script, consulta la última release de cada repo y regenera `payloads.json`.
   Si hubo cambios, lo hace commit y push solo.
3. **GitHub Pages** — sirve `payloads.json` desde `main`.
4. **La app** — lee esa URL como fuente externa y siempre ve el catálogo al día.

## Cómo conectarlo a la app

1. Publica el repo y activa **GitHub Pages** (Settings → Pages → Branch: `main` / root).
2. En la app, habilita la opción **Multiple Payload Sources**.
3. Añade la URL del catálogo:

   ```
   https://<TU-USUARIO>.github.io/<NOMBRE-DEL-REPO>/payloads.json
   ```

   Ejemplo: `https://NeoGondor.github.io/ps5-payloads/payloads.json`

## Añadir / quitar payloads

**No edites `payloads.json` a mano**: lo sobreescribe el Action. Gestiona la lista en `repos/`.

### Añadir un payload

1. Crea un archivo en `repos/` llamado `owner__repo.txt` (o añade una línea a un
   `.txt` existente) con la URL del repo:
   ```
   https://github.com/owner/repo
   ```
2. El Action usará el **primer archivo `.elf`/`.bin`** de la última release.
3. (Opcional) Añádelo a `repos/order.json` para fijar su posición; si no, va al final.
4. Commit y push. El Action regenera el catálogo.

### Elegir archivos concretos de una release

Si una release tiene varios archivos y quieres más de uno, o una versión específica,
usa `#` con patrones separados por comas (`*` = cualquier texto, suele ser la versión):

```
https://github.com/owner/repo#tool_*.elf,helper.elf
```

### Archivos dentro de un .zip

El Payload Manager solo descarga por URL, así que un payload dentro de un `.zip` se
extrae y se sube a una release de **este** repo (tag `extracted-payloads`). Se escribe
`patron-del-zip/archivo`:

```
https://github.com/owner/repo#fan-target*.zip/fan_target_70c.elf
```

### Quitar un payload

Borra la línea (o el archivo) y haz push. El catálogo deja de servirlo.

## Estructura del repo

```
Custom Payload Manager PS5/
├── payloads.json            # catálogo generado (NO editar a mano)
├── config.json              # de dónde sale el script (local / upstream)
├── .nojekyll                # para que Pages sirva el JSON en crudo
├── repos/
│   ├── README.md            # sintaxis de repos/*.txt
│   ├── order.json           # orden y fecha de alta de cada repo
│   └── <owner>__<repo>.txt  # uno por repo seguido
├── scripts/
│   └── update_payloads.py   # el generador (Python stdlib)
└── .github/
    └── workflows/
        └── update.yml       # el Action
```

## Formato del catálogo

`payloads.json` sigue el mismo esquema que el catálogo oficial v2, para que la app lo
trate igual que su fuente incorporada. Cada entrada tiene:

`id`, `name`, `filename`, `url`, `source`, `source_direct`, `description`, `version`,
`category`, `last_update` y `checksum` (SHA-256, solo si GitHub lo proporciona).

- **`url` / `source_direct`** — apuntan al asset de la release del repo original.
- **`source`** — la página de releases del repo original.
- **`category`** — una de las categorías del catálogo oficial
  (`System & Jailbreak`, `Games`, `Loaders`, `Networking & Servers`,
  `Monitoring & Debugging`, `Files & Saves`, `Utilities & Tools`). Se fija en el
  generador (bloque `CATEGORIES` de `scripts/update_payloads.py`); lo que no esté
  listado cae en `Utilities & Tools`.

## Qué meter en el catálogo

Solo payloads que **no están ya en el oficial**. Para saber si uno lo está, mira la
lista de `payloads_v2.json`:

```powershell
# descargar el oficial
Invoke-WebRequest "https://itsplk.github.io/ps5-payloads-mirror/payloads_v2.json" -OutFile official_v2.json
```

Y busca el `name` de tu payload. Si ya está ahí, **no lo añadas**: la app ya lo trae.

## Ejecutar el script a mano

El script no necesita dependencias (solo la librería estándar de Python). Sirve para
probar sin esperar al Action:

```powershell
$env:CATALOG_ROOT = "C:\ruta\del\repo"
python scripts\update_payloads.py
```

## Licencia

Tus payloads. Úsalos bajo tu responsabilidad; cada payload es propiedad de su autor.
El script se basa en el de `rfarkv/ps5-personal-payloads-catalog`.
