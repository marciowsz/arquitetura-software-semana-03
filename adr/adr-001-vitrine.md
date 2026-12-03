# ADR 001 — Escalar catálogo e checkout independentemente

**Status** — Aceito.

**Contexto** — Campanhas concentram tráfego em buscas, enquanto o checkout precisa manter reservas corretas.

**Decisão** — Microserviços com dados próprios por domínio. O estoque valida a reserva em transação local. O catálogo publica alterações por eventos e o índice pode atrasar até 60 segundos. Checkout libera reservas em caso de falha definitiva do pagamento.

**Consequências** — Ganha-se autonomia de implantação e escala por carga. A equipe precisa de operação distribuída, rastreamento, reprocessamento idempotente e reconciliação. Um monólito modular reduziria o custo operacional, mas exigiria escalar a aplicação em conjunto para o cenário assumido.

**Revisão** — Medir p95, atraso do índice e custo por mil buscas em campanha simulada.
