# Monitoreo IoT en Tiempo Real con Kubernetes

Solución de la evaluación práctica de Kubernetes. Simula el monitoreo de sensores en un almacén automatizado mediante tres componentes desacoplados desplegados en el namespace `logistica`.

## Componentes

1. **Base de datos**: Redis 7.2 Alpine con autenticación mediante Secret y persistencia AOF sobre un PersistentVolumeClaim.
2. **Productor**: contenedor Python que ejecuta un script, inyectado desde el manifiesto, que escribe una lectura JSON en Redis cada 3 segundos.
3. **Visualizador**: Redis Commander expuesto con un Service NodePort en el puerto `30082`, conectado automáticamente a la base de datos.

## Estructura

```text
k8s/
├── 00-namespace.yaml             # Namespace logistica
├── 01-database.yaml              # Secret, PVC, Deployment y Service de Redis
├── 02-productor.yaml             # Deployment del productor
└── 03-cliente-visualizador.yaml  # Deployment y Service NodePort de Redis Commander
```

## Tecnologías

- Kubernetes y kubectl
- Redis 7.2
- Python
- Redis Commander

## Despliegue

Requisitos: un clúster de Kubernetes activo (minikube, kind, Docker Desktop o remoto) y `kubectl` configurado.

```bash
kubectl apply -f k8s/
```

Verificación:

```bash
kubectl get pods -n logistica
kubectl get pvc -n logistica
kubectl get svc -n logistica
```

La interfaz de Redis Commander queda en `http://localhost:30082` en Docker Desktop o en un clúster local. En minikube, obtén la URL con:

```bash
minikube service redis-commander-service -n logistica --url
```

## Prueba de resiliencia

1. Comprueba en la interfaz web las claves con prefijo `sensor:rbt-01:*`.
2. Elimina el pod de Redis para simular una caída:

   ```bash
   kubectl delete pod -l app=redis-db -n logistica
   ```

3. Espera a que Kubernetes recree el pod.
4. Comprueba que los datos anteriores se conservan gracias al PersistentVolumeClaim y que el productor se reconectó.
