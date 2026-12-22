# Plano de execução da FIRMA v1

[Índice de acompanhamento](https://github.com/Personed/FIRMA/issues/1) · [Marcos no GitHub](https://github.com/Personed/FIRMA/milestones) · [Critérios de validação](docs/VALIDACAO.md)

Este mapa registra as **61 entregas** da linha de base. Consulte cada issue para ver o estado atual, os critérios de aceite e a evidência exigida. A issue de acompanhamento fica fora da contagem do trabalho técnico.

## Como começar

1. Inicie [#2](https://github.com/Personed/FIRMA/issues/2). Com a base compilando, a persistência [#3](https://github.com/Personed/FIRMA/issues/3) e a prova do Kiri [#8](https://github.com/Personed/FIRMA/issues/8) podem avançar em paralelo.
2. Use dados reais persistidos desde a primeira tela. Antes de escalar a equipe, prove dois desktops na [#15](https://github.com/Personed/FIRMA/issues/15). O catálogo pode avançar em paralelo ao vídeo.
3. Combine as duas trilhas na primeira entrega offline [#28](https://github.com/Personed/FIRMA/issues/28). Feche o ciclo de memória na [#34](https://github.com/Personed/FIRMA/issues/34).
4. Implemente os fluxos comerciais e de descoberta conforme as dependências. Conclua o ensaio de portfólio [#53](https://github.com/Personed/FIRMA/issues/53) antes de qualificar a versão.
5. Reserve a duração real do piloto [#61](https://github.com/Personed/FIRMA/issues/61). O ensaio acelerado detecta defeitos, mas a medição de uso continuado exige 30 dias corridos.

**P0** identifica a base técnica, as proteções e as provas que bloqueiam avanço. **P1** identifica funções de negócio e experiência previstas para a v1. As duas prioridades fazem parte da entrega. A ordem segue as dependências, inclusive quando uma prova P0 exige funcionalidades P1. Os marcos agrupam resultados, sem impor uma fila única.

## Demonstrações que guiam o desenvolvimento

| Marco | Resultado verificável | Issues |
|---|---|---:|
| [M0 · Base local em Rust](https://github.com/Personed/FIRMA/milestone/1) | Abrir offline, gravar, reiniciar e negar gasto não autorizado. | 6 |
| [M1 · Computadores Kiri](https://github.com/Personed/FIRMA/milestone/2) | Ver e controlar duas estações reais sem interferência. | 8 |
| [M2 · Modelos locais](https://github.com/Personed/FIRMA/milestone/3) | Rodar as três funções com pesos escolhidos e medir 16 GB. | 6 |
| [M3 · Trabalho autônomo](https://github.com/Personed/FIRMA/milestone/4) | Receber um pedido e produzir uma entrega local verificada. | 7 |
| [M4 · Memória e Dreaming](https://github.com/Personed/FIRMA/milestone/5) | Recuperar uma correção após interrupção, consolidação e reversão. | 6 |
| [M5 · Operação da FIRMA](https://github.com/Personed/FIRMA/milestone/6) | Executar um ciclo comercial em homologação, inclusive pós-venda. | 9 |
| [M6 · Venture AI](https://github.com/Personed/FIRMA/milestone/7) | Comparar três oportunidades e aceitar a decisão de encerrar todas. | 5 |
| [M7 · Personal Holding](https://github.com/Personed/FIRMA/milestone/8) | Conciliar três empresas isoladas sob um orçamento global. | 5 |
| [M8 · Evolução e lançamento](https://github.com/Personed/FIRMA/milestone/9) | Provar melhoria reversível, recuperação, piloto e versão distribuível. | 9 |

## Dependências diretas

### [M0 · Base local em Rust](https://github.com/Personed/FIRMA/milestone/1)

| Issue | Entrega | Prioridade | Depende de |
|---|---|---|---|
| [#2](https://github.com/Personed/FIRMA/issues/2) | Iniciar o workspace Rust e a verificação contínua | P0 | Livre |
| [#3](https://github.com/Personed/FIRMA/issues/3) | Persistir portfólio, empresas e funcionários com migrações locais | P0 | [#2](https://github.com/Personed/FIRMA/issues/2) |
| [#4](https://github.com/Personed/FIRMA/issues/4) | Implementar o diário durável e a retomada de operações | P0 | [#3](https://github.com/Personed/FIRMA/issues/3) |
| [#5](https://github.com/Personed/FIRMA/issues/5) | Aplicar permissões, cofre, aprovações e parada de emergência | P0 | [#4](https://github.com/Personed/FIRMA/issues/4) |
| [#6](https://github.com/Personed/FIRMA/issues/6) | Reservar e reconciliar orçamento antes de qualquer gasto | P0 | [#4](https://github.com/Personed/FIRMA/issues/4), [#5](https://github.com/Personed/FIRMA/issues/5) |
| [#7](https://github.com/Personed/FIRMA/issues/7) | Abrir o aplicativo offline e navegar por empresa e atividade | P0 | [#3](https://github.com/Personed/FIRMA/issues/3), [#4](https://github.com/Personed/FIRMA/issues/4), [#5](https://github.com/Personed/FIRMA/issues/5) |

### [M1 · Computadores Kiri](https://github.com/Personed/FIRMA/milestone/2)

| Issue | Entrega | Prioridade | Depende de |
|---|---|---|---|
| [#8](https://github.com/Personed/FIRMA/issues/8) | Validar a API local do Kiri e publicar a matriz de compatibilidade | P0 | [#2](https://github.com/Personed/FIRMA/issues/2) |
| [#9](https://github.com/Personed/FIRMA/issues/9) | Provisionar uma estação Kiri persistente e exclusiva por funcionário | P0 | [#3](https://github.com/Personed/FIRMA/issues/3), [#5](https://github.com/Personed/FIRMA/issues/5), [#8](https://github.com/Personed/FIRMA/issues/8) |
| [#10](https://github.com/Personed/FIRMA/issues/10) | Montar a imagem de trabalho com desktop gráfico e navegador visível | P0 | [#8](https://github.com/Personed/FIRMA/issues/8), [#9](https://github.com/Personed/FIRMA/issues/9) |
| [#11](https://github.com/Personed/FIRMA/issues/11) | Transportar a tela por um canal local autenticado por estação | P0 | [#5](https://github.com/Personed/FIRMA/issues/5), [#10](https://github.com/Personed/FIRMA/issues/10) |
| [#12](https://github.com/Personed/FIRMA/issues/12) | Exibir todos os computadores com miniaturas reais e tela ampliada | P0 | [#7](https://github.com/Personed/FIRMA/issues/7), [#11](https://github.com/Personed/FIRMA/issues/11) |
| [#13](https://github.com/Personed/FIRMA/issues/13) | Assumir e devolver o computador sem disputar mouse ou teclado | P0 | [#11](https://github.com/Personed/FIRMA/issues/11), [#12](https://github.com/Personed/FIRMA/issues/12) |
| [#14](https://github.com/Personed/FIRMA/issues/14) | Suspender, despertar e recuperar estações sob pressão de recursos | P0 | [#9](https://github.com/Personed/FIRMA/issues/9), [#11](https://github.com/Personed/FIRMA/issues/11), [#13](https://github.com/Personed/FIRMA/issues/13) |
| [#15](https://github.com/Personed/FIRMA/issues/15) | Demonstrar dois computadores Kiri independentes de ponta a ponta | P0 | [#10](https://github.com/Personed/FIRMA/issues/10), [#12](https://github.com/Personed/FIRMA/issues/12), [#13](https://github.com/Personed/FIRMA/issues/13), [#14](https://github.com/Personed/FIRMA/issues/14) |

### [M2 · Modelos locais](https://github.com/Personed/FIRMA/milestone/3)

| Issue | Entrega | Prioridade | Depende de |
|---|---|---|---|
| [#16](https://github.com/Personed/FIRMA/issues/16) | Exibir o catálogo local por função e gerenciar arquivos GGUF | P0 | [#2](https://github.com/Personed/FIRMA/issues/2), [#7](https://github.com/Personed/FIRMA/issues/7) |
| [#17](https://github.com/Personed/FIRMA/issues/17) | Servir inferência local pelo núcleo Rust com um adaptador llama.cpp | P0 | [#5](https://github.com/Personed/FIRMA/issues/5), [#16](https://github.com/Personed/FIRMA/issues/16) |
| [#18](https://github.com/Personed/FIRMA/issues/18) | Escolher modelos e limites por empresa, função e funcionário | P0 | [#3](https://github.com/Personed/FIRMA/issues/3), [#7](https://github.com/Personed/FIRMA/issues/7), [#17](https://github.com/Personed/FIRMA/issues/17) |
| [#19](https://github.com/Personed/FIRMA/issues/19) | Avaliar o modelo leve de decisão com saída estruturada e abstenção | P0 | [#5](https://github.com/Personed/FIRMA/issues/5), [#6](https://github.com/Personed/FIRMA/issues/6), [#18](https://github.com/Personed/FIRMA/issues/18) |
| [#20](https://github.com/Personed/FIRMA/issues/20) | Compartilhar pesos e administrar RAM, VRAM e fila de inferência | P0 | [#14](https://github.com/Personed/FIRMA/issues/14), [#17](https://github.com/Personed/FIRMA/issues/17), [#18](https://github.com/Personed/FIRMA/issues/18) |
| [#21](https://github.com/Personed/FIRMA/issues/21) | Homologar perfis locais em português e publicar os limites medidos | P0 | [#16](https://github.com/Personed/FIRMA/issues/16), [#17](https://github.com/Personed/FIRMA/issues/17), [#18](https://github.com/Personed/FIRMA/issues/18), [#19](https://github.com/Personed/FIRMA/issues/19), [#20](https://github.com/Personed/FIRMA/issues/20) |

### [M3 · Trabalho autônomo](https://github.com/Personed/FIRMA/milestone/4)

| Issue | Entrega | Prioridade | Depende de |
|---|---|---|---|
| [#22](https://github.com/Personed/FIRMA/issues/22) | Converter o pedido do dono em objetivo, limites e plano verificável | P0 | [#6](https://github.com/Personed/FIRMA/issues/6), [#7](https://github.com/Personed/FIRMA/issues/7), [#18](https://github.com/Personed/FIRMA/issues/18), [#19](https://github.com/Personed/FIRMA/issues/19) |
| [#23](https://github.com/Personed/FIRMA/issues/23) | Compor e ajustar a equipe respeitando competências e capacidade | P0 | [#9](https://github.com/Personed/FIRMA/issues/9), [#12](https://github.com/Personed/FIRMA/issues/12), [#18](https://github.com/Personed/FIRMA/issues/18), [#22](https://github.com/Personed/FIRMA/issues/22) |
| [#24](https://github.com/Personed/FIRMA/issues/24) | Executar o grafo de tarefas com concessão, checkpoint e recuperação | P0 | [#4](https://github.com/Personed/FIRMA/issues/4), [#6](https://github.com/Personed/FIRMA/issues/6), [#22](https://github.com/Personed/FIRMA/issues/22), [#23](https://github.com/Personed/FIRMA/issues/23) |
| [#25](https://github.com/Personed/FIRMA/issues/25) | Executar tarefas no computador certo com ferramentas mediadas | P0 | [#5](https://github.com/Personed/FIRMA/issues/5), [#10](https://github.com/Personed/FIRMA/issues/10), [#13](https://github.com/Personed/FIRMA/issues/13), [#17](https://github.com/Personed/FIRMA/issues/17), [#24](https://github.com/Personed/FIRMA/issues/24) |
| [#26](https://github.com/Personed/FIRMA/issues/26) | Verificar entregas por evidência e devolver falhas para correção | P0 | [#23](https://github.com/Personed/FIRMA/issues/23), [#24](https://github.com/Personed/FIRMA/issues/24), [#25](https://github.com/Personed/FIRMA/issues/25) |
| [#27](https://github.com/Personed/FIRMA/issues/27) | Operar em segundo plano com agenda, intervenções e supervisão | P0 | [#5](https://github.com/Personed/FIRMA/issues/5), [#7](https://github.com/Personed/FIRMA/issues/7), [#13](https://github.com/Personed/FIRMA/issues/13), [#24](https://github.com/Personed/FIRMA/issues/24), [#25](https://github.com/Personed/FIRMA/issues/25) |
| [#28](https://github.com/Personed/FIRMA/issues/28) | Validar a primeira entrega autônoma inteiramente offline | P0 | [#15](https://github.com/Personed/FIRMA/issues/15), [#21](https://github.com/Personed/FIRMA/issues/21), [#26](https://github.com/Personed/FIRMA/issues/26), [#27](https://github.com/Personed/FIRMA/issues/27) |

### [M4 · Memória e Dreaming](https://github.com/Personed/FIRMA/milestone/5)

| Issue | Entrega | Prioridade | Depende de |
|---|---|---|---|
| [#29](https://github.com/Personed/FIRMA/issues/29) | Registrar episódios e fatos com origem, validade e escopo | P0 | [#3](https://github.com/Personed/FIRMA/issues/3), [#5](https://github.com/Personed/FIRMA/issues/5), [#24](https://github.com/Personed/FIRMA/issues/24) |
| [#30](https://github.com/Personed/FIRMA/issues/30) | Montar contexto por relevância, escopo e limite de tokens | P0 | [#17](https://github.com/Personed/FIRMA/issues/17), [#18](https://github.com/Personed/FIRMA/issues/18), [#29](https://github.com/Personed/FIRMA/issues/29) |
| [#31](https://github.com/Personed/FIRMA/issues/31) | Agendar Dreaming só na ociosidade e ceder recursos ao trabalho | P0 | [#20](https://github.com/Personed/FIRMA/issues/20), [#24](https://github.com/Personed/FIRMA/issues/24), [#27](https://github.com/Personed/FIRMA/issues/27), [#29](https://github.com/Personed/FIRMA/issues/29) |
| [#32](https://github.com/Personed/FIRMA/issues/32) | Consolidar episódios em uma revisão de contexto com fontes | P0 | [#18](https://github.com/Personed/FIRMA/issues/18), [#29](https://github.com/Personed/FIRMA/issues/29), [#30](https://github.com/Personed/FIRMA/issues/30), [#31](https://github.com/Personed/FIRMA/issues/31) |
| [#33](https://github.com/Personed/FIRMA/issues/33) | Comparar, publicar e reverter memórias do Dreaming | P0 | [#29](https://github.com/Personed/FIRMA/issues/29), [#30](https://github.com/Personed/FIRMA/issues/30), [#32](https://github.com/Personed/FIRMA/issues/32) |
| [#34](https://github.com/Personed/FIRMA/issues/34) | Medir o benefício do Dreaming com e sem consolidação | P0 | [#21](https://github.com/Personed/FIRMA/issues/21), [#28](https://github.com/Personed/FIRMA/issues/28), [#31](https://github.com/Personed/FIRMA/issues/31), [#32](https://github.com/Personed/FIRMA/issues/32), [#33](https://github.com/Personed/FIRMA/issues/33) |

### [M5 · Operação da FIRMA](https://github.com/Personed/FIRMA/milestone/6)

| Issue | Entrega | Prioridade | Depende de |
|---|---|---|---|
| [#35](https://github.com/Personed/FIRMA/issues/35) | Criar uma operação do zero ou importar uma empresa existente | P1 | [#22](https://github.com/Personed/FIRMA/issues/22), [#23](https://github.com/Personed/FIRMA/issues/23), [#29](https://github.com/Personed/FIRMA/issues/29) |
| [#36](https://github.com/Personed/FIRMA/issues/36) | Provisionar contas digitais e conectar serviços em nome do dono | P0 | [#5](https://github.com/Personed/FIRMA/issues/5), [#6](https://github.com/Personed/FIRMA/issues/6), [#25](https://github.com/Personed/FIRMA/issues/25), [#35](https://github.com/Personed/FIRMA/issues/35) |
| [#37](https://github.com/Personed/FIRMA/issues/37) | Produzir marca, site e produto com prévia e publicação reversível | P1 | [#25](https://github.com/Personed/FIRMA/issues/25), [#26](https://github.com/Personed/FIRMA/issues/26), [#36](https://github.com/Personed/FIRMA/issues/36) |
| [#38](https://github.com/Personed/FIRMA/issues/38) | Unificar e-mail e WhatsApp em uma caixa de trabalho | P1 | [#25](https://github.com/Personed/FIRMA/issues/25), [#29](https://github.com/Personed/FIRMA/issues/29), [#36](https://github.com/Personed/FIRMA/issues/36) |
| [#39](https://github.com/Personed/FIRMA/issues/39) | Operar aquisição de clientes e medir o funil comercial | P1 | [#6](https://github.com/Personed/FIRMA/issues/6), [#35](https://github.com/Personed/FIRMA/issues/35), [#37](https://github.com/Personed/FIRMA/issues/37), [#38](https://github.com/Personed/FIRMA/issues/38) |
| [#40](https://github.com/Personed/FIRMA/issues/40) | Negociar proposta, executar pedido e entregar ao cliente | P1 | [#24](https://github.com/Personed/FIRMA/issues/24), [#26](https://github.com/Personed/FIRMA/issues/26), [#37](https://github.com/Personed/FIRMA/issues/37), [#39](https://github.com/Personed/FIRMA/issues/39) |
| [#41](https://github.com/Personed/FIRMA/issues/41) | Cobrar, acompanhar assinaturas e reconciliar recebimentos | P0 | [#6](https://github.com/Personed/FIRMA/issues/6), [#36](https://github.com/Personed/FIRMA/issues/36), [#40](https://github.com/Personed/FIRMA/issues/40) |
| [#42](https://github.com/Personed/FIRMA/issues/42) | Atender o pós-venda e transformar relatos em melhorias | P1 | [#27](https://github.com/Personed/FIRMA/issues/27), [#30](https://github.com/Personed/FIRMA/issues/30), [#38](https://github.com/Personed/FIRMA/issues/38), [#40](https://github.com/Personed/FIRMA/issues/40), [#41](https://github.com/Personed/FIRMA/issues/41) |
| [#43](https://github.com/Personed/FIRMA/issues/43) | Provar a jornada comercial da criação ao pós-venda | P0 | [#28](https://github.com/Personed/FIRMA/issues/28), [#34](https://github.com/Personed/FIRMA/issues/34), [#35](https://github.com/Personed/FIRMA/issues/35), [#36](https://github.com/Personed/FIRMA/issues/36), [#37](https://github.com/Personed/FIRMA/issues/37), [#38](https://github.com/Personed/FIRMA/issues/38), [#39](https://github.com/Personed/FIRMA/issues/39), [#40](https://github.com/Personed/FIRMA/issues/40), [#41](https://github.com/Personed/FIRMA/issues/41), [#42](https://github.com/Personed/FIRMA/issues/42) |

### [M6 · Venture AI](https://github.com/Personed/FIRMA/milestone/7)

| Issue | Entrega | Prioridade | Depende de |
|---|---|---|---|
| [#44](https://github.com/Personed/FIRMA/issues/44) | Abrir uma tese de investimento e pesquisar oportunidades com fontes | P1 | [#6](https://github.com/Personed/FIRMA/issues/6), [#22](https://github.com/Personed/FIRMA/issues/22), [#25](https://github.com/Personed/FIRMA/issues/25), [#29](https://github.com/Personed/FIRMA/issues/29), [#35](https://github.com/Personed/FIRMA/issues/35) |
| [#45](https://github.com/Personed/FIRMA/issues/45) | Comparar oportunidades e planejar testes de demanda | P1 | [#44](https://github.com/Personed/FIRMA/issues/44) |
| [#46](https://github.com/Personed/FIRMA/issues/46) | Lançar protótipos e medir demanda sem misturar simulação e venda | P1 | [#37](https://github.com/Personed/FIRMA/issues/37), [#39](https://github.com/Personed/FIRMA/issues/39), [#45](https://github.com/Personed/FIRMA/issues/45) |
| [#47](https://github.com/Personed/FIRMA/issues/47) | Promover a oportunidade vencedora ou encerrar o experimento | P1 | [#35](https://github.com/Personed/FIRMA/issues/35), [#36](https://github.com/Personed/FIRMA/issues/36), [#46](https://github.com/Personed/FIRMA/issues/46) |
| [#48](https://github.com/Personed/FIRMA/issues/48) | Validar três hipóteses, uma promoção e a opção de desistir | P0 | [#43](https://github.com/Personed/FIRMA/issues/43), [#44](https://github.com/Personed/FIRMA/issues/44), [#45](https://github.com/Personed/FIRMA/issues/45), [#46](https://github.com/Personed/FIRMA/issues/46), [#47](https://github.com/Personed/FIRMA/issues/47) |

### [M7 · Personal Holding](https://github.com/Personed/FIRMA/milestone/8)

| Issue | Entrega | Prioridade | Depende de |
|---|---|---|---|
| [#49](https://github.com/Personed/FIRMA/issues/49) | Consolidar várias empresas sem expor memórias ou credenciais | P1 | [#6](https://github.com/Personed/FIRMA/issues/6), [#7](https://github.com/Personed/FIRMA/issues/7), [#35](https://github.com/Personed/FIRMA/issues/35), [#41](https://github.com/Personed/FIRMA/issues/41) |
| [#50](https://github.com/Personed/FIRMA/issues/50) | Arbitrar recursos e orçamentos globais entre empresas | P0 | [#6](https://github.com/Personed/FIRMA/issues/6), [#20](https://github.com/Personed/FIRMA/issues/20), [#24](https://github.com/Personed/FIRMA/issues/24), [#49](https://github.com/Personed/FIRMA/issues/49) |
| [#51](https://github.com/Personed/FIRMA/issues/51) | Reinvestir receita e simular alocações com regras explícitas | P1 | [#41](https://github.com/Personed/FIRMA/issues/41), [#49](https://github.com/Personed/FIRMA/issues/49), [#50](https://github.com/Personed/FIRMA/issues/50) |
| [#52](https://github.com/Personed/FIRMA/issues/52) | Delegar, clonar processos e arquivar empresas com isolamento | P1 | [#14](https://github.com/Personed/FIRMA/issues/14), [#23](https://github.com/Personed/FIRMA/issues/23), [#33](https://github.com/Personed/FIRMA/issues/33), [#49](https://github.com/Personed/FIRMA/issues/49), [#50](https://github.com/Personed/FIRMA/issues/50) |
| [#53](https://github.com/Personed/FIRMA/issues/53) | Demonstrar a holding com três empresas concorrentes | P0 | [#15](https://github.com/Personed/FIRMA/issues/15), [#34](https://github.com/Personed/FIRMA/issues/34), [#48](https://github.com/Personed/FIRMA/issues/48), [#49](https://github.com/Personed/FIRMA/issues/49), [#50](https://github.com/Personed/FIRMA/issues/50), [#51](https://github.com/Personed/FIRMA/issues/51), [#52](https://github.com/Personed/FIRMA/issues/52) |

### [M8 · Evolução e lançamento](https://github.com/Personed/FIRMA/milestone/9)

| Issue | Entrega | Prioridade | Depende de |
|---|---|---|---|
| [#54](https://github.com/Personed/FIRMA/issues/54) | Detectar trabalho repetitivo e desenvolver ferramentas em laboratório | P1 | [#25](https://github.com/Personed/FIRMA/issues/25), [#26](https://github.com/Personed/FIRMA/issues/26), [#33](https://github.com/Personed/FIRMA/issues/33), [#42](https://github.com/Personed/FIRMA/issues/42) |
| [#55](https://github.com/Personed/FIRMA/issues/55) | Comparar versões de habilidades e reverter regressões automaticamente | P0 | [#26](https://github.com/Personed/FIRMA/issues/26), [#34](https://github.com/Personed/FIRMA/issues/34), [#54](https://github.com/Personed/FIRMA/issues/54) |
| [#56](https://github.com/Personed/FIRMA/issues/56) | Proteger, exportar e restaurar dados e computadores localmente | P0 | [#3](https://github.com/Personed/FIRMA/issues/3), [#4](https://github.com/Personed/FIRMA/issues/4), [#9](https://github.com/Personed/FIRMA/issues/9), [#29](https://github.com/Personed/FIRMA/issues/29), [#33](https://github.com/Personed/FIRMA/issues/33) |
| [#57](https://github.com/Personed/FIRMA/issues/57) | Validar limites de confiança, privacidade e saída de dados | P0 | [#15](https://github.com/Personed/FIRMA/issues/15), [#25](https://github.com/Personed/FIRMA/issues/25), [#34](https://github.com/Personed/FIRMA/issues/34), [#36](https://github.com/Personed/FIRMA/issues/36), [#38](https://github.com/Personed/FIRMA/issues/38), [#41](https://github.com/Personed/FIRMA/issues/41), [#52](https://github.com/Personed/FIRMA/issues/52), [#55](https://github.com/Personed/FIRMA/issues/55), [#56](https://github.com/Personed/FIRMA/issues/56) |
| [#58](https://github.com/Personed/FIRMA/issues/58) | Medir as três plataformas e o perfil de 16 GB sob carga | P0 | [#15](https://github.com/Personed/FIRMA/issues/15), [#21](https://github.com/Personed/FIRMA/issues/21), [#28](https://github.com/Personed/FIRMA/issues/28), [#34](https://github.com/Personed/FIRMA/issues/34), [#50](https://github.com/Personed/FIRMA/issues/50), [#53](https://github.com/Personed/FIRMA/issues/53) |
| [#59](https://github.com/Personed/FIRMA/issues/59) | Concluir acessibilidade, diagnóstico local e recuperação guiada | P1 | [#7](https://github.com/Personed/FIRMA/issues/7), [#13](https://github.com/Personed/FIRMA/issues/13), [#18](https://github.com/Personed/FIRMA/issues/18), [#27](https://github.com/Personed/FIRMA/issues/27), [#33](https://github.com/Personed/FIRMA/issues/33), [#49](https://github.com/Personed/FIRMA/issues/49), [#56](https://github.com/Personed/FIRMA/issues/56) |
| [#60](https://github.com/Personed/FIRMA/issues/60) | Gerar candidatos de versão e executar ensaio completo de aceitação | P0 | [#43](https://github.com/Personed/FIRMA/issues/43), [#48](https://github.com/Personed/FIRMA/issues/48), [#53](https://github.com/Personed/FIRMA/issues/53), [#55](https://github.com/Personed/FIRMA/issues/55), [#56](https://github.com/Personed/FIRMA/issues/56), [#57](https://github.com/Personed/FIRMA/issues/57), [#58](https://github.com/Personed/FIRMA/issues/58), [#59](https://github.com/Personed/FIRMA/issues/59) |
| [#61](https://github.com/Personed/FIRMA/issues/61) | Conduzir piloto observado de 30 dias com limites e critérios de parada | P0 | [#60](https://github.com/Personed/FIRMA/issues/60) |
| [#62](https://github.com/Personed/FIRMA/issues/62) | Publicar a v1 com evidências, instruções e plano de manutenção | P0 | [#60](https://github.com/Personed/FIRMA/issues/60), [#61](https://github.com/Personed/FIRMA/issues/61) |

## Controle de mudança

Mantenha o rastreamento em [#1](https://github.com/Personed/FIRMA/issues/1). Se o escopo mudar, ajuste esta tabela e os vínculos nas issues afetadas. Uma dependência vencida por evidência equivalente precisa de referência ao PR ou teste. Registrar uma pendência evita que uma simulação seja confundida com funcionalidade entregue.
