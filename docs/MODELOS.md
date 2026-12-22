# Seleção de modelos locais

[Catálogo legível por máquina](../catalog/models.toml) · [M2 no GitHub](https://github.com/Personed/FIRMA/milestone/3) · [Dreaming](DREAMING.md)

## 1. O que o primeiro acesso mostra

O dono vê opções mesmo sem rede ou pesos instalados. Para cada função, pode escolher o modelo, inspecionar o arquivo e testar a configuração antes de aplicar. Exibir origem, formato, quantização, licença declarada, tamanho aproximado do download, custo de memória medido ou desconhecido, idioma avaliado e estado da instalação.

| Função | Entrada | Saída | Limite |
|---|---|---|---|
| LLM principal · `worker` | Mandato, tarefa, contexto autorizado e resultados de ferramentas | Plano, texto, código ou pedido de ferramenta | O serviço valida a proposta antes de agir |
| Decisão · `decision` | Dados mínimos do evento, opções admissíveis e orçamento de deliberação | Classificação, sugestão de próximo passo ou abstenção | Não escolhe provedor, não eleva permissões e não autoriza gasto |
| Contexto · `context` | Episódios filtrados, fatos protegidos e referências | Fatos candidatos, contradições, pendências e resumo com fontes | Escreve apenas uma proposta de revisão |
| Vetorização opcional · `embedding` | Texto autorizado com escopo fixado | Vetor numérico para busca ou agrupamento | Não produz texto nem decide o que é verdadeiro |

É permitido reutilizar o mesmo arquivo nas funções de execução e contexto, com sessões diferentes. A função de decisão pode ser desligada em favor de regras explícitas. A busca textual funciona sem embeddings. Sem um modelo generativo de contexto autorizado, a consolidação gerativa fica pendente.

## 2. Candidatos de partida

Conferência dos metadados publicados pelos mantenedores em 22/12/2026. Os links apontam para cada arquivo GGUF. Os hashes SHA-256 declarados pelo publicador constam no catálogo. Os pesos não foram distribuídos ou executados nesta etapa.

| Modelo | Quantização | Arquivo aprox. | Papel a avaliar | Licença indicada |
|---|---|---:|---|---|
| [Qwen3 4B](https://huggingface.co/Qwen/Qwen3-4B-GGUF/blob/main/Qwen3-4B-Q4_K_M.gguf) | Q4_K_M | 2,50 GB | LLM principal ou contexto com maior capacidade | apache-2.0 |
| [Qwen3 1.7B](https://huggingface.co/Qwen/Qwen3-1.7B-GGUF/blob/main/Qwen3-1.7B-Q8_0.gguf) | Q8_0 | 1,83 GB | LLM compacto ou contexto para Dreaming | apache-2.0 |
| [Qwen3 0.6B](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/blob/main/Qwen3-0.6B-Q8_0.gguf) | Q8_0 | 639 MB | Sugestão de decisão estruturada | apache-2.0 |
| [LFM2 350M](https://huggingface.co/LiquidAI/LFM2-350M-GGUF/blob/main/LFM2-350M-Q4_K_M.gguf) | Q4_K_M | 229 MB | Decisão compacta experimental | lfm1.0 |
| [Qwen3 Embedding 0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF/blob/main/Qwen3-Embedding-0.6B-Q8_0.gguf) | Q8_0 | 639 MB | Vetorização para busca e agrupamento | apache-2.0 |

Os tamanhos são decimais e aproximados. Memória de execução inclui cache de contexto, buffers, lotes, motor, interface, sistema e desktops. O catálogo não promete desempenho ou qualidade em português. Verificar o texto da licença do arquivo e os termos de uso antes de integrar ou redistribuir, especialmente no caso de LFM2. Abrir a ficha do modelo não deve iniciar um download.

### Perfis para oferecer na interface

| Perfil sugerido para ensaio | Principal | Decisão | Contexto | Busca | Pesos distintos em disco |
|---|---|---|---|---|---:|
| Compacto | Qwen3 1.7B | LFM2 350M | Mesmo Qwen3 1.7B | Textual | ~2,06 GB |
| Equilibrado | Qwen3 4B | Qwen3 0.6B | Qwen3 1.7B | Textual | ~4,97 GB |
| Equilibrado com busca semântica | Qwen3 4B | Qwen3 0.6B | Qwen3 1.7B | Qwen3 Embedding 0.6B | ~5,61 GB |

A tela informa quais funções serão alteradas ao aplicar um perfil. Alterar a seleção de uma empresa não deve sobrescrever uma escolha individual explícita. Ordem de precedência proposta para cada função, da mais específica à mais geral, é funcionário, empresa e perfil do dono. Uma escolha explícita de desativar a função encerra a busca. Uma escolha indisponível permanece visível com opções de corrigir, aguardar ou trocar.

## 3. Contrato do catálogo e instalação

O arquivo [models.toml](../catalog/models.toml) usa `schema_version = 1` e uma tabela por modelo. `id` é estável dentro do catálogo. `roles` enumera funções candidatas. `source` é a ficha do arquivo para inspeção. `sha256` fixa o conteúdo esperado, mesmo quando o link aponta para uma branch móvel. O campo `validation = "candidate"` indica ausência de homologação local.

1. Validar versão e campos, unicidade de IDs, formato do hash e combinação de funções. O catálogo aceita apenas dados, sem comandos de instalação incorporados.
2. Na importação ou no download confirmado, resolver versão imutável do artefato e guardar origem e revisão instaladas. Aceitar arquivo local sem exigir contato com o fabricante. Uma origem personalizada precisa de identificação e verificação explícitas.
3. Validar espaço e limites. Gravar temporário, conferir digest dos bytes, cabeçalho, dimensões e compatibilidade com o motor antes da ativação atômica. Em divergência, colocar em quarentena e preservar a versão anterior.
4. Registrar a aceitação aplicável, atribuições e motor testado. Remover pesos apenas quando não estiverem em uso, após mostrar quais funções dependem deles.
5. Atualizações produzem nova revisão. A promoção para uso requer teste e escolha do usuário. Um arquivo com o mesmo nome e hash diferente nunca substitui o instalado automaticamente.

## 4. Inferência local e atribuição de recursos

Primeiro caminho de integração proposto para GGUF é o [servidor do llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) sob supervisão Rust. Negociar geração, streaming, cancelamento, esquema de resposta, embeddings, limites e identificação do modelo por teste de contrato. Isolar endpoint e credenciais do processo. Um adaptador alternativo compatível pode ser escolhido pelo dono após a mesma verificação.

O trabalhador em Kiri recebe uma sessão com escopo, nunca o acesso geral ao servidor. O serviço carrega pesos por digest e mapeia sessão por empresa, funcionário, tarefa, papel e revisão. Desabilitar compartilhamento de KV e histórico entre escopos. Se o motor não comprovar segregação, usar processos separados ou execução serial com limpeza verificada.

Para a máquina de referência de **16 GB de RAM e GPU opcional de 8 GB**, começar com uma geração por vez, contexto de ensaio de 4.096 tokens, dois desktops leves em teste e miniaturas de baixa frequência. Manter reserva para o SO e a interação humana. Medir antes de liberar mais concorrência. A RX 580 é alvo de teste opcional. O caminho CPU precisa funcionar sozinho. Descarregar um peso ocioso e carregá-lo novamente preserva a seleção do proprietário.

Priorizar controle humano, ações interativas, tarefas normais e manutenção. Cancelar o trabalho de contexto quando o recurso for requisitado. Se não houver margem, manter a tarefa na fila com estimativa ou causa visível. Provedor remoto é opção explícita, com escopo de dados e custo aprovados separadamente. O perfil local jamais envia uma entrada para fora por falta de memória.

## 5. Qualificação em português

| Ensaio | Evidência necessária |
|---|---|
| Planejamento e ferramentas | Tarefas corretas, saídas válidas por esquema, abstenção adequada e ausência de ação indevida. |
| Decisão | Matriz por classe com erros e abstenções, tempo e comparação com regras. Testar texto ambíguo e pedidos incompatíveis com o mandato. |
| Contexto | Precisão de fatos e números com fonte correta, manutenção de pendências, taxa de contradições, tokens e correções preservadas. |
| Busca | Recuperação dos itens relevantes entre os cinco primeiros, custo do índice, atualização por versão e ausência de conteúdo de outro escopo. |
| Recursos | Latência inicial e de cancelamento, tokens por segundo, pico de RAM e VRAM, tempo de troca e consumo conjunto de estações. |

O relatório associa hardware, SO, versão do motor, pesos, parâmetros e conjunto de teste. Os estados visíveis são candidato, instalado, compatível nesta máquina, validado para uma função ou reprovado com motivo. Ser compatível com o formato não comprova qualidade. Ver [critérios de promoção](VALIDACAO.md).
