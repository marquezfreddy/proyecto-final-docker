
# **Parte 1 – Setup del Ambiente (MicroK8s + Addons + Configuración v2.0)**

Esta sección describe la instalación, configuración inicial y habilitación de los componentes necesarios para ejecutar el Proyecto Final utilizando **MicroK8s**, **registry local**, **addons de Kubernetes**, y la preparación del entorno para desplegar imágenes personalizadas versión **v2.0**.

---

### 1. Instalación de MicroK8s

Instalamos MicroK8s:

```bash
sudo snap install microk8s --classic
```

Agregamos el usuario al grupo `microk8s`:

```bash
sudo usermod -aG microk8s $USER
sudo chown -f -R $USER ~/.kube
```

Verificamos la instalacion:

```bash
microk8s status --wait-ready
```

---

### 2. Habiltamos Addons 

Habiltamos los addons necesarios con:

```bash
microk8s enable dns
microk8s enable ingress
microk8s enable storage
microk8s enable registry
microk8s enable metrics-server
```

---

## 3. Verificamos que todos los servicios esten activos

```bash
microk8s status
```

Y su puerto:

```bash
microk8s status | grep registry
# -> registry: enabled (localhost:32000)
```

---



### 4. Construcción de imágenes Docker v2.0

### Backend (API)

Desde la raíz del proyecto:

```bash
docker build -t localhost:32000/api:v2 -f Dockerfile .
docker push localhost:32000/api:v2
```

### Frontend (Angular)

Desde la carpeta `frontend/`:

```bash
docker build -t localhost:32000/frontend:v2 -f Dockerfile .
docker push localhost:32000/frontend:v2
```

---

### 5. Verificación de las imágenes cargadas

Se confirmó que ambas imágenes estaban dentro del registry:

```bash
microk8s ctr images ls | grep api
microk8s ctr images ls | grep frontend
```

Ejemplo de salida:

```
docker.io/library/api:v2
docker.io/library/frontend:v2
```

---

## 6. Estructura inicial del proyecto K8s

Al finalizar la Parte 1, el directorio `k8s/` tiene la siguiente estructura:

```
k8s/
├── 00-namespace/
├── 01-configmaps/
├── 02-secrets/
├── 03-storage/
├── 04-databases/
├── 05-backend/
└── 06-frontend/
```


## 7. Resultado de la Parte 1

Al finalizar esta etapa:

* MicroK8s quedó instalado y operando.
* Registry local funcionando en `localhost:32000`.
* Addons de DNS, Storage y Ingress habilitados.
* Imágenes **v2.0 del backend y frontend** construidas y subidas exitosamente al registry.

---


