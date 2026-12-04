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

## Métricas específicas de activity cliffs

Ejemplo independiente de la API ACA: definir pares exclusivamente por estructura y actividad experimental del test, con umbrales fijados antes de evaluar. Para pIC50, una diferencia de 1 equivale a un factor diez en IC50.

~~~python
import numpy as np
from rdkit import Chem, DataStructs
from rdkit.Chem import rdFingerprintGenerator

gen = rdFingerprintGenerator.GetMorganGenerator(radius=2, fpSize=2048)
fps = [gen.GetFingerprint(Chem.MolFromSmiles(s)) for s in X_test.SMILES]
y = np.asarray(y_test).ravel()
pred = np.asarray(model.predict(X_test)).ravel()
pairs = []
for i in range(1, len(fps)):
    sims = DataStructs.BulkTanimotoSimilarity(fps[i], fps[:i])
    for j, sim in enumerate(sims):
        if sim >= 0.8 and abs(y[i]-y[j]) >= 1.0:
            pairs.append((i, j))
if pairs:
    i, j = np.asarray(pairs).T
    members = np.unique(np.r_[i, j])
    print("N pares:", len(i), "N moléculas:", len(members))
    print("RMSE cliff:", np.sqrt(np.mean((pred[members]-y[members])**2)))
    print("MAE diferencia:", np.mean(abs((pred[i]-pred[j])-(y[i]-y[j]))))
    print("Concordancia dirección:", np.mean(np.sign(pred[i]-pred[j]) == np.sign(y[i]-y[j])))
else:
    print("Sin pares elegibles: métricas indefinidas")
~~~

Usar SMILES válidos y targets finitos. Coste cuadrático; limitar a datasets pequeños o implementar búsqueda de vecinos. Los pares comparten moléculas y no son independientes. No ajustar los umbrales mirando las métricas de test.

## Visualización de interpretabilidad latente

~~~python
import shap
import matplotlib.pyplot as plt
latent_shap = explain_with_shap(model, X_train, X_test)
shap.plots.bar(latent_shap, max_display=15, show=False)
plt.tight_layout()
plt.show()
~~~

Las barras representan dimensiones aprendidas, no fragmentos químicos. Para atribución atómica, inspeccionar la estructura devuelta por explain_atoms antes de mapear valores a índices RDKit:

~~~python
from rdkit.Chem import Draw
from rdkit import Chem
s = X_test.SMILES.iloc[0]
explanation = model.explain_atoms(s)
print(explanation)
mol = Chem.MolFromSmiles(s)
for atom in mol.GetAtoms():
    atom.SetProp("atomNote", str(atom.GetIdx()))
Draw.MolToImage(mol, size=(500, 350)).save("atom_indices.png")
~~~

Verificar correspondencia entre índices del grafo y molécula dibujada; la imagen muestra índices, no atribuciones. Registrar baseline y error de completitud.
