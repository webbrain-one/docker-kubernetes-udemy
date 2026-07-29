<b>Resumen:</b> Este proyecto contiene notas útiles para comprender los conceptos básicos de Docker. Consulta el repositorio multi-docker-dockerhub-ci para ver las notas relacionadas con Kubernetes y la integración completa con Docker.

### Tabla de contenidos

|No| nombre de la carpeta      | Descripción del contenido |
|--|:--------------------------|:--------------------|
|1 | previous-to-docker-react  | Archivos que demuestran cómo añadir una imagen de docker sencilla y cómo ejecutarla (carpetas hello-world y redis-image) y cómo crear un docker file y construir su contexto (carpetas simpleweb y visits).|
|2 | archivos sin carpeta      | El conjunto de archivos que están en la carpeta principal se utilizaron para mostrar cómo automatizar el proceso de subir imágenes de docker a Docker Hub a través de Travis y luego obtener las copias actualizadas en una aplicación.|
|3 | complex-react-app         | Aplicación funcional que utiliza Docker hub como referencia para obtener las imágenes actualizadas de Docker hub y que los cambios se reflejen inmediatamente en la aplicación. Además, se inician múltiples servicios como un servidor express, una base de datos postgres, un servidor redis y un worker.|
|4 | Notas de referencia         | Comandos útiles que debes conocer en Docker.|

### 1. previous-to-docker-react 

#### simpleweb

<b>simpleweb</b> muestra cómo construir un archivo docker y luego cómo ejecutarlo con `docker build .`. Una vez construida la imagen de docker, puedes etiquetarla con `docker build -t previous-docker-react/simpleweb:latest . ` donde previous-to-docker es como un <i>id</i>, <i>simpleweb</i> es el nombre del proyecto y <i>:latest</i> es la versión. Recuerda que lo que realizan los comandos anteriores es instalar las dependencias del archivo package.json, el cual contiene la dependencia de express y un script para ejecutar el archivo index.js. Para convertir esto en un contenedor de Docker, debes ejecutar `docker run -p 8080:8080 previous-to-docker/simpleweb` y entonces verás esta aplicación mapeada en el puerto 8080. 

<b>visits</b> muestra cómo construir un archivo <i>docker-compose</i> que indica los <i>múltiples servicios</i> que se van a establecer. En mi archivo docker-compose.yml indiqué establecer un servidor redis y lanzar una aplicación de node en puertos específicos. Para inicializar los múltiples servicios en contenedores docker al mismo tiempo, debes ejecutar `docker-compose up --build` para construir la imagen y ejecutarla simultáneamente. Si solo necesitas ejecutar los múltiples servicios sin reconstruir la imagen, puedes usar `docker-compose up` para inicializar todos los servicios. Nota que en esta carpeta configuré las políticas de reinicio (ver imagen adjunta). 

### 2. archivos sin carpeta

Los archivos sin carpeta se utilizan para indicar a Travis que se conecte automáticamente a Github y luego construya las imágenes especificadas en el Dockerfile (recuerda que Dockerfile.dev se utiliza para el servidor de Desarrollo y Dockerfile sin extensión se utiliza para el servidor de producción). Los archivos Docker tienen un proceso de múltiples pasos; es decir, nuestro archivo docker inicia node y nginx, para que node pueda inicializar React y nginx pueda manejar las solicitudes del navegador y, a su vez, entregar los archivos .jsx correspondientes de React.

Fases múltiples del Dockerfile

<b>Fase de construcción (Build phase)</b>
1. node:alpine obtiene todos los archivos necesarios para instalar las dependencias.
2. copiado del archivo package.json.
3. instalación de dependencias.
4. ejecución de `npm run build`.

<b>Fase de ejecución (Run phase)</b>
1. Uso de nginx.
2. Copia del resultado de `npm run build`.
3. inicio de nginx.

Cada vez que este repositorio se actualiza, Travis obtiene automáticamente este código más reciente y reconstruye las imágenes. 

Para ejecutar este contenedor, ejecutas `docker-compose up` y si has realizado algún cambio en el Dockerfile, no olvides aplicar los cambios y ejecutar la imagen con `docker-compose up --build`.

### 3. complex-react-app

Esta aplicación es una aplicación multi-contenedor porque tiene varias imágenes que se inician como contenedores. Cada imagen tiene su propio Dockerfile porque necesitamos configurar las dependencias para el servidor nginx, el servidor node, la aplicación React (carpeta client) y el worker. 

El archivo docker-compose.yml organiza toda la configuración para la aplicación multi-contenedor. Consulta el código de estos archivos para más referencias.

Hay algunos archivos llamados default.conf que se utilizan para que nginx quede completamente configurado. Consulta el código de estos archivos para más referencias.

El archivo .travis se utiliza para conectar Travis con Github para que podamos obtener el código más reciente, luego las imágenes se reconstruyen y se suben a Dockerhub y, opcionalmente, podemos subir estas imágenes más recientes a una instancia de AWS (esta última opción está comentada en el archivo .travis). Consulta los diagramas para tener una visión completa de cómo interactúan estos servicios entre sí. 

Para comenzar a utilizar el conjunto de contenedores para este set de imágenes multi-docker, simplemente ejecuta `docker-compose up` para inicializar el contenedor y si realizas algún cambio en las imágenes, no olvides reconstruirlas con `docker-compose up --build`. 


### 4. Notas de referencia

#### ¿Qué es Docker?

Docker es una plataforma o ecosistema para crear y ejecutar contenedores. 

#### ¿Qué es un contenedor? 

Docker trabaja con imágenes, que son archivos que contienen todas las dependencias y archivos de configuración para ejecutar un programa. <b>Cuando una imagen se está ejecutando o cuando se instancia, decimos que tenemos un contenedor</b>. Los contenedores tienen su propia configuración aislada de hardware; es decir, el hardware de tu computadora no está relacionado con el hardware de la imagen. 

#### ¿Por qué usar Docker?

Docker simplifica la instalación y ejecución de software sin preocuparse por la configuración o las librerías de dependencias. 

#### ¿Cómo funciona Docker?

Cuando inicializas una imagen, por ejemplo, `docker run hello-world`, el cliente de docker en tu máquina verifica si ya tienes esa imagen en tu caché de imágenes y si este no es el caso, el cliente de docker contacta al servidor de docker para que este contacte a DockerHub para solicitar la imagen; luego, la imagen se almacena en tu caché de imágenes para que la tengas lista la próxima vez que quieras ejecutarla.

      _________________
     |                 |
     |   docker client |
     |        |        |
     |        v        |
     |   docker server |-----> cuando no se encuentra la imagen, el servidor docker contacta a ----> Docker Hub
     |        |        |
     |        v        |
     |   image cache   |
     |_________________|


#### Contenedores

Recuerda que un contenedor es una instancia de una imagen que se está ejecutando. Supongamos que queremos ejecutar un programa antiguo que necesita Python 2.7 y necesitas usar Chrome que necesita Python 3.7. ¿Cómo configuras estas 2 versiones de Python en una misma máquina? Puedes usar contenedores para mantener ambas versiones de Python.

     ________________________________________ 
    |  Contenedor A           Contenedor B     |
    |   ----------------    --------------   |
    |  | Programa antiguo |  |   Chrome     |  |
    |  |      |         |  |      |       |  |
    |  |      v         |  |      v       |  |
    | -------------------------------------- |
    | ||  Python 2.7    |  |   Python 3.7 || |
    | ||                |  |              || |
    | | ----------------    -------------- | |
    | |              Disco Duro            | |
    | |------------------------------------| |
    | ______________________________________ |

Ambas versiones de Python se almacenan en el disco duro porque se dedicó un <b>namespace</b> o espacio dedicado en tu disco para ambas versiones. El Contenedor A tiene recursos y procesos aislados para ejecutar Python 2.7 sin interferir con los procesos y recursos del Contenedor B. 

Recuerda que el namespacing y los grupos de control pertenecen a Linux y cuando instalas Docker en Windows o MACOS, se instala una máquina virtual de Linux para que puedas usar el namespacing y los grupos de control.

#### Imágenes

Una imagen tiene una instantánea del sistema de archivos, dependencias y comandos de inicio para ejecutar un programa. 
         
          _____________________________________________________
         |                                                    |
         |                          Imagen                    |
         | -------------------------------------------------- |
         |                            |                       |
         | Instantánea Sist. Archivos | Comandos de Inicio    |
         |                            |                       |
         | -------------------------- | ----------------------|
         |                            |                       |
         | Prog. antiguo, Python 2.7 | Python setup.py build |
         |                            |                       |
         |____________________________________________________|
         
Ten en cuenta que <i>image_id</i> o <i>container_id</i> se utilizan indistintamente en los siguientes comandos, pero recuerda que un contenedor es una imagen que se está ejecutando. 

#### ¿Cómo crear tus propias imágenes en Docker?

Para ejecutar tus imágenes como contenedores, necesitas crear un Dockerfile:

1. Especificando una imagen base.
2. Definiendo las dependencias para tu imagen.
3. Especificando comandos para inicializar la imagen como un contenedor cuando el sistema inicie.

Este es un ejemplo clásico de cómo escribir un Docker file:

##### FROM alpine
##### RUN apk add --update redis
##### CMD ["redis-server"]

En las líneas anteriores, le estoy especificando al servidor Docker que use alpine para descargar un conjunto de programas preinstalados, luego Docker actualiza redis e inicializa el servidor redis. 

##### `docker build .` - Así es como puedes construir tu imagen una vez que hayas configurado el docker file.

Esto es lo que sucede cuando construyes tu imagen:
          
             _______________________________________
            |                                       |
            |              Mi computadora           |
            |   ---------------------------------   |
            |  |                                |   |
            |  |  Contenedor                    |   |
            |  | -------------------------------|   |
            |  |    ---------------             |   |
            |  |   |  redis-server |            |   |
            |  |    ---------------             |   |
            |  |           |                    |   |
            |  |           v                    |   |
            |  || ----------------------------------|   
            |  ||        Kernel                     |
            |  ||-----------------------------------|
            |  |                                |   |       
            |  |  ------   -------   -----      |   |
            |  | |  RAM | |Red    | | CPU |     |   |
            |  |  ------   -------   -----      |   |
            |  |  Archivos                      |   |
            |  |                                |   |
            |  |   -----  ----  ----            |   |
            |  |  | bin | dev | etc |           |   |
            |  ---------------------------------|   |
            |_______________________________________|  

La imagen se construye y se ha creado una porción específica de RAM, CPU y procesos, así como un sistema de archivos. Una vez que la imagen se está ejecutando, lo cual es un contenedor, puedes controlar las acciones del contenedor desde tu máquina local.  

##### `docker build -t alejandro/pythonprogram:latest .` - Etiqueta tus imágenes de docker.

##### `docker run -p 3001:8080 alejandro/pythonprogram` - Mapeo de puertos: este es un tema muy importante porque una vez que tu contenedor esté activo y funcionando, puedes acceder a él ya sea a través de la shell o por un puerto, es decir, en tu navegador puedes ver los resultados de tu contenedor. El primer puerto es el puerto de tu máquina y el segundo puerto es el puerto de tu contenedor.

##### `docker run -it alejandro/pythonprogram sh` - Depura un contenedor obteniendo acceso a su shell.

##### `docker exec -it <image_id> sh` - Depura un contenedor obteniendo acceso a su shell cuando ya se está ejecutando.

#### Ejecutar múltiples contenedores Docker con Docker Compose

Docker compose nos permite iniciar múltiples contenedores Docker al mismo tiempo; por ejemplo, si queremos iniciar un servidor redis y un servidor node, podemos crear esto en un archivo `docker-compose.yml`.

##### `docker-compose up` - Ejecuta el archivo `.yml` para inicializar los múltiples contenedores.

##### `docker build .` - Reconstruye la imagen del docker file.

##### `docker-compose up --build` - Reconstruye el archivo `.yml` e inicializa los múltiples contenedores.

##### `docker-compose up -d` - Inicia todas tus imágenes de docker y las pone en segundo plano.

##### `docker-compose down` - Apaga los múltiples contenedores de docker.

##### `docker build -f Dockerfile.dev .` - Reconstruye una sola imagen de docker (Dockerfile.dev). Normalmente usamos este comando con el -f para reconstruir el archivo .dev.

#### Volúmenes de Docker

Cada vez que editamos cualquier archivo de la carpeta local, tenemos que reconstruir la imagen con docker para reflejar los cambios, pero puedes usar volúmenes de docker para evitar este paso.

                _________________         _____________________
               |                 |       |                     |
               |   Carpeta local |       |   Contenedor Docker |
                -----------------        ----------------------|
               |    frontend     |  <--- |      referencia     |
               |-----------------|       |---------------------|
               |      /src       |  <--- |      referencia     |
               |_________________|       |_____________________|


##### `docker run -p 3000:3000 -v /app/node_modules -v $(pwd):/app <image_id>` - Los volúmenes de docker pueden iniciarse en el archivo `.yml` o mediante un comando de terminal.

Por favor, consulta el archivo docker-compose.yml de la carpeta raíz para ver cómo convertimos este comando en un script para ser ejecutado por Docker al hacer `docker-compose up`. 

#### Comandos útiles que debes conocer en Docker

##### `docker run <image_name>` - Ejecuta un contenedor de imagen con docker.

##### `docker-compose up` - Se utiliza para iniciar múltiples contenedores Docker al mismo tiempo.

##### `docker ps` - Enumera todos los contenedores que se están ejecutando actualmente. 

##### `docker ps -a` - Igual que `docker ps` pero con información más detallada.

##### `docker image ls` - Enumera todas las imágenes de docker.

##### `docker ps --all` - Enumera todos los contenedores que fueron ejecutados.

##### `docker rmi <image_id>` - Elimina una imagen de docker de la caché de imágenes de docker proporcionando el image_id.

##### `docker rmi <name_of_the_container>` - Elimina una imagen de docker de la caché de imágenes de docker proporcionando el nombre del contenedor.

##### `docker create <image_name> <command>` - Comando de Docker para crear una imagen.

##### `docker start -a <image_id>` - Comando de Docker para iniciar una imagen.

##### `docker run <image_name>` - Comando de Docker para crear e iniciar una imagen al mismo tiempo.

##### `docker system prune` - Borra todos los contenedores que fueron ejecutados y elimina las imágenes de la caché de imágenes.

##### `docker logs <container_id>` - Revisa los logs de un contenedor.

##### `docker stop <container_id>` - Detiene un contenedor. 

##### `docker kill <container_id>` - Detiene un contenedor inmediatamente.

##### `docker exec -it <container_id> <command_to_run>` - Ejecuta un comando en un contenedor (necesitas abrir otra pestaña de terminal y ejecutar este comando mientras el contenedor esté activo).

##### `docker exec -it <container_id> sh` - Inicia una shell en el contenedor.
