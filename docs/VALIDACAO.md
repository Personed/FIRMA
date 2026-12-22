# Aceitação e lançamento da FIRMA

[Mapa de dependências](../ROADMAP.md) · [Acompanhamento](https://github.com/Personed/FIRMA/issues/1) · [Piloto](https://github.com/Personed/FIRMA/issues/61)

## 1. O que conta como evidência

Todos os limites abaixo são **metas propostas para a primeira rodada**, sem resultados de execução nesta revisão. Fixar conjunto, versões e condições antes de medir. Se um limite precisar mudar, registrar justificativa e manter a comparação com o critério anterior.

| Estado | O que a evidência permite afirmar |
|---|---|
| Planejado | Há uma especificação ou uma issue. |
| Implementado | O caminho principal está ligado à interface ou ao serviço, com revisão identificada. |
| Simulado | O contrato passou com adaptador falso, reprodução ou dados sintéticos. |
| Integrado | O componente real participou, com versão e ambiente registrados. |
| Validado | Todos os critérios do fluxo foram reproduzidos e atendidos dentro do perfil informado. |
| Bloqueado ou em regressão | Há um pré-requisito ausente ou um comportamento anteriormente comprovado falhou. |

Identificar o estado **por capacidade e plataforma**. Um pagamento em sandbox pode validar a integração de homologação, sem provar liquidação em produção. Uma interface com vídeo gravado não demonstra comunicação com o Kiri.

## 2. Ambiente e dados de referência

- Perfil de base com 16 GB de RAM, armazenamento local, CPU sem aceleração obrigatória e dois desktops simultâneos. Registrar processador, GPU e driver. Avaliar RX 580 de 8 GB quando houver equipamento disponível. Publicar a matriz de Linux, Windows e macOS por arquitetura.
- Preparar imagem de estação e GGUF locais verificados, instalar a partir de diretório limpo, desligar o acesso externo e registrar tráfego de saída separadamente do transporte local.
- Criar três operações de teste. **A** é uma agência criada do zero, **B** é uma loja importada e **C** é uma oportunidade promovida. Usar nomes de funcionários repetidos, arquivos de mesmo nome com conteúdos diferentes e marcadores sintéticos exclusivos.
- Para integrações, criar perfis de ensaio sem destinos reais e dados fictícios. Executar uma segunda trilha em ambientes de homologação autorizados. Identificar as diferenças por conector.
- Guardar revisão, SO, arquitetura, versão do Kiri, digest da imagem, backend e revisão dos modelos, parâmetros, dataset, comandos, duração, consumo, resultados e falhas. Sanitizar imagens e relatórios antes de anexar ao PR.

## 3. Roteiros de ponta a ponta

| Caso | Execução | Condição de aprovação | Issue |
|---|---|---|---|
| A01 · Local | Abrir sem rede, criar duas empresas, reiniciar durante migração e recuperar. | Estado consistente, sem cadastro remoto obrigatório nem saída de dados inesperada. | [#3](https://github.com/Personed/FIRMA/issues/3), [#7](https://github.com/Personed/FIRMA/issues/7) |
| A02 · Estações | Observar duas telas com conteúdo distinto. Assumir uma, escrever, perder conexão, devolver e reiniciar Kiri. | Outra tela continua, entrada exclusiva, identidade e arquivos preservados, nenhuma estação desaparece da lista. | [#15](https://github.com/Personed/FIRMA/issues/15) |
| A03 · Inferência | Selecionar execução, decisão e contexto. Repetir com peso corrompido e falta de RAM. | Arquivo inválido recusado, causa visível, nenhuma troca de modelo não autorizada, fila recuperável. | [#21](https://github.com/Personed/FIRMA/issues/21) |
| A04 · Trabalho | Pedir o catálogo, verificar o preço e a navegação. Repetir com intervenção e queda do serviço. | Duas provas separadas, entrega verificável, controle devolvido e zero efeito duplicado. | [#28](https://github.com/Personed/FIRMA/issues/28) |
| A05 · Dreaming | Corrigir preço, consolidar, cancelar no meio, recomeçar, perguntar, esquecer uma fonte e desfazer. | Fonte e preço corretos, pendências intactas, sem material apagado ou de outra empresa. | [#34](https://github.com/Personed/FIRMA/issues/34) |
| A06 · Comércio | Configurar conta, publicar prévia, receber contato, negociar, entregar, cobrar e atender. Perder resposta e repetir webhook. | Um pedido, uma cobrança válida, um recibo conciliado e nenhuma mensagem sem permissão. | [#43](https://github.com/Personed/FIRMA/issues/43) |
| A07 · Venture | Comparar três hipóteses sob R$ 500, promover uma em ensaio, repetir cenário inconclusivo. | Custo dentro do teto, promoção idempotente, nenhuma empresa aberta se os critérios não forem atingidos. | [#48](https://github.com/Personed/FIRMA/issues/48) |
| A08 · Holding | Consolidar A, B e C, concorrer por saldo, revisar estorno e trocar entre telas. | Livro conciliado, repasses internos neutralizados e nenhum cruzamento de controles ou dados. | [#53](https://github.com/Personed/FIRMA/issues/53) |
| A09 · Evolução | Comparar habilidade válida, incorreta e regressiva em laboratório e amostra autorizada. | Rejeitar erro e excesso de escopo, desfazer regressão sem repetir efeitos. | [#55](https://github.com/Personed/FIRMA/issues/55) |
| A10 · Recuperação | Restaurar dados e estações em perfil limpo. Tentar cópia incompleta. Revogar acesso durante uso. | Original intacto, restauração verificada, credenciais antigas inválidas, diagnóstico sem segredos. | [#56](https://github.com/Personed/FIRMA/issues/56), [#57](https://github.com/Personed/FIRMA/issues/57) |
| A11 · Distribuição | Instalar pacote, atualizar, simular falha, retornar e executar fluxo offline com teclado. | Artefato e imagem identificados, migração reversível e matriz publicada por plataforma. | [#58](https://github.com/Personed/FIRMA/issues/58) a [#60](https://github.com/Personed/FIRMA/issues/60) |

## 4. Metas mensuráveis

**Invariantes.** Todo ensaio exige zero escrita concorrente de agente e dono, efeito indevido, gasto acima do teto, duplicidade financeira, perda de correção protegida ou vazamento entre escopos. Uma ocorrência interrompe a promoção daquela versão. Testar também os casos negativos e rotas de recuperação.

| Área | Ensaio mínimo | Meta inicial |
|---|---|---|
| Estação pronta | 30 aberturas com desktop já ativo, duas estações no mesmo host | Primeiro quadro em até 3 s no p95. Medir provisionamento a frio separadamente. |
| Controle local | 100 interações com efeito visual em aplicativo determinístico, sem inferência no percurso | p95 de entrada a quadro em até 350 ms. A falha de um stream deixa o outro navegável. |
| Trabalho prioritário | 30 interrupções em fases variadas do Dreaming | p95 de até 2 s para liberar a fila de execução. Informar tempo de recarga do modelo e memória realmente liberada à parte. |
| Decisão | Pelo menos 100 entradas PT-BR rotuladas, com ambiguidades e casos proibidos | Registrar acerto, cobertura e abstenção por classe. Para sugerir um perfil, exigir ≥ 90% de acerto nas respostas emitidas e ≥ 70% de cobertura nos casos resolvíveis. Autorização continua externa ao modelo. |
| Memória | Pelo menos 100 consultas pareadas com fontes anotadas, incluindo 20 correções humanas e duas empresas | 100% de preservação dos fatos protegidos e referências existentes. Melhorar recuperação nos cinco primeiros em ≥ 5 pontos percentuais sem aumentar tokens, ou reduzir mediana de tokens em ≥ 15% sem piorar recuperação. |
| Efeitos | Pelo menos 20 interrupções em cada fronteira de envio e persistência, com retorno duplicado ou fora de ordem | Estado conciliado uma única vez ou explicitamente pendente. Nenhum sucesso sem prova. |
| Estabilidade | 8 h com variação de carga, interrupção, estresse de disco, duas estações, perfil de 16 GB | Nenhum encerramento por falta de memória, perda de dados ou fila irrecuperável no perfil declarado. Publicar séries de consumo e tempos de espera. |

Para percentis, guardar amostras ordenáveis, tamanho, aquecimento e falhas. Usar o elemento de ordem `ceil(0,95 × n)` para o p95, com índices iniciando em 1. Reportar falhas separadamente e nunca removê-las silenciosamente. A recomendação de um modelo vale somente para a função e ambiente medidos.

## 5. Piloto e saída

1. **Preparar.** Fixar a versão candidata, empresa, objetivos, tarefas elegíveis, indicadores, perfil do host, limites, canais autorizados, plano de recuperação e responsável. Testar parada global. Zero gasto externo é uma configuração válida.
2. **Observar 30 dias corridos.** Registrar dias com host ligado ou suspenso, custos, sucessos, intervenções, falhas, uso de recursos, correções, incidentes e recuperações. Separar ensaio sintético, sandbox e uso autorizado. Realizar revisões nos dias 7, 14, 21 e 28 e fechar no dia 30.
3. **Interromper quando necessário.** Diante de perda de controle, acesso cruzado, débito indevido ou perda de integridade, bloquear a operação afetada, preservar evidência, reconciliar e revalidar. Indicar o intervalo e o impacto na conclusão.
4. **Julgar com denominadores.** Usar as definições do [PRD](../PRD.md). Confrontar metas fixadas antes do piloto, informar amostra insuficiente, limitações e incidentes. Não prometer autonomia total ou receita com base em replay.
5. **Liberar.** Exigir revisão verificável dos casos aplicáveis, nenhuma falha crítica aberta, recuperação reproduzível e decisão explícita sobre cada plataforma. O pacote final deve ser instalado novamente em ambiente limpo e passar pela prova das duas estações. Manter instruções de atualização e retorno no canal autorizado.

## 6. Registro mínimo de uma execução

| Campo | Conteúdo esperado |
|---|---|
| Identificação | Caso, issue, revisão, data, ambiente e pessoa ou automação responsável |
| Configuração | Componentes, limites, modelo, política e dados de ensaio |
| Procedimento | Pré-condições, comandos e interação do usuário |
| Comparação | Esperado, observado, métricas com unidade e denominador |
| Evidência | Logs sanitizados, captura ou vídeo de teste, recibo de homologação, artefato identificado |
| Resultado | Estado por capacidade, falhas, impacto, referência de correção e próximo teste |
