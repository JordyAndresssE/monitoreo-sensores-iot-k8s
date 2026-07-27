# Sistema de Monitoreo IoT en Tiempo Real para Almacenes Automatizados (Kubernetes)

Este repositorio contiene la solución completa de la **Evaluación Práctica de Kubernetes**. El sistema consta de tres componentes desacoplados dentro de un clúster de Kubernetes:
1. **Persistencia (Capa de Datos)**: Redis 7.2 Alpine con autenticación mediante Secret y persistencia mediante PersistentVolumeClaim (AOF).
2. **Microservicio Productor (Sensor IoT)**: Contenedor Python-slim/Alpine ejecutando un script inyectado desde el manifiesto YAML que escribe lecturas JSON cada 3 segundos en Redis.
3. **Microservicio Cliente (Visualización)**: Redis Commander expuesto mediante `NodePort` (puerto `30081`), auto-conectado a la base de datos sin requerir configuración manual.

---

## 📁 Estructura del Repositorio

```text
ExamPracKubernetes/
├── k8s/
│   ├── 00-namespace.yaml             # Namespace 'logistica'
│   ├── 01-database.yaml              # Secret + PVC + Deployment Redis + Service
│   ├── 02-productor.yaml             # Deployment Productor (Script Python IoT)
│   └── 03-cliente-visualizador.yaml  # Deployment Redis Commander + Service NodePort
└── README.md                         # Instrucciones de uso y guía de despliegue
```

---

## 🚀 Guía de Despliegue en Kubernetes

### 1. Requisitos Previos
- Tener un clúster de Kubernetes activo (`minikube`, `kind`, `Docker Desktop` o clúster remoto).
- Herramienta `kubectl` configurada.

### 2. Despliegue de Manifiestos
Ejecute el siguiente comando para desplegar todos los recursos en orden:

```bash
kubectl apply -f k8s/
```

O despliegue componente por componente:

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-database.yaml
kubectl apply -f k8s/02-productor.yaml
kubectl apply -f k8s/03-cliente-visualizador.yaml
```

### 3. Verificación del Estado
Compruebe que todos los pods y PVC estén en estado correcto:

```bash
# Verificar pods en el namespace logistica
kubectl get pods -n logistica

# Verificar que el PVC esté Bound
kubectl get pvc -n logistica

# Verificar los servicios expuestos
kubectl get svc -n logistica
```

### 4. Acceso a la Interfaz Web (Redis Commander)
- Si usa **Docker Desktop** o un clúster local: acceda desde su navegador a `http://localhost:30081`.
- Si usa **Minikube**: obtenga la URL ejecutando:
  ```bash
  minikube service redis-commander-service -n logistica --url
  ```

---

## 🧪 Prueba de Resiliencia y Recuperación ante Fallos

1. Ingrese a la interfaz web y verifique las claves con prefijo `sensor:rbt-01:*`.
2. Simule la caída de la base de datos eliminando el Pod de Redis:
   ```bash
   kubectl delete pod -l app=redis-db -n logistica
   ```
3. Espere a que Kubernetes recree automáticamente el Pod.
4. Refresque la interfaz web o consulte los logs para comprobar que **los datos anteriores siguen persistidos** gracias al PersistentVolumeClaim y el productor se reconectó automáticamente.
