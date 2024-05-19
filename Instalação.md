Este guia fornecerá instruções detalhadas sobre como configurar e executar o projeto em seu ambiente local.

## 🛠️ Requisitos do Sistema
Antes de iniciar a instalação, certifique-se de que seu sistema atenda aos seguintes requisitos:

- Node.js (https://nodejs.org/en/download): preferencialmente, 20.13 LTS.
- Docker (opcional, para ambiente de desenvolvimento)
- Git (https://git-scm.com/): Latest Version.
- PostgreSQL (se não estiver usando Docker para o banco de dados)

## 📋 Passo a Passo

Siga estes passos para configurar o projeto em seu ambiente local:

#### 1️⃣ Clonar o Repositório

Clone o repositório do projeto para o seu ambiente local:
```bash
git clone https://github.com/Painel-Solidario-RS/Painel-Solidario-RS.git
```
#### 2️⃣ Configurar o Frontend local
#### 3️⃣ Configurar o Backend local
#### 4️⃣ Configurar o Docker, caso não tiver o PostgreSQL

---
## 🖥️ Configurando o Frontend
Pelo terminal, navegue até o diretório do Frontend
```bash
cd seu-projeto/apps/web
```
Instale as dependências
```bash
npm i
```
Execute em modo de desenvolvimento
```bash
npm run dev
```
Acesse o servidor do frontend local no navegador (irá abrir automaticamente)
```bash
http://localhost:3000
````

---
## 🔙 Configurando o Backend
Pelo terminal, navegue até o diretório do Backend
```bash
cd seu-projeto/apps/backend
```
Instale as dependências
```bash
npm i
```
Execute em modo de desenvolvimento
```bash
npm run start:dev
```
## 🗄️ Configurando o Banco de Dados Localmente

Acessar a raíz do projeto e criar um arquivo `.env` nessa pasta, conforme a estrutura do `.env.sample`:
```bash
cp .env.sample .env
```
📦 **Executando o banco localmente para desenvolvimento**

Para iniciar o banco pelo docker, executar o `docker-compose` para subir o banco localmente:
```bash
docker-compose -f docker-compose.dev.yml --env-file .env up -d --force-recreate
``` 
Caso não exista `docker-compose` na máquina, executar:
```bash
docker compose -f docker-compose.dev.yml --env-file .env up -d --force-recreate
```

🌍 **Executando ambas aplicações (db + app sem live-reload)**

Para iniciar o banco pelo docker, executar o `docker-compose` para subir o banco localmente:
```bash 
docker-compose up -d
```
Caso não exista `docker-compose` na máquina, executar:
```bash
docker compose up -d
```

## 📑 Migrations
Pelo terminal, para sincronizar o banco de produção, será usado Migrations. Para gerá-las use 
```bash
npm run typeorm migration:generate -- <NOME_DA_MIGRATION> -d <CAMINHO_DO_DATA_SOURCE>
```
O caminho do data source a partir da raíz do projeto é `./src/database/data-source.ts`
