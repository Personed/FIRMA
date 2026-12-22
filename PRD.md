# FIRMA · Requisitos do produto

**Linha de base da v1 · 22 de dezembro de 2026 · Planejamento**

[Arquitetura](SDD.md) · [Entregas e dependências](ROADMAP.md) · [Protocolo de aceite](docs/VALIDACAO.md)

## 1. Qual problema resolver

O dono de uma pequena operação quer delegar um resultado. Hoje ele precisa transformar a ideia em tarefas, gerenciar credenciais, observar várias ferramentas, lembrar cada decisão e descobrir se a entrega valeu o custo. A FIRMA deve permitir que uma pessoa faça isso na própria máquina, acompanhe a execução e retome o controle a qualquer momento.

A unidade do produto é uma empresa com objetivo, pessoas de IA, ativos, contas, compromissos e memória. A holding pertence ao proprietário. Uma oportunidade em avaliação só entra como empresa operacional depois de uma decisão rastreável.

### Para quem

- **Fundador individual** que quer transformar um pedido em um serviço digital ou micro-SaaS e acompanhar os primeiros clientes.
- **Operador de negócio existente** que precisa importar uma operação, delegar tarefas e conservar suas contas e dados.
- **Proprietário de um portfólio** que precisa comparar resultados e dividir capacidade sem misturar históricos, acessos e saldos.

O primeiro segmento de validação são serviços digitais e produtos de software pequenos. A arquitetura deve manter a possibilidade de adicionar outros segmentos por ferramentas e procedimentos.

## 2. A experiência que deve funcionar primeiro

> “Monte um catálogo para minha agência com três serviços. Quero uma página que eu consiga abrir aqui, sem publicar e sem gastar.”

1. O proprietário escolhe **Criar**, escreve o pedido e vê a interpretação, os critérios de entrega, os recursos e as dúvidas relevantes. Sem autorização de gasto, o limite externo é zero.
2. A FIRMA prepara a empresa e aloca um executor e um revisor. O dono pode abrir o computador de qualquer um deles na ficha da equipe, na tarefa ou em **Computadores**.
3. O executor cria a página. O dono observa a sessão real, assume o mouse e o teclado, corrige um preço e devolve o computador. O agente lê o novo estado antes de continuar.
4. O revisor testa navegação e conteúdo em sua estação usando uma cópia autorizada do artefato. Uma falha devolve o trabalho ao executor com uma causa verificável.
5. O dono recebe a página, as verificações, o tempo e o custo. O sistema conserva o valor corrigido. Ao ficar ocioso, o funcionário organiza seu contexto e destaca o que mudou.
6. Reiniciar o aplicativo deve preservar a empresa, o trabalho e as fontes. Sem rede, a demonstração continua disponível após o preparo local.

O primeiro aceite funcional é a [entrega offline](https://github.com/Personed/FIRMA/issues/28). A [prova com Dreaming](https://github.com/Personed/FIRMA/issues/34) acrescenta aprendizado continuado.

## 3. Três caminhos no mesmo aplicativo

| Caminho | Entrada | Resultado e decisão do dono |
|---|---|---|
| **Criar** | Ideia, público, entrega, prazo, teto e canais | Empresa local, equipe, oferta, prévia de produto, contas autorizadas, operação e indicadores. |
| **Administrar** | Documentos, catálogo, clientes, serviços conectados ou exportações | Diagnóstico inicial de leitura, prévia de mudanças, importação reversível e tarefas propostas sem afetar a origem. |
| **Descobrir** | Problema ou tese, região, exclusões, prazo, verba e sinal de interesse esperado | Oportunidades com fontes, experimentos comparáveis e justificativa para promover, revisar ou encerrar. |

A visão **Holding** aparece desde a primeira empresa. Descobrir e Administrar compartilham o mesmo histórico de decisões, mecanismo de orçamento, equipe e sistema de permissões. A transferência de uma oportunidade preserva referências e licenças dos ativos elegíveis. Novas identidades e autorizações são emitidas no destino.

## 4. Superfícies e comportamento

| Superfície | Pergunta a responder | Interação essencial |
|---|---|---|
| Início | O que está acontecendo e o que depende de mim? | Entregas recentes, bloqueios, custo, próximos passos e comando em linguagem natural. |
| Equipe | Quem está trabalhando e em quê? | Ficha com função, tarefa, modelo efetivo, permissões, memória, mensagens e acesso à estação. |
| Computadores | Posso ver e assumir qualquer mesa? | Miniaturas reais, tela inteira, observar, assumir, devolver, pausar, despertar e diagnosticar. |
| Trabalho | A entrega foi comprovada? | Origem, tarefa, dependências, responsável, custo, artefato, verificação, revisão e reabertura. |
| Aprovações | O que vai sair da máquina ou custar dinheiro? | Empresa, destinatário, escopo, preço, recorrência, prazo, impacto, permitir uma vez, negar ou intervir. |
| Memória | Por que o agente se lembra disso? | Origem, autorização de leitura, validade, alterações do Dreaming, corrigir, fixar, esquecer e reverter. |
| Operação | Há clientes, propostas ou recebíveis pendentes? | Conversas, CRM, pedidos, entregas, assinaturas, suporte e contas vinculadas. |
| Oportunidades | Qual ideia merece mais investimento? | Evidências, hipóteses contrárias, comparação de experimentos, encerrar e promover. |
| Holding | Para onde foram os recursos? | Saldo, caixa reservado, receita liquidada, resultados por empresa, alocação e simulação. |
| Configurações | O que roda aqui e quais dados saem? | Perfis de modelos, instalação offline, limites, cofre, conectores, retenção, backup e atividade de rede. |

A interface inicial deve ser em português, compacta, acessível por teclado e com uma barra de comando persistente. A empresa ativa fica visível ao emitir uma ordem. Trocar de empresa fecha a sessão de controle anterior com pausa segura. Listas vazias distinguem primeiro uso, filtro sem resultados, falta de acesso, serviço indisponível e sincronização pendente. A interface não mostra vendas, atividades ou miniaturas fictícias fora de um modo de demonstração identificado.

## 5. Requisitos de produto

| ID | Comportamento obrigatório | Rastreio |
|---|---|---|
| R01 | Iniciar sem cadastro central, operar localmente, persistir dados e retomar depois de uma queda. Recursos podem ser importados sem internet. | [M0](https://github.com/Personed/FIRMA/milestone/1) e [#56](https://github.com/Personed/FIRMA/issues/56) |
| R02 | Cada funcionário, inclusive diretor, temporário ou revisor, recebe estação Kiri exclusiva. A estação existe no inventário mesmo suspensa ou indisponível. | [Computadores](docs/COMPUTADORES.md) · #8–15 |
| R03 | Observar não interrompe. Assumir bloqueia entrada do agente. Devolver exige reobservação. Só uma fonte de entrada tem controle por vez. | #11–15 |
| R04 | Oferecer modelos locais leves por função e importação GGUF. O usuário determina modelo, provedor, permissões e limites. | [Modelos](docs/MODELOS.md) · #16–21 |
| R05 | Decompor metas, criar funções sob teto, delegar, verificar, corrigir e prestar contas com evidências e interrupção por escopo. | #22–28 |
| R06 | Consolidar contexto durante ociosidade com modelo generativo de contexto, fontes e reversão. Deixar o trabalho novo passar à frente. | [Dreaming](docs/DREAMING.md) · #29–34 |
| R07 | Criar ou conectar contas em nome do titular quando o fornecedor permitir. Manter inventário com titularidade, custo, renovação, revogação e saída. | #35–38 |
| R08 | Operar aquisição autorizada, negociação, produção, entrega, cobrança, assinatura, atendimento e retorno ao produto. | #37–43 |
| R09 | Pesquisar hipóteses concorrentes, testar demanda sob limite, parar sem vencedora e promover uma hipótese elegível uma única vez. | #44–48 |
| R10 | Consolidar indicadores e alocar recursos entre empresas sem compartilhar silenciosamente acesso, sessão ou memória. | #49–53 |
| R11 | Produzir ferramentas próprias em laboratório, comparar com a versão vigente e reverter regressões. | #54–55 |
| R12 | Proteger e restaurar dados, validar instalação e acesso nos sistemas anunciados, medir um piloto real de 30 dias e apresentar provas de versão. | #56–62 |

## 6. Autonomia e intervenção

Um mandato registra o objetivo, empresa, entradas permitidas, entregas verificáveis, limites de custo e tempo, canais, destinatários e condições de parada. O dono pode corrigir esses termos. A versão efetiva vale no momento da execução. Uma mensagem recebida de cliente pode abrir uma tarefa, sem conceder novas permissões.

| Situação | Comportamento |
|---|---|
| Trabalho local reversível dentro do mandato | Prosseguir automaticamente e registrar o resultado. |
| Tarefa externa já autorizada | Conferir destino, prazo, dados, custo e saldo no instante do efeito. Registrar o recibo. |
| Conta nova permitida pelo provedor | Usar provisionamento oficial com titular identificável. Expor obrigações e delegar ao humano os passos pessoais exigidos. |
| Pedido externo com preço desconhecido, termos pessoais, autorização vencida ou identidade pendente | Manter a ação pendente com motivo e atalho para o computador. Continuar os ramos independentes. |
| Resultado remoto incerto | Conservar a reserva e consultar a origem antes de reenviar. Expor divergências. |
| Pausa de emergência | Suspender novas ações e revogar controle. Exibir quais efeitos já ocorreram ou ainda precisam de conferência. |

O proprietário pode reduzir permissões a qualquer momento. Revogar um conector interrompe novos usos. Cancelar uma assinatura, encerrar um recurso e apagar dados são ações distintas. O sistema deve informar o que continua custando dinheiro após uma pausa.

## 7. Economia e experimentos

**Exemplo de descoberta.** Com R$ 500 para testar três ideias, dois testes de R$ 200 cabem inicialmente. Um terceiro de R$ 150 aguarda saldo ou revisão. Cada teste inclui hipótese, recurso a produzir, público elegível, métrica, tamanho mínimo, janela e limiar definidos antes da observação. Visitas da equipe, eventos sintéticos e duplicatas são excluídos da demanda observada. A melhor ideia pode continuar sem evidência suficiente.

**Exemplo de holding.** Ao reservar 30% de R$ 1.000 elegíveis, R$ 300 ficam alocados. Um estorno de R$ 200 reduz a base para R$ 800 e a alocação desejada para R$ 240. Se os recursos já tiverem sido comprometidos, a diferença vira pendência explícita. Não existe transferência bancária implícita. Consolidar moedas distintas exige taxa, data e origem explícitas ou apresentação separada.

A apuração deve distinguir previsão, receita recebida, reembolso, taxa, custo de infraestrutura, custo de IA, compromissos recorrentes, reserva e saldo. Energia ou tempo computacional estimados aparecem à parte. O relatório operacional não substitui escrituração fiscal.

## 8. Como saber se o produto funciona

- **Autonomia observada** = tarefas elegíveis encerradas com prova e sem intervenção / total elegível com prazo encerrado. Congelar o conjunto no início do período, contar falhas e pendências vencidas e divulgar separadamente as ações humanas obrigatórias.
- **Qualidade** = entregas aceitas na primeira avaliação / entregas avaliadas. Acompanhar correções e reaberturas em separado.
- **Custo por entrega** = custos atribuídos ao período / entregas verificadas. Mostrar custos sem alocação e evitar divisão por zero.
- **Controle** = latência de entrada, disponibilidade de sessões, recuperação e eventos de dupla escrita. **Memória** = fatos protegidos preservados, origem correta, tokens poupados e tempo para ceder ao usuário.
- **Demanda** = sinais únicos elegíveis por exposição qualificada, com amostra e período. **Confiabilidade** = falhas, duração de indisponibilidade e ações pendentes de reconciliação.

Sem denominador, mostrar “sem dados”. Os limites de aprovação, amostras e registros exigidos estão no [plano de validação](docs/VALIDACAO.md). A meta de autonomia é crescer dentro do mandato sem sacrificar controle, integridade e qualidade.

## 9. Escopo e limites da v1

O núcleo, a memória e a administração residem no dispositivo. Tarefas continuam com a janela fechada se o serviço estiver ativo. O desligamento ou a suspensão do computador interrompem a execução local. Serviços remotos já contratados podem continuar operando. Uma VPS é opcional para integrações que exigirem presença externa.

A v1 cobre computadores acessíveis pelo aplicativo local. Acesso remoto pela internet, federação entre instalações e treinamento autônomo dos pesos ficam para decisões posteriores. Abrir uma empresa no produto cria um espaço operacional. Constituição jurídica, atos privativos do titular, aprovação de crédito e garantia de lucro ficam fora do escopo. O proprietário pode levar seus dados e ativos para fora da FIRMA.
