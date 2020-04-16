
Anaconda es una instalación de Python que ya trae preinstalado todos los paquetes necesarios para tu labor en la Ciencia de Datos, tiene más de 1400 paquetes. Nos permite configurar ambientes virtuales para poder utilizar diferentes versiones de nuestros paquetes.

conda --version para conocer la versión y saber que lo tenemos instalado
conda --help nos da todos los comandos que podemos usar.
conda list nos lista todos los paquetes que Anaconda instaló.

Una buena práctica es generar un ambiente virtual por cada proyecto, los ambientes virtuales nos permiten generar varios proyectos con diferentes versiones de la librería sin generarnos errores de compatibilidad. Tradicionalmente en Python se utiliza virtualenv

conda create --name [nombre-del-proyecto] [librerías-a-usar]
conda create --name nombre_ambiente beautifulsoup4 requests numpy pandas matplotlib yaml
Para activar source activate nombre_ambiente
Para salir source deactivate

conda env list nos muestra los ambientes virtuales que tenemos
conda remove --name [nombre-del-proyecto] --all para eliminar nuestro entorno virtual con todos nuestros paquetes

