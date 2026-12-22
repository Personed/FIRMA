# Guia de desenvolvimento da FIRMA

Este arquivo vale para todo o repositório. O produto combina três fluxos em uma instalação local do proprietário. Cada funcionário de IA trabalha em um computador Kiri que o usuário consegue ver e controlar.

## Comece por aqui

1. Leia [PRD.md](PRD.md), [SDD.md](SDD.md), [ROADMAP.md](ROADMAP.md) e os critérios da issue em andamento. A [issue #1](https://github.com/Personed/FIRMA/issues/1) organiza o conjunto.
2. Confira a branch, o estado do diretório e as instruções mais específicas nos caminhos que vai alterar. Preserve trabalho alheio. Não publique credenciais, dados de máquinas pessoais ou transcrições de clientes.
3. Se o pedido for desenvolver o projeto de ponta a ponta, selecione a primeira entrega com dependências verificadas. No início é [#2](https://github.com/Personed/FIRMA/issues/2). A prova do Kiri pode começar após a base Rust. Priorize a primeira entrega offline antes de ampliar integrações comerciais.
4. Defina um cenário observável ou teste de regressão antes de implementar. Conecte a alteração ao fluxo real. Exercite sucesso, entrada inválida, permissão negada, interrupção e recuperação conforme o risco.
5. Ao concluir uma entrega, registre evidência, reavalie as dependências e avance no escopo autorizado. Se faltar um provedor, hardware ou acesso, descreva a dependência exata e prossiga nas frentes independentes.

## Invariantes

- **Local-first.** A instalação com recursos preparados opera sem login central, VPS, telemetria ou rede externa. Relate quando um pedido precisa de internet. Exponha o estado da fila se o host estiver suspenso ou indisponível.
- **Rust-first.** O serviço, o agente de estação, a política, o armazenamento, a coordenação, o orçamento e a memória são Rust. Mantenha a UI fina. Encapsule motores e executáveis externos, declarando versão, origem, licença e razão de uso.
- **Um funcionário, um Kiri.** Inclua direção, temporários, revisão e laboratório. Sem execução de trabalho do funcionário no host, sem contêiner compartilhado entre funcionários e sem substituição silenciosa por outro runtime. Um trabalhador especializado é tão visível quanto os demais.
- **Computador verdadeiro.** Exiba a sessão em que as ferramentas atuam. Estação desconectada continua no inventário. Controle humano revoga a entrada automatizada. Uma imagem ilustrativa, vídeo gravado ou terminal isolado não satisfazem o requisito de desktop.
- **Modelo escolhido pelo proprietário.** Respeite seleção, provedor, função, limite e escopo. Não baixe pesos, troque o provedor, envie contexto para a nuvem ou consuma uma assinatura sem autorização. Compartilhe apenas pesos imutáveis, nunca sessões privadas.
- **Autorização no serviço.** Revalide ator, empresa, operação, geração, destino, prazo, consentimento e orçamento no ponto de efeito. Um modelo de decisão, uma ferramenta ou conteúdo de terceiros não concede privilégios.
- **Dados segregados.** Todo acesso começa com escopo validado. Aplique a separação em arquivos, índices, memória, prompts, tela, logs, filas e cópias de segurança. A holding lê projeções autorizadas.
- **Efeitos recuperáveis.** Reutilize a chave de idempotência para a mesma intenção. Reconcilie operações incertas antes de repetir. Use aritmética inteira para dinheiro, moeda explícita e lançamentos compensatórios.
- **Aprendizado reversível.** Dreaming preserva fontes, fatos protegidos, exclusões e correções do dono. Ferramentas geradas passam por laboratório e avaliação independente. Nenhuma melhoria pode conceder a si mesma acesso ou editar os controles que a validam.

## Práticas de código

- Use tipos distintos para IDs, dinheiro, geração da estação e concessão de tarefa. Mantenha validações de negócio fora da WebView e de prompts. Versione mensagens que atravessam processos.
- Evite `unwrap` em caminhos falíveis de produção. Retorne erros que indiquem a próxima ação, sem expor segredos. Delimite processos filhos, filas, tempo de execução, tentativas e tamanho das entradas. Documente invariantes de qualquer trecho `unsafe`.
- Injete relógio e adaptadores para testes determinísticos. Separe testes unitários de integrações com Kiri, pesos reais e provedores. Não exija serviços pagos ou dados reais para rodar a suíte básica.
- Faça migrações recuperáveis e valide restauração em perfil temporário. Documente conflitos entre versões. Preserve o cofre e as bases existentes durante testes.
- Evite módulos vazios e estados de sucesso simulados na interface final. Um fluxo de demonstração deve indicar a origem sintética de dados e bloquear efeitos produtivos.
- Mantenha documentação e interface em português claro. Atualize os contratos, dependências e exemplos na mesma alteração que muda o comportamento.

## Como verificar

A linha de base contém planejamento, sem workspace executável. A issue #2 deve introduzir os comandos abaixo e confirmar os pré-requisitos no README. Execute na raiz após a criação do manifesto.

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
```

Use o gerenciador definido pelo lockfile da interface quando ela existir. Documente os comandos reais de build, testes visuais e empacotamento. Se a alteração tocar os fluxos abaixo, acrescente a prova correspondente aos testes gerais.

| Alteração | Evidência adicional |
|---|---|
| Kiri, sessão ou entrada | [Duas telas simultâneas](docs/COMPUTADORES.md), controle exclusivo, queda e reconexão, versão do runtime e plataforma. |
| Inferência ou seleção | [Perfil real](docs/MODELOS.md) com revisão, quantização, consumo, latência e teste de nenhuma troca não autorizada. |
| Memória | [Consolidação e reversão](docs/DREAMING.md) com conflito, exclusão, prioridade de trabalho e comparação mensurável. |
| Efeito, conta ou pagamento | Fluxo de homologação com recibo sanitizado, perda de confirmação, repetição de evento e conciliação. |
| Interface | Fluxo acionado pelo usuário, foco por teclado, estados vazio, carregando, erro e recuperação. |
| Distribuição | [Matriz de aceite](docs/VALIDACAO.md), instalação limpa, migração, restauração e evidência para cada plataforma anunciada. |

## O que incluir no PR

Vincule a issue, explique a mudança observável, informe os sistemas e versões testados, liste comandos e resultados, inclua prova sanitizada, riscos e como desfazer. Classifique o que foi **implementado**, **simulado**, **validado em integração** ou **bloqueado**. Feche uma issue apenas com todos os critérios demonstrados. Uma suíte verde com adaptador falso prova o contrato local, sem comprovar uma estação real ou integração externa.

Use dados sintéticos e contas de homologação. Não dispare mensagens reais, contrate serviços, publique em produção ou movimente dinheiro para satisfazer testes de desenvolvimento. O piloto tem escopo e autorizações próprios.
