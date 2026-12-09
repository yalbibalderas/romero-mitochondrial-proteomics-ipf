# romero-mitochondrial-proteomics-ipf

Proteómica mitocondrial label-free de fibroblastos pulmonares de pacientes con fibrosis pulmonar idiopática (IPF) bajo condiciones de hipoxia. Incluye aislamiento de mitocondrias, análisis proteómico, y validación por western blot y microscopía electrónica.

> **Repositorio relacionado:** [romero-balderas-hypoxia-ipf-fibroblasts](https://github.com/yalbibalderas/romero-balderas-hypoxia-ipf-fibroblasts) — Análisis transcriptómico en fibroblastos IPF bajo hipoxia (Romero & Balderas-Martínez et al., Cells 2022).

## Cita

Romero Y, Castillejos-López M, Luis-Garcia ER, Becerra-Cervera A, Aparicio-Bautista DI, Herrera I, Ruiz V, Ríos-Castro E, Becerril C, Torres-Ramírez N, Ortiz-Hernández R, Cisneros J, Torres-Soria AK, Zuñiga J, Flores-Soto E, Balderas-Martinez YI, Carlos-Reyes Á, Torres-Espíndola LM, Velázquez-Cruz R, Aquino-Gálvez A. *Mitochondrial proteomics reveals reductive metabolism dependent on glutamine in fibroblasts of idiopathic pulmonary fibrosis under hypoxia.* Sci Rep. 2026;16(1):1555. doi: [10.1038/s41598-025-26911-3](https://doi.org/10.1038/s41598-025-26911-3). PMID: [41521217](https://pubmed.ncbi.nlm.nih.gov/41521217/).

## Colaboradores

- Dr. Yair Romero (Facultad de Ciencias, UNAM) — Primer autor
- Dra. Yalbi I. Balderas-Martínez (Laboratorio de Biología Computacional, INER)
- Dr. Rafael Velázquez-Cruz (INMEGEN)
- Dr. Arnoldo Aquino-Gálvez (Departamento de Fibrosis Pulmonar, INER) — Autor de correspondencia

## Estructura del proyecto

```
romero-mitochondrial-proteomics-ipf/
├── README.md
├── LICENSE
├── .gitignore
├── romero-mitochondrial-proteomics-ipf.Rproj
├── scripts/                    # Scripts de análisis
├── data/                       # Datos proteómicos procesados
├── results/                    # Resultados, figuras, tablas
└── docs/                       # Manuscrito, suplementarios
```

## Datos

Ningún dato pesado está en git. Hay dos fuentes, que no son lo mismo:

| Qué | Dónde | Tamaño |
|---|---|---|
| Crudos del espectrómetro (Synapt G2-Si, `.raw` en `.zip` por condición), tablas de péptidos por muestra y búsqueda de proteínas | **PRIDE [PXD064472](https://www.ebi.ac.uk/pride/archive/projects/PXD064472)** (público; doi: [10.6019/PXD064472](https://doi.org/10.6019/PXD064472)) | 47 archivos, 530 GB |
| Proyectos de análisis de Progenesis QI v4.2 (`*.ProgenesisQIPExperiment` y carpetas `.Analysis`), búsquedas `.mgf`/`.mzid`, `proteins.csv` | NAS del laboratorio, share `proyecto-romero-proteomics-ipf` (en el servidor: `/vol/vol3/qnap/proyecto-romero-proteomics-ipf_nas/raw/Proteomics/`), manifiesto sha256 verificado | 641 archivos, 195 GB |

Los proyectos de Progenesis solo están en el NAS; si se perdieran, se rehacen desde los crudos de PRIDE repitiendo el análisis. Detalle: [docs/procedencia-datos-nas-2026-12-09.md](docs/procedencia-datos-nas-2026-12-09.md).

## Resumen del estudio

Se aislaron mitocondrias de fibroblastos pulmonares (IPF vs control) bajo condiciones de hipoxia (1% O₂) y normoxia (21% O₂). Se realizó análisis proteómico label-free para caracterizar las diferencias en el perfil proteómico mitocondrial.

**Hallazgos principales:**
- **Controles:** Metabolismo de ácidos grasos y regulación de acetil-CoA, con leve aumento en mitofagia como respuesta apropiada a condiciones de bajo oxígeno
- **IPF:** Adaptación particular en metabolismo de glutamina, posiblemente involucrada en diferenciación a miofibroblasto y alteración en producción de colágeno

## Herramientas

- R / RStudio
- Label-free proteomics (espectrometría de masas)
- Microscopía electrónica (validación de aislamiento mitocondrial)
- Western blot (validación)

---

## English

Mitochondrial label-free proteomics of lung fibroblasts from idiopathic pulmonary fibrosis (IPF) patients under hypoxia conditions. Includes mitochondrial isolation, proteomic analysis, and validation by western blot and electron microscopy.

### Citation

Romero Y, et al. *Mitochondrial proteomics reveals reductive metabolism dependent on glutamine in fibroblasts of idiopathic pulmonary fibrosis under hypoxia.* Sci Rep. 2026;16(1):1555. doi: [10.1038/s41598-025-26911-3](https://doi.org/10.1038/s41598-025-26911-3).

### Data

No large data are kept in git. There are two distinct sources:

- **Mass spectrometer raw files** (Synapt G2-Si `.raw`, zipped per condition), per-sample peptide tables and the protein search: public in **PRIDE [PXD064472](https://www.ebi.ac.uk/pride/archive/projects/PXD064472)** (doi: [10.6019/PXD064472](https://doi.org/10.6019/PXD064472)); 47 files, 530 GB.
- **Progenesis QI v4.2 analysis projects** (`*.ProgenesisQIPExperiment` and `.Analysis` folders), `.mgf`/`.mzid` searches and `proteins.csv`: on the lab NAS, share `proyecto-romero-proteomics-ipf`, with a verified sha256 manifest; 641 files, 195 GB. These exist only on the NAS; if lost, they can be rebuilt from the PRIDE raw files by repeating the analysis.

See [docs/procedencia-datos-nas-2026-12-09.md](docs/procedencia-datos-nas-2026-12-09.md).

### Related data

- Transcriptomic analysis of the same experimental system: [romero-balderas-hypoxia-ipf-fibroblasts](https://github.com/yalbibalderas/romero-balderas-hypoxia-ipf-fibroblasts)
