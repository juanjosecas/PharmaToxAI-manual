# Evidencia regulatoria: QMRF, QPRF y QRRF

Referencia: [reporting_evidence.py](https://github.com/juanjosecas/PharmaToxAI/blob/a5d4a3ecc6abb9a5aca6e62958e14054c306acfa/src/pharmatoxai/reporting_evidence.py). Versión de desarrollo 0.4.0a1; utilizar la instalación fijada en el [tutorial 05](05-qsar-gnn.md).

## Auditoría del modelo

Continuar desde el QMRF del [tutorial 04](04-persistencia-inferencia-qmrf.md). El nuevo generador admite evidence, ad_artifacts y ad_thresholds. Los dos últimos deben proporcionarse juntos. Para modelos de grafos puede utilizar el AD persistido sobre embeddings.

El diccionario evidence debe contener evidencia verificable, no declaraciones genéricas:

| Principio | Campos |
| --- | --- |
| R01 Endpoint | endpoint_units, experimental_protocol, context_of_use |
| R02 Algoritmo | algorithm_description, preprocessing, software_versions |
| R03 AD | ad_reference, ad_justification |
| R04 Validación | split_strategy, independence_evidence, robustness |
| R05 Interpretación | mechanistic_evidence |

```python
import json
from pathlib import Path
from pharmatoxai.reporting_evidence import assess_evidence, artifact_manifest
from pharmatoxai.generate_qmrf import export_qmrf

report = json.loads(Path("qmrf_report.json").read_text(encoding="utf-8"))
report["oecd_principles"] = assess_evidence(report)
export_qmrf(report, "qmrf_auditado.json")
print(report["oecd_principles"])
```

Adaptar la ruta al artefacto del tutorial anterior. Los estados son missing_evidence y review_required; ninguno certifica aceptación. El generador registra solapamiento y duplicados de identificadores, pero eso no sustituye la auditoría de duplicados químicos ni independencia experimental.

## Predicciones individuales e integración

Ejemplo sintético de formato, sin significado toxicológico:

```python
from pharmatoxai.reporting_evidence import generate_qprf_report, generate_qrrf_report
from pharmatoxai.generate_qmrf import export_qmrf, convert_qmrf_to_doc

common = dict(substance_id="demo-001", smiles="CCO",
              endpoint="Endpoint sintético", units="u.a.",
              context_of_use="Demostración de formato")
p1 = generate_qprf_report(model_id="A", qmrf_reference="A.json",
                          prediction=1.2, **common)
p2 = generate_qprf_report(model_id="B", qmrf_reference="B.json",
                          prediction=1.5, **common)
combined = generate_qrrf_report([p1, p2])
export_qmrf(p1, "qprf_A.json")
export_qmrf(p2, "qprf_B.json")
export_qmrf(combined, "qrrf.json")
convert_qmrf_to_doc("qrrf.json", ["qrrf.docx", "qrrf.txt"])
```

En este ejemplo las referencias son ilustrativas y faltan AD, incertidumbre, análogos y revisión experta. No se calcula un resultado integrado: el usuario debe justificar integration_method, integrated_result y justification. QRRF exige al menos dos QPRF con sustancia, endpoint, unidades y contexto coincidentes. Verificar además identidad estructural y procedencia de cada modelo: la función no demuestra independencia ni concordancia científica.

## Manifiesto de artefactos

```python
manifest = artifact_manifest("saved_models/gine")
Path("manifest.json").write_text(
    json.dumps(manifest, indent=2, ensure_ascii=False), encoding="utf-8"
)
```

Adaptar el directorio al modelo guardado. El manifiesto registra ruta, tamaño y SHA-256 sin deserializar modelos. Guardarlo fuera del directorio inventariado. Un hash permite comprobar integridad, no autenticidad ni validez científica.

## Exportación y limitaciones

JSON estricto, DOCX y TXT; instalar el extra reports si se necesita python-docx. Los valores no finitos se representan como null. El AD de distancia distingue filas no evaluadas y fuera del dominio. La interpretación latente no es evidencia mecanística. Los formatos generados son informes internos de apoyo, no formularios oficiales certificados. Ejemplos contrastados estáticamente con el código; ejecución pendiente.
