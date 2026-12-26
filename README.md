# jamesir-cloud-lab
Laboratório prático de engenharia de cloud na AWS, com foco em arquiteturas orientadas a eventos, infraestrutura como código (Terraform), microsserviços, computação serverless e segurança em cloud.

## Visão geral
O projeto implementa uma plataforma de processamento de dados na AWS, baseada em arquitetura orientada a eventos. A solução contempla ingestão de arquivos, processamento síncrono e assíncrono, persistência relacional e publicação de eventos, com infraestrutura gerenciada por Terraform.

## Arquitetura

```mermaid
flowchart TD
    A[Arquivo recebido] --> B[Lambda Python]
    B --> C[API Gateway]
    B --> D[SQS]
    C --> E[Resultado síncrono]
    D --> F[Resultado assíncrono]
```
