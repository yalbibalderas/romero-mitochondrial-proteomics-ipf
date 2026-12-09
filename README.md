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

Los datos crudos de proteómica (195 GB, experimentos de Progenesis QI de 2023) no están en git. Viven en el NAS del laboratorio, share `proyecto-romero-proteomics-ipf` (en el servidor: `/vol/vol3/qnap/proyecto-romero-proteomics-ipf_nas/raw/Proteomics/`), con manifiesto sha256 verificado. Detalle: [docs/procedencia-datos-nas-2026-12-09.md](docs/procedencia-datos-nas-2026-12-09.md).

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

Raw proteomics data (195 GB, Progenesis QI experiments from 2023) are not in git. They are stored on the lab NAS, share `proyecto-romero-proteomics-ipf`, with a verified sha256 manifest. See [docs/procedencia-datos-nas-2026-12-09.md](docs/procedencia-datos-nas-2026-12-09.md).

### Related data

- Transcriptomic analysis of the same experimental system: [romero-balderas-hypoxia-ipf-fibroblasts](https://github.com/yalbibalderas/romero-balderas-hypoxia-ipf-fibroblasts)
