# Fluxo Detalhado da Esteira de Segurança

## Estágio 1 — Test
Testes unitários e lint. Roda cedo no pipeline para dar feedback rápido ao desenvolvedor antes de investir tempo em build e scans mais pesados.

## Estágio 2 — Build
Compilação/empacotamento da aplicação. Gera o artefato que será analisado nos estágios seguintes.

## Estágio 3 — Sec (SAST, SCA, DAST, Container Scan)

### SAST (SonarQube)
Analisa o código-fonte estaticamente, buscando padrões inseguros e débito técnico. **Critério de bloqueio:** Quality Gate reprovado.

### SCA (Dependency-Check)
Verifica dependências de terceiros contra o banco de dados NVD. **Critério de bloqueio:** CVE com CVSS ≥ 7.0 sem exceção documentada.

### DAST Baseline (OWASP ZAP)
Ataca a aplicação já em execução em staging, capturando vulnerabilidades que só existem em tempo de execução (ex: configuração insegura de headers). Roda apenas em `main`, evitando ruído a cada merge request.

### Container Scan (Trivy)
Verifica a imagem Docker gerada contra CVEs conhecidas **antes** da publicação definitiva no registry — evita propagar uma imagem vulnerável para produção.

## Estágio 4 — Sonar
Consulta o resultado do Quality Gate via API, útil quando se quer desacoplar a execução do scan (estágio Sec) da decisão de bloqueio (estágio Sonar) — por exemplo, para permitir repetir a checagem sem reexecutar a análise completa.

## Estágio 5 — Dojo
Centraliza os achados de SCA e DAST em uma única plataforma (DefectDojo) via chamada à API REST. Isso evita que cada ferramenta de segurança vire um painel isolado — toda a organização acompanha vulnerabilidades em um único lugar, correlacionando achados entre projetos.

## Estágio 6 — Docker
Build e push da imagem para o registry, condicionado à aprovação dos estágios de segurança anteriores.

---

## Por que uma arquitetura de templates centralizados, e não um pipeline por projeto?

| Abordagem | Manutenção | Padronização | Onboarding de novo projeto |
|---|---|---|---|
| Pipeline duplicado por projeto | Cada correção precisa ser replicada manualmente em N repositórios | Cada equipe pode divergir do padrão sem perceber | Lento — copiar/colar e adaptar do zero |
| **Templates centralizados via `include`** | Corrigir uma vez, propaga para todos os consumidores | Padrão único, garantido pela plataforma | Rápido — poucas linhas de `include` |

## Métricas de acompanhamento sugeridas

- Nº de vulnerabilidades bloqueadas por estágio / mês
- Tempo médio entre detecção e correção (MTTR de vulnerabilidade)
- Nº de projetos migrados para o padrão centralizado de templates
- % de builds que passam em todos os gates na primeira tentativa
