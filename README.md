# Semana 03 — Defesa de arquitetura e trade-offs

## 1. Requisitos priorizados

P1 é indispensável no lançamento. P2 deve ser verificado antes de ampliar a operação. Valores propostos para o estudo, sujeitos a teste. Referência dos atributos: [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html).

| Sistema e atributo principal | Prioridade | Critério verificável |
|---|---|---|
| Vitrine Web — flexibilidade (escalabilidade) | P1 | Sustentar 500 buscas/s por 30 min com p95 ≤ 250 ms e erros < 1%. |
| Vitrine Web | P1 | Em compras concorrentes para a última unidade, confirmar no máximo uma reserva. |
| Vitrine Web | P2 | Refletir 99% das alterações de catálogo na busca em até 60 s. |
| Banco Aurora — segurança | P1 | Validar MFA em 100% das transferências e bloquear operações fora das permissões da conta. |
| Banco Aurora | P1 | Manter débito e crédito atômicos em testes de interrupção e efetivar apenas uma transferência por chave repetida. |
| Banco Aurora | P2 | Vincular 100% das transferências aprovadas a um registro auditável com ator, horário e resultado. |
| Arena Sprint — eficiência de desempenho | P1 | Obter p95 ≤ 100 ms entre envio de comando e recebimento do estado confirmado, com oito jogadores e RTT regional ≤ 60 ms. |
| Arena Sprint | P1 | Publicar 20 snapshots/s por partida e descartar comandos repetidos pelo número de sequência. |
| Arena Sprint | P2 | Restaurar a sessão em até 5 s após o restabelecimento da conexão em 95% dos testes com a instância da partida ativa. |

## 2. Registros de decisão

| Registro | Contexto | Decisão e status | Consequências |
|---|---|---|---|
| [ADR 001](adr/adr-001-vitrine.md) | Campanhas pressionam catálogo e checkout de forma desigual. | Microserviços — Aceito | Escala independente com maior esforço de operação e reconciliação. |
| [ADR 002](adr/adr-002-banco.md) | Transferências exigem atomicidade e auditoria. | Monólito modular — Aceito | Transação local com implantação compartilhada. |
| [ADR 003](adr/adr-003-arena.md) | Jogadores precisam de regras e estado coerentes em tempo real. | Cliente-servidor autoritativo — Aceito | Estado comum com custo regional e dependência do servidor de partida. |

## 3. Defesa e cenário de crise

- [Slides para a diretoria](slides/defesa-arquitetural.pdf)
- [C4 de contêineres da Arena Sprint](diagramas/c4-arena.png)

Se a Vitrine Web passar de 500 para 5.000 buscas/s em um mês, aumentar réplicas de catálogo pode aliviar a API, mas o índice, as filas e o estoque continuam com capacidade finita. O primeiro teste deve repetir o pico com mistura realista de busca e compra. Acompanhar p95, saturação, atraso da fila e reservas rejeitadas. Se a busca degradar, limitar consultas caras e servir índice com atraso dentro do limite de 60 s enquanto se aumenta capacidade. Se o estoque saturar, limitar a entrada no checkout preservando a verificação transacional. A aprovação de orçamento depende dos resultados, incluindo custo por mil consultas.

## 4. Reflexão

O diagrama registra estrutura. O ADR preserva contexto, alternativas, critérios e custos aceitos, permitindo revisar a escolha quando as premissas mudarem. Para a diretoria, a defesa associa a decisão ao impacto no negócio. Escalar catálogo separadamente reduz a necessidade de ampliar todo o checkout durante campanhas, ao custo de manter monitoramento e resposta a incidentes distribuídos.
