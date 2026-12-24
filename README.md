# Sidecar design pattern:

Sidecar pattern is about separating cross-cutting operations(Logging, Monitoring, Configuration, Authentication) from a microservice to reduce its internal complexity.

We have two services to demonstrate the sidecar design pattern. book-service POST/GET books and logs generated as part of it will be written to a remote location(`/logs/book-service.log`) in POD.
logging-service reads the logs from the remote location and forward to console(in realtime we may forward the logs centralized location such as ELK Stack, Prometheus).

`POD: combined-service ` contains below 2 containers
```bash
container-1: book-service       image: book-service:1.0        application: book-service.jar
container-2: sidecar-service    image: sidecar-service:1.0     application: logging-service.jar
```

1. Clean and Build the project.

    ```bash
    mvn clean install
    ```

2. Start the minikube using driver vfkit.

    ```bash
    minikube start --driver=vfkit
    ```

3. Build Docker images.

    ```bash
    cd ./book-service
    docker build -t book-service:1.0 .
    cd ../logging-service
    docker build -t sidecar-service:1.0 .
    ```

4. Load docker images to minikube's container runtime

    ```bash
    minikube image load book-service:1.0
    minikube image load sidecar-service:1.0
    ```

5. Apply deployment and service objects to kubernetes cluster

    ```bash
    kubectl apply -f k8s-deployment.yaml
    kubectl apply -f k8s-service.yaml
    kubectl get all
    ```

6. Enable port-forwarding to reach your service as we are sending the request from our local machine to the app running inside the POD.

    ```bash
    kubectl port-forward service/combined-service 8080:80
    ```

7. Add book `POST /api/v1/book` 

    ```bash
    curl -X POST 'http://localhost:8080/api/v1/books' \
      -H 'Accept: application/json' \
      -H 'Content-Type: application/json' \
      -d '{
        "id": "103",
        "title": "EJB",
        "author": "Suro"
      }'
    ```

8. Fetch books `GET /api/v1/book`
    
   ```bash
    curl -X GET 'http://localhost:8080/api/v1/books' \
      -H 'Accept: application/json'
    ```

9. Checking the logs from the pod.

    ```bash
    POD_NAME=$(kubectl get pods -l app=combined-service -o jsonpath='{.items[0].metadata.name}')
    kubectl exec -it $POD_NAME -- cat /logs/book-service.log
    ```

10. Check the logs from sidecar container.
    
    ```bash
    kubectl logs $POD_NAME -c sidecar-service
    ```

11. Clear all Kubernetes resources.

    ```bash
    kubectl delete deployments combined-service
    kubectl delete svc combined-service
    ```

12. Stop Minikube.

    ```bash
    minikube stop
    ```