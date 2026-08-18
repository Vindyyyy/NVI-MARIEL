# CLAUDE.md

Contexto deste repositório para o Claude Code.

## Sobre o projeto

Site institucional da **NVI & MARIEL Consultores Associados**, consultoria especializada em:
- Estruturação cadastral no sistema Petrobras/Transpetro
- Acompanhamento de licitações e rodízios
- Gestão e implantação de contratos
- PGR (NR-01) e treinamentos de NR (NR-01, NR-06, NR-20, NR-33, NR-35)

Público-alvo: empresas que disputam ou pretendem disputar contratos no sistema Petrobras/Transpetro. Tom institucional, técnico e sério — sem jargão de marketing genérico.

Repositório é publicado via GitHub Pages (`nvi-mariel-consultores.github.io`), então o site final deve ser HTML/CSS/JS estático, sem dependência de build step ou framework em runtime.

## Contato oficial (usar exatamente estes dados)

- Telefone 1: +55 21 98231-4078
- Telefone 2: +55 47 98461-1584
- E-mail: nviemariel@gmail.com

## Identidade visual — NÃO REDESENHAR

Os arquivos de logo já existem e estão prontos. **Manter exatamente como estão**, apenas referenciá-los como `<img>`/`<picture>` no HTML novo:

- `logo-horizontal-dark.svg`
- `logo-horizontal-light.svg`
- `logo-icon-dark.svg`
- `logo-icon-light.svg`

Paleta usada nos logos e no site atual (manter):
- Azul-marinho (texto/fundo escuro): `#0B2A4A`
- Azul (accent/links): `#1D5EA8`
- Azul claro (no ícone, fundo escuro): `#5AA6E8`
- Verde (accent secundário/CTA): `#4C9A2A`
- Verde claro (no ícone, fundo escuro): `#7EC24E`
- Bege/fundo claro: `#F6F4EF`
- Bege escuro (seções alternadas): `#EFEBDF`
- Texto sobre fundo claro: `#2B2B2E`
- Fundo azul mais escuro (footer): `#08213A`

Tipografia atual (manter):
- Títulos: **Space Grotesk** (600/700)
- Corpo: **Inter** (400/500/600/700)
- Google Fonts: `Space+Grotesk:wght@500;600;700` + `Inter:wght@400;500;600;700`

## Tarefa: reconstruir o index.html do zero

O `index.html` atual **não é HTML/CSS puro** — foi exportado de uma ferramenta de canvas de design e usa tags proprietárias (`x-dc`, `sc-if`, `sc-for`, bindings `{{ }}`) que dependem do `support.js` (71KB) para renderizar em runtime. Isso não deve ser replicado.

Objetivo da reconstrução:
- HTML5 semântico + CSS puro (ou CSS simples/organizado, sem framework), JS vanilla só onde necessário (ex.: menu mobile).
- Sem dependência de `support.js` — pode ser removido do site final.
- Mesma paleta, tipografia e conteúdo (textos, serviços, FAQ, seções) do site atual — pode reescrever a estrutura de código, mas preservar a informação.
- Responsivo de verdade (mobile-first ou com breakpoints testados), não apenas `clamp()` decorativo.
- Evitar clichês visuais de site "feito por IA" (ex.: gradientes genéricos roxo/azul, ícones fofos aleatórios, glassmorphism forçado, blobs decorativos sem propósito, grid 3 colunas genérico repetido em toda seção sem variação).
- Definir o design system (cores, tipografia, espaçamento, componentes) antes de escrever o HTML/CSS da página.

## Regra obrigatória antes de considerar o trabalho pronto

**Sempre testar o resultado com o Playwright MCP em três larguras — 375px, 768px e 1440px — antes de dizer que a tarefa está concluída.** Verificar layout, quebras de texto, overlaps e navegação (incluindo o menu mobile) em cada uma.
