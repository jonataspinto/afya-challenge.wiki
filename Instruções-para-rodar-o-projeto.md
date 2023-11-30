## Requisitos
- nodeJS versão 18 ou mais recente

----

## Executar projeto em modo de desenvolvimento
#### Instale as dependencias
  ```bash
    npm install
  ```
#### Inicie a aplicação
 ```bash
    npm run dev
  ```
Abra [http://localhost:3000](http://localhost:3000) para visualizar no seu browser.

### Rodando com Docker

#### Requisitos

Instale o [Docker Desktop](https://docs.docker.com/get-docker/) para Mac, Windows ou Linux. `Docker Desktop` inclui `Docker Compose`` como parte da instalação.

#### Iniciar servidor de desenvolvimento:

Build da imagem:

```shell
  docker compose build
```

Rodando o container da aplicação:

```shell
  docker compose up -d
```

Acesse [localhost:3000](http://localhost:3000) para visualizar em seu navegador. :tada:

----

## Build para produção

  ```bash
    npm run build
  ```
#### executando aplicação pronta para produção  
  ```bash
    npm run start
  ```
>**Note**
>
> - Qualquer alteração enviada para a branch `main` acionará o fluxo de deploy para https://afya-challenge-jon.netlify.app/.
---
## Executar testes
  ```bash
    npm run test
  ```
#### cobertura de testes (coverage)
  ```bash
    npm run test:coverage
  ```
#### modo watch
  ```bash
    npm run test:watch
  ```

### Testes e2e:

> **Note**
> O cypress está configurado para acessar o ambiente http://localhost:3000, então o projeto deve estar rodando antes de executar o comando de testes.

Rodando os testes:

```shell
  npm run test:cypress
```

