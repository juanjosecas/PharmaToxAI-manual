# QSAR con grafos moleculares (PyG)

Estado: experimental. Referencia: [código y workflow original](https://github.com/juanjosecas/PharmaToxAI/blob/a5d4a3ecc6abb9a5aca6e62958e14054c306acfa/docs/pyg_integration.md), versión de desarrollo 0.4.0a1.

## Instalación reproducible

```bash
git clone https://github.com/juanjosecas/PharmaToxAI.git
cd PharmaToxAI
git checkout a5d4a3ecc6abb9a5aca6e62958e14054c306acfa
python -m pip install -e '.[pyg]'
python -c "import torch, torch_geometric; print(torch.__version__, torch_geometric.__version__, torch.cuda.is_available())"
```

Python >= 3.11. El extra pyg declara torch-geometric >= 2.5; registrar las versiones efectivamente instaladas.

## Entrenamiento y evaluación

Reutilizar la curación del [tutorial 02](02-preparacion-molecular.md) y la partición externa del [tutorial 03](03-modelado-validacion.md). Conservar los SMILES curados y los identificadores originales. X_train y X_test son DataFrames con columna SMILES, y los targets correspondientes deben estar alineados. Excluir duplicados químicos entre particiones y reservar el test para evaluación final.

```python
from pharmatoxai.nn_training import train_gnn_regression
from pharmatoxai.evaluation import evaluate_model, explain_with_shap
from pharmatoxai.model_persistence import save_model, load_model
from pharmatoxai.inference import batch_predict

result = train_gnn_regression(X_train, y_train, epochs=40, random_state=42)
model = result["model"]
metrics = evaluate_model(model, X_test, y_test)
model.fit_ad(X_train, n_components=0.95)
flags = model.predict_ad(X_test)
latent_shap = explain_with_shap(model, X_train, X_test)
atom_explanation = model.explain_atoms(X_test["SMILES"].iloc[0])
save_model(model, X_train, X_test, y_train, y_test,
           model_name="gine", metrics=metrics, ad_flags=flags)
loaded = load_model("saved_models/gine", load_ad_info=True)
predictions = batch_predict("saved_models/gine", [X_test])
```

GINE emplea 44 características nodales y 14 de enlace, enlaces bidireccionales, mean pooling y una cabeza lineal. No requiere escalado externo de descriptores. MSE es la pérdida predeterminada.

## Activity cliffs

Como variante experimental, entrenar con:

```python
result_aca = train_gnn_regression(
    X_train, y_train, loss="aca",
    aca_config={"structural": True, "similarity_threshold": 0.8},
    batch_strategy="analogue", epochs=40, random_state=42,
)
```

Comparar contra MSE usando idénticas particiones y semillas. El umbral 0.8 es ilustrativo; seleccionar hiperparámetros exclusivamente con datos de desarrollo. Evaluar errores globales y en pares de análogos con diferencias de actividad definidas para el endpoint.

## AD, interpretación y persistencia

- Ajustar el AD exclusivamente con embeddings de las filas usadas para entrenar. No equivale a AD químico ni a incertidumbre calibrada.
- SHAP devuelve un objeto shap.Explanation sobre dimensiones latentes de la cabeza lineal.
- Integrated Gradients atribuye contribuciones con baseline de características cero y topología fija; registrar el error de completitud. No demuestra causalidad química.
- Guardado joblib con pesos CPU; cargar únicamente artefactos confiables y versiones compatibles. Comparar predicciones antes y después de cargar.
- Alternativa de integración: train_qsar_regression con model_type="pyg_gine", tune=False, run_rfe=False y estimator_kwargs.

## Limitaciones

Regresión de un target, épocas fijas, validación externa. Sin clasificación, early stopping interno, tuning integrado, descriptores híbridos, AD químico ni ONNX. Los ejemplos se contrastaron con la documentación fuente; su ejecución y los tests PyG quedan pendientes.
