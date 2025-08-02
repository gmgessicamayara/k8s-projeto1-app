# Projeto Kubernetes - App HTML

Este projeto contém os arquivos para deployment de uma aplicação Node.js no Kubernetes.

## Arquivos

- `Dockerfile`: Para criar a imagem da aplicação.
- `deployment.yml`: Deployment Kubernetes com 2 réplicas.
- `service.yml`: Serviço LoadBalancer para expor a aplicação na porta 80.

## Como usar

1. Buildar a imagem Docker:

```bash
docker build -t gmgess/app-html:latest .
```

2. Enviar a imagem para um registry (Docker Hub, por exemplo):

```bash
docker push gmgess/app-html:latest
```

3. Aplicar os manifests no cluster Kubernetes:

```bash
kubectl apply -f deployment.yml
kubectl apply -f service.yml
```

4. Verificar o serviço e o IP externo (se disponível):

```bash
kubectl get svc app-html-service
```
