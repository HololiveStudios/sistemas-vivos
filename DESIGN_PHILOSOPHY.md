# DESIGN PHILOSOPHY — Visual-First

Design primeiro, código depois. O site é uma experiência visual, não uma coleção de componentes.
HTML = estrutura semântica. CSS, imagem, vídeo, SVG, tipografia e movimento = experiência.

## Antes de implementar
1. Direção de arte definida (referências reais: Awwwards, Land-book, SiteInspire)
2. Tipografia, cor, composição, respiro
3. Assets identificados (fotografia, vídeo, SVG, textura)

## Regras
- Nada de layout SaaS genérico, cards repetitivos, seções previsíveis
- Asset-driven: não recriar arte visual com 15 divs quando imagem/SVG resolve
- Mínimo de elementos, sem wrappers desnecessários, sem JS excessivo
- Movimento com propósito: CSS p/ simples, GSAP+ScrollTrigger p/ scroll, Lenis só se agregar
- Todo elemento visual tem motivo para existir

## Stack
HTML semântico + CSS · GSAP/ScrollTrigger · Lenis · Bun · Cloudflare Pages/Workers
