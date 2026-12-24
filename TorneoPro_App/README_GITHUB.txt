GUIA PARA GENERAR EL APK DESDE TU CELULAR

1. En el navegador del celular entra a github.com e inicia sesion.
2. Pulsa + y elige New repository.
3. Nombre: TorneoPro. Marca Private (opcional) y pulsa Create repository.
4. Entra al repositorio y usa Add file > Upload files.
5. Descomprime este ZIP primero. Sube TODO el contenido de la carpeta TorneoPro_App al repositorio, conservando las carpetas. Deben quedar android/, web/, .github/ y README.txt en la raiz.
   Consejo: si la web de GitHub movil no te deja subir carpetas completas, activa "Sitio para ordenador" en el menu del navegador.
6. Pulsa Commit changes.
7. Abre la pestaña Actions del repositorio. Si pregunta si quieres habilitar workflows, confirma.
8. En el flujo "Build TorneoPro APK", pulsa Run workflow > Run workflow.
9. Espera a que termine en verde. Abre esa ejecucion, baja a Artifacts y descarga TorneoPro-APK.
10. Descomprime el archivo descargado y abre app-debug.apk para instalarlo. Android puede pedir permiso para instalar apps desde el navegador/gestor de archivos.

Si falla, abre el registro de la ejecucion (Build TorneoPro APK) y comparte una captura del error.

NOTA: La APK de depuracion sirve para instalar y probar. Para publicar en Play Store se necesita una version firmada y cumplir los requisitos vigentes de Google Play.
