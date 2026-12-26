# marketing-setup

Herramientas instaladas en la carpeta `marketing`, sin videos ni material.
Requisitos: Git, Node 22, Python 3.11 y FFmpeg.

1. Restaurar las skills de `skills-lock.json` (`reel-editor` ya viene en el repo):

       npx -y skills install

2. OpenMontage, en la misma versión que la otra PC:

       git clone https://github.com/calesthio/OpenMontage tools/OpenMontage
       cd tools/OpenMontage
       git checkout ba0f204eabf9e9e7ecbc7ad2f14a0c4988e39745

   Crear un entorno `.venv` con Python 3.11, instalar `requirements.txt` y `piper-tts`,
   correr `npm install` en `remotion-composer` y copiar `.env.example` a `.env`.
