# ADR 002 — Manter transferências em transação local

**Status** — Aceito.

**Contexto** — Saldo, razão e auditoria precisam refletir a mesma transferência, inclusive após tentativas repetidas.

**Decisão** — Monólito modular com identidade, transferências, razão e extratos. Débito, crédito, auditoria e idempotência são persistidos na mesma transação.

**Consequências** — Reduz a reconciliação e simplifica a implantação. Banco e aplicação passam a compartilhar limites de escrita e janela de implantação. Microserviços exigiriam coordenação distribuída para o mesmo fluxo.

**Revisão** — Testar falha entre débito e crédito, repetição simultânea e acesso sem permissão. Monitorar contenção no banco.
