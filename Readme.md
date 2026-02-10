# Sistema de Identificación Canina y Generación de Identikits (70 Razas)

Este proyecto presenta un pipeline integral de Visión por Computadora diseñado para la localización, clasificación y reconstrucción visual de mascotas extraviadas. Integra modelos de detección (**YOLOv8**), clasificación experta (**ResNet18**) y generación de imágenes (**Stable Diffusion**).

##  Estructura del Repositorio

Basado en la organización de archivos locales:

* **`TUIA_Computer_Vision_2026.ipynb`**: Notebook principal con el flujo de EDA, entrenamiento y evaluación.
* **`tuia_computer_vision_2026.py`**: Script de despliegue para la interfaz funcional en Gradio.
* **`INFORME_TP_2026.pdf`**: Documentación técnica detallada con resultados y conclusiones.
* **`ANEXO_ETAPA_5.ipynb`**: Documentación técnica específica del módulo de IA Generativa.
* **`modelo_resnet18_perros.pth`**: Pesos del clasificador entrenado con **Mixup Selectivo**.
* **`modelo_custom_cnn_perros.pth`**: Modelo base desarrollado desde cero para análisis comparativo.
* **`resnet18_dogs.onnx` / `.data`**: Clasificador optimizado para alta velocidad en CPU.
* **`yolov8n.onnx`**: Detector de objetos optimizado para producción.
* **`referencia_razas/`**: Catálogo de imágenes para la búsqueda semántica mediante CLIP.

##  Innovaciones Técnicas (Unidad 5)

### 1. Robustez mediante Mixup Selectivo (Lógica Generativa)
Para gestionar el desbalance de las 70 razas, se implementó una **Lógica Generativa Selectiva**. Esta técnica sintetiza nuevas muestras para clases con menos de 100 imágenes mediante interpolación, logrando una **Especificidad del 99.86%** y un **Accuracy del 90%**.

### 2. Generación de Identikits Condicionales
El sistema permite la reconstrucción visual de mascotas mediante un pipeline generativo:
* **Recorte de Rostro:** Extracción automática de la región de interés mediante YOLOv8.
* **Transformación img2img:** Uso de **Stable Diffusion v1.5** para proyectar atributos específicos (texturas, accesorios) sobre la base morfológica detectada.


##  Optimización Industrial (Benchmark CPU)
El sistema garantiza viabilidad en hardware estándar sin necesidad de GPU dedicada:
* **Latencia Original (PyTorch):** 0.114s
* **Latencia Optimizada (ONNX):** **0.070s** (Mejora del **61.6%**).
* **Fidelidad Numérica:** Diferencia máxima de precisión de **2.86e-06** (insignificante).

##  Instalación y Requisitos

Para ejecutar el proyecto y su interfaz, instale las dependencias necesarias:

```bash
pip install ultralytics onnxruntime gradio pandas numpy torch torchvision diffusers transformers accelerate















