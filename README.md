# Projeto CI/CD com GitLab Runner, AWS EC2 e Docker

## Visão Geral

Este projeto foi desenvolvido como uma prática de implementação de um ambiente completo de CI/CD, utilizando GitLab Runner em uma instância AWS EC2 para automatizar o processo de build, publicação e deploy de uma aplicação web containerizada com Docker.

A aplicação consiste em um site estático em HTML, CSS e JavaScript, servido por um container Apache HTTP Server.

## Objetivo

O principal objetivo deste projeto é demonstrar:

- a criação de um pipeline de integração contínua com GitLab CI/CD;
- a automação do build de uma imagem Docker;
- o push da imagem para um repositório Docker Hub;
- o deploy automático do container em uma máquina EC2;
- o uso de GitLab Runner como agente de execução do pipeline.

## Arquitetura do Projeto

O fluxo do projeto é o seguinte:

1. O código é enviado para o repositório GitLab.
2. O pipeline definido em [.gitlab-ci.yml](.gitlab-ci.yml) é executado.
3. A etapa de build cria uma imagem Docker a partir do [Dockerfile](app/tivo-1.0.0/Dockerfile).
4. A imagem é enviada para o Docker Hub.
5. A etapa de deploy executa o container na instância EC2, expondo a aplicação na porta 80.

## Estrutura do Repositório

- [app/tivo-1.0.0](app/tivo-1.0.0): arquivos da aplicação web e do Dockerfile.
- [.gitlab-ci.yml](.gitlab-ci.yml): definição do pipeline de CI/CD.
- [app/tivo-1.0.0/Dockerfile](app/tivo-1.0.0/Dockerfile): configuração da imagem Docker usada para rodar a aplicação.

## Tecnologias Utilizadas

- Docker
- GitLab CI/CD
- GitLab Runner
- AWS EC2
- Apache HTTP Server
- HTML, CSS e JavaScript

## Pipeline CI/CD

O pipeline está dividido em duas etapas:

### 1. Build

Na etapa de build, o projeto:

- monta a imagem Docker a partir da aplicação localizada em [app/tivo-1.0.0](app/tivo-1.0.0);
- publica a imagem no Docker Hub com a tag definida no pipeline.

### 2. Deploy

Na etapa de deploy, o projeto:

- baixa a imagem publicada;
- executa um container na porta 80;
- disponibiliza a aplicação para acesso via navegador.

## Como Executar Localmente

### Construir a imagem Docker

```bash
docker build -t victornbjj/aws-projeto:1.0 app/tivo-1.0.0
```

### Rodar o container localmente

```bash
docker run -dti --name aws-runner -p 80:80 victornbjj/aws-projeto:1.0
```

A aplicação ficará disponível em:

```text
http://localhost
```

## Pré-requisitos

Para que o pipeline funcione corretamente, são necessários:

- uma instância EC2 com Docker instalado;
- um GitLab Runner registrado e configurado para executar jobs Docker;
- acesso à rede para comunicação com o Docker Hub;
- credenciais válidas para publicação da imagem.

## Configurações Importantes

No arquivo [.gitlab-ci.yml](.gitlab-ci.yml), é necessário ajustar:

- o nome do repositório no Docker Hub;
- a tag da imagem, caso deseje alterar a versão;
- o tag do runner utilizado, caso o nome seja diferente.

## Considerações Finais

Este projeto representa uma implementação prática de automação de deploy utilizando containers Docker em um ambiente de integração contínua com GitLab e AWS EC2. Ele serve como base para estudos de DevOps, pipelines CI/CD, automação de infraestrutura e publicação de aplicações.

## Autor

Projeto desenvolvido como parte de estudos e prática em DevOps e CI/CD.
