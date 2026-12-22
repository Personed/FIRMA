# FIRMA

**Descubra uma oportunidade, coloque a empresa para trabalhar e acompanhe cada computador a partir da sua máquina.**

A FIRMA reúne operação empresarial, pesquisa de novos negócios (Venture AI) e gestão de portfólio (Personal Holding) em um aplicativo local-first com núcleo em Rust. O proprietário define a meta, o orçamento e os limites. Cada funcionário de IA tem um computador Kiri próprio que o dono pode observar, assumir e devolver.

> **Estágio atual** · Especificação e planejamento da v1. Este repositório contém os requisitos, o desenho técnico, o catálogo de candidatos locais e o roteiro de validação. O aplicativo ainda será implementado.

[Plano central](https://github.com/Personed/FIRMA/issues/1) · [9 marcos](https://github.com/Personed/FIRMA/milestones) · [61 entregas](ROADMAP.md) · [Começar pela base Rust](https://github.com/Personed/FIRMA/issues/2)

## Uma instalação, três caminhos

| O dono pede | O que a FIRMA deve entregar |
|---|---|
| “Abra uma agência de sites. Faça a primeira entrega localmente.” | Equipe, estações visíveis, oferta, trabalho verificado e histórico dos custos. |
| “Descubra qual destas três ideias vale testar com R$ 500.” | Hipóteses com fontes, experimentos com teto, evidência de demanda e decisão de avançar ou encerrar. |
| “Administre estas empresas e reserve 30% da receita elegível.” | Livros separados, visão consolidada, regra simulável de alocação e controle por empresa. |

## Primeira demonstração

Com os recursos instalados e a internet desligada, dois funcionários abrem desktops distintos. Um produz um catálogo local, o outro o testa. O dono assume o primeiro computador, altera um preço e devolve o controle. A segunda estação continua ativa. Depois de um intervalo ocioso, o Dreaming reorganiza a memória e o funcionário recupera o preço corrigido com a fonte. O proprietário consegue desfazer a consolidação.

| Para decidir ou construir | Leia |
|---|---|
| Escopo, fluxos, métricas e limites | [PRD](PRD.md) |
| Serviços Rust, estado, eventos, contratos e falhas | [SDD](SDD.md) |
| Ordem de execução, dependências e prioridades | [Roadmap](ROADMAP.md) |
| Regras para pessoas e agentes de código | [AGENTS.md](AGENTS.md) |
| Sessão gráfica, isolamento e controle humano | [Computadores Kiri](docs/COMPUTADORES.md) |
| LLM, decisão, contexto e embeddings | [Modelos locais](docs/MODELOS.md) · [Catálogo TOML](catalog/models.toml) |
| Consolidação ociosa, fontes e reversão | [Dreaming](docs/DREAMING.md) |
| Testes de aceitação, piloto e lançamento | [Validação](docs/VALIDACAO.md) |

O núcleo funciona no computador do proprietário. Acesso externo, publicação, contato com clientes e gastos dependem das permissões concedidas. Com a máquina desligada, o trabalho local fica suspenso.
