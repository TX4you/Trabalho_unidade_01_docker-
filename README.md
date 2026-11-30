# Guess Game — Docker Compose

## 1. Identificação do trabalho

**Instituição:** PUC Minas  
**Disciplina:** Conteinerização e Orquestração com Kubernetes  
**Unidade:** 01 — Docker  
**Trabalho:** Implementação de Estrutura com Docker Compose

---

## 2. Objetivo

Este projeto tem como objetivo implementar uma arquitetura conteinerizada utilizando Docker Compose para a aplicação Guess Game, disponibilizada originalmente como material da disciplina.

A solução contempla:

- Conteinerização do backend Python com Flask;
- Conteinerização do frontend React;
- Utilização do PostgreSQL como banco de dados;
- NGINX como servidor web e proxy reverso;
- Balanceamento de carga entre instâncias do backend;
- Persistência dos dados;
- Reinício automático dos containers;
- Isolamento de redes;
- Verificação de disponibilidade dos serviços;
- Versionamento independente das imagens Docker;
- Facilidade de instalação, execução e manutenção.

A proposta concentra-se na infraestrutura de execução da aplicação, sem necessidade de reformulação das funcionalidades originais do jogo.

---

## 3. Arquitetura da solução

A arquitetura é composta por três serviços, distribuídos inicialmente em quatro containers.

```text
                     USUÁRIO
                        |
                   Porta 8080
                        |
                +---------------+
                |     NGINX     |
                | React + Proxy |
                +---------------+
                        |
                   app-network
                        |
                Balanceamento
                  Round Robin
                   /         \
                  /           \
        +-----------+     +-----------+
        | Backend 1 |     | Backend 2 |
        |   Flask   |     |   Flask   |
        | Porta 5000|     | Porta 5000|
        +-----------+     +-----------+
                  \           /
                   \         /
                   data-network
                        |
                +---------------+
                |  PostgreSQL   |
                |  Porta 5432   |
                +---------------+
                        |
                +---------------+
                | postgres_data |
                | Volume Docker |
                +---------------+
```

O NGINX é o único serviço com porta publicada no host. O backend e o banco de dados comunicam-se por meio das redes internas do Docker.

### 3.1. Serviços

| Serviço        | Tecnologia     | Instâncias | Porta interna |
| -------------- | -------------- | ---------: | ------------: |
| Frontend       | React + NGINX  |          1 |            80 |
| Backend        | Python + Flask |          2 |          5000 |
| Banco de dados | PostgreSQL     |          1 |          5432 |

---

## 4. Tecnologias utilizadas

| Tecnologia     | Versão                    | Finalidade                      |
| -------------- | ------------------------- | ------------------------------- |
| Python         | 3.12 Slim                 | Ambiente de execução do backend |
| Flask          | Conforme requirements.txt | API da aplicação                |
| Node.js        | 18.17.0                   | Construção do frontend React    |
| React          | Conforme package.json     | Interface gráfica               |
| NGINX          | 1.28 Alpine               | Servidor web e proxy reverso    |
| PostgreSQL     | 16 Alpine                 | Banco de dados relacional       |
| Docker         | Versão compatível         | Conteinerização                 |
| Docker Compose | V2                        | Orquestração dos containers     |

As versões de Python e Node.js foram mantidas conforme a orientação apresentada no enunciado do trabalho.

---

## 5. Estrutura do repositório

```text
.
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── README.md
├── requirements.txt
├── requirements-dev.txt
├── requirements-freeze.txt
├── run.py
├── start-backend.sh
├── guess/
├── repository/
├── tests/
└── frontend/
    ├── .dockerignore
    ├── .gitignore
    ├── Dockerfile
    ├── nginx.conf
    ├── default.conf
    ├── package.json
    ├── package-lock.json
    ├── public/
    └── src/
```

### 5.1. Principais arquivos de infraestrutura

| Arquivo             | Responsabilidade                                         |
| ------------------- | -------------------------------------------------------- |
| docker-compose.yml  | Definição e orquestração dos serviços                    |
| Dockerfile          | Construção da imagem do backend                          |
| frontend/Dockerfile | Construção do frontend e configuração do NGINX           |
| frontend/nginx.conf | Proxy reverso e balanceamento de carga                   |
| .env.example        | Modelo de configuração do ambiente                       |
| .dockerignore       | Exclusão de arquivos desnecessários do contexto de build |
| .gitignore          | Proteção de arquivos locais e configurações sensíveis    |

---

## 6. Decisões de design

### 6.1. Conteinerização do backend

O backend utiliza a imagem `python:3.12-slim`, preservando a versão de Python utilizada no desenvolvimento da aplicação original.

As dependências são instaladas a partir do arquivo `requirements.txt`.

A utilização de uma imagem Slim reduz a quantidade de componentes desnecessários no ambiente de execução.

O processo Flask é executado por um usuário não privilegiado, denominado `appuser`, aplicando o princípio do menor privilégio.

O backend utiliza a porta interna 5000 e não possui publicação direta de porta no host.

### 6.2. Conteinerização do frontend

O Dockerfile do frontend utiliza a estratégia Multi-Stage Build.

**Primeiro estágio — Build:**

- Utiliza Node.js 18.17.0;
- Instala as dependências da aplicação;
- Utiliza o package-lock.json para instalação reproduzível;
- Compila a aplicação React;
- Gera os arquivos estáticos de distribuição.

**Segundo estágio — Runtime:**

- Utiliza NGINX 1.28 Alpine;
- Recebe apenas os arquivos compilados do frontend;
- Disponibiliza a aplicação web;
- Encaminha as requisições da API ao backend.

Essa estratégia reduz o tamanho da imagem final e evita a necessidade de manter o Node.js no ambiente de execução do frontend.

### 6.3. Proxy reverso

O NGINX centraliza o acesso à aplicação.

As requisições destinadas ao frontend são atendidas diretamente pelos arquivos estáticos do React.

As requisições iniciadas com `/api/` são encaminhadas às instâncias do backend Flask, removendo o prefixo `/api/` antes do encaminhamento.

Essa abordagem permite utilizar uma única URL de acesso à aplicação e reduz a exposição direta dos serviços internos.

### 6.4. Balanceamento de carga

O Docker Compose configura inicialmente duas réplicas do backend.

O NGINX utiliza um agrupamento de servidores denominado `backend_pool`, associado ao serviço `backend` na porta 5000.

O algoritmo de distribuição utilizado é o Round Robin, comportamento padrão do NGINX, que distribui as requisições entre as instâncias disponíveis.

A resolução dinâmica de nomes utiliza o DNS interno do Docker, permitindo que o NGINX acompanhe alterações nos endereços IP das instâncias.

A configuração também contempla tratamento de falhas de comunicação e novas tentativas de encaminhamento quando aplicável.

Essa estratégia permite:

- Distribuir requisições entre múltiplas instâncias;
- Reduzir a dependência de um único container de backend;
- Facilitar a escalabilidade horizontal;
- Melhorar a disponibilidade da camada de aplicação.

### 6.5. Banco de dados PostgreSQL

O PostgreSQL é executado em um container independente, utilizando a imagem `postgres:16-alpine`.

Todas as instâncias do backend utilizam o mesmo banco de dados, permitindo compartilhar os registros e o estado persistente da aplicação.

O banco de dados não possui porta publicada no host e está conectado exclusivamente à rede de dados.

---

## 7. Redes Docker

A arquitetura utiliza duas redes do tipo Bridge.

### 7.1. app-network

Responsável pela comunicação entre o NGINX e as instâncias do backend.

Serviços participantes:

- Frontend;
- Backend.

### 7.2. data-network

Responsável pela comunicação entre as instâncias do backend e o PostgreSQL.

Serviços participantes:

- Backend;
- PostgreSQL.

Essa rede é configurada como interna, restringindo sua conectividade externa.

### 7.3. Justificativa

A separação das redes reduz a exposição desnecessária dos serviços e estabelece uma segmentação entre a camada de apresentação, aplicação e armazenamento.

O frontend não precisa acessar diretamente o PostgreSQL.

| Serviço    | app-network | data-network |
| ---------- | ----------- | ------------ |
| Frontend   | Sim         | Não          |
| Backend    | Sim         | Sim          |
| PostgreSQL | Não         | Sim          |

---

## 8. Persistência de dados

O PostgreSQL utiliza um volume Docker denominado `postgres_data`.

O volume é montado no diretório:

```text
/var/lib/postgresql/data
```

A configuração permite que os dados permaneçam armazenados independentemente da substituição ou recriação do container do banco de dados.

O armazenamento utiliza o driver local do Docker.

A remoção dos containers não implica automaticamente a remoção dos dados armazenados no volume.

Entretanto, a exclusão explícita do volume ocasionará a perda dos dados persistidos.

---

## 9. Resiliência e disponibilidade

### 9.1. Reinício automático

Todos os serviços utilizam a política:

```yaml
restart: unless-stopped
```

Essa política permite o reinício automático dos containers quando seus processos são encerrados inesperadamente, respeitando as interrupções realizadas manualmente pelo administrador.

### 9.2. Healthchecks

A arquitetura utiliza verificações de disponibilidade para identificar o estado dos serviços.

| Serviço    | Verificação                         |
| ---------- | ----------------------------------- |
| PostgreSQL | pg_isready                          |
| Backend    | Requisição HTTP ao endpoint /health |
| Frontend   | Requisição HTTP ao servidor NGINX   |

Os healthchecks permitem identificar containers que estão em execução, mas não apresentam condições adequadas de funcionamento.

A política de reinício atua sobre o encerramento do processo do container. Um estado `unhealthy`, isoladamente, não provoca necessariamente seu reinício automático.

### 9.3. Dependências entre serviços

O backend aguarda o PostgreSQL apresentar estado saudável antes de iniciar.

O frontend aguarda o backend apresentar estado saudável antes de iniciar.

Essa estratégia reduz problemas relacionados à ordem de inicialização dos serviços.

### 9.4. Limites da arquitetura

A utilização de múltiplas instâncias do backend aumenta a disponibilidade da camada de aplicação.

Entretanto, o PostgreSQL e o NGINX possuem inicialmente apenas uma instância cada.

Portanto, a solução apresenta mecanismos de recuperação de falhas, mas não constitui uma arquitetura de alta disponibilidade integral ou distribuída entre múltiplos hosts.

---

## 10. Pré-requisitos

Para executar o projeto, é necessário possuir:

- Git;
- Docker Engine ou Docker Desktop;
- Docker Compose V2;
- Acesso à internet para obtenção das imagens e dependências;
- Porta 8080 disponível no host.

Não é necessário instalar Python, Node.js, PostgreSQL ou NGINX diretamente no sistema operacional.

Verifique as instalações:

```bash
docker --version
docker compose version
git --version
```

---

## 11. Instalação e execução

### 11.1. Clonar o repositório

```bash
git clone https://github.com/TX4you/Trabalho_unidade_01_docker-.git
```

Acessar o diretório:

```bash
cd Trabalho_unidade_01_docker-
```

### 11.2. Configurar as variáveis de ambiente

Criar o arquivo `.env` a partir do modelo disponibilizado:

```bash
cp .env.example .env
```

Variáveis disponíveis:

| Variável          | Valor padrão       | Finalidade                   |
| ----------------- | ------------------ | ---------------------------- |
| APP_PORT          | 8080               | Porta externa da aplicação   |
| BACKEND_VERSION   | 1.0.0              | Versão da imagem do backend  |
| FRONTEND_VERSION  | 1.0.0              | Versão da imagem do frontend |
| POSTGRES_VERSION  | 16-alpine          | Versão da imagem PostgreSQL  |
| POSTGRES_DB       | guess_game         | Nome do banco                |
| POSTGRES_USER     | guess_user         | Usuário do banco             |
| POSTGRES_PASSWORD | guess_dev_password | Senha de desenvolvimento     |

As credenciais disponibilizadas são destinadas exclusivamente ao ambiente de demonstração e desenvolvimento.

O arquivo `.env` não deve ser versionado.

### 11.3. Validar a configuração

```bash
docker compose config --quiet
```

A ausência de mensagens de erro indica que a configuração foi interpretada corretamente pelo Docker Compose.

### 11.4. Construir as imagens e iniciar os serviços

```bash
docker compose up -d --build
```

O Docker Compose realizará:

1. Obtenção das imagens base;
2. Construção da imagem do backend;
3. Construção da imagem do frontend;
4. Criação das redes;
5. Criação do volume PostgreSQL;
6. Inicialização do banco de dados;
7. Inicialização das instâncias do backend;
8. Inicialização do frontend NGINX.

### 11.5. Verificar os containers

```bash
docker compose ps
```

A configuração inicial prevê quatro containers:

- Um PostgreSQL;
- Dois backends Flask;
- Um frontend NGINX.

Aguardar até que os serviços estejam em execução e apresentem estado saudável.

---

## 12. URL de acesso à aplicação

Após a inicialização dos serviços, acessar pelo navegador:

**http://localhost:8080**

Caso a variável `APP_PORT` seja alterada, utilizar a porta correspondente.

O endpoint de verificação do backend, disponibilizado por meio do proxy reverso, pode ser consultado com:

```bash
curl -i http://localhost:8080/api/health
```

---

## 13. Operação e manutenção

### 13.1. Consultar os containers

```bash
docker compose ps
```

### 13.2. Consultar os logs

```bash
docker compose logs -f
```

### 13.3. Consultar logs individuais

```bash
docker compose logs -f backend
```

```bash
docker compose logs -f frontend
```

```bash
docker compose logs -f postgres
```

### 13.4. Reiniciar os serviços

```bash
docker compose restart
```

### 13.5. Parar os serviços

```bash
docker compose stop
```

### 13.6. Inicializar novamente

```bash
docker compose start
```

### 13.7. Remover os containers preservando os dados

```bash
docker compose down
```

O volume PostgreSQL permanece armazenado.

### 13.8. Remoção completa do ambiente

```bash
docker compose down -v
```

**ATENÇÃO:** este comando remove também os volumes associados ao projeto, ocasionando a perda dos dados armazenados no PostgreSQL.

Utilizar apenas quando for necessário eliminar completamente o ambiente e seus dados.

---

## 14. Atualização dos componentes

A arquitetura permite versionar e atualizar os componentes de forma independente.

As versões são centralizadas no arquivo `.env`.

### 14.1. Atualização do backend

Após disponibilizar uma nova versão dos arquivos do backend, alterar:

```dotenv
BACKEND_VERSION=1.1.0
```

Construir e atualizar exclusivamente o serviço backend:

```bash
docker compose build backend
docker compose up -d --no-deps backend
```

O frontend e o PostgreSQL não precisam ser reconstruídos.

### 14.2. Atualização do frontend

Alterar:

```dotenv
FRONTEND_VERSION=1.1.0
```

Construir e atualizar exclusivamente o serviço frontend:

```bash
docker compose build frontend
docker compose up -d --no-deps frontend
```

O backend e o PostgreSQL permanecem independentes dessa atualização.

### 14.3. Atualização do PostgreSQL

Alterar a variável para uma versão compatível da imagem PostgreSQL:

```dotenv
POSTGRES_VERSION=16-alpine
```

Obter a imagem atualizada:

```bash
docker compose pull postgres
```

Recriar o serviço:

```bash
docker compose up -d --no-deps postgres
```

O volume persistente continuará associado ao serviço.

Antes de realizar atualizações do banco de dados, recomenda-se efetuar backup.

Atualizações entre versões principais do PostgreSQL possuem requisitos específicos de migração. Não devem ser realizadas apenas substituindo a versão da imagem.

### 14.4. Atualização utilizando imagens previamente construídas

Caso as imagens correspondentes às versões desejadas já estejam publicadas em um registry acessível, é possível obtê-las e atualizar os componentes sem reconstruir localmente:

```bash
docker compose pull backend
docker compose up -d --no-build --no-deps backend
```

```bash
docker compose pull frontend
docker compose up -d --no-build --no-deps frontend
```

Essa estratégia depende da publicação prévia das imagens com os nomes e versões configurados no Compose.

### 14.5. Benefícios do
