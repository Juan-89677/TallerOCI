<img width="1919" height="1075" alt="imagen" src="https://github.com/user-attachments/assets/11ead00d-9701-49a0-acb6-0b1fd4def30c" />
<img width="1919" height="1075" alt="imagen" src="https://github.com/user-attachments/assets/cccca055-e643-494c-a265-c9fcf86ad48e" />
# Solucion Taller
### Paso 1:
<img width="1210" height="506" alt="image" src="https://github.com/user-attachments/assets/c9d359f7-63a3-4cf4-9e00-f9404d677f03" />
En esta captura abrí el proyecto en VS Code para revisar sus carpetas y crear el archivo de configuración de la base de datos. En el panel izquierdo comprobé que se descargaron bien la carpeta frontend (con la parte visual de la página), el archivo app.py (el código en Python que conecta con Oracle) y requirements.txt (las librerías necesarias). Además, usé el archivo de ejemplo env.example como guía para crear mi propio archivo .env (que aparece marcado en verde con una U porque Git lo ignora para mantener mis contraseñas seguras). No tuve ningún problema en este paso

### Paso 2:
<img width="1284" height="564" alt="image" src="https://github.com/user-attachments/assets/1c70c78e-7a4f-4fd5-ab7f-982ab46ca27a" />
Aquí entré a mi base de datos en Oracle Cloud para revisar que todo estuviera bien antes de conectarla con Python. Miré que el estado dijera Available y revisé abajo en la parte de Network que no pidiera el wallet (Not required en mTLS) y que la lista de IPs permitidas estuviera activa, para asegurarme de que mi computador sí se pudiera conectar sin bloqueos. Todo estaba bien configurado y no tuve ningún error

### Paso 3:
<img width="1919" height="1079" alt="imagen" src="https://github.com/user-attachments/assets/e2e60eab-89ae-45fe-9536-6882459a36f8" />
abrí la terminal de VS Code para preparar el proyecto y encender el servidor local. Primero creé el entorno virtual .venv e instalé las librerías de requirements.txt (como Flask y oracledb), y después arranqué la aplicación ejecutando app.py. Como se ve en la consola de abajo, el servidor quedó corriendo en el puerto 5000 y empezó a responder bien (con códigos 200 y 201) cuando entré desde el navegador a revisar el estado y a guardar los primeros datos. No tuve ningún fallo y la conexión con Oracle funcionó a la primera

### Paso 4:
<img width="1919" height="1038" alt="imagen" src="https://github.com/user-attachments/assets/ff8c9640-411b-434d-8319-5a7a786daae0" />
Aquí (correspondiente al Paso 4.2) abrí el navegador y entré a http://localhost:5000/api/estado para probar si el servidor en Python realmente lograba conectarse con la base de datos en Oracle Cloud. La página me respondió con {"esquema":"ECORED","estado":"ok"}, lo que confirma que la conexión por TLS quedó bien configurada, que el usuario ECORED entró sin problema y que todo estaba listo para empezar a guardar datos desde la página. No hubo ningún error en este paso

### Paso 5:
<img width="1912" height="1012" alt="imagen" src="https://github.com/user-attachments/assets/22563e51-7f27-4d81-b213-4ded6aac9994" />
 entré a Database Actions > SQL en Oracle Cloud usando el usuario ECORED y ejecuté SELECT * FROM materiales; para revisar directamente en la base de datos si lo que había guardado desde la página web realmente había quedado registrado en la nube. Como se ve en la tabla de resultados de abajo, apareció el registro con ID_MATERIAL = 1, vinculado al ID_EMPRESA = 1 (Reciclar Bogotá), con los 80 kg de Cartón en Bodega principal. Esto me confirmó que la página web y la base de datos en Oracle se estaban comunicando bien y guardando la información relacionada correctamente, sin ningún error

### Paso 6:
<img width="767" height="324" alt="image" src="https://github.com/user-attachments/assets/c0a3ba4e-9be2-447a-a423-cc8fe5515354" />
creé en la carpeta principal del proyecto el archivo dockerfile (sin extensión) con todas las instrucciones para empaquetar la aplicación dentro de Docker. Ahí definí que usara la base ligera python:3.12-slim, creara la carpeta de trabajo /app, instalara las librerías de requirements.txt, copiara el código del backend (app.py) junto con el frontend/, abriera el puerto 5000 y arrancara la aplicación automáticamente con python app.py. Todo quedó bien escrito y sin ningún error

### Paso 7:
<img width="1919" height="1075" alt="imagen" src="https://github.com/user-attachments/assets/4ecec3bb-339e-4cee-aeec-6e6925cf0703" />
abrí la terminal de VS Code con Docker Desktop encendido y ejecuté docker build -t ecored-oracle:v1 . para construir la imagen de mi aplicación a partir del archivo dockerfile. Como se ve en la consola de abajo, se ejecutaron todos los pasos de construcción sin ningún fallo (instalando las librerías y copiando los archivos) y, al comprobar con docker images, confirmé que la imagen ecored-oracle:v1 quedó creada y guardada en mi computador lista para arrancarse

### Paso 8:
<img width="960" height="490" alt="image" src="https://github.com/user-attachments/assets/4be8609e-e0bf-4ad8-a003-49f521b1c26d" />
abrí el navegador y entré a http://localhost:8080 para comprobar que la aplicación web ya estaba respondiendo directamente desde el contenedor Docker. Como se ve en la pantalla, pude iniciar sesión con el acceso simulado (juancarlospadilla67) y cargar la interfaz principal con los módulos de Empresas y Materiales, confirmando que el redireccionamiento del puerto 8080 local al 5000 del contenedor y la conexión con Oracle Cloud funcionaron sin ningún error.

