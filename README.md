# Numen Vision

Desarrollé Numen Vision para NUMEN SpA con el fin de detectar actividad localmente en hardware perimetral y enviar alertas para eventos seleccionados. Optimicé un modelo de detección para cámaras con vista cenital e integré la detección, el procesamiento de eventos y un panel de control.

La validación incluyó una prueba en banco con reproducción de video y pruebas posteriores con una cámara física en una instalación residencial de prueba. Utilicé esas pruebas para revisar las detecciones y el comportamiento de las alertas.

## Stack tecnológico

- **Visión por computador:** fine-tuning de modelos de detección, OpenCV, NumPy y seguimiento de objetos con ByteTrack.
- **Inferencia en el dispositivo:** ONNX Runtime, RKNN y aceleración por NPU Rockchip.
- **Video y cámaras IP:** FFmpeg, go2rtc, RTSP, ONVIF y WebRTC.
- **Backend y datos:** Python, FastAPI, APIs REST y SQLite.
- **Panel web:** HTML, CSS, JavaScript y aplicación web progresiva (PWA).
- **Infraestructura y alertas:** Linux, systemd, Caddy, Google Cloud Compute Engine y Telegram Bot API.
- **Validación y herramientas de desarrollo:** pruebas automatizadas, GitHub Actions y Docker para validación y preparación de modelos.
