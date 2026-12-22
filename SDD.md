# FIRMA · Desenho do sistema

**Proposta técnica da v1 · 22 de dezembro de 2026**

[Requisitos](PRD.md) · [Estações](docs/COMPUTADORES.md) · [Inferência](docs/MODELOS.md) · [Memória](docs/DREAMING.md) · [Testes](docs/VALIDACAO.md)

## 1. Decisões e limites

| Decisão para a implementação | Razão e consequência |
|---|---|
| Aplicativo Tauri 2 e serviço de usuário em Rust | O serviço sobrevive ao fechamento da janela. Interface empacotada localmente e sem recursos de CDN. CLI e janela fazem chamadas tipadas ao mesmo serviço. |
| Rust estável, workspace Cargo e domínio independente | Agendamento, estado, orçamento, autorização, memória, protocolos, agente da estação e supervisão ficam em Rust. TypeScript fica na interface. Bibliotecas nativas e programas externos são adaptadores substituíveis. |
| SQLite local, catálogo do dono e uma base por empresa | Permite operação offline e restauração por empresa. Um coordenador serializa cada fluxo de escrita. Transações entre bases são tratadas explicitamente. |
| Um contêiner Kiri por funcionário com volume e sessão próprios | Isola estações e reduz a duplicação de infraestrutura. Não equivale a uma VM independente por funcionário. Validar as garantias reais antes de habilitar uma plataforma. |
| Serviço de inferência local com pesos compartilháveis | Evita recarregar o mesmo arquivo por funcionário. Sessões, prompts, ferramentas, memória e caches não transitam entre identidades. |
| Efeitos mediados pelo serviço do proprietário | O modelo sugere e o trabalhador solicita. O núcleo valida identidade, política, recursos e orçamento a cada ação. |
| Conectores externos opcionais | Administração, memória, tarefas locais e desktops independem de uma conta central, serviço SaaS ou PostgreSQL. Contas e integrações públicas dependem de rede e de requisitos dos fornecedores. |

Estas são escolhas de projeto. A [prova de compatibilidade do Kiri](https://github.com/Personed/FIRMA/issues/8) e a [homologação local](https://github.com/Personed/FIRMA/issues/21) precedem alegações de suporte.

## 2. Processos

```mermaid
flowchart TD
    UI["Desktop Tauri e CLI"] --> D["Serviço Rust do proprietário"]
    D --> S["Agendador e políticas"]
    D --> DB["Catálogo e bancos locais"]
    D --> V["Sessões gráficas"]
    S --> K["Adaptador Kiri"]
    S --> M["Motor de modelos locais"]
    S --> X["Intermediário de efeitos"]
    K --> A["Estação A"]
    K --> B["Estação B"]
    V --> A
    V --> B
    X --> E["Provedores autorizados"]
```

O serviço local é o componente de confiança que orquestra o trabalho. O raciocínio operacional de cada funcionário, o cliente de ferramentas e os processos do usuário rodam em sua estação. A estação envia solicitações pelo canal autenticado que o serviço abriu. O motor de modelos é compartilhado como serviço de cálculo. Nem o motor nem a interface têm autoridade para iniciar pagamentos ou controlar o Kiri diretamente.

### Limites do workspace proposto

| Unidade | Responsabilidade |
|---|---|
| `apps/desktop`, `apps/cli` | UI, configurações, navegação acessível e diagnóstico. Sem SQL, invocação livre de shell ou credenciais do provedor na WebView. |
| `apps/firmad` | Serviço de sessão do usuário, IPC, injeção de adaptadores, fila e ciclo de vida. Instância única por perfil. |
| `apps/worker`, `images/workstation` | Binário Rust e imagem OCI por funcionário. Sessão gráfica, ferramentas locais e checkpoints. |
| `crates/domain`, `crates/store` | Tipos de identidade, comandos, eventos, migrações, armazenamento de objetos e projeções. |
| `crates/policy`, `crates/ledger` | Autorização determinística, reservas, lançamentos, limites, aprovações e reconciliação. |
| `crates/kiri`, `crates/desktop-session` | Detecção de capacidades, contêiner, volume, ponte visual, concessão de controle e supervisão. |
| `crates/inference`, `crates/memory` | Catálogo, filas, sessões isoladas, busca, contexto e manutenção ociosa. |
| `crates/workflow`, `crates/connectors` | Tarefas, verificação, laboratório de habilidades e integrações mediadas. |
| `crates/business`, `crates/venture`, `crates/holding` | Pedidos e suporte, hipóteses e experimentos, consolidação e alocação. |
| `tests/e2e`, `tests/fixtures` | Testes de jornadas e dados sintéticos. Integrações reais identificadas por plataforma. |

Criar os módulos com o primeiro uso efetivo. A direção das dependências é de adaptadores para contratos do núcleo. O domínio recebe relógio, gerador de IDs, transporte, inferência e armazenamento por interfaces testáveis. Uma única plataforma inicial de implantação evita coordenação por microsserviços.

## 3. Armazenamento, identidade e autoridade

O diretório privado do usuário abriga `owner.sqlite`, `companies/<id>/company.sqlite`, objetos segregados, manifestos de volume, índices locais, modelos somente leitura e backups protegidos. Nunca usar nome de exibição como caminho. O cofre de credenciais tem ciclo de vida próprio.

| Local | Registros principais e invariantes |
|---|---|
| Catálogo do proprietário | `companies`, `memberships`, `stations`, `resource_leases`, `policy_versions` e `approvals`. Unicidade de estação ativa por empresa e funcionário e de volume por estação. |
| Livro do proprietário | `accounts`, `reservations`, `journal_entries` e `postings`. Escopo obrigatório de empresa. Lançamentos por moeda balanceados, chave externa única, ajustes compensatórios. A empresa lê projeções autorizadas. |
| Operação empresarial | `employees`, `mandates`, `tasks`, `edges`, `attempts`, `events`, `outbox`, `inbox` e `artifacts`. Eventos ordenados por agregado e versão. Resultado por operação idempotente. |
| Conhecimento | `episodes`, `facts`, `evidence`, `revisions`, `dream_jobs`, `forget_markers` e `index_versions`. Cada fonte referencia escopo, classe, versão e validade. |
| Negócio | `provider_accounts`, `contacts`, `consents`, `conversations`, `offers`, `orders`, `deliveries`, `invoices` e `tickets`. Segredos somente por referência ao cofre. |
| Experimentação | `ventures`, `hypotheses`, `experiments`, `observations`, `promotions`, `skills` e `evaluations`. Um ambiente experimental recebe armazenamento e limites próprios. Promoção com origem e destino únicos. |

Usar chaves estrangeiras habilitadas em cada conexão, índices por escopo e estado, transações curtas e migrações versionadas. O catálogo é autoridade para aprovações, concessões e saldo. O banco de cada empresa é autoridade para tarefas e conteúdo. Uma projeção atrasada nunca autoriza gasto ou ação.

Adotar SQLite em disco local compatível com WAL, com versão corrigida e testada, sincronização adequada à durabilidade, checkpoints monitorados e limites de crescimento. Não tratar WAL de várias bases como uma única transação atômica. Para cópia consistente, coordenar escrita com volumes e usar API de backup ou snapshot suportado. Recuperar primeiro em perfil isolado.

## 4. Mensagens e concorrência

IPC por socket local no diretório do usuário em sistemas Unix e canal com ACL do usuário em Windows. Validar versão do protocolo, identidade da sessão do SO e concessão da janela. Conferir capacidades em cada comando. Não confiar no identificador fornecido pela UI. Eventos têm sequência e assinatura de escopo pelo emissor autenticado. Em reconexão, reproduzir a partir da última sequência reconhecida ou fornecer uma nova projeção.

Exemplo de pedido interno de ferramenta do funcionário, com IDs fictícios. O serviço associa o remetente real ao canal e confronta os campos recebidos com o estado.

```json
{
  "v": 1,
  "command_id": "cmd_7",
  "company_id": "co_8",
  "employee_id": "emp_2",
  "station_id": "st_2",
  "control_epoch": 11,
  "task_id": "task_9",
  "attempt_epoch": 3,
  "mandate_version": 4,
  "operation": "artifact.render_preview",
  "input": { "artifact_id": "art_15" },
  "idempotency_key": "co_8/task_9/preview/2"
}
```

| Família de comando | Resposta ou evento observável | Falha esperada |
|---|---|---|
| `company.create`, `venture.promote` | `CompanyReady` após materialização | `DuplicateOrigin` retorna o destino existente |
| `station.ensure`, `station.watch` | `StationStateChanged` e ingresso de uso único | `KiriUnavailable` mantém o cartão |
| `control.take`, `control.release` | `ControllerChanged` com geração atual | `StaleEpoch` ou `Busy` |
| `task.claim`, `tool.request`, `task.verify` | `Claimed`, `EffectRecorded`, `Verified` | `ExpiredLease`, `NeedsApproval` ou `NeedsEvidence` |
| `budget.reserve`, `payment.reconcile` | `Reserved`, `Settled` ou `Reversed` | `InsufficientBudget` ou `UnknownOutcome` |
| `memory.correct`, `dream.commit`, `dream.undo` | `MemoryRevisionChanged` | `RevisionConflict` ou `SourceRevoked` |
| `scope.pause`, `scope.resume` | `ScopeStateChanged` com operações em voo | `NotAuthorized` |

Cada consumidor registra a chave recebida e aplica a mudança uma vez em sua transação local. O serviço utiliza repetição limitada com espera progressiva para leituras e operações comprovadamente idempotentes. Tratar timeouts depois de envio como resultado incerto.

## 5. Do pedido à entrega

```mermaid
stateDiagram-v2
    [*] --> Rascunho
    Rascunho --> Pronta: mandato válido
    Pronta --> Executando: concessão e estação prontas
    Executando --> Aguardando: decisão ou recurso
    Aguardando --> Pronta: revalidação
    Executando --> Incerta: confirmação perdida
    Incerta --> Verificando: efeito reconciliado
    Incerta --> Pronta: ausência de efeito provada
    Executando --> Verificando: artefato ou recibo
    Verificando --> Pronta: corrigir dentro do limite
    Verificando --> Concluida: evidência aceita
    Verificando --> Bloqueada: tentativas esgotadas
    Executando --> Pausada: intervenção
    Pausada --> Pronta: retomada explícita
    Concluida --> [*]
```

Antes de agendar, validar o grafo acíclico e a existência de critérios de aceite. Cada tentativa recebe geração, limite de custo, prazo, quantidade máxima de passos e verificador. O supervisor invalida respostas de gerações expiradas. Se o resultado não muda e os mesmos erros persistem, encerra a repetição e mostra a menor decisão pendente.

Um pedido de cancelamento invalida novas concessões em qualquer estado aberto. O estado final de cancelamento depende da conciliação de efeitos já enviados. A decisão de parar deve chegar ao intermediário de efeitos e à ponte de entrada mesmo que o modelo esteja travado.

### Efeito externo e orçamento

1. O funcionário registra uma intenção com chave estável, propósito, parâmetros normalizados, evidência e faixa de preço. A base empresarial grava intenção e caixa de saída na mesma transação.
2. O coordenador confere identidade, mandato, política, versão da sessão e destino. Se necessário, emite uma aprovação que vincula os parâmetros exatos e vence.
3. Em uma transação do livro central, verifica os limites globais e locais, reserva o pior custo elegível, consome a aprovação aplicável e cria a operação de despacho única. Se faltar saldo, grava o motivo e não despacha.
4. Antes de enviar, revalida geração, pausa, consentimento e destino. Registra a transição para envio e usa idempotência do provedor quando disponível. Uma interrupção após essa fronteira exige consulta à origem.
5. Uma resposta comprovada ou notificação autenticada liquida, cancela ou ajusta o compromisso uma vez. A caixa de entrada empresarial processa o resultado por chave e atualiza a tarefa. Falha entre bases é recuperada por reconciliação.
6. Se o provedor não permitir identificar o efeito, reter a reserva e solicitar conferência específica. A fila continua para os trabalhos independentes.

Valor monetário é inteiro em unidade mínima com moeda explícita. Percentuais em pontos-base, multiplicação verificada e regra de arredondamento reproduzível. Disponível é limite efetivo menos consumo aplicável e reservas ainda abertas. Recebimentos só ampliam limite por regra autorizada. Projeções incluem data de corte. Transferências internas possuem lançamentos correlatos excluídos do resultado consolidado.

## 6. Limites dos conectores

Um adaptador declara capacidades, escopos, tipo de autorização, consulta de estado, estimativa de custo, execução, cancelamento e eventos. Alguns provedores oferecem apenas uma parte desse contrato. Mostrar indisponibilidade para as demais operações.

| Domínio | Primeiro caminho de homologação | Alternativa local |
|---|---|---|
| Identidade e e-mail | Caixa dedicada com [AgentMail](https://docs.agentmail.to/knowledge-base/creating-first-inbox) em conta do titular | Caixa de teste com mensagens sintéticas e rascunhos |
| Infraestrutura | Estudar [Cloudflare via Stripe Projects](https://blog.cloudflare.com/agents-stripe-projects/) e OAuth onde disponível. Requer verificar consentimentos, disponibilidade, região e preço antes da execução. | Servir prévia dentro da estação sem link público |
| Código e implantação | Repositório autorizado por instalação GitHub com escopo mínimo e ambiente de homologação | Git local por projeto e pacote exportável |
| Atendimento | E-mail e conector oficial do WhatsApp com identidade empresarial e regras de envio verificadas na implementação | Importar histórico consentido, preparar respostas e testar fluxo com eventos sintéticos |
| Pagamentos | [Stripe em ambiente de teste](https://docs.stripe.com/testing) e [eventos autenticados](https://docs.stripe.com/webhooks). Um provedor real exige habilitação própria. | Livro de simulação segregado da operação real |

Quando for necessário receber eventos públicos, preferir consulta de saída suportada pelo provedor ou um retransmissor opcional e explicitamente conectado. Validar origem, recência e idempotência no serviço local. O retransmissor não recebe acesso à sessão gráfica, às chaves do dono ou ao plano de controle. A interface informa indisponibilidade até haver um caminho de entrega válido.

## 7. Domínios empresariais

- **FIRMA.** Contato elegível → proposta versionada → aceite da versão atual → pedido único → tarefa e entrega verificada → cobrança → liquidação → suporte. Consentimento, aceite, pagamento e entrega são eventos distintos. Um webhook repetido não inicia outro pedido.
- **Venture AI.** Uma hipótese contém fontes, evidência contrária, janela, orçamento e limiar congelados antes da medição. Eventos são classificados por ambiente e origem. A promoção usa registro central único por oportunidade, cria destino em preparação, transfere apenas ativos autorizados, reemite acessos e só então abre a empresa. Falha deixa a origem recuperável.
- **Personal Holding.** A projeção do catálogo usa agregados liberados. Abrir um detalhe exige nova autorização. A simulação usa cópia somente leitura sem conectores de execução. Uma regra versionada calcula alocação desejada sobre receita elegível líquida e registra apenas a diferença em relação ao alocado anteriormente.
- **Evolução.** O laboratório executa em estação Kiri separada. O manifesto de uma ferramenta lista versão, permissões, entradas, saída, orçamento e testes. Comparar versão ativa e candidata nos mesmos casos reservados. Executar em paralelo sem segundo efeito, adotar por amostra autorizada e restaurar por ponteiro de versão ao regredir. O laboratório não altera os mecanismos de controle.

## 8. Privacidade e operação

| Risco | Controle | Como provar |
|---|---|---|
| Conteúdo recebido solicita mudar uma regra | Origem de dados separada de autoridade, escopo validado no host | Um e-mail fictício não altera o mandato nem vira autorização no Dreaming |
| Vazamento entre estações | Volumes independentes, rede restrita, sessão vinculada a geração, limpeza de caches | Marcadores únicos em tela, arquivo, perfil e prompt em testes simultâneos |
| Perda ou duplicação de efeito | Diário, reserva, documento de origem e reconciliação | Queda nos limites de cada transação e notificação duplicada |
| Saturação do host | Admissão por capacidade e prioridade humana, cotas por estação, cancelamento de manutenção | Teste em 16 GB e degradação explícita sem trocar modelo |
| Exposição de dados locais | Permissões do SO, cofre do usuário, minimização no diário, backups protegidos, diagnóstico com prévia | Restauração limpa, acesso revogado e inspeção de exportação |
| Indisponibilidade do próprio serviço | Instância supervisionada, última sequência durável e retomada conservadora | Encerrar processo sob carga e reabrir sem reaplicar ação incerta |

Logs operacionais usam IDs opacos, duração, versão, classe de erro, custo e correlação. Não guardar capturas de tela continuamente, teclas, conversas completas por padrão, chaves ou raciocínio interno. Métricas ficam locais. Exportações para diagnóstico exigem seleção e prévia. A trilha de decisões conserva motivo observável e referência de evidência.

A primeira execução detecta Kiri, recursos, dependências gráficas e pesos. A atualização prepara cópia consistente e confere compatibilidade entre aplicativo, serviço e imagem. Em incompatibilidade, abrir diagnóstico de recuperação e manter dados intactos. O [plano de validação](docs/VALIDACAO.md) define quais plataformas podem ser distribuídas.

### Referências técnicas

[API de contêineres do Kiri](https://docs.runkiri.com/kiri-runtime/docker/containers/) · [Arquitetura e licenças do Kiri](https://github.com/libracoder/kiri) · [Capacidades Tauri](https://v2.tauri.app/security/capabilities/) · [SQLite WAL](https://www.sqlite.org/wal.html) · [Servidor llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)

As opções de conector são pontos de partida. Fixar versões e registrar testes de contrato em cada integração antes de distribuir.
