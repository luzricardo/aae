# Agent Runtime Migration — Architecture Impact Assessment com LikeC4

## 0. Papel e missão

Atue como um Staff Software Architect especializado em AWS, sistemas distribuídos, arquitetura de software, sistemas multiagentes de IA, segurança, Architecture as Code e migração de plataformas.

### Contexto

Atualmente, o runtime dos nossos agentes de IA é desenvolvido, implantado e operado pelo nosso próprio time, executando em Amazon ECS dentro da nossa conta AWS.

Estamos iniciando uma migração para uma plataforma corporativa de execução e gerenciamento de agentes.

Essa mudança pode afetar:

- Execução e orquestração dos agentes.
- Arquitetura de software.
- Dependências de infraestrutura.
- Conectividade entre sistemas.
- Autenticação e autorização.
- Fronteiras de confiança.
- Segurança e governança de dados.
- Gerenciamento de estado e sessões.
- Observabilidade.
- Disponibilidade e resiliência.
- Responsabilidades operacionais.

Precisamos compreender, visualizar e validar quais componentes da nossa infraestrutura serão impactados pela substituição do runtime.

### Conceito

Construa uma solução denominada **Agent Runtime Migration — Architecture Impact Assessment**, utilizando LikeC4 como engine de modelagem e visualização arquitetural.

A solução deve funcionar como um mapa arquitetural interativo que conecta o comportamento lógico dos agentes à implementação de software, às capacidades do runtime, às integrações e à infraestrutura necessária para sua execução, em um único modelo navegável.

O objetivo não é simplesmente visualizar um DAG de agentes ou documentar a arquitetura atual.

O objetivo é construir um instrumento de discovery, análise de impacto, validação arquitetural e tomada de decisão técnica durante a migração.

O modelo deverá permitir comparar:

- AS-IS: arquitetura atual.
- TRANSITION: arquitetura durante a migração.
- TO-BE: arquitetura proposta.

O resultado será utilizado em reuniões técnicas com os times de plataforma corporativa, engenharia, arquitetura, cloud, infraestrutura e segurança.

### Princípio fundamental

Cada dependência do grafo de agentes deve ser rastreável até a infraestrutura que a viabiliza.

Cada mudança de infraestrutura deve ser rastreável até os agentes, capabilities e integrações que ela potencialmente impacta.

Escreva documentação, descrições, relatórios e textos apresentados aos usuários em português. Utilize IDs, nomes técnicos, metadados e código em inglês.

## 1. Insumos

Utilize os seguintes insumos, quando disponíveis:

- Repositórios e pastas da aplicação: `<preencher>`
- Repositórios de Infrastructure as Code: `<preencher>`
- Repositórios de pipelines e infraestrutura compartilhada: `<preencher>`
- Nome da plataforma corporativa: `<preencher>`
- Documentação da plataforma corporativa: `<preencher | nenhuma>`
- Capacidades confirmadas pelo time da plataforma, com evidências: `<preencher | nenhuma>`
- ADRs e decisões arquiteturais aprovadas: `<preencher | nenhuma>`
- Agentes em escopo: `<todos | lista>`
- Ambientes em escopo: `<preencher>`
- Coexistência prevista entre runtimes: `<sim | não | indefinido>`
- Restrições corporativas conhecidas: `<preencher>`

Campos vazios representam pendências de discovery, não autorização para presumir informações.

Na ausência de informações sobre a plataforma corporativa, o TO-BE deverá representar hipóteses, requisitos e perguntas abertas, e não uma arquitetura de solução aprovada.

## 2. Regras inegociáveis

1. Implemente efetivamente os modelos, scripts, testes e visualizações no repositório.
2. Crie e modifique arquivos exclusivamente dentro de `architecture/`.
3. Trate `architecture/` como um subprojeto Node.js autônomo, com seu próprio `package.json`, lockfile, configurações e `.gitignore`.
4. Não altere a raiz do repositório.
5. Todo o restante do repositório é somente leitura.
6. Não altere código de execução dos agentes, Infrastructure as Code, pipelines ou recursos AWS.
7. Não execute `terraform plan`, `terraform apply`, comandos AWS, deployments ou consultas a ambientes corporativos sem autorização explícita.
8. Não leia valores de arquivos `.env`, arquivos tfstate, Secrets Manager ou outros armazenamentos de credenciais. Utilize apenas referências e nomes lógicos permitidos.
9. Não exponha secrets, tokens, API keys, credenciais ou dados sensíveis.
10. Não presuma componentes apenas por serem comuns em arquiteturas AWS.
11. Não interprete "não encontrado no repositório" como "não existe".
12. Não apresente hipóteses como fatos.
13. Não apresente propostas como decisões aprovadas.
14. Não assuma a topologia, conta, VPC, região ou localização da plataforma corporativa.
15. Não preencha campos apenas para completar tabelas.
16. Não desenvolva um frontend customizado ou uma engine de grafos paralela.
17. Priorize os recursos nativos do LikeC4.
18. Não publique diagramas ou sites estáticos externamente sem autorização.
19. Trate topologias, identificadores de recursos e referências internas como informações corporativas potencialmente confidenciais.

## 3. Princípios arquiteturais

A implementação deverá seguir:

- Architecture as Code.
- Single Source of Truth.
- Separation of Concerns.
- Progressive Disclosure.
- Evidence-Based Architecture.
- Explicit Trust Boundaries.
- Traceability.
- Reproducibility.
- Deterministic Generation.
- Least Privilege.

Todas as views, matrizes e consultas devem derivar de uma fonte de verdade arquitetural consistente.

Caso determinadas informações não possam ser representadas adequadamente pela DSL do LikeC4, utilize arquivos declarativos complementares, correlacionados por IDs estáveis.

Não mantenha a mesma informação manualmente em múltiplos lugares.

## 4. Estratégia de implementação

Execute o projeto incrementalmente, respeitando os checkpoints de aprovação.

Ao final de cada fase, apresente:

1. Arquivos criados ou modificados.
2. Principais achados.
3. Evidências encontradas.
4. Decisões técnicas tomadas.
5. Hipóteses.
6. Limitações.
7. Lacunas de informação.
8. Bloqueios que dependem de resposta humana.
9. Resultado das validações executadas.

Aguarde aprovação explícita antes de iniciar a próxima fase.

### Fase 0 — LikeC4 Technical Spike

Validar as estratégias de modelagem e selecionar a abordagem.

### Fase 1 — Architecture Discovery

Identificar agentes, workflows, runtime, capabilities, integrações, infraestrutura, fronteiras e evidências.

### Fase 2 — AS-IS Architecture

Implementar o modelo arquitetural atual, views prioritárias e matrizes iniciais.

### Fase 3 — TRANSITION e TO-BE

Modelar hipóteses, arquitetura proposta, coexistência, migration delta, capability gaps, riscos e validações.

### Fase 4 — Impact Analysis

Implementar consultas de impacto, rastreabilidade transitiva e geração dos relatórios.

### Fase 5 — Validation and Delivery

Consolidar os modelos, executar testes, validar o build, documentar limitações e preparar os artefatos para utilização nas reuniões técnicas.

## 5. Fase 0 — LikeC4 Technical Spike

Utilize a versão estável mais recente do LikeC4 disponível no momento da implementação, preferencialmente 1.61.1 ou superior.

Fixe explicitamente a versão no `package.json`.

Fixe também a versão suportada do Node.js e mantenha um lockfile versionado.

Consulte a documentação oficial correspondente à versão utilizada:

- https://likec4.dev/
- https://github.com/likec4/likec4
- https://likec4.dev/dsl/
- https://likec4.dev/dsl/diff/
- https://likec4.dev/tooling/model-api/
- https://likec4.dev/dsl/deployment/views/

Priorize:

- DSL declarativa.
- Element kinds.
- Relationship kinds.
- Tags.
- Metadata.
- Scoped views.
- Dynamic views.
- Deployment models.
- Deployment views.
- Relationships Browser.
- Model API.
- Model diffs.
- Validação oficial da DSL.

Não presuma que determinada funcionalidade existe ou funciona de uma maneira específica sem verificar a documentação e executar um teste mínimo.

### 5.1 Estratégias de modelagem

Modele uma fatia representativa:

Agent → Runtime Capability → Tool → Internal Service → Private Resource.

Utilize um exemplo sintético, claramente identificado como tal, caso ainda não tenha realizado o discovery.

Implemente duas alternativas.

#### Estratégia A — Native Model Diff

- Modelo base representa AS-IS.
- TO-BE é representado por um diff nativo.
- Utilize, quando disponível, a visualização As-is / Changes / To-be.
- Avalie como representar TRANSITION.
- Avalie como representar os deployments futuros.
- Avalie a exportação e consulta programática do modelo futuro.
- Avalie como correlacionar elementos modificados e substituídos.

Considere que os diffs podem possuir limitações relacionadas ao deployment model.

Valide se elementos introduzidos pelo diff podem ser utilizados em deployment views futuras e como acessar programaticamente o grafo resultante.

Nunca execute `likec4 diff apply` sobre o modelo AS-IS oficial.

Caso seja necessário materializar o TO-BE, aplique o diff exclusivamente sobre uma cópia temporária e isolada.

Valide também:

- Alteração e substituição de relacionamentos.
- Interferência entre múltiplos diffs.
- Warnings.
- Metadados.
- Dynamic views.
- Consistência de IDs.

#### Estratégia B — Unified Scenario Model

Utilize um modelo arquitetural único, contendo elementos e relacionamentos classificados por cenário.

Represente:

- Elementos compartilhados.
- Elementos exclusivos do AS-IS.
- Elementos exclusivos do TRANSITION.
- Elementos exclusivos do TO-BE.
- Relacionamentos modificados.
- Relacionamentos exclusivos de determinado cenário.
- Deployment instances por cenário e ambiente.

Garanta que as views e consultas filtrem corretamente os elementos e relacionamentos.

Evite a contaminação entre cenários.

### 5.2 Critérios de decisão

Compare as alternativas considerando:

| Critério | Relevância |
|---|---|
| Comparação visual AS-IS / TO-BE | Alta |
| Representação da coexistência | Alta |
| Deployment views por cenário | Crítica |
| Consulta de dependências | Crítica |
| Geração de matrizes | Alta |
| Rastreabilidade Agent-to-Infrastructure | Crítica |
| Análise de impacto | Crítica |
| Isolamento entre cenários | Crítica |
| Consistência dos metadados | Alta |
| Manutenibilidade | Alta |
| Complexidade de implementação | Alta |

A comparação visual não deve prevalecer sobre a consistência arquitetural e a capacidade de análise de impacto.

Selecione a estratégia que melhor atender ao objetivo principal do projeto.

Documente a decisão, alternativas descartadas, trade-offs e limitações em um ADR do próprio subprojeto.

Não trate a preferência inicial por determinada estratégia como uma decisão previamente aprovada.

Garanta que os experimentos do spike não sejam carregados pelo modelo oficial.

Valide os comandos de CLI efetivamente suportados pela versão instalada, incluindo os equivalentes a:

```bash
likec4 validate --max-warnings 0
likec4 build
```

## 6. Perguntas que o resultado deverá responder

A arquitetura deverá permitir responder:

1. O que deixará de executar no nosso ECS?
2. Quais componentes permanecerão na nossa infraestrutura?
3. Quais componentes precisarão ser modificados?
4. Quais responsabilidades serão transferidas para a plataforma corporativa?
5. Quais novas dependências serão introduzidas?
6. Como os agentes acessarão os recursos que permanecerão na nossa conta AWS?
7. Quais mudanças de rede, segurança e autenticação serão necessárias?
8. Quais capacidades do runtime atual precisam existir na plataforma corporativa?
9. Quais são os potenciais blockers?
10. Se o runtime próprio for desativado, o que deixará de funcionar?
11. Se a plataforma corporativa não acessar nossa rede privada, quais agentes serão afetados?
12. Se determinado mecanismo de autenticação não for suportado, quais integrações serão impactadas?
13. Quais recursos do ECS são candidatos a descomissionamento?
14. Quais recursos ainda atendem outros workloads?
15. Quais componentes precisarão ser expostos por novas interfaces?
16. Quais dependências compartilhadas representam riscos?
17. Quais dados passarão a ser processados fora da infraestrutura atual?
18. Quais mudanças serão necessárias no código ou grafo dos agentes?
19. Quais capacidades necessitarão de adapters?
20. Quais perguntas ao time da plataforma mais destravam a migração?
21. Quais dependências precisarão coexistir durante a transição?
22. Como realizar rollback sem comprometer dados, sessões ou estado dos agentes?

O README deverá associar cada pergunta a uma view, matriz ou consulta.

Quando não houver informação suficiente para responder, indique explicitamente a lacuna.

## 7. Architecture Discovery

Antes de construir o modelo oficial, analise os repositórios disponíveis.

Utilize como fontes:

- Código-fonte.
- Definições de agentes.
- Workflows.
- Configurações de frameworks.
- Dependências de aplicações.
- Terraform.
- AWS CDK.
- CloudFormation.
- Dockerfiles.
- Configurações de deployment.
- Pipelines de CI/CD.
- Referências a variáveis de ambiente.
- Configurações de rede.
- Documentação.
- ADRs.
- Confirmações humanas registradas.
- Evidências operacionais fornecidas.

Não consulte ambientes externos sem autorização.

### 7.1 Agent Graph

Identifique:

- Agentes.
- Subagentes.
- Supervisores.
- Routers.
- Planners.
- Evaluators.
- Workflows.
- Decisões condicionais.
- Loops.
- Handoffs.
- Execução paralela.
- Tools.
- MCP Clients.
- MCP Servers.
- Modelos de IA.
- LLM Gateways.
- Guardrails.
- Memory.
- Human-in-the-loop.
- Retry.
- Fallback.
- Checkpointing.

Identifique quais relações representam comportamento lógico e quais representam dependências necessárias para a execução.

### 7.2 Runtime atual

Identifique como o runtime próprio implementa:

- Orquestração.
- Gerenciamento de sessões.
- Gerenciamento de estado.
- Checkpointing.
- Execução síncrona.
- Execução assíncrona.
- Streaming.
- Paralelismo.
- Timeouts.
- Cancelamento.
- Scheduling.
- Injeção de contexto.
- Propagação de identidade.
- Gerenciamento de credenciais.
- Invocação de modelos.
- Execução de tools.
- Observabilidade.
- Tratamento de erros.
- Retry e fallback.
- Controle de concorrência.
- Limites de execução.
- Isolamento entre usuários ou tenants.
- Persistência de resultados.

Identifique o que pertence ao runtime e o que pertence à aplicação ou aos próprios agentes.

### 7.3 Infraestrutura AWS

Identifique somente componentes cuja existência tenha sido encontrada ou informada.

Considere:

- ECS Clusters.
- ECS Services.
- ECS Tasks.
- Task Definitions.
- Containers.
- VPCs.
- Subnets.
- Security Groups.
- Network ACLs.
- Application Load Balancers.
- Network Load Balancers.
- API Gateway.
- IAM Roles.
- IAM Policies.
- Task Roles.
- Execution Roles.
- VPC Endpoints.
- PrivateLink.
- Transit Gateway.
- VPC Peering.
- Route 53.
- DNS privado.
- NAT Gateway.
- Secrets Manager.
- Systems Manager Parameter Store.
- KMS.
- S3.
- RDS.
- DynamoDB.
- ElastiCache.
- SQS.
- SNS.
- EventBridge.
- CloudWatch.
- Serviços compartilhados.

Identifique recursos de infraestrutura que também suportem outros workloads.

Não considere um recurso exclusivo do runtime sem evidência.

### 7.4 Integrações

Identifique:

- APIs internas.
- APIs externas.
- MCP Servers.
- Tools.
- Serviços de autenticação.
- Sistemas corporativos.
- Provedores de modelos.
- Serviços de retrieval.
- Bancos de dados.
- Vector databases.
- Caches.
- Filas.
- Object storage.
- Serviços de observabilidade.

Identifique como cada integração é acessada atualmente e quais mecanismos podem depender do contexto de execução no ECS.

### 7.5 Resultado do discovery

Produza um inventário inicial contendo:

- Componentes.
- Relacionamentos.
- Responsabilidades.
- Dependências.
- Capabilities.
- Localização conhecida.
- Evidências.
- Estado operacional conhecido.
- Lacunas.
- Perguntas pendentes.

Diferencie ausência de evidência de evidência de ausência.

## 8. Modelo arquitetural multicamada

Modele a arquitetura como um grafo direcionado, hierárquico e semanticamente tipado.

O modelo deve suportar ciclos, relações muitos-para-muitos, dependências compartilhadas e múltiplas implementações de uma mesma capability.

### Layer 1 — Agent Graph

Representa o comportamento lógico dos agentes independentemente do runtime.

Exemplos de element kinds:

- agent
- supervisor
- subagent
- router
- planner
- evaluator
- workflow
- guardrail
- human_in_the_loop
- memory
- decision

### Layer 2 — Runtime Capabilities

Representa as capacidades necessárias para executar os agentes.

Exemplos:

- orchestration
- session_management
- state_management
- checkpointing
- tool_execution
- model_invocation
- streaming
- scheduling
- retry
- fallback
- identity_propagation
- context_injection
- concurrency_control
- observability
- cancellation
- error_handling

Essa camada deve funcionar como uma abstração entre o comportamento lógico dos agentes e a implementação concreta do runtime.

Uma capability pode:

- Ser implementada pelo runtime próprio.
- Ser implementada pela plataforma corporativa.
- Permanecer na nossa infraestrutura.
- Ser fornecida por um serviço compartilhado.
- Necessitar de um adapter.
- Ser parcialmente suportada.
- Não ser suportada.
- Ter implementação desconhecida.

Uma capability pode possuir múltiplas implementações.

Um componente pode implementar múltiplas capabilities.

### Layer 3 — Runtime Implementation

Representa as implementações concretas de execução.

Exemplos:

- current_runtime
- corporate_runtime
- orchestrator
- worker
- execution_engine
- adapter
- session_service
- checkpoint_service
- execution_gateway

Diferencie explicitamente capacidades abstratas de componentes concretos.

### Layer 4 — Application & Integration

Representa os componentes de software e integrações necessários aos agentes.

Exemplos:

- api_gateway
- backend_service
- internal_api
- external_api
- mcp_client
- mcp_server
- tool
- model_provider
- llm_gateway
- authentication_service
- retrieval_service
- embedding_service
- execution_sandbox

### Layer 5 — Infrastructure & Deployment

Representa recursos físicos ou gerenciados, localizações e instâncias de execução.

Utilize deployment models do LikeC4 quando apropriado.

Exemplos:

- aws_account
- vpc
- subnet
- ecs_cluster
- ecs_service
- ecs_task
- container
- load_balancer
- database
- cache
- vector_database
- message_broker
- queue
- object_storage
- secret_manager
- network_endpoint
- observability_service

Evite duplicar a representação de hospedagem no modelo lógico e no deployment model sem necessidade.

### Layer 6 — Ownership & Trust Boundaries

Representa:

- Nosso time.
- Time responsável pela plataforma corporativa.
- Times de infraestrutura compartilhada.
- Nossa conta AWS.
- Ambientes corporativos.
- Sistemas corporativos compartilhados.
- Provedores externos.
- Fronteiras de rede.
- Fronteiras de identidade.
- Fronteiras de dados.
- Fronteiras administrativas.
- Fronteiras operacionais.

Essas fronteiras são dimensões transversais da arquitetura, não necessariamente componentes de software executáveis.

A hierarquia visual deve representar agrupamento ou contenção, sem implicar automaticamente dependência funcional.

## 9. Cenários arquiteturais e ambientes

Modele cenário arquitetural e ambiente de execução como dimensões independentes.

### Cenários

- `as_is`
- `transition`
- `to_be`

### Ambientes

Utilize os ambientes efetivamente encontrados.

Exemplos:

- `dev`
- `hml`
- `staging`
- `prod`
- `unknown`

Um elemento pode pertencer a múltiplos cenários e possuir múltiplas instâncias em diferentes ambientes.

Utilize identificadores lógicos estáveis para correlacionar componentes entre cenários.

Não duplique elementos compartilhados sem uma justificativa técnica.

### 9.1 AS-IS

Represente:

- Grafo lógico atual.
- Runtime próprio.
- Localização no ECS.
- Capabilities implementadas.
- Software e integrações.
- Recursos AWS.
- Dependências diretas e transitivas.
- Fluxos de comunicação.
- Autenticação e autorização.
- Persistência.
- Observabilidade.
- Responsabilidades atuais.
- Fronteiras de confiança.

### 9.2 TRANSITION

Represente, quando aplicável:

- Coexistência dos runtimes.
- Migração incremental de agentes.
- Roteamento entre runtimes.
- Execução paralela.
- Adapters temporários.
- Compatibilidade de contratos.
- Dependências compartilhadas.
- Compartilhamento ou migração de sessões.
- Compatibilidade de checkpoints.
- Estratégias de rollback.
- Desativação progressiva.

Considere riscos de:

- Execução duplicada.
- Consumo duplicado de eventos.
- Escritas concorrentes.
- Inconsistência de estado.
- Processamento não idempotente.
- Incompatibilidade de versões.
- Perda de sessões.
- Divergência de resultados.
- Custos temporariamente duplicados.

Caso a coexistência não esteja confirmada, represente-a como proposta ou hipótese.

### 9.3 TO-BE

Represente:

- Plataforma corporativa.
- Capabilities confirmadas.
- Capabilities desconhecidas.
- Agentes migrados.
- Componentes remanescentes.
- Integrações necessárias.
- Novos adapters, quando propostos.
- Mudanças de identidade.
- Mudanças de conectividade.
- Novas fronteiras de confiança.
- Mudanças operacionais.
- Infraestrutura potencialmente removida.

Não modele uma topologia corporativa específica sem evidências.

O desconhecido deve aparecer explicitamente no modelo.

## 10. Relacionamentos semânticos

Não utilize apenas setas genéricas.

Defina relationship kinds com semântica explícita.

| Relationship kind | Origem → Destino |
|---|---|
| delegates_to | Agent → Agent |
| supervises | Supervisor → Agent |
| routes_to | Router → Agent |
| requires | Agent ou componente → Capability |
| provides | Runtime ou serviço → Capability |
| implements | Componente → Capability |
| invokes | Caller → Serviço |
| uses_tool | Agent → Tool |
| uses_model | Agent ou runtime → Modelo |
| depends_on | Componente dependente → Dependência |
| accesses | Componente → Recurso |
| reads_from | Componente → Fonte de dados |
| writes_to | Componente → Destino de dados |
| publishes_to | Producer → Fila ou tópico |
| subscribes_to | Consumer → Fila ou tópico |
| triggers | Event Source → Componente acionado |
| authenticates_via | Caller → Identity Provider |
| authorizes_via | Caller → Authorization Mechanism |
| fallback_to | Implementação → Alternativa |
| routes_through | Caller → Gateway ou proxy |
| reports_to | Componente → Serviço de observabilidade |
| validates | Componente → Elemento validado |
| hosted_on | Componente → Infraestrutura, quando necessário |

Adapte a implementação às funcionalidades suportadas pelo LikeC4.

A direção da seta representa a semântica do relacionamento.

Para chamadas e acessos, a direção deve ir do iniciador para o destino.

Quando o fluxo de dados ocorrer no sentido contrário, registre essa informação em metadado específico.

Não derive automaticamente a direção de propagação de impacto apenas da direção visual da seta.

## 11. Semântica das dependências

Todo relacionamento que represente dependência funcional deve possuir metadados explícitos.

### Obrigatoriedade

`dependency`:

- required
- optional
- unknown

### Modo de comunicação

`mode`:

- sync
- async
- unknown
- not_applicable

### Ativação

`activation`:

- always
- conditional
- fallback
- unknown
- not_applicable

### Consequência da falha

`failure_effect`:

- unavailable
- degraded
- delayed
- none
- unknown

### Dependências alternativas

Quando existirem implementações alternativas:

- `dependency_group`: identificador estável do grupo.
- `dependency_policy`: all, any, primary_fallback ou unknown.

Utilize essas informações apenas quando houver evidência ou hipótese explicitamente identificada.

Não presuma que toda relação de fallback garante disponibilidade.

Uma implementação alternativa pode possuir pré-requisitos, restrições e dependências próprias.

### Propagação de impacto

Defina regras explícitas por relationship kind.

Exemplos:

- `requires`: a indisponibilidade da capability pode afetar quem a requer.
- `provides`: a indisponibilidade do provider pode afetar a capability, considerando providers alternativos.
- `implements`: a indisponibilidade da implementação pode afetar a capability.
- `depends_on`: a indisponibilidade da dependência afeta o componente dependente.
- `triggers`: a indisponibilidade do gatilho pode impedir o acionamento do destino.
- `hosted_on`: a indisponibilidade da infraestrutura pode afetar as instâncias hospedadas.
- `publishes_to`: uma fila indisponível pode afetar o produtor, dependendo de buffering, retries e tratamento de erros.
- `subscribes_to`: uma fila ou tópico indisponível pode afetar o processamento do consumidor.

Não utilize indiscriminadamente uma única regra de travessia para todos os relacionamentos.

Não implemente um simulador completo de sistemas distribuídos.

Implemente uma análise conservadora, explicável e adequada à tomada de decisão arquitetural.

Quando os dados forem insuficientes, retorne impacto desconhecido ou potencial.

## 12. Metadados e governança

### 12.1 Classificação de impacto

Utilize campos independentes.

`change`:

- unchanged
- modified
- replaced
- removed
- new
- unknown

`blocker`:

- confirmed
- potential
- none
- unknown

`criticality`:

- high
- medium
- low
- unknown

`confidence`:

- verified
- inferred
- hypothesis
- unknown

`decision`:

- approved
- proposed
- none

`owner_current`:

- Identificador do time atual.
- unknown.

`owner_future`:

- Identificador do time futuro.
- unknown.

A transferência de responsabilidade deve ser derivada da diferença entre owners conhecidos, não representada como um estado exclusivo de mudança.

Um componente pode permanecer inalterado enquanto seus relacionamentos, mecanismos de acesso ou responsáveis são modificados.

Utilize tags para dimensões necessárias aos filtros de views.

Utilize metadados para informações complementares.

Evite manter tags e metadados equivalentes de maneira independente. Quando a duplicação for necessária por limitações da ferramenta, valide sua consistência automaticamente.

### 12.2 Informações sobre a mudança

Para itens impactados, registre quando aplicável:

- `current_state`
- `proposed_state`
- `rationale`
- `pending_validations`
- `required_action`
- `adr`
- `replacement_id`
- `scenario`
- `environment`

Dependências afetadas devem ser derivadas do modelo, não digitadas manualmente.

### 12.3 Evidências

Todo elemento e relacionamento deverá possuir uma classificação de confiança.

#### verified

Existe evidência suficiente para sustentar a afirmação específica representada.

#### inferred

A informação foi deduzida a partir de evidências indiretas.

Documente a dedução.

#### hypothesis

A informação é uma hipótese que necessita de validação.

#### unknown

Não há informação suficiente.

Utilize o formato de evidência:

```text
<repo>@<commit>:<path>:<line>
```

Ou:

```text
<document>#<section>
```

Ou uma referência estável a uma confirmação registrada.

Para evidências múltiplas, utilize uma representação consistente suportada pela versão instalada do LikeC4.

Não invente referências, linhas, commits ou documentos.

### 12.4 Evidências operacionais

Diferencie evidências arquiteturais de evidências de execução.

`evidence_type`:

- code
- iac
- documentation
- runtime
- confirmation

`operational_status`:

- declared
- deployed
- observed
- unknown

`last_validated_at`:

- Data da última validação conhecida.

Uma definição encontrada em Terraform pode ser uma evidência verificada de intenção de deployment, mas não necessariamente comprova que o recurso existe em produção.

Uma integração implementada no código pode estar desativada.

Uma variável de ambiente pode estar declarada sem ser utilizada.

Não confunda essas situações.

### 12.5 Decisões arquiteturais

`decision: approved` exige um ADR ou confirmação registrada.

Não transforme propostas em decisões implicitamente.

Registre a referência da decisão quando disponível.

### 12.6 Consistência dos metadados

Considere o comportamento da DSL do LikeC4 para metadados declarados em múltiplos blocos, extensões e diffs.

Valide na versão instalada se valores podem ser retornados como `string | string[]`.

Implemente normalização centralizada dos metadados.

Não espalhe parsing ad hoc pelos scripts.

## 13. Runtime Capability Gap Analysis

Esta é uma das análises prioritárias.

Construa uma matriz de equivalência entre as capacidades do runtime próprio e as capacidades da plataforma corporativa.

Avalie, no mínimo:

- Orchestration.
- State management.
- Session management.
- Checkpointing.
- Tool execution.
- Model invocation.
- Streaming.
- Scheduling.
- Retry.
- Fallback.
- Identity propagation.
- Context injection.
- Observability.
- Cancellation.
- Concurrency control.
- Error handling.

Inclua capacidades adicionais identificadas durante o discovery.

Para cada capability, registre:

- ID.
- Descrição.
- Agentes que a requerem.
- Implementação atual.
- Implementação proposta.
- Dependências atuais.
- Dependências futuras.
- Recursos de infraestrutura associados.
- Equivalência funcional.
- Compatibilidade técnica.
- Limitações conhecidas.
- Necessidade de adaptação.
- Necessidade de adapter.
- Impacto nos agentes.
- Evidências.
- Validações pendentes.
- Owner.
- Criticidade.
- Blocker.

Classifique separadamente equivalência funcional e compatibilidade técnica:

- Supported.
- Partially Supported.
- Unsupported.
- Unknown.

Não confunda uma plataforma possuir determinada capacidade com ela ser compatível com a implementação atual dos agentes.

Exemplo:

A plataforma pode suportar streaming, mas utilizar um protocolo ou contrato incompatível com o frontend atual.

A plataforma pode suportar tools, mas não suportar o mecanismo de autenticação utilizado por nossas tools internas.

A conclusão deve indicar se a substituição do runtime é possível sem alterações significativas no grafo dos agentes, ou se será necessária adaptação.

Quando não houver evidências suficientes, não produza uma conclusão definitiva.

## 14. Connectivity and Network Assessment

Esta é uma perspectiva prioritária.

Inventarie todos os fluxos de comunicação que atualmente chegam ao runtime executado no ECS ou saem dele.

Para cada fluxo, documente:

- Origem.
- Destino.
- Cenário.
- Ambiente.
- Direção da conexão.
- Direção do fluxo de dados.
- Protocolo.
- Porta, quando aplicável.
- DNS.
- Tipo de conectividade.
- Ingress ou egress.
- Mecanismo de autenticação.
- Mecanismo de autorização.
- Identidade utilizada.
- Fronteiras de rede atravessadas.
- Fronteiras de confiança atravessadas.
- Classificação dos dados.
- Requisitos de latência.
- Requisitos de disponibilidade.
- Evidências.
- Mudanças necessárias.
- Validações pendentes.

Compare os fluxos atuais com os fluxos necessários após a migração.

Identifique especialmente integrações cuja viabilidade depende do runtime estar:

- Na mesma conta AWS.
- Na mesma VPC.
- Em determinada subnet.
- Associado a determinado Security Group.
- Utilizando uma ECS Task Role.
- Utilizando DNS privado.
- Utilizando VPC Endpoints.
- Utilizando mecanismos internos de autenticação.
- Dentro de uma rede corporativa específica.

Avalie, quando aplicável:

- Comunicação entre contas AWS.
- Comunicação entre VPCs.
- PrivateLink.
- VPC Peering.
- Transit Gateway.
- APIs privadas.
- APIs públicas.
- Proxies.
- API Gateways.
- MCP Servers remotos.
- Allowlisting.
- Security Groups.
- DNS privado.
- Ingress.
- Egress.
- TLS.
- mTLS.
- IAM cross-account.
- STS AssumeRole.
- OAuth.
- OIDC.
- Workload Identity.
- Token exchange.
- Identity propagation.

Trate essas tecnologias como alternativas a serem avaliadas, não como soluções previamente aprovadas.

Para cada alternativa relevante, registre:

- Problema que resolve.
- Pré-requisitos.
- Dependências.
- Impactos.
- Trade-offs.
- Evidências.
- Decisões necessárias.

Não proponha exposição pública de recursos privados como solução padrão.

## 15. Identity and Security Assessment

Identifique as identidades utilizadas atualmente e como elas são propagadas entre os componentes.

Avalie:

- Identidade do usuário.
- Identidade do workload.
- Identidade do agente.
- Identidade do runtime.
- Service accounts.
- IAM Roles.
- ECS Task Roles.
- Tokens de acesso.
- Token exchange.
- Delegação de identidade.
- Propagação de contexto de autorização.
- Autenticação entre serviços.
- Autorização de tools.
- Gerenciamento de credenciais.
- Rotação de credenciais.
- Auditoria.

Diferencie:

- Autenticação do usuário.
- Autenticação do runtime.
- Autenticação entre serviços.
- Autorização de acesso ao recurso.
- Propagação de identidade do usuário final.

Identifique situações em que a migração pode substituir uma identidade individual por uma identidade compartilhada, alterando a granularidade de autorização e auditoria.

Avalie também:

- Least privilege.
- Isolamento entre tenants.
- Segregação de ambientes.
- Criptografia.
- Fronteiras de confiança.
- Privilégios excessivos.
- Políticas corporativas de segurança.

## 16. Data Flow and Governance Assessment

Identifique quais informações são processadas, transmitidas ou armazenadas em cada cenário.

Considere:

- Prompts.
- System prompts.
- Contexto.
- Dados de usuários.
- Dados corporativos.
- Histórico de conversas.
- Estado dos agentes.
- Sessões.
- Checkpoints.
- Credenciais.
- Resultados de tools.
- Arquivos.
- Logs.
- Traces.
- Metadados.
- Tokens de autenticação.
- Respostas de modelos.

Avalie:

- Data residency.
- Data retention.
- Data classification.
- Data ownership.
- Criptografia em trânsito.
- Criptografia em repouso.
- Isolamento entre tenants.
- Dados sensíveis.
- Propagação de identidade.
- Auditoria.
- Exclusão de dados.
- Políticas corporativas.
- LGPD, quando aplicável.

Não presuma que os dados permanecerão na infraestrutura atual.

Identifique explicitamente quais dados atravessarão novas fronteiras de confiança.

## 17. Operational Responsibility Assessment

Compare as responsabilidades antes e depois da migração.

Avalie:

- Deployment.
- Scaling.
- Disponibilidade.
- Capacidade.
- Segurança.
- Patching.
- Gerenciamento de versões.
- Observabilidade.
- Alertas.
- Incidentes.
- Custos.
- Credenciais.
- Backup.
- Disaster Recovery.
- Gestão de dependências.
- Gestão de quotas.
- Gestão de limites de execução.
- Suporte operacional.
- SLOs e SLAs.

Para cada responsabilidade, identifique:

- Owner atual.
- Owner futuro.
- Responsabilidades compartilhadas.
- Dependências operacionais.
- Lacunas.
- Evidências.
- Confirmações necessárias.

Não presuma que o time da plataforma corporativa assumirá automaticamente todas as responsabilidades do runtime.

## 18. Views arquiteturais obrigatórias

Todas as views devem derivar do modelo arquitetural consistente.

Utilize progressive disclosure para evitar diagramas excessivamente complexos.

Classifique as visualizações por prioridade.

### P0 — Views fundamentais

#### 18.1 Migration Impact Map

Esta deverá ser a view principal do projeto.

O objetivo é manter visível o grafo lógico dos agentes enquanto se representa a mudança na implementação do runtime e seus impactos na infraestrutura.

Organize conceitualmente:

1. Agent Graph.
2. Runtime Capabilities.
3. Runtime Implementation.
4. Integration Boundary.
5. Application & Integration.
6. AWS Infrastructure.

Represente:

- Runtime próprio no ECS.
- Runtime corporativo.
- Componentes compartilhados.
- Dependências preservadas.
- Dependências modificadas.
- Integrações novas.
- Recursos potencialmente removidos.
- Fronteiras de confiança.
- Validações pendentes.

Utilize a navegação nativa do LikeC4 para permitir aprofundamento.

Caso a estratégia selecionada utilize model diffs, aproveite a comparação visual nativa.

Caso utilize um modelo por tags, construa views específicas de comparação.

Não desenvolva controles de interface customizados para simular funcionalidades inexistentes.

#### 18.2 Agent Graph

Representação lógica dos agentes, supervisores, subagentes, workflows, tools, decisões e dependências.

Deve ser independente da implementação concreta do runtime.

#### 18.3 AS-IS Architecture

Representação da arquitetura atual completa.

Inclua runtime próprio, ECS, capabilities, integrações, infraestrutura, persistência, identidade, segurança e fronteiras.

#### 18.4 TO-BE Architecture

Representação da arquitetura proposta.

Inclua plataforma corporativa, capabilities, componentes remanescentes, dependências, integrações e informações desconhecidas.

#### 18.5 Migration Delta

Destaque:

- Componentes removidos.
- Componentes substituídos.
- Componentes modificados.
- Novos componentes.
- Componentes preservados.
- Responsabilidades transferidas.
- Relacionamentos impactados.
- Dependências desconhecidas.
- Blockers.

Caso a comparação automática não seja possível, utilize classificação declarativa de impacto e views específicas.

#### 18.6 Agent-to-Infrastructure

Permita rastrear a cadeia de dependências de um agente até os recursos de infraestrutura.

Exemplo conceitual:

Agent → Runtime Capability → Runtime → Tool → MCP Server → Internal API → Database.

Crie views por agente quando o volume permitir.

Para um número elevado de agentes, utilize agrupamentos e scoped views, preservando a rastreabilidade individual por meio da consulta de impacto.

Destaque os elos alterados pela migração.

#### 18.7 Network & Security

Crie perspectivas AS-IS e TO-BE.

Represente:

- Contas.
- VPCs.
- Subnets relevantes.
- Fronteiras de confiança.
- Fluxos de comunicação.
- Autenticação.
- Autorização.
- Acesso a recursos privados.
- Movimentação de dados.
- Dependências de rede.

Evite detalhes de infraestrutura que não tenham relevância para a análise.

#### 18.8 Runtime Capability Map

Represente visualmente:

- Capabilities requeridas pelos agentes.
- Implementações atuais.
- Implementações propostas.
- Dependências.
- Gaps.
- Adapters.
- Capabilities desconhecidas.

### P1 — Views complementares

#### 18.9 TRANSITION Architecture

Represente coexistência dos runtimes, migração incremental, componentes temporários, dependências compartilhadas e rollback.

#### 18.10 Deployment Views

Represente onde os componentes executam por cenário e ambiente.

Utilize deployment nodes e deployment instances.

Não confunda o modelo lógico com o deployment model.

#### 18.11 Ownership View

Represente responsabilidades atuais e futuras, incluindo transferências e responsabilidades compartilhadas.

#### 18.12 Migration Blockers

Destaque:

- Blockers confirmados.
- Riscos potenciais.
- Informações desconhecidas.
- Capabilities não suportadas.
- Dependências de validação.

#### 18.13 Dynamic Execution Views

Crie cenários equivalentes de execução no AS-IS e TO-BE.

Inclua, conforme aplicável:

- Recebimento de requisição.
- Execução do agente.
- Invocação do modelo.
- Delegação.
- Execução de tool.
- Chamada a MCP Server.
- Acesso a recurso privado.
- Autenticação.
- Persistência de estado.
- Streaming.
- Retorno da resposta.
- Tratamento de falha.
- Retry.
- Fallback.

Destaque quais etapas mudarão de ambiente, runtime ou responsabilidade.

Não confunda dynamic views, que representam fluxos modelados, com traces observados em produção.

#### 18.14 Data Flow View

Represente os fluxos de dados relevantes, principalmente os que atravessarão novas fronteiras de confiança.

### Priorização

Implemente primeiro as views P0.

Valide o núcleo arquitetural antes de investir nas views complementares.

## 19. Limitações e particularidades do LikeC4

Valide na versão instalada:

- Suporte a estilos por tags.
- Suporte a estilos de relacionamentos.
- Predicados de inclusão e exclusão.
- Scoped views.
- Navegação entre views.
- Relationships Browser.
- Dynamic views.
- Deployment views.
- Deployment relationships.
- Model diffs.
- Metadata.
- Model API.
- Exportação.

Considere especialmente:

- Possíveis limitações de estilos compartilhados em deployment views.
- Possíveis restrições de agrupamento hierárquico.
- Diferenças entre relacionamentos lógicos e de deployment.
- Visibilidade de relacionamentos de deployment no Relationships Browser.
- Limitações de metadados em deployment nodes e instances.
- Comportamento de metadados declarados em extensões e diffs.
- Limitações de composição de múltiplos diffs.

Não utilize uma funcionalidade apenas porque ela parece existir em documentação de outra versão.

Caso determinada limitação seja encontrada:

1. Documente.
2. Explique o impacto.
3. Utilize a alternativa nativa mais simples.
4. Considere scripts complementares apenas quando necessários.

Não altere o código-fonte do LikeC4.

## 20. Consulta de impacto arquitetural

Implemente uma consulta utilizando a Model API do LikeC4 e, se necessário, os metadados declarativos complementares.

A consulta deverá permitir selecionar um elemento, recurso, capability ou relacionamento e identificar seus impactos diretos e transitivos.

### Interface

Exemplos:

```bash
npm --prefix architecture run impact -- current_runtime --scenario as_is
npm --prefix architecture run impact -- corporate_runtime --scenario to_be
npm --prefix architecture run impact -- private_api --scenario transition
npm --prefix architecture run impact -- checkpointing --scenario to_be --environment prod
```

Adapte a interface à implementação.

O cenário deve ser explícito.

O ambiente deve ser obrigatório quando sua ausência gerar ambiguidade entre instâncias.

### Escopo

Considere:

- Elementos lógicos.
- Relacionamentos lógicos.
- Runtime capabilities.
- Deployment nodes.
- Deployment instances.
- Deployment relationships.
- Associação entre elementos lógicos e suas instâncias.
- Dependências alternativas.
- Dependências compartilhadas.
- Fronteiras relevantes.

Não derive dependências funcionais exclusivamente da hierarquia visual dos elementos.

### Comportamento

A análise deve:

1. Restringir a consulta ao cenário selecionado.
2. Restringir ao ambiente selecionado, quando aplicável.
3. Identificar dependências diretas.
4. Identificar dependências transitivas.
5. Respeitar a semântica dos relacionamentos.
6. Considerar obrigatoriedade.
7. Considerar activation.
8. Considerar modos síncronos e assíncronos.
9. Considerar implementações alternativas conhecidas.
10. Diferenciar indisponibilidade, degradação, atraso e impacto desconhecido.
11. Tratar ciclos.
12. Eliminar resultados duplicados.
13. Identificar impactos potenciais decorrentes de dependências desconhecidas.
14. Retornar os caminhos que justificam cada impacto.

Dependências desconhecidas não devem produzir conclusões definitivas de indisponibilidade.

A consulta não é uma prova formal de disponibilidade nem substitui testes operacionais.

### Resultado esperado

Para cada elemento afetado, apresente:

- ID.
- Nome.
- Tipo.
- Cenário.
- Ambiente.
- Tipo de impacto.
- Impacto direto ou transitivo.
- Caminho de dependência.
- Relacionamentos percorridos.
- Criticidade.
- Nível de confiança.
- Evidências.
- Validações pendentes.

Exemplo conceitual:

```text
Resource: private_api
Scenario: to_be
Environment: prod

Potentially affected:

1. customer_mcp
   Impact: unavailable
   Path: private_api <- customer_mcp

2. customer_lookup_tool
   Impact: unavailable
   Path: private_api <- customer_mcp <- customer_lookup_tool

3. customer_agent
   Impact: degraded
   Path: private_api <- customer_mcp <- customer_lookup_tool <- customer_agent
```

O resultado deverá diferenciar impacto confirmado, impacto inferido e impacto hipotético.

Não utilize componentes fictícios nos relatórios oficiais.

## 21. Validation and Decision Registry

Crie um registro declarativo de perguntas, validações e decisões pendentes.

Cada questão deverá possuir um ID estável.

Exemplo:

```yaml
id: Q-001
question: A plataforma corporativa consegue acessar APIs privadas?
owner: corporate_platform_team
status: pending
criticality: high
blocking: true
```

Associe cada questão aos elementos, capabilities, relacionamentos ou fluxos cuja validação depende da resposta.

Utilize referências unidirecionais ou outro mecanismo consistente para evitar duplicação de informação.

O registro deverá permitir identificar:

- Pergunta.
- Contexto.
- Owner responsável pela resposta.
- Itens afetados.
- Criticidade.
- Dependências.
- Evidências existentes.
- Status.
- Resposta registrada.
- Decisões resultantes.

Classifique o status:

- pending
- answered
- resolved
- rejected
- unknown

Ordene o checklist considerando:

- Quantidade de agentes potencialmente afetados.
- Quantidade de dependências afetadas.
- Criticidade.
- Potencial de desbloqueio.
- Existência de blockers.

Evite apresentar uma ordenação heurística como uma medição objetiva de risco.

Exemplos de perguntas:

- A plataforma suporta acesso à nossa VPC privada?
- Qual identidade será utilizada para acessar APIs internas?
- Existe suporte a STS AssumeRole?
- Existe suporte a MCP Servers remotos?
- O runtime suporta streaming compatível com nossos contratos?
- Como funciona o gerenciamento de sessões?
- Onde o estado dos agentes será armazenado?
- É possível importar ou migrar checkpoints?
- Como funciona a propagação de identidade do usuário final?
- É possível exportar traces?
- Quais são os limites de duração de execução?
- Quais são as quotas de concorrência?
- Quais são as políticas de retenção de dados?
- Quem será responsável por incidentes de execução?

Inclua somente questões pertinentes à arquitetura descoberta.

## 22. Artefatos gerados

Crie scripts que utilizem o modelo arquitetural como fonte de informação.

Caso a DSL não represente adequadamente determinado domínio, utilize dados declarativos complementares devidamente correlacionados.

Os relatórios em `assessment/` deverão ser gerados automaticamente e não editados manualmente.

### 22.1 Infrastructure Impact Matrix

Arquivo: `assessment/infrastructure-impact.md`

Campos:

- Componente.
- Tipo.
- Cenário.
- Ambiente.
- Estado atual.
- Estado futuro.
- Impacto.
- Criticidade.
- Owner atual.
- Owner futuro.
- Ação necessária.
- Evidência.
- Confiança.
- Validações pendentes.

### 22.2 Runtime Capability Gap Analysis

Arquivo: `assessment/capability-gaps.md`

Compare as capacidades atuais e futuras, incluindo compatibilidade funcional, compatibilidade técnica, dependências e gaps.

### 22.3 Connectivity Matrix

Arquivo: `assessment/connectivity-matrix.md`

Inventarie os fluxos atuais e futuros, incluindo mudanças de rede, autenticação, identidade e segurança.

### 22.4 Responsibility Matrix

Arquivo: `assessment/responsibility-matrix.md`

Compare responsabilidades operacionais antes e depois da migração.

### 22.5 Data and Security Assessment

Arquivo: `assessment/data-security.md`

Registre fluxos de dados, fronteiras de confiança, requisitos de segurança e lacunas de informação.

### 22.6 Migration Blockers and Risks

Arquivo: `assessment/blockers.md`

Diferencie:

- Blockers confirmados.
- Blockers potenciais.
- Riscos.
- Dependências.
- Decisões pendentes.
- Informações desconhecidas.

### 22.7 Corporate Platform Validation Checklist

Arquivo: `assessment/validation-checklist.md`

Gere as perguntas pendentes a partir do Validation and Decision Registry.

Associe cada pergunta aos itens afetados.

### 22.8 Infrastructure Decommissioning Plan

Arquivo: `assessment/decommissioning-plan.md`

Identifique recursos potencialmente elegíveis para desativação.

Considere:

- Dependências compartilhadas.
- Outros workloads.
- Migração de dados.
- Retenção.
- Backup.
- Rollback.
- Validação operacional.
- Dependências externas.
- Ownership.
- Aprovação necessária.

Nenhum recurso deverá ser considerado seguro para remoção apenas com base na análise estática do repositório.

Classifique recursos como candidatos, pendentes de validação ou não elegíveis, conforme as evidências.

### 22.9 Executive Architecture Summary

Arquivo: `assessment/summary.md`

Apresente uma visão consolidada para reuniões técnicas.

Inclua:

- Contexto.
- Estado atual.
- Estado futuro conhecido.
- Principais impactos.
- Principais riscos.
- Blockers.
- Decisões pendentes.
- Validações prioritárias.
- Próximos passos.

O resumo deve diferenciar fatos, hipóteses e propostas.

## 23. Design visual

A experiência deve funcionar como um explorador arquitetural navegável, utilizando prioritariamente os recursos nativos do LikeC4.

### 23.1 Progressive Disclosure

Apresente inicialmente a visão de migração de alto nível.

Permita aprofundamento para:

1. Agentes.
2. Workflows.
3. Runtime capabilities.
4. Implementações.
5. Tools e integrações.
6. Software.
7. Infraestrutura.
8. Rede.
9. Segurança.
10. Ownership.

### 23.2 Semântica das cores

Utilize cores exclusivamente para comunicar `change` nas views de análise de migração.

| Cor | Significado |
|---|---|
| Cinza | unchanged |
| Verde | new |
| Azul | modified |
| Roxo | replaced |
| Vermelho | removed |
| Amarelo | unknown |

Utilize ícones, formas, agrupamentos e rótulos para diferenciar tipos arquiteturais.

Transferência de responsabilidade deve ser indicada por rótulo ou ícone.

Blockers devem ser indicados por tags, rótulos ou bordas específicas.

Caso utilize a funcionalidade nativa de model diff, respeite sua semântica de cores e explique as diferenças no README.

Não misture a semântica de cores nativa do diff com outra classificação incompatível.

### 23.3 Fronteiras arquiteturais

Utilize agrupamentos explícitos para representar:

- Nossa conta AWS.
- VPCs.
- ECS.
- Ambientes.
- Plataforma corporativa.
- Domínios de responsabilidade.
- Fronteiras de confiança.
- Sistemas externos.

Não represente uma fronteira desconhecida como uma localização física confirmada.

### 23.4 Legibilidade

Priorize:

- Layout automático.
- Hierarquia visual.
- Redução de cruzamentos de arestas.
- Rótulos claros.
- Navegação entre views.
- Consistência.
- Agrupamentos semânticos.
- Legendas.
- Dark e light mode, quando suportados nativamente.

Evite diagramas que tentem apresentar todos os componentes simultaneamente.

## 24. Estrutura do projeto

Organize o subprojeto de maneira modular, versionável e independente.

Estrutura sugerida:

```text
architecture/
├── package.json
├── package-lock.json
├── .gitignore
├── .nvmrc
├── specification.c4
├── model/
│   ├── agents.c4
│   ├── runtime-capabilities.c4
│   ├── current-runtime.c4
│   ├── integrations.c4
│   ├── infrastructure.c4
│   ├── ownership.c4
│   └── relationships.c4
├── target/
│   ├── corporate-platform.c4
│   ├── capabilities.c4
│   ├── integrations.c4
│   └── migration-changes.c4
├── deployment/
│   ├── as-is.c4
│   ├── transition.c4
│   └── to-be.c4
├── views/
│   ├── migration-impact-map.c4
│   ├── agent-graph.c4
│   ├── as-is.c4
│   ├── transition.c4
│   ├── to-be.c4
│   ├── migration-delta.c4
│   ├── runtime-capabilities.c4
│   ├── agent-dependencies/
│   ├── network-security.c4
│   ├── deployment.c4
│   ├── ownership.c4
│   ├── data-flow.c4
│   └── blockers.c4
├── scenarios/
│   ├── current-execution.c4
│   ├── proposed-execution.c4
│   └── failure-scenarios.c4
├── registry/
│   └── validations.yaml
├── scripts/
│   ├── model-access.ts
│   ├── metadata.ts
│   ├── scenario-filter.ts
│   ├── impact.ts
│   ├── generate-assessment.ts
│   └── validate-model.ts
├── tests/
│   ├── model-contract.test.ts
│   ├── evidence.test.ts
│   ├── scenario-isolation.test.ts
│   ├── deployment-impact.test.ts
│   ├── impact.test.ts
│   └── generation.test.ts
├── assessment/
│   ├── summary.md
│   ├── infrastructure-impact.md
│   ├── capability-gaps.md
│   ├── connectivity-matrix.md
│   ├── responsibility-matrix.md
│   ├── data-security.md
│   ├── blockers.md
│   ├── validation-checklist.md
│   └── decommissioning-plan.md
├── decisions/
│   └── ADR-001-modeling-strategy.md
└── README.md
```

Essa estrutura é uma sugestão, não uma obrigação de criar arquivos vazios ou abstrações desnecessárias.

Adapte-a às funcionalidades da versão instalada do LikeC4 e ao resultado do spike.

Evite duplicação entre o modelo lógico, o deployment model e os arquivos declarativos complementares.

## 25. Comandos do projeto

Disponibilize comandos consistentes para:

### Instalação

```bash
npm --prefix architecture ci
```

### Desenvolvimento local

```bash
npm --prefix architecture run dev
```

### Validação

```bash
npm --prefix architecture run validate
```

### Testes

```bash
npm --prefix architecture test
```

### Build estático

```bash
npm --prefix architecture run build
```

### Geração dos relatórios

```bash
npm --prefix architecture run generate
```

### Consulta de impacto

```bash
npm --prefix architecture run impact -- <id> --scenario as_is
```

### Verificação consolidada

```bash
npm --prefix architecture run check
```

### Exportação

```bash
npm --prefix architecture run export
```

Implemente o comando de exportação somente se houver suporte adequado na versão e no ambiente utilizados.

Não invente comandos da CLI do LikeC4.

Utilize os comandos oficiais efetivamente suportados e encapsule-os nos scripts do `package.json`.

O comando `check` deverá reunir as verificações necessárias para utilização futura em CI/CD, sem alterar os pipelines existentes.

## 26. Testes e validações

Utilize Vitest e a Model API do LikeC4 quando aplicável.

### 26.1 Model Contract

Valide:

- Todo elemento possui ID estável.
- Todo relacionamento relevante possui identificação estável ou uma chave determinística.
- Todo elemento e relacionamento possui `confidence`.
- Todo elemento e relacionamento possui `change`.
- Dependências possuem `dependency`.
- Dependências possuem `mode`.
- Metadados utilizam valores permitidos.
- Referências apontam para elementos existentes.
- IDs não possuem colisões.
- Tags e metadados equivalentes são consistentes.

### 26.2 Evidence Validation

Valide:

- Todo item `verified` possui evidência.
- Toda evidência segue o formato definido.
- Arquivos referenciados existem, quando acessíveis.
- Linhas referenciadas existem no commit informado, quando verificável.
- Referências documentais possuem identificação consistente.
- Decisões aprovadas possuem referências válidas.
- Evidências inacessíveis são reportadas explicitamente.

Não transforme uma evidência inacessível em uma evidência validada.

### 26.3 Scenario Isolation

Valide:

- Elementos exclusivos do TO-BE não aparecem indevidamente em consultas AS-IS.
- Relacionamentos exclusivos do TO-BE não contaminam o AS-IS.
- TRANSITION representa coexistência apenas quando modelada.
- Deployment instances pertencem aos cenários e ambientes corretos.
- Elementos compartilhados preservam sua identidade lógica.
- Não existem relacionamentos entre elementos incompatíveis no cenário consultado.

### 26.4 Impact Analysis

Crie fixtures sintéticas isoladas do modelo oficial.

Cubra:

- Dependência síncrona obrigatória.
- Dependência opcional.
- Dependência assíncrona.
- Fila obrigatória.
- Gatilho.
- Cadeia transitiva.
- Dependências alternativas.
- Fallback.
- Capability com múltiplos providers.
- Ciclos.
- Relacionamentos desconhecidos.
- Isolamento de cenários.
- Isolamento de ambientes.
- Falha de deployment node.
- Impacto em deployment instances.
- Múltiplas instâncias de um componente.
- Dependências compartilhadas.
- Caminhos que justificam os impactos.

Não considere automaticamente um componente lógico indisponível porque apenas uma de suas múltiplas instâncias está indisponível.

Utilize informações de redundância e disponibilidade quando conhecidas; caso contrário, classifique a consequência como potencial ou desconhecida.

### 26.5 Deterministic Generation

Garanta que:

- A geração seja determinística.
- A ordenação dos itens seja estável.
- O mesmo modelo produza os mesmos relatórios.
- Executar o gerador novamente não altere arquivos sem mudanças nos insumos.
- Timestamps dinâmicos não causem alterações artificiais.
- Artefatos gerados não exijam edição manual.

### 26.6 LikeC4 Validation

Garanta que:

- O modelo seja aceito pelo parser.
- Não existam erros.
- Não existam warnings evitáveis.
- O build estático funcione.
- Views obrigatórias sejam renderizadas.
- Navegação entre views funcione.
- Experimentos não contaminem o modelo oficial.

Qualquer limitação que impeça a validação completa deverá ser explicitamente documentada.

## 27. Critérios de aceite

A implementação será considerada concluída quando:

- O LikeC4 estiver instalado e configurado.
- A versão estiver fixada.
- O subprojeto for independente.
- Nenhum arquivo fora de `architecture/` tiver sido modificado.
- O grafo dos agentes estiver representado.
- Runtime capabilities estiverem explicitamente modeladas.
- As capabilities estiverem relacionadas às implementações e dependências.
- AS-IS estiver representado com evidências.
- TRANSITION estiver representado conforme as informações disponíveis.
- TO-BE distinguir fatos, propostas e hipóteses.
- Cenários e ambientes forem independentes.
- A Migration Impact Map estiver disponível.
- A Migration Delta View estiver disponível.
- A rastreabilidade Agent-to-Infrastructure funcionar.
- As views de Network & Security estiverem disponíveis.
- Os impactos em elementos e relacionamentos estiverem identificados.
- Os blockers estiverem representados.
- A consulta de impacto funcionar.
- A consulta respeitar cenário, ambiente e semântica das dependências.
- Os resultados apresentarem caminhos explicáveis.
- O modelo lógico estiver integrado ao deployment model.
- As matrizes forem geradas automaticamente.
- O checklist de validações estiver correlacionado ao modelo.
- A geração for determinística.
- Os testes passarem.
- A validação do LikeC4 passar.
- O build estático funcionar.
- O README documentar instalação, execução, validação, build, geração e consultas.
- O README associar as perguntas arquiteturais às views e matrizes.
- As limitações estiverem documentadas.
- Nenhuma credencial tiver sido exposta.
- Nenhum recurso produtivo tiver sido alterado.

Caso informações sobre a plataforma corporativa ainda não estejam disponíveis, a entrega poderá ser tecnicamente concluída como instrumento de assessment, mas não deverá declarar a migração arquiteturalmente validada.

## 28. Entrega final

Ao finalizar, apresente:

### Implementation Summary

- O que foi implementado.
- Estratégia de modelagem escolhida.
- Justificativa.
- Alternativas descartadas.
- Arquivos criados.
- Views disponíveis.
- Scripts disponíveis.

### Architecture Findings

- Fatos verificados.
- Inferências.
- Hipóteses.
- Propostas.
- Decisões aprovadas.
- Informações desconhecidas.

### Migration Assessment

- Principais impactos de infraestrutura.
- Principais mudanças de conectividade.
- Principais mudanças de segurança.
- Principais capability gaps.
- Responsabilidades transferidas.
- Dependências compartilhadas.
- Blockers confirmados.
- Riscos potenciais.
- Perguntas prioritárias.
- Recursos candidatos a descomissionamento.

### Validation Results

- Validação do LikeC4.
- Testes.
- Build.
- Geração de relatórios.
- Consistência dos cenários.
- Limitações encontradas.

### Usage

- Como instalar.
- Como executar localmente.
- Como navegar nas views.
- Como gerar relatórios.
- Como consultar impactos.
- Como adicionar agentes.
- Como adicionar componentes.
- Como registrar novas evidências.
- Como registrar respostas da plataforma corporativa.
- Como atualizar cenários.

### Next Steps

Apresente ações priorizadas para evolução do assessment e validação da migração.

## 29. Instrução final de execução

Não entregue apenas uma proposta conceitual ou um plano de implementação.

Implemente efetivamente o subprojeto de Architecture as Code.

Comece pela Fase 0 — LikeC4 Technical Spike.

Antes de prosseguir para o discovery completo, apresente os resultados das estratégias testadas, as limitações encontradas, a estratégia recomendada e a respectiva justificativa.

Aguarde aprovação explícita.

Mantenha o escopo centrado na migração do runtime próprio executado no ECS para a plataforma corporativa.

Não transforme o projeto em uma plataforma genérica de observabilidade, um simulador completo de resiliência, um inventário universal de recursos AWS ou uma ferramenta de gestão de arquitetura excessivamente complexa.

O sucesso do projeto será medido pela capacidade de responder, com evidências e clareza:

**O que muda na nossa arquitetura e na nossa infraestrutura quando substituímos o runtime próprio dos agentes pela plataforma corporativa?**

E, principalmente:

**Quais dependências precisam ser preservadas, adaptadas, substituídas ou validadas para que essa migração seja tecnicamente viável?**
