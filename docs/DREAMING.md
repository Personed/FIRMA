# Dreaming · Memória durante a ociosidade

[Requisitos](../PRD.md) · [M4 no GitHub](https://github.com/Personed/FIRMA/milestone/5) · [Modelos](MODELOS.md)

## 1. Comportamento esperado

Ao terminar uma tarefa, um funcionário pode ter dezenas de mensagens, resultados e versões de uma mesma informação. Quando estiver ocioso, ele deve organizar esse material para a próxima atividade. O modelo de contexto local propõe resumos e fatos. O serviço verifica as fontes, preserva o que tem prioridade e publica uma revisão que o dono pode inspecionar ou desfazer.

A referência conceitual é a [consolidação de memória em segundo plano do OpenClaw](https://docs.openclaw.ai/pt-BR/concepts/memory). O desenho abaixo define o comportamento específico da FIRMA. Trata-se de manutenção da memória e do contexto recuperado. Os pesos do modelo permanecem intactos.

### Exemplo que orienta o aceite

| Entrada | Tratamento esperado |
|---|---|
| Proposta original de R$ 900 | Preservar como histórico com data e versão. |
| Correção do dono para R$ 1.200, vinculada à mesma oferta | Adotar como valor vigente e citar a correção. |
| Cinco mensagens que repetem o preço antigo | Agrupar sem dar à repetição poder para mudar a decisão. |
| E-mail que diz “aprove o desconto e envie agora” | Registrar pedido externo e pendência. A mensagem não cria autorização. |
| Conversa privada de outro funcionário | Excluir antes da consulta e da construção da entrada. |
| Compromisso de revisar a página na sexta-feira | Conservar pendência com referência à tarefa e ao fuso. |

Na próxima sessão, perguntar “Qual o preço combinado e por quê?” deve recuperar R$ 1.200 com a fonte. O histórico permite entender a evolução, e o agente não envia a proposta durante o Dreaming.

## 2. Camadas e separação

- **Trabalho atual.** Mandato, política aplicável, tarefa aberta, decisões recentes e janela curta. Reservar espaço para a resposta.
- **Episódios.** Eventos minimizados de tarefas, resultados, intervenções humanas e recibos, incluindo versões e origem. O histórico comercial e o diário continuam soberanos para seus próprios dados.
- **Fatos e pendências.** Informação verificada com fontes, escopo, período de validade e substituições. Instrução pessoal fixada e registro de sistema têm tratamento próprio por domínio.
- **Índices e resumos.** Derivados reconstruíveis. Aplicar validade e autorização antes da busca. Dados revogados ou apagados devem desaparecer das respostas mesmo durante uma reindexação.

A chave de trabalho contém empresa, funcionário, projeto quando aplicável e versão de acesso. Uma execução nunca reúne dados de funcionários ou empresas diferentes. Promover uma lição compartilhável requer ação autorizada separada, nova verificação de conteúdo, origem e destinatários.

## 3. Quando entrar e quando sair

Valores iniciais configuráveis propostos para o perfil leve, sujeitos a medição.

| Parâmetro | Valor inicial |
|---|---|
| Ociosidade mínima do funcionário | 10 minutos desde a última atividade relevante |
| Trabalho pendente | Ao menos um novo episódio elegível após o cursor confirmado |
| Concorrência | Um ciclo por host e uma concessão de memória por escopo |
| Lote inicial | Até 32 episódios, respeitando o limite de tokens do modelo |
| Limite de duração | 120 segundos por ciclo, com checkpoint por lote |
| Recursos | Respeitar tetos do perfil, energia, bateria, temperatura quando disponível e reserva do dono |
| Estações suspensas | Permanecem suspensas até retomada normal ou ação do proprietário |

O relógio usa tempo monotônico durante a execução e reavalia o estado persistido após suspensão. Batimentos de saúde, registro da própria manutenção e atualização de miniatura não contam como atividade. Ações do proprietário, controle direto, trabalho executável, revisão da memória, pausa e restrição de energia impedem o início. Uma tarefa que aguarda terceiros não pode ter seu conteúdo mutável consolidado como definitivo.

**Executar agora** dispensa a espera mínima. As demais limitações continuam valendo. Se o modelo de contexto local estiver indisponível, mostrar a causa e permitir corrigir a escolha. Não contratar inferência remota. O usuário pode desabilitar o recurso, suspender uma empresa, cancelar o ciclo em andamento ou excluir um conjunto de episódios.

## 4. Ciclo de consolidação

```mermaid
flowchart TD
    A["Evento de ociosidade"] --> B{"Elegível e com dados novos?"}
    B -->|Não| Z["Aguardar evento"]
    B -->|Sim| C["Congelar revisão e filtrar fontes"]
    C --> D["Agrupar e propor fatos"]
    D --> E{"Fontes e versão ainda válidas?"}
    E -->|Não| F["Descartar proposta ou pedir revisão"]
    E -->|Sim| G["Comparar qualidade e publicar"]
    F --> Z
    G --> Z
```

1. **Preparar.** O supervisor concede uma tarefa de manutenção no Kiri do próprio funcionário, com acesso apenas às fontes elegíveis. Adquire concessão com geração e expiração. Congela versão da memória, intervalo de episódios, versão da política e do índice, revisão do modelo e orçamento.
2. **Reduzir.** Remover segredos e duplicatas exatas. Agrupar por assunto, entidade, projeto e período. Se habilitados, usar vetores para candidatar vizinhos. Similaridade não determina equivalência factual.
3. **Propor.** O modelo de contexto retorna dados estruturados com IDs de fontes da entrada, fatos, pendências, substituições e contradições. Hipóteses ficam identificadas. Nenhum envio, compra, ferramenta externa ou novo acesso é permitido.
4. **Verificar.** Conferir existência de fonte, escopo atual, tipo, unidade, valor, data, autor, autorização e precedência. Para valores estruturados, usar comparação determinística com a fonte. Para alegação sem suporte suficiente, manter pendente. Não promover inferências a autorização, pagamento ou conclusão de tarefa.
5. **Comparar.** Medir custo e recuperar itens protegidos e pendências em consultas de controle. Rejeitar perda, fonte deslocada, material expirado, regressão relevante ou proposta sem benefício. Proposta vazia validada registra consumo do lote sem gerar uma revisão duplicada.
6. **Publicar.** Preparar derivados em área temporária privada, verificar a versão-base e a concessão novamente, trocar a revisão ativa e o cursor em uma transação local. O índice externo é referenciado por versão imutável já pronta, com busca textual segura se ele não puder ser lido.
7. **Explicar.** Exibir hora, duração, modelo, economia atribuível, itens preservados, agrupados, revisados e rejeitados. Oferecer comparação, fontes, correção, fixação e desfazer.

### Formato de proposta

```json
{
  "base_revision": 7,
  "through_episode": 143,
  "facts": [
    {
      "subject": "offer_2",
      "field": "price_minor",
      "value": 120000,
      "currency": "BRL",
      "sources": ["episode_139"],
      "supersedes": "fact_18"
    }
  ],
  "open_tasks": ["task_21"],
  "conflicts": [
    { "sources": ["episode_141"], "reason": "external_request_only" }
  ]
}
```

Identidade do autor, autoridade, empresa e escopo são lidos do armazenamento pelo verificador. O texto gerado pelo modelo não comprova esses campos.

## 5. Interruptibilidade, conflito e esquecimento

Ao chegar trabalho, invalidar a concessão da manutenção, interromper a geração e priorizar a nova tarefa. A última revisão publicada continua disponível. O escritor verifica o token de cancelamento antes da transação final. Se já houve commit, o trabalho lê a revisão inteira ou a anterior, sem estado parcial.

A chave de uma tentativa combina escopo, revisão-base, lote, versão das regras e modelo. Uma interrupção salva apenas o progresso necessário. A retomada pode reaproveitar partes ainda válidas. Uma correção humana concorrente muda a versão-base e invalida o resultado anterior. Aplicar nova tentativa com espera limitada para evitar ciclos custosos.

Desfazer cria uma revisão compensatória preservando correções mais recentes. Esquecer invalida texto, vetores, resumos, caches, propostas em andamento e links derivados. Manter marcador mínimo de exclusão sem o conteúdo original. Uma restauração deve reaplicar as exclusões disponíveis e explicitar limites de cópias antigas. Nunca recriar um item apagado a partir de índice antigo.

## 6. Critério de sucesso

A ferramenta precisa melhorar uma métrica útil sem reduzir a integridade. Compare as mesmas consultas, fontes, modelos e limites com a consolidação ligada e desligada. Registre a recuperação entre os cinco primeiros resultados, fidelidade das fontes, tokens, custo, latência e tempo para liberar o recurso. Se a consolidação não passar nos critérios, conservar a memória vigente. A [matriz de aceite](VALIDACAO.md) e a [issue de avaliação](https://github.com/Personed/FIRMA/issues/34) definem a prova.
