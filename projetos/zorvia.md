# ZORVIA

Fidelização + agenda para beleza e estética: a cliente lê o QR da loja, valida o atendimento, entra na agenda e vira cliente.

- **Preços:** Essencial R$ 49,90 · Profissional R$ 99,90 · Premium R$ 149,90 /mês
- **Repo:** `israelegp13-gif/ZORVIA` · **Produção:** https://zorvia.israel-egp13.workers.dev
- **Stack:** Supabase + Cloudflare
- **Estado no código (conferido em 2027-01-01):** CRM e fidelização na main com RLS; cartão digital da cliente (link de 90 dias, revogável); agenda + QR em fases A1–A8 (schema, QR/página pública, agendamento público, agenda administrativa, check-in/fila, fidelidade automática, notificações internas, preparo de lembretes). Envelope digital com QR e voucher para amiga (E1–E4). Cobrança Asaas B1–B5 no código (planos, checkout, webhook, inadimplência com tolerância e gestão da assinatura), com checkout em **Sandbox**: ainda sem cobrança real. Nova tela de login. Deploy e validação em produção não conferidos.
- **Marca:** Obsidian/violeta, Manrope/Inter, sem rosa/neon.
- **Domínio** `zorvia.app`: para depois, por decisão de Israel (2026-12-29).
- Merge, deploy manual e dados de produção só com o "sim" de Israel para aquela etapa.
