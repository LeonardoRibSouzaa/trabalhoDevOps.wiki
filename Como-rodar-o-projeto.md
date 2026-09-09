# Como rodar o projeto

## Pré-requisitos
- Node.js 24 ou superior
- Git
- Docker

## Opção 1 — Localmente
```bash
git clone https://github.com/LeonardoRibSouzaa/trabalhoDevOps.git
cd trabalhoDevOps
npm install
npm run dev
Aplicação disponível em http://localhost:5173

Opção 2 — Via Docker

docker compose up --build
Aplicação disponível em http://localhost:8080

O container usa build multi-stage: a etapa 1 (Node 24) compila a aplicação com
npm run build; a etapa 2 (Nginx Alpine) serve apenas os arquivos estáticos
gerados. A imagem final não contém o código-fonte nem o Node.