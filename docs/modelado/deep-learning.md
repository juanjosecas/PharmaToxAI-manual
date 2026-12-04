# Deep learning con PyTorch

**Módulos:** `pharmatoxai.nn_models` y `pharmatoxai.nn_training`. La implementación actual proporciona MLP para regresión y clasificación sobre matrices de descriptores/fingerprints; no asumir que estas redes aprovechan directamente la conectividad de grafos moleculares.

## Entrenamiento de una MLP

~~~python
from pharmatoxai.nn_training import train_nn_regression

artifact = train_nn_regression(
    X_train, y_train,
    hidden_layers=(64, 32),
    dropout=0.2,
    use_batch_norm=True,
    epochs=50,
    batch_size=32,
    learning_rate=1e-3,
    weight_decay=1e-4,
    val_split=0.2,
    early_stopping_patience=8,
    device="cpu",
    random_state=42,
    verbose=False,
)
model = artifact["model"]
print(artifact["training"]["n_epochs_run"])
~~~

El entrenador devuelve `model`, historial y metadatos; conserva además un scaler en `artifact["preprocessing"]["scaler_object"]`. Antes de inferir, consultar qué normalización y tratamiento de NaN aprendió el entrenamiento. **No pasar directamente un DataFrame crudo a la red sin aplicar el mismo preprocesamiento.**

## Clasificación

~~~python
from pharmatoxai.nn_training import train_nn_classification

artifact = train_nn_classification(
    X_train, y_train,
    hidden_layers=(64, 32),
    epochs=50,
    batch_size=32,
    val_split=0.2,
    early_stopping_patience=8,
    device="cpu",
    random_state=42,
    verbose=False,
)
~~~

La arquitectura interna devuelve logits; para obtener probabilidades deben utilizarse herramientas compatibles con la tarea y el preprocesamiento guardado. No aplicar directamente `sigmoid` a logits multiclase como si representaran probabilidades independientes.

## Reproducibilidad y comparación

Registrar semilla, librerías, dispositivo, batch size, epochs, criterio de parada, tamaño de cada partición y curva de pérdida. La semilla controla parte del azar, pero la ejecución GPU puede no ser determinista en todas las operaciones.

Las redes neuronales con pocas muestras moleculares pueden presentar alta varianza. Evaluar contra baselines clásicos con el mismo holdout, evitando elegir el modelo por métricas calculadas durante entrenamiento. Para GPU, consultar [instalación GPU](../introduccion/gpu.md).

**Fuentes:** [nn_models.py](https://github.com/juanjosecas/PharmaToxAI/blob/main/src/pharmatoxai/nn_models.py), [nn_training.py](https://github.com/juanjosecas/PharmaToxAI/blob/main/src/pharmatoxai/nn_training.py).


## Fundamentos de arquitectura y optimización

Una red multicapa aplica transformaciones afines y activaciones sucesivas:

$$
h^{(\ell+1)}=\phi(W^{(\ell)}h^{(\ell)}+b^{(\ell)}),\qquad
\hat y=W^{(L)}h^{(L)}+b^{(L)}
$$

Los parámetros son pesos \(W\) y sesgos \(b\). hidden_layers=(64, 32) configura dos capas ocultas de esas dimensiones; no define directamente el número de moléculas ni de características de entrada.

### Función de pérdida y clasificación

En regresión con error cuadrático:

$$
MSE=\frac{1}{n}\sum_i(y_i-\hat y_i)^2
$$

Para una clasificación con \(C\) clases mutuamente excluyentes, los logits \(z_c\) se convierten en probabilidades mediante softmax:

$$
p_c=\frac{\exp(z_c)}{\sum_{j=1}^{C}\exp(z_j)},\qquad
\mathcal L_{\mathrm{CE}}=-\sum_i\log p_{i,y_i}
$$

La implementación de MLP clasificadora devuelve logits: no aplicar softmax antes de una pérdida como CrossEntropyLoss que ya lo incorpora internamente.

### Regularización y optimizador

Con dropout de tasa \(p\), cada activación se anula estocásticamente con probabilidad \(p\) **durante entrenamiento**; en evaluación la máscara se desactiva. dropout=0.2 no significa eliminar un 20 % fijo de neuronas del modelo final.

El weight decay de AdamW añade contracción desacoplada de parámetros, esquemáticamente:

$$
\theta_{t+1}=(1-\eta\lambda)\theta_t-\eta\,\widehat g_t
$$

donde \(\eta\) es learning_rate y \(\widehat g_t\) resume el paso adaptativo. batch_size determina cuántas observaciones contribuyen a cada gradiente; epochs representa el máximo de pasadas completas por train, no el número garantizado si actúa early stopping.

| Parámetro | Efecto típico | Riesgo |
| --- | --- | --- |
| hidden_layers | Capacidad de representación | Sobreajuste con pocos compuestos |
| dropout | Regularización aleatoria | Subajuste si es excesivo |
| use_batch_norm | Estabilización de activaciones por lote | Comportamiento sensible a batches pequeños |
| learning_rate | Magnitud de actualización | Inestabilidad o convergencia lenta |
| weight_decay | Penalización/contracción | Subajuste si es alto |
| batch_size | Ruido del gradiente y memoria | Lotes pequeños pueden afectar BatchNorm |
| val_split | Porción interna destinada a validación | Debe quedar aislada del ajuste de preprocesamiento |
| early_stopping_patience | Pasadas sin mejora toleradas | Parada prematura o sobreajuste |
| clip_grad_norm | Cota de norma de gradiente | Cambia dinámica de optimización |
| device, use_amp | Hardware y precisión mixta | Diferencias numéricas y reproducibilidad |

### Preprocesamiento de la validación interna

**Implementación corregida:** `train_nn_regression` y `train_nn_classification` separan entrenamiento y validación interna antes de ajustar imputación y `StandardScaler`. Los parámetros de preprocesamiento se aprenden en train y se reutilizan en validación. Las métricas globales del artefacto siguen calculándose sobre las observaciones suministradas al entrenamiento y no sustituyen un test externo.

También las métricas de performance del artefacto se calculan sobre el conjunto proporcionado al entrenador, no sobre un test independiente.

### Modelos pequeños y coste

En datasets moleculares modestos suele haber pocos datos frente al número de parámetros. La comparación con Ridge, RandomForest y boosting debe realizarse bajo el mismo split y con incertidumbre del desempeño, en lugar de atribuir ventaja a la complejidad de la arquitectura.

## Curvas de entrenamiento integradas

El entrenador devuelve un historial de pérdidas. La función `plot_training_history` espera claves como `train_loss` y `val_loss`.

~~~python
import matplotlib.pyplot as plt
from pharmatoxai.visualization import plot_training_history

history = artifact.get("history")
if history and "train_loss" in history:
    fig, axes = plot_training_history(history, metrics=["loss"])
    plt.show()
~~~

Si el historial está guardado en otra clave de la versión instalada, inspeccionar `artifact.keys()` y pasar el diccionario que contenga las series por época. La pérdida de validación interna tiene las limitaciones de preprocesamiento señaladas en este capítulo.

## GNN nativa: comparación con MSE

Con X_train como DataFrame de SMILES curados y y_train alineado, entrenar dos variantes sobre la misma partición de desarrollo:

~~~python
from pharmatoxai.nn_training import train_gnn_regression

baseline = train_gnn_regression(X_train, y_train, epochs=40, random_state=42)
aca = train_gnn_regression(
    X_train, y_train, epochs=40, random_state=42,
    loss="aca", aca_config={"structural": True, "similarity_threshold": 0.8},
    batch_strategy="analogue",
)
~~~

Comparar sobre validación separada antes de elegir una variante; reservar test final. GINE nativa es experimental y solo admite regresión de un target, sin early stopping interno. Véase [pipeline completo](../tutoriales/05-qsar-gnn.md).

## Comparación de backends sobre una partición común

Usar X_train/X_test numéricos y G_train/G_test con SMILES, índices idénticos y mismos targets. Ejemplo de comparación fija, sin tuning sobre test.

~~~python
import pandas as pd
from sklearn.metrics import mean_absolute_error
from pharmatoxai.training import train_qsar_regression
from pharmatoxai.nn_training import train_nn_regression, train_gnn_regression

assert X_train.index.equals(G_train.index)
assert X_test.index.equals(G_test.index)
rf = train_qsar_regression(X_train, y_train, model_type="random_forest",
    tune=False, run_rfe=False, random_state=42, n_jobs=1)["model"]
mlp = train_nn_regression(X_train, y_train, epochs=40, random_state=42)["model"]
gine = train_gnn_regression(G_train, y_train, epochs=40, random_state=42)["model"]
deepchem = train_qsar_regression(G_train, y_train, model_type="dmpnn",
    tune=False, run_rfe=False, random_state=42)["model"]
rows = []
for name, model, X in [("RF", rf, X_test), ("MLP", mlp, X_test),
                       ("GINE", gine, G_test), ("D-MPNN", deepchem, G_test)]:
    rows.append({"model": name, "MAE": mean_absolute_error(y_test, model.predict(X))})
print(pd.DataFrame(rows))
~~~

Instalar backends opcionales en entornos compatibles y registrar fallos por separado. La comparación incluye diferencias de representación y presupuesto de ajuste. La validación interna aleatoria de MLP debe sustituirse por grupos cuando el objetivo sea extrapolación estructural. Verificar interfaces de predicción antes de ejecutar el benchmark completo.
