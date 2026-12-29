# 3_kaique — Portfólio de Kaique

> Portfólio de um fotógrafo, produtor e ativista cultural preto e transmasculino.

**Status:** `em implementação` · **Domínio/cliente:** Kaique · **Herança:** mãe `Desenvolvimento`

## O que é / Para que serve

Site-portfólio para apresentar ensaios fotográficos, produção cultural e ativismo, com foco em representação e acessibilidade.

Repositório público `https://github.com/budkee/3_kaique` (submódulo da mãe no path `3_kaique` — mesmo nome da pasta local). Já contém extração do `transgrafias.pdf`, seed de conteúdo, site Astro e configuração Docker.

## Features e status

- [ ] Apresentação / bio
- [ ] Galeria de ensaios fotográficos
- [ ] Portfólio de produção cultural
- [ ] Agenda / contato
- [ ] Acessibilidade (alt texts descritivos, legendas, contraste adequado — requisito central do projeto, não um extra)
- [ ] Internacionalização / idiomas do site (definir no briefing se será PT-BR apenas ou multilíngue)
- [ ] Domínio próprio e deploy contínuo

## Stack

- **Astro** (site estático, HTML/CSS/JS) servido por **nginx** em Docker.
- **PocketBase** (v2, na VPS) como CMS com usuário/senha e upload de imagens.
- **Scripts JavaScript puro** (Node ESM) para extrair PDF, gerar/validar seed e sincronizar.
- Acesso v1 privado via **Tailscale** (`nb.quoll-sirius.ts.net`), sem Netlify.

## Como instalar e executar (Docker)

```bash
docker compose up --build
# http://localhost:8080
```

Variáveis opcionais: `SITE_PORT` (padrão `8080`) e `SHOW_RASCUNHOS` (padrão `true`; use `false` para mostrar só publicados).

Na VPS, o mesmo `compose.yml` roda com `docker compose up -d --build` + `tailscale serve --bg http://127.0.0.1:8080`. Detalhes em `docs/docker.md`.

Sem Docker (desenvolvimento):
```bash
npm install && npm --prefix site install
npm run build && npm --prefix site run dev
```

## Estrutura do repo

```text
3_kaique/
├── README.md
├── transgrafias.pdf          # material-fonte
├── content/seed/             # perfil, tema, trabalhos (editável)
├── extracao/transgrafias/    # texto, fontes, paleta, imagens extraídas
├── scripts/*.mjs             # extração, seed, validação, import/export (JS puro)
├── site/                     # Astro (templates e mídia otimizada)
├── docker/                   # nginx.conf
├── docs/                     # decisões, plano, Docker, manutenção
├── .opencode/skills/portfolio-from-source/
├── Dockerfile
├── compose.yml
└── .dockerignore
```

## Pendências / próximos passos

- [X] Briefing com Kaique: referências visuais, textos/bio, curadoria inicial de ensaios/fotos (com autorização de uso de imagem e créditos), redes sociais e domínio desejado
- [ ] Definir stack e identidade visual (tipografia, paleta, contraste e layout que valorize as fotografias sem excesso visual)
- [ ] Definir estratégia de imagens (formatos modernos WebP/AVIF, `srcset` responsivo, compressão, peso máximo por página e textos alternativos/legendas por foto)
- [X] Criar `.gitignore` adequado à stack escolhida
- [ ] Curar os 21 rascunhos (títulos, anos, tipos, capas, `alt` descritivo) e aprovar tema
- [ ] Subir PocketBase + usuário da Kaique e concluir import/export
- [ ] Publicar na VPS via Docker + Tailscale

## Links

- **Repositório GitHub**: https://github.com/budkee/3_kaique
- **Referência de stack estática existente na mãe**: `budkee/budkee.github.io` (https://github.com/budkee/budkee.github.io — localmente em `../0_hub/0_budkee.github.io`)
- **Links de deploy, design/protótipo e redes do cliente**: a definir no briefing
