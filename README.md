# TAAG Bioresources

Repositorio para almacenar registros curados de microorganismos, fichas HTML bilingües y trazabilidad de fuentes revisadas.

## Propósito

Este repositorio funciona como base de datos liviana y auditable para el cepario/bioresource TAAG. No debe usarse como fuente científica primaria; las fuentes oficiales y certificadas deben quedar registradas en cada ficha.

## Estructura

- `data/records.jsonl`: base append-only con un JSON por búsqueda/registro.
- `data/records.csv`: versión tabular compatible con planillas.
- `data/strains/`: espacio opcional para exportaciones sanitizadas del registro interno de cepas.
- `reports/html/`: fichas HTML bilingües generadas por microorganismo.
- `sources/reviewed_sources.csv`: control de fuentes consultadas, usadas y descartadas.
- `schema/`: esquemas JSON para validar registros.
- `assets/`: recursos visuales, incluido el logo TAAG.

## Regla de privacidad

No subir planillas internas completas del cepario si contienen datos operacionales, privados o sensibles. Preferir exportaciones sanitizadas y versionar solo campos aprobados.
