# KAFKA multi-node cluster setup

### Tools that required for this setup
1. Docker Desktop
2. Kubernetes
3. Kind

### Required manifest files:
1. Create kafka-cluster-config
2. Create a namespace
3. Create service
4. Create pv
5. Create stateful set


**Kind commands to create Multinode Kafka cluster**
1. kind create cluster --name kafka-cluster --config kafka-cluster-config.yaml
2. kubectl apply -f kafka-namespace.yaml
3. kubectl apply -f kafka-service.yaml
4. kubectl apply -f kafka-pv.yaml
5. kubectl apply -f kafka-statefulset.yaml


### Useful commands:
* kubectl get storageclass
* kind delete cluster --name kafka-cluster
* kind create cluster --config kind-config.yaml
* kubectl get pvc -n kafka

