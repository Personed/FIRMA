# Computadores dos funcionários

[Desenho do sistema](../SDD.md) · [M1 no GitHub](https://github.com/Personed/FIRMA/milestone/2) · [Prova das duas estações](https://github.com/Personed/FIRMA/issues/15)

## O que o proprietário precisa enxergar

Na lista da equipe, cada pessoa tem o comando **Abrir computador**. Em **Computadores**, o dono vê todas as estações cadastradas e pode filtrar por empresa, funcionário, tarefa e estado. A tela ampliada mostra o mesmo navegador e as mesmas janelas que o funcionário usa. Observar preserva o trabalho em curso. Assumir entrega teclado e mouse ao proprietário. Devolver avisa ao agente que o ambiente pode ter mudado.

Exemplo de teste de identidade visual. Ana abre um editor com o texto “Catálogo A” e Bruno abre o navegador com “Revisão B”. O proprietário edita o preço na estação A enquanto o relógio de B continua mudando. Quando o transporte de A falha, seu cartão continua na lista e mostra a hora do último quadro, a causa conhecida e a ação **Reconectar**.

## 1. O que cabe ao Kiri e à FIRMA

O [Kiri Runtime](https://docs.runkiri.com/kiri-runtime/docker/containers/) expõe operações de contêiner por uma API compatível com Docker Engine. A [arquitetura publicada](https://github.com/libracoder/kiri) descreve uma VM Linux compartilhada ou execução direta no kernel Linux, conforme a plataforma. O plano adota um contêiner por funcionário, com limites e proteção em profundidade. A capacidade de isolar código hostil é limitada pela plataforma subjacente. O suporte exige validação dos controles efetivos.

A FIRMA constrói a imagem de estação, o ambiente gráfico e o canal local de observação e controle. Uma lista de contêineres em execução, sozinha, não indica quais empregados existem nem qual vídeo está funcionando.

| Componente | Responsabilidade |
|---|---|
| Cadastro no host | Dono, empresa, funcionário, ID da estação, geração, referência de volume, imagem esperada, estado desejado e pausa humana. |
| Adaptador Kiri em Rust | Identificar o endpoint do Kiri sem alterar contexto global. Criar, iniciar, inspecionar, parar, observar saúde e reconciliar recursos. |
| Imagem OCI da FIRMA | Usuário comum, sessão gráfica virtual, gerenciador de janelas leve, navegador visível protegido, editor, terminal, ponte RFB restrita e trabalhador Rust. |
| Intermediário de tela em Rust | Emitir ingresso temporário, autenticar origem, negociar modo, transportar quadros, filtrar entrada e encerrar sessão. |
| UI local | Inventário persistente, miniaturas, foco, tela inteira, indicação de controle, aviso de defasagem e recuperação. |

## 2. Prova técnica antes da integração

A [issue #8](https://github.com/Personed/FIRMA/issues/8) mede a versão instalada em cada SO. Confirmar comunicação local, inspeção de imagem por digest, volumes privados, execução sem privilégios, limites, rede desabilitada, canal binário bidirecional sem TTY, cancelamento e recuperação após reinício. Provar separadamente o comportamento do sistema de arquivos e de permissões em cada host.

**Caminho preferido.** O serviço abre uma sessão de execução local no contêiner, com programa fixo, sem shell interpolado e sem TTY. A ponte comunica pelo fluxo binário com um servidor gráfico disponível apenas dentro da estação. O adaptador trata enquadramento, stderr separado, desconexão e limite de buffer. Uma conexão de controle independente permite parar o vídeo sem interromper o diário.

**Se a plataforma divergir.** Testar um transporte privado equivalente e documentar a decisão. Não publicar portas VNC, expor links de compartilhamento, desativar o isolamento ou usar o daemon errado como recuperação automática. Até existir transporte aprovado, a UI conserva o inventário e explica o bloqueio.

## 3. Sessão gráfica real

O primeiro desenho a medir usa display virtual X11, gerenciador de janelas leve, servidor RFB local e visualizador [noVNC](https://novnc.com/noVNC/docs/API.html) empacotado, ou cliente equivalente. Manter um único display por estação. Os comandos de navegador operam sobre o perfil e a janela existentes. Em um trabalho visual, abrir uma segunda instância invisível invalida a prova.

O servidor local da FIRMA termina a sessão do visualizador e aplica as permissões no protocolo. O atributo visual de somente leitura é uma conveniência de interface. A proteção efetiva exige separar fluxo de observação de entrada ou validar as mensagens no intermediário. Um proxy de bytes que aceita todas as mensagens do visualizador não fornece essa garantia.

- Ingresso de uso único por usuário, janela, estação, geração e modo, com validade inicial proposta de 30 segundos para abertura. O canal estabelecido tem concessão separada, renovável e revogável.
- Preferir IPC local. Quando o visualizador exigir WebSocket, vincular somente à interface local, limitar origens ao aplicativo autorizado, validar a sessão antes de enviar frames e evitar tokens em URL ou logs.
- Limitar taxa e resolução de miniaturas, manter no máximo o quadro mais recente por estação e alocar maior frequência apenas à área em foco. Marcar indisponibilidade após perda de batimentos. Descartar a imagem em bloqueio, revogação ou troca de empresa.
- Desabilitar compartilhamento automático de área de transferência, arquivos e áudio. Aplicar transferência explícita, com escopo e auditoria, quando necessária. Ocultar a prévia durante entrada de credenciais e eliminar gravação automática.
- Exibir a identidade da empresa e do funcionário em tela cheia. Sempre oferecer uma forma de sair da captura do teclado e pausar por fora do desktop.

## 4. Estado e reconciliação

Separar quatro dimensões. O estado do vídeo não pode apagar um registro de funcionário.

| Dimensão | Valores de referência | Fonte |
|---|---|---|
| Intenção | ativa, suspensa, arquivada | Serviço local |
| Estação observada | aguardando Kiri, criando, iniciando, pronta, degradada, parada, falhou | Inspeção e saúde do trabalhador |
| Vídeo | conectando, ao vivo, defasado, desconectado, oculto | Quadros da geração válida |
| Dono da entrada | agente, transição, humano, pausa segura | Concessão exclusiva no serviço |

Na abertura, consultar cadastro e anexar a última inspeção, saúde e vídeo por chave composta. Se o Kiri não responder, exibir os registros com estado desconectado. Se o contêiner sumiu, procurar a identidade e o volume por metadados esperados. Recriar somente após validar propriedade. Uma colisão entra em quarentena com opção de diagnóstico. A remoção do contêiner não implica exclusão do volume.

### Assumir, devolver e recuperar

```mermaid
sequenceDiagram
    participant D as Dono
    participant S as Serviço Rust
    participant A as Funcionário no Kiri
    D->>S: Assumir estação
    S->>S: Invalidar geração e bloquear novas ações
    S->>A: Parar entrada e ferramentas
    A-->>S: Confirmar pausa e efeitos em voo
    S-->>D: Conceder escrita exclusiva
    D->>S: Devolver controle
    S->>S: Revogar escrita humana e trocar geração
    S->>A: Observar tela e conferir estado da tarefa
    A-->>S: Confirmar novo plano
    S-->>A: Liberar execução permitida
```

Se o trabalhador não confirmar a pausa, manter observação e oferecer parada segura. Controle humano exige confirmação do bloqueio efetivo também no navegador, nas ferramentas e em processos que possam injetar entrada. O serviço rejeita ações e quadros fora de geração. Uma janela que perdeu conexão enquanto controlava deixa a estação pausada. Após encerramento inesperado do host, reconciliar antes de liberar entrada. O agente nunca executa novamente um clique pendente apenas porque a sessão foi restabelecida.

## 5. Dados, rede e recursos

- Volumes exclusivos por empresa e estação com perfis distintos de navegador, diretórios temporários privados e arquivos de checkpoint. Sem montagem da pasta pessoal do host, dispositivos de entrada físicos, socket do Kiri ou banco da holding.
- Usuário não privilegiado, capacidades mínimas, bloqueio de elevação, raiz protegida, temporários graváveis limitados, cotas de processo, disco e memória. Provar que a configuração é aplicada, inclusive ao navegador.
- Modo local com rede desativada. Quando a tarefa precisar de web, fornecer saída controlada por intermediário autorizado, com verificação de destino e redirecionamentos. O canal de dados não dá acesso a serviços administrativos do host. Revogar ao mudar o mandato.
- Um contêiner persiste por identidade lógica, mesmo que a instância física seja recriada. Sob pressão, interromper manutenção antes de trabalho ativo. Não suspender a estação sob controle humano sem aviso. Ao parar processos, indicar o que pode ser restaurado de arquivos e o que precisará ser reaberto.

## 6. Aceite prático

1. Criar A e B com perfis privados. Abrir uma janela diferente em cada um e verificar quadros reais em movimento.
2. Observar A sem interferir, assumir A, digitar texto com acentos e rolar. B continua trabalhando. Um segundo observador não consegue enviar entrada.
3. Interromper a janela humana. Confirmar pausa de A, reconectar e devolver. Testar uma ação atrasada e conferir que a geração antiga foi recusada.
4. Parar vídeo, Kiri e aplicativo, em etapas distintas. Validar lista estável, motivos corretos, reabertura do volume e nenhum efeito duplicado.
5. Repetir entre empresas com marcadores privados e permissões revogadas. Inspecionar dados, tela e registros. Gravar apenas o ensaio com conteúdo sintético.

A [matriz de validação](VALIDACAO.md) fixa metas mensuráveis. Um teste sem Kiri comprova no máximo o contrato da interface.
