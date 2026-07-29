# CI/CD Security Playbook — Templates Reutilizáveis de Pipeline

Repositório central de templates de CI/CD reutilizáveis via `include` do GitLab CI, projetado para padronizar e agilizar a adoção de portões de segurança (SAST, DAST, SCA, Container Scan) em qualquer projeto da organização — sem que cada equipe precise reescrever a mesma lógica de pipeline do zero.

> Este repositório documenta a **arquitetura genérica** de um playbook de CI/CD que implementei em ambiente profissional. Nomes de organização, URLs internas, tokens e IDs de runner foram removidos — substitua pelos valores reais do seu ambiente antes de usar.

## 🎯 Por que um repositório central de templates?

Em vez de cada projeto manter sua própria cópia de configuração de SAST/DAST/SCA (com risco de divergência e manutenção duplicada), os projetos **consomem templates versionados** deste repositório via `include`. Isso garante:

- **Padronização** — todo projeto usa o mesmo padrão de portão de segurança, sem exceções silenciosas
- **Manutenção centralizada** — corrigir ou evoluir um template aqui propaga a mudança para todos os projetos que o consomem
- **Onboarding rápido** — um novo projeto adota a esteira de segurança completa com poucas linhas de configuração

## 📁 Estrutura de Jobs

```
ci-templates/
├── templates/
│   ├── build/       # Templates de build (ex: Maven, Node/pnpm, Composer)
│   ├── docker/       # Build e push de imagem Docker para o registry
│   ├── sec/          # SAST, DAST Baseline, SCA, Container Scan
│   ├── sonar/        # Integração com SonarQube (Quality Gate)
│   ├── dojo/         # Envio automatizado de achados ao DefectDojo (via API)
│   ├── test/         # Testes unitários e lint
│   └── workflow/     # Regras de comportamento da pipeline (quando cada stage roda)
└── example-consumer/
    └── .gitlab-ci.yml   # Exemplo de como um projeto consome estes templates
```

## 🧩 Categorias de template

| Pasta | Função |
|---|---|
| `build/` | Compilação da aplicação (Maven, pnpm, Composer, etc.) |
| `docker/` | Build da imagem Docker e publicação no registry interno |
| `sec/` | Portões de segurança: SAST, DAST Baseline, SCA, Container Scan |
| `sonar/` | Análise estática via SonarQube com Quality Gate obrigatório |
| `dojo/` | Centralização de achados de segurança no DefectDojo via API (curl) |
| `test/` | Testes unitários e verificação de lint |
| `workflow/` | Regras de quando cada stage deve rodar (ex: DAST só em `main`) — sobrescrevível pelo projeto consumidor |

## 🔄 Fluxo de consumo por um projeto

```mermaid
flowchart LR
    A[Projeto individual] -->|include remoto| B[ci-templates: workflow]
    A -->|include remoto| C[ci-templates: build]
    A -->|include remoto| D[ci-templates: sec/sast, sec/sca, sec/dast]
    A -->|include remoto| E[ci-templates: sonar]
    A -->|include remoto| F[ci-templates: dojo]
    D --> G[Resultados centralizados no DefectDojo]
    E --> G
```

## ⚙️ Como um projeto consome os templates

O projeto que executa a pipeline referencia os templates via `include`, apontando para este repositório e a branch/tag desejada:

```yaml
include:
  - project: 'sua-org/ci-templates'
    ref: 'main'
    file: '/templates/workflow/workflow.yml'
  - project: 'sua-org/ci-templates'
    ref: 'main'
    file: '/templates/build/build-generic.yml'
  - project: 'sua-org/ci-templates'
    ref: 'main'
    file: '/templates/sec/sast.yml'
  - project: 'sua-org/ci-templates'
    ref: 'main'
    file: '/templates/sec/sca.yml'
  - project: 'sua-org/ci-templates'
    ref: 'main'
    file: '/templates/sonar/sonar-scan.yml'
  - project: 'sua-org/ci-templates'
    ref: 'main'
    file: '/templates/dojo/dojo-import.yml'
```

Veja um exemplo completo em [`example-consumer/.gitlab-ci.yml`](example-consumer/.gitlab-ci.yml).

## 🔑 Variáveis necessárias (configuradas no projeto consumidor)

| Variável | Descrição | Proteção recomendada |
|---|---|---|
| `SONAR_HOST_URL` | URL da instância SonarQube | Visible |
| `SONAR_TOKEN` | Token de autenticação do SonarQube | **Masked + Protected** |
| `DOJO_HOST` | URL da instância DefectDojo | Visible |
| `DOJO_API` | Token de acesso da API do DefectDojo | **Masked + Protected** |

> ⚠️ Tokens de autenticação **nunca** devem ser commitados no repositório — sempre configurados como variáveis de CI/CD marcadas como Masked e Protected.

## 📊 Portões de segurança (critérios de bloqueio)

- **SAST (SonarQube):** bloqueia merge se Quality Gate reprovar (vulnerabilidade Alta/Crítica introduzida)
- **SCA:** bloqueia build se dependência tiver CVE com CVSS ≥ 7.0 sem exceção documentada
- **DAST Baseline:** roda em ambiente de staging antes de deploy em produção
- **Container Scan:** valida imagem Docker contra CVEs conhecidas antes da publicação no registry

## 📄 Documentação adicional

Veja [`docs/pipeline-flow.md`](docs/pipeline-flow.md) para o racional detalhado de cada estágio.
