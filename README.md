# mytek-site

Site da **mytek**, empresa de software e IA: CRM, landing page e dashboards numa plataforma só.

**No ar:** https://mytek.com.br

## Stack

Next.js 16, React 19, Tailwind CSS 4 e Motion. Exportação estática publicada no Cloudflare Pages, com funções em `functions/` (chat e contato).

## Rodar localmente

```bash
pnpm install
pnpm dev
```

Abra http://localhost:3000.

## Deploy

Push na `main` publica sozinho no Cloudflare Pages. Não existe workflow de deploy no GitHub Actions, e não deve existir: veja os detalhes em [DEPLOY.md](DEPLOY.md).

## Outros documentos

- [CHAT_WIDGET_SETUP.md](CHAT_WIDGET_SETUP.md): configuração do chat do site
- [HANDOFF-REBRAND.md](HANDOFF-REBRAND.md): guia do rebrand Ultravioleta
- [CHANGELOG.md](CHANGELOG.md)
- [docs/README-template-original-velora.md](docs/README-template-original-velora.md): README do template usado como base
