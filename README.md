# ♻️ Recycle Project AI

Sistema inteligente de clasificación de residuos mediante visión computacional. El proyecto utiliza YOLOv8 para detectar objetos en imágenes y un módulo de clasificación para asociarlos con materiales reciclables como plástico, metal, vidrio o cartón.

## 🎯 Objetivo

Desarrollar una aplicación de inteligencia artificial que apoye la correcta separación de residuos, integrando detección de objetos, microservicios, comunicación gRPC y gestión del ciclo de vida del modelo mediante MLflow.

## 🧠 Funcionamiento general

1. El usuario carga una imagen desde la interfaz web.
2. El servicio de aplicación envía la imagen al servicio de inferencia mediante gRPC.
3. El servicio de inferencia ejecuta YOLOv8 sobre la imagen.
4. Las clases detectadas se clasifican según su posible material reciclable.
5. La aplicación muestra los resultados al usuario.

## 🏗️ Arquitectura

```text
Usuario
  │
  ▼
app_service - Streamlit
  │ gRPC
  ▼
inference_service - YOLOv8
  │
  ▼
material_classifier
```

## 🛠️ Tecnologías utilizadas

- Python
- YOLOv8 / Ultralytics
- PyTorch
- Streamlit
- gRPC
- MLflow
- OpenCV
- Pillow
- Docker
- pytest

## 📁 Estructura del proyecto

```text
recycle-project-ai/
├── app_service/              # Interfaz Streamlit y cliente gRPC
├── inference_service/        # Servidor gRPC e inferencia YOLOv8
├── proto/                    # Definiciones y archivos generados de gRPC
├── notebooks/                # Registro del modelo en MLflow
├── tests/                    # Pruebas unitarias
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

## 🚀 Ejecución local

```bash
git clone https://github.com/Julianlopez2001/recycle-project-ai.git
cd recycle-project-ai
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

En una terminal, iniciar el servicio de inferencia:

```bash
python inference_service/server.py
```

En otra terminal, iniciar la interfaz:

```bash
streamlit run app_service/app.py
```

## 🐳 Ejecución con Docker

```bash
docker compose up --build
```

Luego abrir:

```text
http://localhost:8501
```

## 🧪 Pruebas

```bash
pytest tests/
```

## 📊 Modelo

El sistema utiliza **YOLOv8n**, modelo liviano de la familia YOLOv8, preentrenado sobre COCO. Sobre sus detecciones se aplica una capa de reglas para mapear objetos cotidianos a categorías de materiales reciclables.

## 📌 Estado del proyecto

Proyecto académico enfocado en demostrar la integración de modelos de visión computacional dentro de una arquitectura de microservicios con buenas prácticas de ingeniería de software.

## 👨‍💻 Autor

**Julián David López Ramos**  
Ingeniero Mecatrónico | Especialista en Inteligencia Artificial  
GitHub: [Julianlopez2001](https://github.com/Julianlopez2001)
