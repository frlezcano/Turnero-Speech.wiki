## Wiki de Turnero-Speech, bienvenido: Guía de Instalación

### Requisitos Previos

* **Python:** Asegúrate de tener instalado Python en tu sistema. Recomendamos utilizar `pyenv` para gestionar múltiples versiones de Python.
* **pyenv:** Un gestor de versiones de Python que facilita la instalación y el uso de diferentes versiones.
* **poetry:** Un gestor de dependencias de Python que simplifica la creación y gestión de entornos virtuales.

### Clonación del Repositorio y Configuración del Entorno

1. **Clonar el repositorio:**
   ```bash
   git clone git@github.com:frlezcano/Turnero-Speech.git Turnero-Speech
   cd Turnero-Speech

2. **Verificar versiones de Python:**
   ```Bash
   venv versions

   Si no encuentras la versión 3.12, instálala:
   ```Bash
   venv install 3.12

3. **Seleccionar la versión de Python:**
   ```Bash
   poetry env use 3.12

4. **Activar el entorno virtual:**
   ```Bash
   poetry shell

5. **Instalar las dependencias:**
   ```Bash
   poetry install

   **Las dependencias y sus versiones se detallan en 
   ```Bash
   /Turnero-Speech/pyproject.toml

### Reproducción de Audio (FFmpeg)

Para reproducir el audio generado, necesitarás FFmpeg.

* **macOS:**
   ```bash
   brew install ffmpeg

* **GNU/Linux:**
   ```bash
   sudo apt install ffmpeg

* **windows:**
   Consulta la documentación oficial de FFmpeg para obtener instrucciones específicas, si no te da la pantalla azul XD


