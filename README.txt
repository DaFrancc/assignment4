name: Francisco Vivas
eid: fv3836
comments: On Fedora, Cockpit (cockpit.socket) already listens on port 9090. Either run
  "sudo systemctl stop cockpit.socket" first, or map Prometheus to another host port
  (e.g. -p 9091:9090) and open http://localhost:9091 instead.
  Removed python-setuptools (Python 2) from the Dockerfile because its install hung.

Setup
-----
Install Minikube, kubectl, and Docker directly on the host (not inside multipass).

Start Minikube:
    minikube start --driver=docker --container-runtime=docker

Terminal 1
----------
Connect Docker CLI to the Minikube Docker daemon:
    eval $(minikube docker-env)

Build the container image (inside Minikube's Docker daemon so the cluster can use it):
    docker build -t fv3836-assignment4:latest .

Deploy the instrumented application (NodePort Service on 32767):
    kubectl apply -f greetings.yaml
    kubectl get pods,svc

Port forward localhost:8081 to port 80 of the Service:
    kubectl port-forward service/greetings 8081:80

Terminal 2
----------
Make sure the target in prometheus.yml is <minikube ip>:32767:
    minikube ip

Run Prometheus as a Docker container on the minikube network (host Docker daemon,
i.e. do NOT run eval $(minikube docker-env) in this terminal):
    docker run -d --name prometheus --network minikube -p 9090:9090 -v ./prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus

Terminal 3
----------
Hit the application endpoints:
    curl http://localhost:8081/
    curl http://localhost:8081/greetings
    curl http://localhost:8081/listcontents
    curl http://localhost:8081/getk8sobjects
    curl http://localhost:8081/metrics

Prometheus
----------
Open http://localhost:9090
    Status -> Target health: greetings target should be UP
    Query: custom_request_count_total -> Execute -> Graph

Cleanup
-------
    docker rm -f prometheus
    kubectl delete -f greetings.yaml
