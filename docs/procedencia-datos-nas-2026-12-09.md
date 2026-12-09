# Procedencia de los datos crudos — 2026-12-09

Los datos crudos de proteómica (`data/raw/Proteomics/`, 641 archivos, 195 GB) no se versionan en
git (`.gitignore`: `data/raw/`). Desde el 2026-12-09 su copia de referencia vive en el NAS del
laboratorio:

| | |
|---|---|
| Share del QNAP | `proyecto-romero-proteomics-ipf` (cuota 250 GB) |
| Montaje en el servidor | `/vol/vol3/qnap/proyecto-romero-proteomics-ipf_nas` |
| Datos | `raw/Proteomics/` |
| Integridad | `MANIFEST.sha256` (calculado en el origen) |
| Fechas originales | `INVENTARIO-origen.tsv` (mayo y junio de 2023) |
| Detalle | `PROCEDENCIA-2026-12-09.md` |

## Cómo se copió

1. Línea base en el origen (Mac de Yalbi): 644 archivos, 194,984,128,764 bytes; se excluyeron
   3 `.DS_Store` → 641 archivos, 194,984,108,272 bytes.
2. `rsync -r --size-only --partial` de la Mac al share, vía el servidor por el túnel de
   Cloudflare (la Mac no alcanza la red del NAS). Sin fechas ni permisos: el montaje CIFS no
   deja a `labbic` cambiarlos.
3. Verificación en el servidor leyendo el NAS: **641/641 sha256 idénticos, 0 fallas**.

## Para trabajar con los datos

En el servidor:

```bash
cd /vol/vol3/qnap/proyecto-romero-proteomics-ipf_nas/raw
sha256sum -c ../MANIFEST.sha256   # comprobar integridad (lee 195 GB)
```

Los proyectos de Progenesis QI (`*.ProgenesisQIPExperiment`) se abren en Windows con Progenesis;
hay que copiar el archivo del experimento junto con su carpeta `.Analysis`.
