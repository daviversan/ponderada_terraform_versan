# Provisionamento de Infraestrutura na AWS com Terraform

Documentação da ponderada de **Infraestrutura como Código (IaC)** utilizando
[Terraform](https://www.terraform.io/) para provisionar uma instância **EC2** na
**Amazon Web Services (AWS)**.

O trabalho segue o tutorial oficial da HashiCorp:
[Build Infrastructure — AWS Get Started](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-create).

---

## Sumário

1. [Objetivo](#1-objetivo)
2. [Pré-requisitos](#2-pré-requisitos)
3. [Estrutura do repositório](#3-estrutura-do-repositório)
4. [Passo a passo executado](#4-passo-a-passo-executado)
   - [4.1. Instalação e configuração da AWS CLI](#41-instalação-e-configuração-da-aws-cli)
   - [4.2. Definição do código Terraform](#42-definição-do-código-terraform)
   - [4.3. `terraform init`](#43-terraform-init)
   - [4.4. `terraform fmt` e `terraform validate`](#44-terraform-fmt-e-terraform-validate)
   - [4.5. `terraform plan`](#45-terraform-plan)
   - [4.6. `terraform apply`](#46-terraform-apply)
5. [Itens provisionados na nuvem](#5-itens-provisionados-na-nuvem)
6. [Destruindo a infraestrutura](#6-destruindo-a-infraestrutura)
7. [Conclusão](#7-conclusão)

---

## 1. Objetivo

Provisionar, de forma declarativa e reprodutível, uma instância de máquina
virtual (**EC2**) na AWS utilizando o Terraform, evidenciando todo o ciclo de
vida da infraestrutura: escrita do código, inicialização, planejamento,
aplicação e verificação dos recursos criados na nuvem.

---

## 2. Pré-requisitos

| Ferramenta | Versão utilizada | Função |
|------------|------------------|--------|
| Terraform  | `1.15.6`         | Ferramenta de IaC que provisiona os recursos |
| AWS CLI    | `2.x`            | Autenticação e interação com a conta AWS |
| Provider AWS (`hashicorp/aws`) | `5.100.0` (constraint `~> 5.92`) | Plugin do Terraform para a AWS |
| Conta AWS  | —                | Conta com credenciais (Access Key / Secret Key) |

---

## 3. Estrutura do repositório

```
ponderada_terraform_versan/
├── README.md
├── .gitignore
├── docs/
│   └── images/                     # Prints utilizados nesta documentação
└── learn-terraform-get-started-aws/
    ├── terraform.tf                # Configuração do Terraform e do provider
    ├── main.tf                     # Definição dos recursos (AMI + EC2)
    ├── .terraform.lock.hcl         # Lock das versões dos providers
    └── terraform.tfstate           # Estado da infraestrutura (não versionado)
```

> **Observação:** os arquivos de estado (`*.tfstate`) e credenciais ficam fora do
> controle de versão por meio do [.gitignore](.gitignore), seguindo as boas
> práticas de segurança.

---

## 4. Passo a passo executado

### 4.1. Instalação e configuração da AWS CLI

Antes de utilizar o Terraform, é necessário autenticar-se na AWS. A AWS CLI foi
instalada e configurada com as credenciais da conta:

```bash
aws configure
# AWS Access Key ID     [********************]
# AWS Secret Access Key [********************]
# Default region name   [us-west-2]
# Default output format  [json]
```

> **Propósito:** o Terraform reutiliza as credenciais configuradas na AWS CLI
> para autenticar-se e criar recursos na conta.

![Configuração da AWS CLI](docs/images/aws_user_terraform.png)

---

### 4.2. Definição do código Terraform

O código está dividido em dois arquivos dentro de
[learn-terraform-get-started-aws/](learn-terraform-get-started-aws/).

**[terraform.tf](learn-terraform-get-started-aws/terraform.tf)** — declara o
provider AWS e a versão mínima do Terraform:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.92"
    }
  }

  required_version = ">= 1.2"
}
```

**[main.tf](learn-terraform-get-started-aws/main.tf)** — define a região, busca
dinamicamente a AMI mais recente do Ubuntu 24.04 e provisiona a instância EC2:

```hcl
provider "aws" {
  region = "us-west-2"
}

data "aws_ami" "ubuntu" {
  most_recent = true

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }

  owners = ["099720109477"] # Canonical
}

resource "aws_instance" "app_server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t2.micro"

  tags = {
    Name = "learn-terraform"
  }
}
```

> **Propósito:**
> - O bloco `data "aws_ami"` consulta a AMI Ubuntu mais recente, evitando IDs
>   fixos que ficam obsoletos.
> - O recurso `aws_instance` cria uma máquina virtual `t2.micro` (elegível ao
>   *free tier*) com a tag `learn-terraform`.

---

### 4.3. `terraform init`

Inicializa o diretório de trabalho, baixando o provider da AWS.

```bash
terraform init
```

```text
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 5.92"...
- Installing hashicorp/aws v5.100.0...
- Installed hashicorp/aws v5.100.0 (signed by HashiCorp)

Terraform has been successfully initialized!
```

> **Propósito:** preparar o ambiente, instalar o provider e gerar o arquivo de
> lock (`.terraform.lock.hcl`).

![Resultado do terraform init](docs/images/terraform_init.png)

---

### 4.4. `terraform fmt` e `terraform validate`

Formata e valida a sintaxe e a consistência da configuração.

```bash
terraform fmt
terraform validate
```

```text
Success! The configuration is valid.
```

> **Propósito:** garantir que o código está bem formatado e que não há erros
> antes de planejar a infraestrutura.

![Resultado do terraform validate](docs/images/terraform_validate.png)

---

### 4.5. `terraform plan`

Gera o plano de execução, mostrando o que será criado **sem aplicar nada**.

```bash
terraform plan
```

```text
Terraform will perform the following actions:

  # aws_instance.app_server will be created
  + resource "aws_instance" "app_server" {
      + ami                          = "ami-096f5760b00bcd95c"
      + instance_type                = "t2.micro"
      + availability_zone            = (known after apply)
      + public_ip                    = (known after apply)
      + tags                         = {
          + "Name" = "learn-terraform"
        }
      # ...
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

> **Propósito:** revisar previamente as mudanças. O `+` indica recurso a ser
> criado. Neste caso: **1 recurso a adicionar**.

![Resultado do terraform plan](docs/images/terraform_plan.png)

---

### 4.6. `terraform apply`

Aplica o plano e provisiona efetivamente os recursos na AWS.

```bash
terraform apply
# Digite "yes" para confirmar
```

```text
aws_instance.app_server: Creating...
aws_instance.app_server: Still creating... [10s elapsed]
aws_instance.app_server: Creation complete after 22s [id=i-01caee44882f24f0c]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

> **Propósito:** criar a instância EC2 na nuvem. Ao final, o Terraform registra
> o estado em `terraform.tfstate`.

![Resultado do terraform apply](docs/images/terraform_apply.png)

---

## 5. Itens provisionados na nuvem

A execução do `terraform apply` criou os recursos abaixo, confirmados pelo
arquivo de estado (`terraform.tfstate`):

### 5.1. Instância EC2

| Atributo | Valor |
|----------|-------|
| **ID da instância** | `i-01caee44882f24f0c` |
| **Tipo** | `t2.micro` |
| **AMI** | `ami-096f5760b00bcd95c` (Ubuntu 24.04 LTS) |
| **Estado** | `running` |
| **Região** | `us-west-2` |
| **Zona de disponibilidade** | `us-west-2c` |
| **IP público** | `35.89.187.99` |
| **DNS público** | `ec2-35-89-187-99.us-west-2.compute.amazonaws.com` |
| **IP privado** | `172.31.4.255` |
| **Tag** | `Name = learn-terraform` |
| **Volume raiz** | 8 GB, `gp3` |

#### Evidência no Console da AWS

A instância pode ser verificada no console da AWS, em **EC2 → Instances**:

![Instância EC2 no Console da AWS](docs/images/ec2_instance.png)

### 5.2. Recurso de dados (data source)

Além da instância, o Terraform consultou (sem criar) a AMI mais recente do
Ubuntu 24.04 por meio do `data "aws_ami" "ubuntu"`, resolvendo dinamicamente o
ID `ami-096f5760b00bcd95c`.

---

## 6. Destruindo a infraestrutura

Para evitar custos, os recursos podem ser removidos com:

```bash
terraform destroy
# Digite "yes" para confirmar
```

```text
aws_instance.app_server: Destroying... [id=i-01caee44882f24f0c]
aws_instance.app_server: Destruction complete after 31s

Destroy complete! Resources: 1 destroyed.
```

> **Propósito:** remover todos os recursos provisionados, retornando a conta ao
> estado inicial.

![Resultado do terraform destroy](docs/images/terraform_destroy.png)

---

## 7. Conclusão

Por meio do Terraform, foi possível provisionar uma instância EC2 na AWS de
forma totalmente declarativa, demonstrando os principais comandos do fluxo de
trabalho de IaC (`init`, `validate`, `plan`, `apply` e `destroy`). A abordagem
garante **reprodutibilidade**, **versionamento** e **rastreabilidade** da
infraestrutura, eliminando a necessidade de configuração manual no console.
