# Home Assistant
- Roda em Managed app (MicroVM) da Hostinger em São Paulo, sem VPS tradicional.
- Acesso privado via Tailscale; domínio público antigo fechado.
- HA-MCP conecta o Muse; modo somente leitura desligado por decisão do dono.
- Ferramentas MCP reduzidas no painel em 20/12/2026: 34 ativadas / 51 desativadas; a de reportar problema é obrigatória e travada na interface.
- Uptime Kuma e recebedor de webhook isolado rodam no mesmo compose, só na rede privada.
- PostgreSQL (só rede interna) e Grafana (só Tailscale) entraram em 21/12/2026, sem upgrade; recorder migrado do SQLite para o PostgreSQL, histórico antigo preservado no backup anterior à migração.
- Backup automático criptografado ativo, ainda só com cópia local permanente.
- Pendências em issues: cópia externa do backup e chave Google AI.
