# jamesir-cloud-lab
Laboratório prático de engenharia de cloud na AWS, com foco em arquiteturas orientadas a eventos, infraestrutura como código (Terraform), microsserviços, computação serverless e segurança em cloud.

## Visão geral
O projeto implementa uma plataforma de processamento de dados na AWS, baseada em arquitetura orientada a eventos. A solução contempla ingestão de arquivos, processamento síncrono e assíncrono, persistência relacional e publicação de eventos, com infraestrutura gerenciada por Terraform.

## Arquitetura

```mermaid
flowchart TD
    A[S3 Inbound] -->|Notificação de objeto criado| B[Lambda Python]

    B -->|Consulta credenciais| SM[Secrets Manager]

    B -->|Registros síncronos| C[API Gateway]
    B -->|Registros assíncronos| D[SQS]

    D -.-> DLQ[Dead Letter Queue]

    C --> E[API Go - EKS/ECS]
    D --> F[Worker Go - EKS/ECS]

    E -.->|Consulta credenciais via IRSA| SM
    F -.->|Consulta credenciais via IRSA| SM

    E --> G[Amazon RDS / Aurora]
    F --> G

    G -.->|Consulta dados consolidados| H[Finalização e geração do arquivo - A definir]
    H --> I[S3 Outbound]
    I -->|Object Created Event| J[EventBridge]
    J --> K[Notificações / Outros consumidores]
```

A arquitetura está em evolução. As decisões sobre os serviços de computação e alguns componentes de processamento serão definidas durante o desenvolvimento.

## Stack tecnológica

- **Cloud:** Amazon Web Services (AWS)
- **Infraestrutura como código:** Terraform
- **Ingestão e processamento de arquivos:** Python
- **API e Workers:** Go
- **Banco de dados:** PostgreSQL (RDS PostgreSQL / Aurora PostgreSQL)
- **Mensageria:** Amazon SQS
- **Armazenamento:** Amazon S3

## Repositórios

Os repositórios abaixo compõem a solução e serão disponibilizados conforme sua implementação.

| Repositório | Responsabilidade |
|---|---|
| jamesir-cloud-lab | Visão geral e ponto central do projeto. Documentação técnica e decisões arquiteturais |
| jamesir-cloud-lab-infra | Infraestrutura AWS com Terraform |
| jamesir-cloud-lab-ingestion | Ingestão e parsing de arquivos |
| jamesir-cloud-lab-api | API em Go |
| jamesir-cloud-lab-worker | Processamento assíncrono em Go |


## Documentação

A documentação técnica do projeto será organizada no diretório [`doc/`](doc/), incluindo:

- Decisões arquiteturais (ADRs).
- Diagramas de arquitetura e fluxos.
- Documentação de infraestrutura.
- Contratos de integração e mensagens.
- Procedimentos operacionais.

### Estrutura de diretórios

```text
jamesir-cloud-lab/
├── README.md
└── doc/
    ├── architecture/
    │   ├── overview.md
    │   └── diagrams/
    ├── decisions/
    │   └── README.md
    ├── infrastructure/
    └── processing/
        └── batch-processing.md