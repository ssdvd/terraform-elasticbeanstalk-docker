# terraform-elasticbeanstalk-docker

Infraestrutura como código para rodar uma API Django em container no AWS Elastic Beanstalk, com ambientes de homologação e produção provisionados pelo Terraform.

Projeto da formação de Infraestrutura como Código da Alura.

## O que é provisionado

| Arquivo | Recursos |
| --- | --- |
| [`infra/beanstalk.tf`](infra/beanstalk.tf) | Aplicação, ambiente (plataforma Docker em Amazon Linux 2023) e versão da aplicação |
| [`infra/ecr.tf`](infra/ecr.tf) | Repositório de imagens no ECR |
| [`infra/s3.tf`](infra/s3.tf) | Bucket com o pacote de deploy (`.zip` com o `Dockerrun.aws.json`) |
| [`infra/role.tf`](infra/role.tf) | Role e instance profile das instâncias do Beanstalk |

O Elastic Beanstalk cuida das instâncias EC2, do Auto Scaling e do deploy; o Terraform só descreve a aplicação e os limites.

## Ambientes

| Variável | homolog | prod |
| --- | --- | --- |
| `nome` | `homolog` | `producao` |
| `ambiente` | `env-homolog` | `env-prod` |
| `maquina` | `t2.micro` | `t2.micro` |
| `max` (instâncias) | 3 | 5 |

Cada ambiente guarda o state em uma chave própria do mesmo bucket S3.

## A aplicação

A pasta [`app-clientes/`](app-clientes) tem a API de exemplo do curso: Django REST Framework com um cadastro de clientes (`/clientes`). O [`Dockerfile`](app-clientes/Dockerfile) instala as dependências, roda as migrações, carrega os dados iniciais e sobe o servidor na porta `8000`.

## Pré-requisitos

- [Terraform](https://developer.hashicorp.com/terraform/install) 1.2 ou superior
- AWS CLI com credenciais no perfil `default`
- Docker
- Um bucket S3 para o state remoto (ajuste o nome nos arquivos `backend.tf`)

## Como usar

O exemplo usa produção; para homologação, troque `prod` por `homolog` e `producao` por `homolog`.

1. Gere o pacote de deploy dentro da pasta do ambiente. O `Dockerrun.aws.json` aponta para a imagem no ECR, então ajuste o endereço para a sua conta:

   ```bash
   cd env/prod
   zip producao.zip Dockerrun.aws.json
   ```

2. Crie a infraestrutura:

   ```bash
   terraform init
   terraform apply
   ```

3. Builde e envie a imagem para o ECR criado:

   ```bash
   docker build -t producao:v1 ../../app-clientes
   aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin SUA_CONTA.dkr.ecr.us-east-2.amazonaws.com
   docker tag producao:v1 SUA_CONTA.dkr.ecr.us-east-2.amazonaws.com/producao:v1
   docker push SUA_CONTA.dkr.ecr.us-east-2.amazonaws.com/producao:v1
   ```

4. Atualize o ambiente para a versão publicada:

   ```bash
   aws elasticbeanstalk update-environment --environment-name env-prod --version-label env-prod
   ```

Para remover tudo, rode `terraform destroy`.

## Segurança

O app lê a configuração do ambiente: defina `DJANGO_SECRET_KEY` nas propriedades de ambiente do Beanstalk (sem ela, uma chave aleatória é gerada a cada início). `DJANGO_DEBUG` fica desligado por padrão; use `DJANGO_DEBUG=1` só localmente.

## Estrutura

```
app-clientes/   # API Django + Dockerfile
infra/          # módulo: Beanstalk, ECR, S3 e IAM
env/homolog/    # ambiente de homologação
env/prod/       # ambiente de produção + Dockerrun.aws.json
notes/          # anotações das aulas
```
