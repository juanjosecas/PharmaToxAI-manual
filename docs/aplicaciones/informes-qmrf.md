# Informes QSAR y QMRF

**Módulo:** `pharmatoxai.generate_qmrf`. El objetivo es reunir metadatos, definición del endpoint, algoritmo, datos, validación, dominio de aplicabilidad e interpretación en un registro auditable.

## Metadatos mínimos

~~~python
from pharmatoxai.generate_qmrf import build_qmrf_metadata, export_qmrf

meta = build_qmrf_metadata(
    model_name="QSAR experimental",
    authors=["Equipo de investigación"],
    endpoint="Actividad (unidad definida)",
)
export_qmrf({"metadata": meta}, "outputs/report_metadata.json")
~~~

El ejemplo crea solamente **metadatos**; no debe presentarse como un informe QMRF completo.

## Compilar un informe a partir del experimento

~~~python
from pharmatoxai.generate_qmrf import generate_qmrf_report, export_qmrf

report = generate_qmrf_report(
    model=model,
    X_train=X_train, y_train=y_train,
    X_test=X_test, y_test=y_test,
    y_pred=model.predict(X_test),
    train_idx=train_idx, test_idx=test_idx,
    model_name="QSAR modelo 01",
    endpoint="Activity (unidad documentada)",
    task_type="regression",
    extra={"source_commit": "REEMPLAZAR_CON_COMMIT_REAL"},
)
export_qmrf(report, "outputs/qmrf.json")
~~~

`generate_qmrf_report` también admite resumen de datos, SHAP y dominio de aplicabilidad. Desde la revisión a5d4a3e, `oecd_principles` contiene estados `missing_evidence` o `review_required` y campos faltantes por criterio. La presencia de evidencia no certifica cumplimiento científico o regulatorio.

## Completar manualmente

Registrar protocolo y calidad de las mediciones, unidad, tratamiento de replicados, criterios de curación, train/test split, representaciones moleculares, algoritmo y parámetros, evaluación interna y externa, incertidumbre, AD y explicación mecanística cuando sea defendible.

Para documentación en Word existe `generate_word_report`; necesita `python-docx` y una estructura de datos compatible. No confundir el generador de JSON con un validador automático OECD.

**Fuentes:** [generate_qmrf.py](https://github.com/juanjosecas/PharmaToxAI/blob/main/src/pharmatoxai/generate_qmrf.py) y [documentación QMRF](https://github.com/juanjosecas/PharmaToxAI/blob/main/docs/OECD_QSAR_REPORTS.md).

## Ejemplo: inspección de evidencia faltante

~~~python
from pharmatoxai.reporting_evidence import assess_evidence

for principle, item in assess_evidence(report).items():
    print(principle, item["status"], item["missing"])
~~~

El argumento evidence de generate_qmrf_report permite aportar referencias verificables. ad_artifacts y ad_thresholds deben suministrarse juntos si se reutiliza AD persistido. Véase [QPRF, QRRF y exportación](../tutoriales/08-evidencia-regulatoria.md).
