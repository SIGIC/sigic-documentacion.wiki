# Guía de Preparación del Sistema Base para Servicios Docker en Ubuntu Server 24.04  
**Convenio de Asignación de Recursos: C-107/2025**

---

## Introducción

Este documento describe los pasos necesarios para preparar un sistema **Ubuntu Server 24.04 LTS** para desplegar servicios usando **Docker y Docker Compose**.

Incluye:

- Configuraciones básicas de seguridad (*hardening*)
- Creación de un archivo de swap de 4 GB  
  > El tamaño del swap en esta guía considera 4 GB, pero debe adecuarse a la necesidad específica de cada caso.
- Instalación del entorno base necesario

El objetivo es contar con una base robusta, segura y lista para levantar contenedores con Docker sin pasos innecesarios ni configuraciones inseguras.

---

# 1. Actualización del sistema

**Descripción:**  
Se actualizarán los paquetes existentes para asegurar que el sistema esté al día con los parches de seguridad y mejoras disponibles.

## Comandos

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y apt-transport-https ca-certificates curl gnupg lsb-release software-properties-common
```

---

# 2. Hardening básico del sistema

## 2.1 Crear un nuevo usuario sin privilegios de root (opcional para dev)

**Descripción:**  
Por razones de seguridad, se recomienda no trabajar directamente con el usuario `root`.

En esta guía se menciona el usuario `deployer`, pero:

- Por seguridad es conveniente adoptar un usuario distinto.
- Debido a la naturaleza de esta guía, este no debe ser el usuario definitivo, sino uno determinado por el administrador.
- Es completamente opcional para ambientes de desarrollo.

## Comandos

```bash
sudo adduser deployer
sudo usermod -aG sudo deployer
```

---

# 3. Crear y configurar un archivo de swap de 4 GB

**Descripción:**  
Un archivo de swap permite mejorar el rendimiento en sistemas con poca RAM al ofrecer espacio temporal de intercambio.

En el primer comando se usa el valor `4G` para indicar un tamaño de 4 GB.  
Este valor debe ajustarse según la necesidad específica de cada caso.

## Comandos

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

---

# 4. Instalar Docker (incluye Docker Compose)

**Descripción:**  
Se instalará Docker y su CLI moderno que ya incluye Docker Compose como plugin.

## 4.1 Agregar repositorio oficial de Docker

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
```

## 4.2 Instalar Docker y sus componentes

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 4.3 Comprobar instalación de Docker Compose

```bash
docker compose version
```

---

# 5. Verificación final

**Descripción:**  
Se comprobará que Docker está funcionando correctamente.

```bash
docker run hello-world
```
