# Numen Vision

[Español](#español) | [English](#english)

## Español

Desarrollé Numen Vision para NUMEN SpA con el fin de detectar actividad localmente en hardware perimetral y enviar alertas para eventos seleccionados. Optimicé un modelo de detección para cámaras con vista cenital e integré la detección, el procesamiento de eventos y un panel de control.

El sistema está diseñado para atender a varios clientes y gestionar sus instalaciones desde una plataforma centralizada, con monitoreo y soporte remoto. Combina procesamiento local de video con servicios en la nube, siguiendo un modelo SaaS para la gestión del servicio.

La validación incluyó una prueba en banco con reproducción de video y pruebas posteriores con una cámara física en una instalación residencial de prueba. Utilicé esas pruebas para revisar las detecciones y el comportamiento de las alertas.

### Stack tecnológico

- **Visión por computador:** fine-tuning de modelos de detección, OpenCV, NumPy y seguimiento de objetos con ByteTrack.
- **Inferencia en el dispositivo:** ONNX Runtime, RKNN y aceleración por NPU Rockchip.
- **Video y cámaras IP:** FFmpeg, go2rtc, RTSP, ONVIF y WebRTC.
- **Backend y datos:** Python, FastAPI, APIs REST y SQLite.
- **Panel web:** HTML, CSS, JavaScript y aplicación web progresiva (PWA).
- **Infraestructura y alertas:** Linux, systemd, Caddy, Google Cloud Compute Engine y Telegram Bot API.
- **Validación y herramientas de desarrollo:** pruebas automatizadas, GitHub Actions y Docker para validación y preparación de modelos.

## English

I developed Numen Vision for NUMEN SpA to detect activity locally on edge hardware and send alerts for selected events. I fine-tuned an object detection model for overhead camera views and integrated detection, event processing, and a dashboard.

The system is designed to serve multiple customers and manage their installations from a central platform with remote monitoring and support. It combines local video processing with cloud services in a SaaS-style service model.

Validation included a bench test with replayed video and later tests with a physical camera in a residential test environment. I used these tests to review detections and alert behavior.

### Technology stack

- **Computer vision:** object detection model fine-tuning, OpenCV, NumPy, and object tracking with ByteTrack.
- **On-device inference:** ONNX Runtime, RKNN, and Rockchip NPU acceleration.
- **Video and IP cameras:** FFmpeg, go2rtc, RTSP, ONVIF, and WebRTC.
- **Backend and data:** Python, FastAPI, REST APIs, and SQLite.
- **Web dashboard:** HTML, CSS, JavaScript, and a progressive web app (PWA).
- **Infrastructure and alerts:** Linux, systemd, Caddy, Google Cloud Compute Engine, and the Telegram Bot API.
- **Validation and development tooling:** automated tests, GitHub Actions, and Docker for validation and model preparation.
