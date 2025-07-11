<div align="justify">


## Introducción

Este documento proporciona una guía paso a paso para configurar un entorno de desarrollo desde cero, comenzando por la instalación del sistema operativo hasta la implementación de herramientas esenciales para el desarrollo de software. Está dirigido a desarrolladores, administradores de sistemas y entusiastas de la tecnología que deseen tener un entorno optimizado y listo para trabajar.

## Objetivos General

Establecer un entorno de desarrollo integral y optimizado mediante la configuración de un sistema operativo base, personalización de sus componentes esenciales, instalación de herramientas de desarrollo, configuración de entornos de programación y optimización del sistema, para proporcionar una plataforma de trabajo eficiente y adecuada a las necesidades específicas del desarrollador.
</div>

# Guía de Preparación del Sistema Base para Servicios Docker en Ubuntu Server 24.04

## Introducción
<div align="justify">

Este documento describe los pasos necesarios para preparar un sistema Ubuntu Server 24.04 LTS para desplegar servicios usando Docker y Docker Compose. Incluye configuraciones básicas de seguridad (hardening), la creación de un archivo de swap de 4 GB (el tamaño del swap en esta guía considera 4 GB, pero se debe adecuar a la necesidad específica de cada caso), y la instalación del entorno base necesario.

El objetivo es contar con una base robusta, segura y lista para levantar contenedores con Docker sin pasos innecesarios ni configuraciones inseguras.



## 1. Actualización del sistema

Descripción: Se actualizarán los paquetes existentes para asegurar que el sistema esté al día con los parches de seguridad y mejoras disponibles.

Comandos:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y apt-transport-https ca-certificates curl gnupg lsb-release software-properties-common
```


## 2. Hardening básico del sistema

**2.1 Crear un nuevo usuario sin privilegios de root**

Descripción: Por razones de seguridad, se recomienda no trabajar directamente con el usuario root. En esta guía se menciona el usuario “deployer”, pero por seguridad es conveniente adoptar un usuario distinto, debido a la naturaleza de esta guía este no debe ser el usuario que se use, y debe ser determinado por el administrador.

Comandos:
```bash
sudo adduser deployer
sudo usermod -aG sudo deployer
```

**2.2 Configurar el firewall con UFW**
Descripción: Se habilitará el firewall UFW y se abrirá únicamente el puerto necesario para SSH. Nota: es necesario usar la directiva allow para exponer los protocolos necesarios en cada caso, por ejemplo HTTP, HTTPs, etc. En esta guía se indica como ejemplo únicamente el protocolo SSH pero es necesario adecuar cada caso de acuerdo a su aplicación y necesidad.

Comandos:
```bash
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status
```


## 3. Crear y configurar un archivo de swap de 4 GB

Descripción: Un archivo de swap permite mejorar el rendimiento en sistemas con poca RAM al ofrecer espacio temporal de intercambio. En este ejemplo en el primero comando se usa el valor 4G para indicar un tamaño de 4 GB, se debe adecuar de acuerdo a la necesidad de cada caso específico. 

Comandos:
```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
echo 'vm.vfs_cache_pressure=50' | sudo tee /etc/sysctl.d/99-vfs_cache_pressure.conf
sudo sysctl --system
mount -a
```


## 4. Instalar Docker (incluye Docker Compose)

Descripción: Se instalará Docker y su CLI moderno que ya incluye Docker Compose como plugin

**4.1 Agregar repositorio oficial de Docker**

Comandos:
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
```


**4.2 Instalar Docker y sus componentes**

Comandos:
```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**4.3 Comprobar instalación de Docker Compose**

Comandos:
```bash
docker compose version

```


##  5. Verificación final

Descripción: Se comprobará que Docker está funcionando correctamente.

Comandos:
```bash
docker run hello-world

```
</div>


# SIGIC Geonode
<div align="justify">

Proyecto plantilla de GeoNode. Genera un proyecto Django con soporte para GeoNode.



## Tabla de Contenidos

- [Inicio rápido con Docker](#inicio-rápido-con-docker)
- [Iniciar tu servidor usando Docker](#iniciar-tu-servidor-usando-docker)
- [Ejecutar la instancia en un sitio público](#ejecutar-la-instancia-en-un-sitio-público)
- [Detener las imágenes Docker](#detener-las-imágenes-docker)
- [Respaldo y restauración desde imágenes Docker](#respaldo-y-restauración-desde-imágenes-docker)
- [Consejos: configuración de requirements.txt](#consejos-configuración-de-requirementstxt)
- [Guía para levantar GeoNode SIGIC localmente](#guía-para-levantar-geonode-sigic-localmente)




## Inicio rápido con Docker

```bash
python3.10 -m venv ~/.venvs/project_name
source ~/.venvs/sigic_geonode/bin/activate

pip install Django==4.2.9

mkdir ~/project_name

GN_VERSION=main # Define la rama o etiqueta desde la que deseas generar el proyecto
django-admin startproject --template=http://gitlab.geoint.mx/sigic/geonode-compose/-/archive/$GN_VERSION/geonode-compose-main.zip -e py,sh,md,rst,json,yml,ini,env,sample,properties -n monitoring-cron -n Dockerfile project_name ~/project_name

cd ~/project_name
python create-envfile.py
```

`create-envfile.py` acepta los siguientes argumentos:

- `--https`: Habilita SSL. Deshabilitado por defecto.
- `--env_type`:
  - `prod`: Se desactiva DEBUG y se solicita un certificado válido al servidor ACME de Let's Encrypt.
  - `test`: Se desactiva DEBUG y se genera un certificado de prueba para pruebas locales.
  - `dev`: DEBUG está activado y no se genera ningún certificado.
- `--hostname`: URL que servirá como host de GeoNode (por defecto: localhost).
- `--email`: Correo electrónico del administrador. Obligatorio si `--env_type` está en `prod`.
- `--geonodepwd`: Contraseña del administrador de GeoNode.
- `--geoserverpwd`: Contraseña del administrador de GeoServer.
- `--pgpwd`: Contraseña del administrador de PostgreSQL.
- `--dbpwd`: Contraseña del usuario de la base de datos de GeoNode.
- `--geodbpwd`: Contraseña del usuario de la base de datos geoespacial.
- `--clientid`: ID de cliente OAuth2 de GeoServer para GeoNode.
- `--clientsecret`: Secreto del cliente OAuth2 de GeoServer para GeoNode.

```bash
docker compose build
docker compose up -d
```



## Iniciar tu servidor usando Docker

Necesitas Docker 1.12 o superior. Una vez que tengas el proyecto configurado, ejecuta:

```bash
docker-compose build --no-cache
docker-compose up -d
```

En sistemas Windows, antes de ejecutar `docker-compose up`, asegúrate de establecer:

```bash
set COMPOSE_CONVERT_WINDOWS_PATHS=1
```

Accede al sitio en: [http://localhost/](http://localhost/)



## Ejecutar la instancia en un sitio público

### Arrancar la imagen

```bash
docker-compose up --build -d
```



## Detener las imágenes Docker

```bash
docker-compose stop
```



## Eliminar completamente las imágenes Docker

⚠ **ADVERTENCIA**: Esto eliminará todos los contenedores e imágenes creados.

🔸 *NOTA*: Las imágenes deben estar detenidas primero.

```bash
docker system prune -a
```


## Respaldo y restauración desde imágenes Docker

**Ejecutar un respaldo**

```bash
SOURCE_URL=$SOURCE_URL TARGET_URL=$TARGET_URL ./sigic_geonode/br/backup.sh $BKP_FOLDER_NAME
```

- `BKP_FOLDER_NAME`: Valor por defecto = `backup_restore`. Carpeta compartida ubicada en root.
- `SOURCE_URL`: URL del servidor que genera el archivo de backup.
- `TARGET_URL`: URL del servidor de destino a sincronizar.

Ejemplo:

```bash
docker exec -it django4sigic_geonode sh -c 'SOURCE_URL=$SOURCE_URL TARGET_URL=$TARGET_URL ./sigic_geonode/br/backup.sh $BKP_FOLDER_NAME'
```

**Ejecutar una restauración**

```bash
SOURCE_URL=$SOURCE_URL TARGET_URL=$TARGET_URL ./sigic_geonode/br/restore.sh $BKP_FOLDER_NAME
```

- `BKP_FOLDER_NAME`: Valor por defecto = `backup_restore`.
- `SOURCE_URL` y `TARGET_URL`: URLs del origen y destino, respectivamente.

Ejemplo:

```bash
docker exec -it django4sigic_geonode sh -c 'SOURCE_URL=$SOURCE_URL TARGET_URL=$TARGET_URL ./sigic_geonode/br/restore.sh $BKP_FOLDER_NAME'
```

## Consejos: configuración de requirements.txt

**Aumentar conexiones máximas de PostgreSQL**

Puedes modificar la variable `POSTGRESQL_MAX_CONNECTIONS` en el archivo `.env`:

```env
POSTGRESQL_MAX_CONNECTIONS=200
```

Esto permitirá hasta 200 conexiones simultáneas en PostgreSQL.

---

## Guía para levantar GeoNode SIGIC localmente
  
Para levantar GeoNode de manera local en tu máquina virtual, puedes consultar la siguiente guía:

- [Guía para levantar GeoNode SIGIC localmente](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Entorno/Sigic_Geonode/Gu%C3%ADa-para-levantar-GeoNode-SIGIC-localmente)

En esta guía encontrarás cómo clonar el repositorio oficial ([Geonode Compose](https://gitlab.centrogeo.edu.mx/sigic/geonode-compose)), configurar correctamente el entorno, ejecutar los scripts necesarios y levantar todos los servicios con Docker. También se incluyen instrucciones para actualizar el proyecto y resolver posibles problemas durante el despliegue local.

</div>



## Pre-requisitos
<div align="justify">
Asegúrate de tener instalado en tu máquina virtual :

- Python 3.10
- Git
- Docker
- Docker Compose v2

## ESCENARIO A: Instalación inicial

#### 1. Clonar el repositorio oficial

```bash 
git clone https://gitlab.centrogeo.edu.mx/sigic/geonode-compose.git
cd geonode-compose

```
#### 2. Crear y editar el archivo .env

```
python3 create-envfile.py —env_type=dev —hostname=ip/host/dominio

```

El comando `create-envfile.py` debe adaptarse a la configuración específica de cada entorno.  
Por ejemplo, si estás trabajando en una máquina virtual local o en una red privada, puedes usar la IP de la VM como  `--hostname`, o bien un nombre de dominio si ya cuentas con uno asignado públicamente.

`--env_type:`
Define el tipo de entorno SSL:

`dev:` DEBUGSSL está habilitado, pero no se genera ningún certificado.

`--hostname:`
La URL donde se servirá GeoNode. Por defecto es localhost.

```
nano .env
```
En el archivo `.env`, configura las variables para que tengan las siguientes caracteristicas:

```
SOCIALACCOUNT_OIDC_PROVIDER_ENABLED=True
SOCIALACCOUNT_ADAPTER=sigic_geonode.adapters.account_adapters.SigicOpenIDConnectAdapter
SOCIALACCOUNT_PROVIDER_NAME=SIGICSSO

SOCIALACCOUNT_OIDC_ACCESS_TOKEN_URL=https://iam.dev.geoint.mx/realms/sigic/protocol/openid-connect/token
SOCIALACCOUNT_OIDC_AUTHORIZE_URL=https://iam.dev.geoint.mx/realms/sigic/protocol/openid-connect/auth
SOCIALACCOUNT_OIDC_ID_TOKEN_ISSUER=https://iam.dev.geoint.mx/realms/sigic
SOCIALACCOUNT_OIDC_PROFILE_URL=https://iam.dev.geoint.mx/realms/sigic/protocol/openid-connect/userinfo

GITLAB_USER=tu_usuario_gitlab
GITLAB_USERPAT=tu_token_personal
GITLAB_IP=10.2.7.26

```
>`SOCIALACCOUNT_OIDC_PROVIDER_ENABLED` debe configurarse en `true` o `false` dependiendo de si se quiere habilitar la autenticación con OIDC (mediante Keycloak). Si no se va utilizar OIDC, puedes establecerla en `false`.

>`GITLAB_USER` y `GITLAB_USERPAT` son necesarias para autenticarte correctamente y permitir el acceso a los repositorios privados en GitLab. En caso de no contar con un token de acceso personal (Personal Access Token) de GitLab,consulta el [Anexo A](https://gitlab.centrogeo.edu.mx/sigic/documentacion/-/wikis/home/Entorno/Sigic_Geonode/Gu%C3%ADa-para-levantar-GeoNode-SIGIC-localmente/ANEXO-A.-).


####  3. Da permisos a scripts

Utilice el siguiente comando en la terminal:
```
chmod +x fix_network.sh
```

Este comando modifica los permisos del archivo, otorgándole al usuario actual la capacidad de ejecutarlo. Sin este paso, intentar ejecutar el script podría resultar en un error de `“permiso denegado”`.

#### 4. Crear la red Docker externa
Debido a características particulares de la infraestructura de red disponible es necesario crear manualmente una red Docker externa con ciertas modificaciones.

> ⚠️ En condiciones normales no se requeriría este paso, pero en este entorno es obligatorio para que los contenedores se comuniquen correctamente entre sí.

Utiliza el script incluido en el repositorio:

```
sudo sh fix_network.sh
```
Este comando crea la red llamada sigic-network con los parámetros específicos necesarios (driver bridge, MTU reducido), los cuales evitan problemas de conectividad entre contenedores y con servicios externos como GeoServer o PostgreSQL.

#### 5. Construye los servicios

Para este paso, se utiliza el script incluido en el repositorio que automatiza tanto la construcción como el levantamiento de los servicios necesarios para GeoNode:

```
sudo sh docker-build.sh

```

> Importante: Durante el primer arranque de los contenedores, es posible que alguno de ellos (especialmente django4sigic_geonode) muestre un estado de error o aparezca como `unhealthy`. Esto es un comportamiento normal, ya que algunos servicios requieren más tiempo para inicializar correctamente o dependen de que otros contenedores estén completamente listos.
>
En este caso, simplemente espere unos minutos y vuelva a ejecutar el comando


####  6. Accede a GeoNode

Abre tu navegador e ingresa:

```
http://<TU_IP>:8000
```

Puedes conocer tu IP con:

```
ip a
```

Busca la IP de la interfaz `eth0`.

__________________________________________________________________

### ESCENARIO B: Actualizacion

Sigue estos pasos para *actualizar el código y reconstruir solo si es necesario*.


#### Paso 1: Ir al directorio del proyecto

```
cd ~/geonode-compose
```

#### Paso 2: Verifica si tienes cambios locales (opcional)

```
git status
```

* Si tienes cambios no confirmados, guarda con:

```
git stash
```

#### Paso 3: Hacer git pull para obtener la actualizacion del repositorio

```
git pull
```
Este paso es *obligatorio antes de reconstruir*.
El proyecto se actualiza con frecuencia, y si no haces pull, pueden fallar dependencias.


#### Paso 4: Ejecutar el script de red por seguridad

```
sudo sh fix_network.sh
```

> Asegúrate de que la red sigic-network siga existiendo y esté configurada correctamente.


#### Paso 5: Reconstruir los servicios (si hay cambios)

Para este paso, se utiliza el script incluido en el repositorio que automatiza tanto la construcción como el levantamiento de los servicios necesarios para GeoNode:


```
sudo sh docker-build.sh
```

Este comando se debe ejecutar tanto al instalar por primera vez como al actualizar el proyecto después de un git pull.

> Asegúrate de haber ejecutado previamente sh fix_network.sh y de tener el archivo .env correctamente configurado.

### Resumen de comandos

#### Primer uso

```
git clone https://gitlab.centrogeo.edu.mx/sigic/geonode-compose.git
cd geonode-compose
cp .env.sample .env
nano .env  # corrige valores
sudo sh fix_network.sh
sudo sh docker-build.sh
```

#### Actualización

```
cd geonode-compose
git stash  # opcional si tienes cambios
git pull
sudo sh fix_network.sh
sudo sh docker-build.sh

```

## Verificación de los servicios

```
docker ps
```

Verifica si los contenedores están corriendo correctamente.


### Logs de servicios

```
docker compose logs -f
```

### Verifica conectividad a GitLab

Antes de levantar los contenedores, asegúrate de que tu máquina puede acceder al GitLab que contiene los repos privados (por ejemplo: `gitlab.centrogeo.edu.mx`).

```
ping gitlab.centrogeo.edu.mx
```

* Si responde, tienes conectividad básica.
* Si dice `Name or service not known` o `Destination Host Unreachable`, hay un problema de DNS o red.


### Verifica con `curl`

```
curl -I https://gitlab.centrogeo.edu.mx
```

Deberías ver una respuesta `HTTP/2 200` o algo similar.


### Verifica interfaces de red con `ip link`

Esto te permite confirmar que las interfaces como `docker0` o `br-...` están activas (`UP`), especialmente si tuviste problemas de conexión entre contenedores.

```
ip link
```

Verás algo así:

```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,DOWN> ...
4: br-xxxxxx: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
```


*  Las interfaces que usas deben aparecer como `UP`.
*  Si están `DOWN`, reinicia Docker:

```
sudo systemctl restart docker
```

Y/o recrea la red personalizada:

```bash
docker network rm sigic-network
docker network create \
  --driver=bridge \
  --opt com.docker.network.driver.mtu=1360 \
  sigic-network
```
 
# ANEXO A.

## Crear token personal en GitLab

1. Ve a **GitLab > Preferences > Access Tokens**.

2. Crea un token nuevo con los permisos:

   * `read_user`
   * `read_repository`
   * `write_repository`
   * `read_api`
   * `read_registry`
   * `read_virtual_registry`

3. Copia el token de acceso personal (PAT) recién generado y guárdalo en un lugar seguro, ya que no volverá a ser visible. Posteriormente, podrás pegarlo en el archivo `.env` como valor de la variable `GITLAB_USERPAT`.
</div>