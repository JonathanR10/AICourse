# Proyectos de Inteligencia Artificial

Coleccion de cuadernos desarrollados durante el diplomado en inteligencia artificial.
Los ejercicios abarcan clasificacion tradicional, redes neuronales, aprendizaje por
refuerzo, procesamiento de lenguaje natural y vision por computadora.

## Proyecto destacado

### Clasificacion de flores con Oxford Flowers 102

> [Abrir el proyecto final](IACourse/6.-%20Version_Final_Proyecto_Final_Visión_Flores.ipynb)

El notebook [6.- Version_Final_Proyecto_Final_Vision_Flores.ipynb](IACourse/6.-%20Version_Final_Proyecto_Final_Visión_Flores.ipynb)
clasifica imagenes de flores entre 102 categorias utilizando transferencia de
conocimiento.

#### Dataset

- Dataset: `oxford_flowers102`, obtenido con TensorFlow Datasets.
- Divisiones utilizadas: entrenamiento, validacion y prueba.
- Preprocesamiento: ajuste de tamano y transformacion propia de cada modelo.
- Objetivo: detectar la clase correcta de una imagen de flor.

#### Modelos comparados

| Modelo | Extraccion de caracteristicas | Tamano de entrada | Vector generado |
|---|---:|---:|---:|
| ResNet50V2 | Pesos de ImageNet, congelado | 224 x 224 | 2048 |
| VGG19 | Pesos de ImageNet, congelado | 224 x 224 | 4096 |
| Xception | Pesos de ImageNet, congelado | 299 x 299 | 2048 |

Los tres clasificadores utilizan como cabezal una red densa con:

- Capa de 512 neuronas con ReLU.
- Dropout de 0.5.
- Capa de 256 neuronas con ReLU.
- Capa softmax de 102 clases.
- Adam y entropia cruzada categorica durante 25 epochs.

El cuaderno tambien incluye funciones para extraer caracteristicas, crear los
datasets, entrenar y evaluar cada clasificador, guardar los modelos y cargar un
pipeline completo para realizar predicciones.

## Otros cuadernos

| Archivo | Tema |
|---|---|
| [1.- Diplomado_clasificacion_proyecto.ipynb](IACourse/1.-%20Diplomado_clasificacion_proyecto.ipynb) | Clasificacion con Heart Failure Prediction: EDA, hold-out, k-fold y modelos supervisados |
| [2.- DiplomadoIA_Tarea_red_vanilla_FMNIST_TF2.ipynb](IACourse/2.-%20DiplomadoIA_Tarea_red_vanilla_FMNIST_TF2.ipynb) | Clasificador vanilla de Fashion MNIST con TensorFlow |
| [3.- Tarea_EMNIST_Diplomado.ipynb](IACourse/3.-%20Tarea_EMNIST_Diplomado.ipynb) | Clasificacion de caracteres alfabéticos con EMNIST |
| [4.- AtariDonkeyKong_ReinforceLearning.ipynb](IACourse/4.-%20AtariDonkeyKong_ReinforceLearning.ipynb) | Aprendizaje por refuerzo aplicado al entorno Atari Donkey Kong |
| [5.- NLP_clasico - Spam detector.ipynb](IACourse/5.-%20NLP_clásico%20-%20Spam%20detector.ipynb) | Clasificacion clasica de mensajes de spam con NLP |

## Tecnologias

- Python
- TensorFlow y Keras
- TensorFlow Datasets
- NumPy
- OpenCV
- scikit-learn
- pandas y matplotlib
- tqdm

## Ejecucion

Los cuadernos estan preparados especialmente para Google Colaboratory. Para
ejecutar el proyecto destacado:

1. Abrir [6.- Version_Final_Proyecto_Final_Visión_Flores.ipynb](IACourse/6.-%20Version_Final_Proyecto_Final_Visión_Flores.ipynb).
2. Seleccionar un entorno de ejecucion con GPU.
3. Ejecutar las celdas desde el inicio.
4. Descargar TensorFlow Datasets cuando se solicite y esperar la construccion
   de las caracteristicas de los tres modelos.

Para trabajar fuera de Colab puede ser necesario adaptar `cv2_imshow` por
las funciones de visualizacion disponibles en el entorno.
