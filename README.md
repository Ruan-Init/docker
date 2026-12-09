# docker — API Express em container Docker

![Node.js](https://img.shields.io/badge/Node.js-14-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)

Demo de uma API mínima em Express rodando dentro de um container Docker, com um manifesto Kubernetes de exemplo para deploy.

## O que faz

- Uma rota `GET /` que responde `Olá, Docker!`
- `Dockerfile` com a imagem Node.js 14 e a aplicação na porta 3000
- `deployment.yaml` com um Deployment Kubernetes de exemplo (3 réplicas, imagem `ruab28/teste`)

> Projeto de estudo/demo — não há demo online. Para ver funcionando, rode localmente ou no Docker.

## Stack

- Node.js 14
- Express 4
- Docker
- Kubernetes (manifesto de exemplo)

## Como rodar

### Local (Node.js)

```bash
npm install
node index.js
```

Acesse http://localhost:3000 — deve responder `Olá, Docker!`

### Com Docker

```bash
docker build -t teste-docker .
docker run -p 3000:3000 teste-docker
```

### Com Kubernetes (exemplo)

```bash
kubectl apply -f deployment.yaml
```

> O manifesto aponta para a imagem `ruab28/teste` no Docker Hub — ajuste o nome da imagem para a sua antes de aplicar.

## Endpoints

| Método | Rota | Resposta |
| ------ | ---- | -------- |
| GET | `/` | `Olá, Docker!` |

## Estrutura

```
.
├── index.js          # API Express (GET /)
├── Dockerfile        # Imagem Node 14, porta 3000
├── deployment.yaml   # Deployment Kubernetes (3 réplicas)
├── .dockerignore
├── package.json
└── package-lock.json
```
