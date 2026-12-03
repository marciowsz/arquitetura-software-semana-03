# ADR 003 — Centralizar a autoridade sobre a partida

**Status** — Aceito.

**Contexto** — Jogadores precisam de resultados coerentes sob latência e reconexão.

**Decisão** — Cliente-servidor com servidor autoritativo regional. O lobby seleciona a região e a instância. O cliente envia comandos numerados e recebe snapshots por WebSocket seguro.

**Consequências** — A autoridade é comum aos participantes e partidas independentes permitem distribuir carga. Há custo regional e uma falha da instância encerra a partida inicial. Peer-to-peer reduziria servidores dedicados, mas dificultaria a arbitragem e a consistência.

**Revisão** — Medir atraso sob perda de pacotes e decidir se o transporte ordenado precisa ser substituído.
