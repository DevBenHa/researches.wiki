# Documentación sobre todos los tópicos necesarios
 ## Arquitectura Kubernetes
*    https://jee-appy.blogspot.com/2018/08/understanding-kubernetes-architecture.html 
 ## Software necesario para trabajar (Hay que instalarlo)
* Cloud SDK
  -   Google SDK
      - [General SDK](https://cloud.google.com/sdk/docs/quickstarts)
      - [SDK para RedHat/CentOS](https://cloud.google.com/sdk/docs/quickstart-redhat-centos)
* Kubernetes engine - kubectl
  - [Como instalar kubectl](https://cloud.google.com/kubernetes-engine/docs/quickstart)

## Archivos YAML
  - Claims
  - Discos y volúmenes persistentes
  - Deployments
  - Services
  - Pods
## Crear Imagenes de Docker
* Dockerfile
    - Cómo crear una imagen de docker 
      - [doc1](https://www.howtoforge.com/tutorial/how-to-create-docker-images-with-dockerfile/ )
      - [doc2](https://codefresh.io/docker-tutorial/build-docker-image-dockerfiles/ )
      - [doc3](https://www.adictosaltrabajo.com/2015/07/29/docker-for-dummies/#07) en español
* Push image a google cloud
    - [Como subir imagenes a container registry](https://cloud.google.com/container-registry/docs/pushing-and-pulling)

# Clusters
* Crear un cluster
    - Seleccionar el tipo de hardware para los nodos del cluster
* Cluster privado
    - https://cloud.google.com/kubernetes-engine/docs/how-to/private-clusters#private_master 
* Usar discos persistentes 
    - https://cloud.google.com/kubernetes-engine/docs/tutorials/persistent-disk 
* Config Maps
    - https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/#create-a-configmap 
    - https://cloud.google.com/kubernetes-engine/docs/concepts/configmap 
* Secrets
    - https://kubernetes.io/docs/concepts/configuration/secret/ 
    - https://cloud.google.com/kubernetes-engine/docs/concepts/secret
* Ref
    - [Como crear un cluster desde la consola de Google](https://github.com/DevBenHa/researches/blob/master/kubernetes/files/Como-crear-un-cluster-en-kubernetes-engine.pdf)
# Config Maps
Ejemplo de archivo YML de configmap
  - https://drive.google.com/open?id=1-KnFDvPNdjOBdifw2YY2RrLDqdgsLW4k 
# Archivos YAML
Ejemplos de archivo YML 
* POD
  - https://drive.google.com/open?id=1CRJVpEGWddqC-lnR_5riWBgYhV_eQVR6 
* Volumen
  - https://drive.google.com/open?id=11RTAlVfd6kWF0YAst8S526J17OrB1Anu 
* Servicio
  - https://drive.google.com/open?id=1TuaS8xt3nTsomaqmHvUs9BS7gfS1NGL4 
  - https://docs.google.com/document/d/1zdwqt_x5_cqOlUzsQfG--Ej_8tnlNlDef0Z0l4ORzp0/edit?usp=sharing Como crear un servicio desde la GUI


## Ejemplo Funcional
  https://drive.google.com/open?id=1-KnFDvPNdjOBdifw2YY2RrLDqdgsLW4k 

# Permisos necesarios para el usuario de google cloud
 * Kubernetes Engine
 * Compute Engine
 * Stackdriver 
 * Logging
 * Error Report
 * ...

# Monitoreo
 * Se necesitan roles de owner casi, esto hay que revisarlo.
# Reporte de errores
 * edit permission for this project
# Ejemplos:
  * https://codelabs.developers.google.com/codelabs/cloud-springboot-kubernetes/#0 