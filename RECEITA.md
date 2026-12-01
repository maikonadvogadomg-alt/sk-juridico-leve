# 🧬 Receita para recriar: Navegador SK

_Gerada sem IA, lendo 128 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** Navegador SK
- **Partes de código:** 93 (37 tela, 53 logica, 0 servidor, 0 dados, 3 estilo)
- **Tem servidor (rotas /api):** não — dá para ser só HTML
- **Peças de fora (bibliotecas):** node:fs, node:http, node:path

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-base.js         ← Navegador SK — 00-base.js: peças comuns (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/00-base.js)
js/15-busca.js        ← Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android nã (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/10-busca.js)
js/20-traducao.js     ← Navegador SK — 20-traducao.js: traduz para o português, de graça (trad (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/20-traducao.js)
js/25-leitura.js      ← Navegador SK — 30-leitura.js: tira só o texto principal da página (mod (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/30-leitura.js)
js/30-pagina.js       ← Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou  (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/40-pagina.js)
js/35-guardar.js      ← Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas  (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/50-guardar.js)
js/40-inicio.js       ← Navegador SK — 90-inicio.js: liga os botões e reabre a última página ( (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/90-inicio.js)
js/45-guia-maikon.js  ← 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mi (era app/ferramentas/ai-studio/js/lib/guia-maikon.js)
js/50-pc-extras.js    ← logica (era app/ferramentas/ai-studio/js/pc-extras.js)
js/55-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era app/ferramentas/ai-studio/lib/segredos.js)
js/60-base.js         ← Navegador SK — 00-base.js: peças comuns (era app/ferramentas/navegador-sk/js/00-base.js)
js/65-busca.js        ← Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android nã (era app/ferramentas/navegador-sk/js/10-busca.js)
js/70-traducao.js     ← Navegador SK — 20-traducao.js: traduz para o português, de graça (trad (era app/ferramentas/navegador-sk/js/20-traducao.js)
js/75-leitura.js      ← Navegador SK — 30-leitura.js: tira só o texto principal da página (mod (era app/ferramentas/navegador-sk/js/30-leitura.js)
js/80-pagina.js       ← Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou  (era app/ferramentas/navegador-sk/js/40-pagina.js)
js/85-guardar.js      ← Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas  (era app/ferramentas/navegador-sk/js/50-guardar.js)
js/90-inicio.js       ← Navegador SK — 90-inicio.js: liga os botões e reabre a última página ( (era app/ferramentas/navegador-sk/js/90-inicio.js)
js/91-ia.js           ← Assistente Jurídico — 10-ia.js Fala com a IA. Principal: Google Gemini (era app/js/10-ia.js)
js/92-online.js       ← SK Jurídico HTML — 12-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/ (era app/js/12-online.js)
js/93-voz.js          ← Assistente Jurídico — 12-voz.js 🎤 Ditado (falar e virar texto) e 🔊 l (era app/js/12-voz.js)
js/94-nuvem.js        ← SK Jurídico HTML — 13-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O MESMO (era app/js/13-nuvem.js)
js/95-entrada.js      ← SK Jurídico HTML — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) (era app/js/14-entrada.js)
js/96-importar.js     ← Assistente Jurídico — 15-importar.js Lê arquivos: PDF, Word (.docx), T (era app/js/15-importar.js)
js/97-internet.js     ← Assistente Jurídico — 16-internet.js 🌐 Pesquisa na internet para QUAL (era app/js/16-internet.js)
js/98-banco.js        ← SK Jurídico HTML — 17-banco.js · 🗄 BANCO (23/11) — igual ao painel do (era app/js/17-banco.js)
js/98-texto.js        ← Assistente Jurídico — 18-texto.js Transforma o texto que a IA devolve  (era app/js/18-texto.js)
js/98-processar.js    ← Assistente Jurídico — 20-processar.js ⚡ Processar: cole/abra o texto d (era app/js/20-processar.js)
js/98-motor.js        ← SK Jurídico HTML — 21-motor.js · ⚙️ O MOTOR DO SEU JURÍDICO (17/11) Os (era app/js/21-motor.js)
js/98-drive.js        ← Assistente Jurídico — 22-drive.js ☁️ GOOGLE DRIVE DIRETO: manda e busc (era app/js/22-drive.js)
js/98-regras.js       ← Assistente Jurídico — 25-regras.js 📜 O "cérebro" do seu escritório, q (era app/js/25-regras.js)
js/98-editor.js       ← Assistente Jurídico — 30-editor.js ✏️ Editor com formatação de verdade (era app/js/30-editor.js)
js/98-docx.js         ← Assistente Jurídico — 35-docx.js ⬇ Word de VERDADE (.docx), feito aqui (era app/js/35-docx.js)
js/98-conversa.js     ← Assistente Jurídico — 40-conversa.js 💬 Conversa com a IA sobre o caso (era app/js/40-conversa.js)
js/98-documentos.js   ← Assistente Jurídico — 50-documentos.js 📁 Documentos salvos no aparelh (era app/js/50-documentos.js)
js/98-biblioteca.js   ← Assistente Jurídico — 55-biblioteca.js 📐 Modelos (peças prontas com [ (era app/js/55-biblioteca.js)
js/98-restaurar.js    ← SK Jurídico HTML — 56-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/ (era app/js/56-restaurar.js)
js/98-codigos.js      ← Assistente Jurídico — 60-codigos.js 🧪 MEUS CÓDIGOS: playground que GU (era app/js/60-codigos.js)
js/98-ferramentas.js  ← Assistente Jurídico — 70-ferramentas.js 🧰 As ferramentas que já funci (era app/js/70-ferramentas.js)
js/98-config.js       ← Assistente Jurídico — 80-config.js ⚙️ Chave da IA (Gemini grátis + Gro (era app/js/80-config.js)
js/98-conta-neon-embutida.js← 🐘 CONTA NO NEON EMBUTIDA (26/11) — igual à Replit: abriu em qualquer  (era app/js/conta-neon-embutida.js)
js/98-janela-pc.js    ← 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a ja (era app/js/janela-pc.js)
js/98-conta-neon.js   ← logica (era app/js/lib/conta-neon.js)
js/98-nuvem-neon.js   ← 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HT (era app/js/lib/nuvem-neon.js)
js/98-playground-replit.js← logica (era app/js/lib/playground-replit.js)
js/98-reconhecer.js   ← ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML  (era app/js/lib/reconhecer.js)
js/98-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era app/js/lib/segredos.js)
js/98-nuvem-embutida.js← ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg (era app/js/nuvem-embutida.js)
js/98-tema.js         ← 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os  (era app/js/tema.js)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era app/kits/voz-francisco.py)
js/98-montar.js       ← npm run build → copia o app (pasta app/) para dist/, sem precisar inst (era scripts/montar.mjs)
js/98-servir.js       ← npm start → abre a pasta dist num servidorzinho (http://127.0.0.1:5173 (era scripts/servir.mjs)
js/98-banco-neon.js   ← Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 (era app/ferramentas/ai-studio/ferramentas/banco-neon.html)
js/98-chat-rapido.js  ← Chat IA Pro — Saulo — Chat IA Pro (era app/ferramentas/ai-studio/ferramentas/chat-rapido.html)
js/98-desmontador-backup.js← Restaurador Universal — ♻️ Restaurador Universal v21/11-A (era app/ferramentas/ai-studio/ferramentas/desmontador-backup.html)
js/98-dividir-juntar.js← Mesa: Divisor-22.html + Juntador-2.html (era app/ferramentas/ai-studio/ferramentas/dividir-juntar.html)
js/98-gerenciador-chaves.js← Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 (era app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html)
js/98-imagem.js       ← Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.h (era app/ferramentas/ai-studio/ferramentas/imagem.html)
js/98-leitor-backup.js← 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos (era app/ferramentas/ai-studio/ferramentas/leitor-backup.html)
js/98-markdown.js     ← Visualizador de Markdown — Visualizador de Markdown (era app/ferramentas/ai-studio/ferramentas/markdown.html)
js/98-navegador-sk.js ← Navegador SK (era app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html)
js/98-ai-studio.js    ← AI Studio PC — Título (era app/ferramentas/ai-studio/index.html)
js/98-banco-neon.js   ← Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 (era app/ferramentas/banco-neon.html)
js/98-calculadora-sentenca.js← Calculadora de Sentença — Modelo Geral (v25/11-A) — Auditoria Financei (era app/ferramentas/calculadora-sentenca.html)
js/98-colador.js      ← Colador de Links — 🔗 Colador de Links (era app/ferramentas/colador.html)
js/98-colecionador.js ← Colecionador de Comandos (era app/ferramentas/colecionador.html)
js/98-comparador.js   ← Comparador de Versões — ⚖️ Comparador de Versões (era app/ferramentas/comparador.html)
js/98-comunicacoes.js ← Comunicações Processuais — ⚖️ Comunicações Processuais (era app/ferramentas/comunicacoes.html)
js/98-conversor-indices.js← Conversor de Índices — Conversor de índices (era app/ferramentas/conversor-indices.html)
js/98-datajud.js      ← Processos e Jurisprudência (CNJ) — Processos e jurisprudência (era app/ferramentas/datajud.html)
js/98-desmontador-backup.js← Restaurador Universal — ♻️ Restaurador Universal v21/11-A (era app/ferramentas/desmontador-backup.html)
js/98-desmontador-codigo.js← Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar (era app/ferramentas/desmontador-codigo.html)
js/98-extrator-regras.js← Extrator de Regras — 🧩 Extrator de Regras (era app/ferramentas/extrator-regras.html)
js/98-extrator.js     ← Extrator de Sites — 🛠️ Extrator de Sites (era app/ferramentas/extrator.html)
js/98-gerenciador-chaves.js← Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 (era app/ferramentas/gerenciador-chaves.html)
js/98-juntador.js     ← Juntador de Arquivos — 🧩 Juntador de Arquivos (era app/ferramentas/juntador.html)
js/98-limpador.js     ← Limpador de Processos — Limpador de Processos (era app/ferramentas/limpador.html)
js/98-montador-simples.js← Montador Simples (v25/11-B) — Montador simples (era app/ferramentas/montador-simples.html)
js/98-montador.js     ← Montador Universal — 🧩 Montador Universal (era app/ferramentas/montador.html)
js/98-navegador-sk.js ← Navegador SK (era app/ferramentas/navegador-sk/index.html)
js/98-organizador-codigos.js← Organizador de Códigos — 🗂 Organizador de Códigos (era app/ferramentas/organizador-codigos.html)
js/98-organizador.js  ← Organizador de Documentos — 📑 Organizador de Documentos (era app/ferramentas/organizador.html)
js/98-perito.js       ← Perito de Metadados — Perito de Metadados (era app/ferramentas/perito.html)
js/98-raio-x-zip.js   ← Raio-X de ZIP — 🩻 Raio-X de ZIP (era app/ferramentas/raio-x-zip.html)
js/98-testar-ia.js    ← Testar chave de IA — 🔌 Testar chave de IA (era app/ferramentas/testar-ia.html)
js/98-transcrever.js  ← Transcrever Áudio — 🎙 Transcrever Áudio (era app/ferramentas/transcrever.html)
js/98-verificador-citacoes.js← Verificador de Citações (era app/ferramentas/verificador-citacoes.html)
js/98-versao-netlify.js← Minha versão no Netlify (era app/ferramentas/versao-netlify.html)
js/98-app.js          ← SK Jurídico HTML (era app/index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/00-base.js` | `js/10-base.js` | logica | Navegador SK — 00-base.js: peças comuns | — |
| 2 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/10-busca.js` | `js/15-busca.js` | logica | Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do  | — |
| 3 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/20-traducao.js` | `js/20-traducao.js` | logica | Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), man | — |
| 4 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/30-leitura.js` | `js/25-leitura.js` | logica | Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura) | — |
| 5 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/40-pagina.js` | `js/30-pagina.js` | logica | Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitu | — |
| 6 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/50-guardar.js` | `js/35-guardar.js` | logica | Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮ | — |
| 7 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/90-inicio.js` | `js/40-inicio.js` | logica | Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada) | — |
| 8 | `app/ferramentas/ai-studio/js/lib/guia-maikon.js` | `js/45-guia-maikon.js` | logica | 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A | — |
| 9 | `app/ferramentas/ai-studio/js/pc-extras.js` | `js/50-pc-extras.js` | logica | $id, esc, lerPref, gravarPref | — |
| 10 | `app/ferramentas/ai-studio/lib/segredos.js` | `js/55-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 11 | `app/ferramentas/navegador-sk/js/00-base.js` | `js/60-base.js` | logica | Navegador SK — 00-base.js: peças comuns | — |
| 12 | `app/ferramentas/navegador-sk/js/10-busca.js` | `js/65-busca.js` | logica | Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do  | — |
| 13 | `app/ferramentas/navegador-sk/js/20-traducao.js` | `js/70-traducao.js` | logica | Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), man | — |
| 14 | `app/ferramentas/navegador-sk/js/30-leitura.js` | `js/75-leitura.js` | logica | Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura) | — |
| 15 | `app/ferramentas/navegador-sk/js/40-pagina.js` | `js/80-pagina.js` | logica | Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitu | — |
| 16 | `app/ferramentas/navegador-sk/js/50-guardar.js` | `js/85-guardar.js` | logica | Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮ | — |
| 17 | `app/ferramentas/navegador-sk/js/90-inicio.js` | `js/90-inicio.js` | logica | Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada) | — |
| 18 | `app/js/00-core.js` | css/app.css | logica | Assistente Jurídico — 00-core.js  (A LOCOMOTIVA: vem primeiro) Cria o "caixa comum" J que  | — |
| 19 | `app/js/10-ia.js` | `js/91-ia.js` | logica | Assistente Jurídico — 10-ia.js Fala com a IA. Principal: Google Gemini (chave grátis, AIza | — |
| 20 | `app/js/12-online.js` | `js/92-online.js` | logica | SK Jurídico HTML — 12-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Com a nuvem liga | — |
| 21 | `app/js/12-voz.js` | `js/93-voz.js` | logica | Assistente Jurídico — 12-voz.js 🎤 Ditado (falar e virar texto) e 🔊 leitura em voz NATURA | — |
| 22 | `app/js/13-nuvem.js` | `js/94-nuvem.js` | logica | SK Jurídico HTML — 13-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O MESMO LOGIN e o MESMO Sup | — |
| 23 | `app/js/14-entrada.js` | `js/95-entrada.js` | logica | SK Jurídico HTML — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abr | — |
| 24 | `app/js/15-importar.js` | `js/96-importar.js` | logica | Assistente Jurídico — 15-importar.js Lê arquivos: PDF, Word (.docx), TXT, MD, RTF, HTML. P | — |
| 25 | `app/js/16-internet.js` | `js/97-internet.js` | logica | Assistente Jurídico — 16-internet.js 🌐 Pesquisa na internet para QUALQUER IA (Ollama, Gro | — |
| 26 | `app/js/17-banco.js` | `js/98-banco.js` | logica | SK Jurídico HTML — 17-banco.js · 🗄 BANCO (23/11) — igual ao painel do Neon Abre por ⚙️ Co | — |
| 27 | `app/js/18-texto.js` | `js/98-texto.js` | logica | Assistente Jurídico — 18-texto.js Transforma o texto que a IA devolve (com ##, **negrito** | — |
| 28 | `app/js/20-processar.js` | `js/98-processar.js` | logica | Assistente Jurídico — 20-processar.js ⚡ Processar: cole/abra o texto do processo → escolha | — |
| 29 | `app/js/21-motor.js` | `js/98-motor.js` | logica | SK Jurídico HTML — 21-motor.js · ⚙️ O MOTOR DO SEU JURÍDICO (17/11) Os textos abaixo viera | — |
| 30 | `app/js/22-drive.js` | `js/98-drive.js` | logica | Assistente Jurídico — 22-drive.js ☁️ GOOGLE DRIVE DIRETO: manda e busca arquivos na SUA co | — |
| 31 | `app/js/25-regras.js` | `js/98-regras.js` | logica | Assistente Jurídico — 25-regras.js 📜 O "cérebro" do seu escritório, que cresce com o temp | — |
| 32 | `app/js/30-editor.js` | `js/98-editor.js` | logica | Assistente Jurídico — 30-editor.js ✏️ Editor com formatação de verdade (folha A4, padrão A | — |
| 33 | `app/js/35-docx.js` | `js/98-docx.js` | logica | Assistente Jurídico — 35-docx.js ⬇ Word de VERDADE (.docx), feito aqui no aparelho, sem in | — |
| 34 | `app/js/40-conversa.js` | `js/98-conversa.js` | logica | Assistente Jurídico — 40-conversa.js 💬 Conversa com a IA sobre o caso — por texto ou por  | — |
| 35 | `app/js/50-documentos.js` | `js/98-documentos.js` | logica | Assistente Jurídico — 50-documentos.js 📁 Documentos salvos no aparelho + 🕐 histórico do  | — |
| 36 | `app/js/55-biblioteca.js` | `js/98-biblioteca.js` | logica | Assistente Jurídico — 55-biblioteca.js 📐 Modelos (peças prontas com [CAMPOS]) e 📚 Ementa | — |
| 37 | `app/js/56-restaurar.js` | `js/98-restaurar.js` | logica | SK Jurídico HTML — 56-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) Escolha QUALQUER | — |
| 38 | `app/js/60-codigos.js` | `js/98-codigos.js` | logica | Assistente Jurídico — 60-codigos.js 🧪 MEUS CÓDIGOS: playground que GUARDA. Para os seus c | — |
| 39 | `app/js/70-ferramentas.js` | `js/98-ferramentas.js` | logica | Assistente Jurídico — 70-ferramentas.js 🧰 As ferramentas que já funcionam, cada uma no se | — |
| 40 | `app/js/80-config.js` | `js/98-config.js` | logica | Assistente Jurídico — 80-config.js ⚙️ Chave da IA (Gemini grátis + Groq de reserva), voz,  | — |
| 41 | `app/js/99-app.js` | css/app.css | logica | Assistente Jurídico — 99-app.js  (O ÚLTIMO VAGÃO: vem por último) Monta cada módulo na sua | — |
| 42 | `app/js/conta-neon-embutida.js` | `js/98-conta-neon-embutida.js` | logica | 🐘 CONTA NO NEON EMBUTIDA (26/11) — igual à Replit: abriu em qualquer aparelho → e-mail +  | — |
| 43 | `app/js/janela-pc.js` | `js/98-janela-pc.js` | logica | 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara d | — |
| 44 | `app/js/lib/conta-neon.js` | `js/98-conta-neon.js` | logica | ativa, conn, sessao, guardarSessao | — |
| 45 | `app/js/lib/nuvem-neon.js` | `js/98-nuvem-neon.js` | logica | 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o ende | — |
| 46 | `app/js/lib/playground-replit.js` | `js/98-playground-replit.js` | logica | ESC, App, completo, limparDoc | — |
| 47 | `app/js/lib/reconhecer.js` | `js/98-reconhecer.js` | logica | ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Receb | — |
| 48 | `app/js/lib/segredos.js` | `js/98-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 49 | `app/js/nuvem-embutida.js` | `js/98-nuvem-embutida.js` | logica | ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave | — |
| 50 | `app/js/tema.js` | `js/98-tema.js` | logica | 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escu | — |
| 51 | `app/kits/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 52 | `scripts/montar.mjs` | `js/98-montar.js` | logica | npm run build → copia o app (pasta app/) para dist/, sem precisar instalar nada. Tira o qu | — |
| 53 | `scripts/servir.mjs` | `js/98-servir.js` | logica | npm start → abre a pasta dist num servidorzinho (http://127.0.0.1:5173) | — |
| 54 | `app/ferramentas/ai-studio/ferramentas/banco-neon.html` | `js/98-banco-neon.js` | tela | Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 | — |
| 55 | `app/ferramentas/ai-studio/ferramentas/chat-rapido.html` | `js/98-chat-rapido.js` | tela | Chat IA Pro — Saulo — Chat IA Pro | — |
| 56 | `app/ferramentas/ai-studio/ferramentas/desmontador-backup.html` | `js/98-desmontador-backup.js` | tela | Restaurador Universal — ♻️ Restaurador Universal v21/11-A | — |
| 57 | `app/ferramentas/ai-studio/ferramentas/dividir-juntar.html` | `js/98-dividir-juntar.js` | tela | Mesa: Divisor-22.html + Juntador-2.html | — |
| 58 | `app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html` | `js/98-gerenciador-chaves.js` | tela | Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 | — |
| 59 | `app/ferramentas/ai-studio/ferramentas/imagem.html` | `js/98-imagem.js` | tela | Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html | — |
| 60 | `app/ferramentas/ai-studio/ferramentas/leitor-backup.html` | `js/98-leitor-backup.js` | tela | 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos | — |
| 61 | `app/ferramentas/ai-studio/ferramentas/markdown.html` | `js/98-markdown.js` | tela | Visualizador de Markdown — Visualizador de Markdown | — |
| 62 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/css/estilo.css` | css/app.css | estilo | — | — |
| 63 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html` | `js/98-navegador-sk.js` | tela | Navegador SK | manifest.json, icone.svg, estilo.css, 00-base.js |
| 64 | `app/ferramentas/ai-studio/index.html` | `js/98-ai-studio.js` | tela | AI Studio PC — Título | guia-maikon.js, jszip.min.js, segredos.js, pc-extras.js |
| 65 | `app/ferramentas/banco-neon.html` | `js/98-banco-neon.js` | tela | Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 | — |
| 66 | `app/ferramentas/calculadora-sentenca.html` | `js/98-calculadora-sentenca.js` | tela | Calculadora de Sentença — Modelo Geral (v25/11-A) — Auditoria Financeira — Calculadora de  | — |
| 67 | `app/ferramentas/colador.html` | `js/98-colador.js` | tela | Colador de Links — 🔗 Colador de Links | manifest.json |
| 68 | `app/ferramentas/colecionador.html` | `js/98-colecionador.js` | tela | Colecionador de Comandos | — |
| 69 | `app/ferramentas/comparador.html` | `js/98-comparador.js` | tela | Comparador de Versões — ⚖️ Comparador de Versões | — |
| 70 | `app/ferramentas/comunicacoes.html` | `js/98-comunicacoes.js` | tela | Comunicações Processuais — ⚖️ Comunicações Processuais | — |
| 71 | `app/ferramentas/conversor-indices.html` | `js/98-conversor-indices.js` | tela | Conversor de Índices — Conversor de índices | — |
| 72 | `app/ferramentas/datajud.html` | `js/98-datajud.js` | tela | Processos e Jurisprudência (CNJ) — Processos e jurisprudência | — |
| 73 | `app/ferramentas/desmontador-backup.html` | `js/98-desmontador-backup.js` | tela | Restaurador Universal — ♻️ Restaurador Universal v21/11-A | — |
| 74 | `app/ferramentas/desmontador-codigo.html` | `js/98-desmontador-codigo.js` | tela | Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar | ,  |
| 75 | `app/ferramentas/extrator-regras.html` | `js/98-extrator-regras.js` | tela | Extrator de Regras — 🧩 Extrator de Regras | jszip.min.js |
| 76 | `app/ferramentas/extrator.html` | `js/98-extrator.js` | tela | Extrator de Sites — 🛠️ Extrator de Sites | — |
| 77 | `app/ferramentas/gerenciador-chaves.html` | `js/98-gerenciador-chaves.js` | tela | Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 | — |
| 78 | `app/ferramentas/juntador.html` | `js/98-juntador.js` | tela | Juntador de Arquivos — 🧩 Juntador de Arquivos | — |
| 79 | `app/ferramentas/limpador.html` | `js/98-limpador.js` | tela | Limpador de Processos — Limpador de Processos | — |
| 80 | `app/ferramentas/montador-simples.html` | `js/98-montador-simples.js` | tela | Montador Simples (v25/11-B) — Montador simples | — |
| 81 | `app/ferramentas/montador.html` | `js/98-montador.js` | tela | Montador Universal — 🧩 Montador Universal | — |
| 82 | `app/ferramentas/navegador-sk/css/estilo.css` | css/app.css | estilo | — | — |
| 83 | `app/ferramentas/navegador-sk/index.html` | `js/98-navegador-sk.js` | tela | Navegador SK | manifest.json, icone.svg, estilo.css, 00-base.js |
| 84 | `app/ferramentas/organizador-codigos.html` | `js/98-organizador-codigos.js` | tela | Organizador de Códigos — 🗂 Organizador de Códigos | — |
| 85 | `app/ferramentas/organizador.html` | `js/98-organizador.js` | tela | Organizador de Documentos — 📑 Organizador de Documentos | — |
| 86 | `app/ferramentas/perito.html` | `js/98-perito.js` | tela | Perito de Metadados — Perito de Metadados | — |
| 87 | `app/ferramentas/raio-x-zip.html` | `js/98-raio-x-zip.js` | tela | Raio-X de ZIP — 🩻 Raio-X de ZIP | — |
| 88 | `app/ferramentas/testar-ia.html` | `js/98-testar-ia.js` | tela | Testar chave de IA — 🔌 Testar chave de IA | — |
| 89 | `app/ferramentas/transcrever.html` | `js/98-transcrever.js` | tela | Transcrever Áudio — 🎙 Transcrever Áudio | — |
| 90 | `app/ferramentas/verificador-citacoes.html` | `js/98-verificador-citacoes.js` | tela | Verificador de Citações | — |
| 91 | `app/ferramentas/versao-netlify.html` | `js/98-versao-netlify.js` | tela | Minha versão no Netlify | — |
| 92 | `app/css/app.css` | css/app.css | estilo | 23/11: SEM "ESTICAR IGUAL CHICLETE" — o Android estica a tela quando passa da ponta (e às  | — |
| 93 | `app/index.html` | `js/98-app.js` | tela | SK Jurídico HTML | manifest.json, icon-192.png, app.css, jszip.min.js |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "Navegador SK" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-base.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/00-base.js`, 39 linhas)

```text
Crie js/10-base.js. Ele faz: Navegador SK — 00-base.js: peças comuns.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-busca.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/10-busca.js`, 69 linhas)

```text
Crie js/15-busca.js. Ele faz: Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do navegador). No navegador: tenta direto e depois a CASCATA de proxies grátis (a mesma do extrator do Gemini, que funciona): AllOrigins → corsproxy.io → CodeTabs → AllOrigins (cru). Último recurso: leitor r.jina.ai (só o texto).
No app original ele tinha estas funções/partes: comTempo, pareceHtml, lerTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-traducao.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/20-traducao.js`, 47 linhas)

```text
Crie js/20-traducao.js. Ele faz: Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), mantendo a página.
No app original ele tinha estas funções/partes: tradTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-leitura.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/30-leitura.js`, 35 linhas)

```text
Crie js/25-leitura.js. Ele faz: Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura).
No app original ele tinha estas funções/partes: limpa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-pagina.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/40-pagina.js`, 120 linhas)

```text
Crie js/30-pagina.js. Ele faz: Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitura), com tradução.
No app original ele tinha estas funções/partes: modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-guardar.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/50-guardar.js`, 78 linhas)

```text
Crie js/35-guardar.js. Ele faz: Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮.
No app original ele tinha estas funções/partes: favs, pintarFavs, textoAtual, titulo, precisa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-inicio.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/90-inicio.js`, 22 linhas)

```text
Crie js/40-inicio.js. Ele faz: Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada).
No app original ele tinha estas funções/partes: pintarModo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-guia-maikon.js` (era `app/ferramentas/ai-studio/js/lib/guia-maikon.js`, 118 linhas)

```text
Crie js/45-guia-maikon.js. Ele faz: 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A IA de cada app lê isto sozinha: assim ela já sabe o que ele tem, para que serve cada coisa, e quando é melhor mandar para outra ferramenta ou "levar para o Claude". Para atualizar: troque este arquivo nos apps (o Claude manda a versão nova junto).
No app original ele tinha estas funções/partes: resumoParaClaude, esconder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-pc-extras.js` (era `app/ferramentas/ai-studio/js/pc-extras.js`, 329 linhas)

```text
Crie js/50-pc-extras.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr, registrar, tabelaDesempenho, vozNatural, limparTexto, pedacos, falarNatural, botaoCalar, vozBoaDoAparelho, ligarVoz.
Ele chamava estes endereços: http://127.0.0.1:7790/falar. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-segredos.js` (era `app/ferramentas/ai-studio/lib/segredos.js`, 47 linhas)

```text
Crie js/55-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/60-base.js` (era `app/ferramentas/navegador-sk/js/00-base.js`, 39 linhas)

```text
Crie js/60-base.js. Ele faz: Navegador SK — 00-base.js: peças comuns.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 12 — `js/65-busca.js` (era `app/ferramentas/navegador-sk/js/10-busca.js`, 69 linhas)

```text
Crie js/65-busca.js. Ele faz: Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do navegador). No navegador: tenta direto e depois a CASCATA de proxies grátis (a mesma do extrator do Gemini, que funciona): AllOrigins → corsproxy.io → CodeTabs → AllOrigins (cru). Último recurso: leitor r.jina.ai (só o texto).
No app original ele tinha estas funções/partes: comTempo, pareceHtml, lerTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 13 — `js/70-traducao.js` (era `app/ferramentas/navegador-sk/js/20-traducao.js`, 47 linhas)

```text
Crie js/70-traducao.js. Ele faz: Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), mantendo a página.
No app original ele tinha estas funções/partes: tradTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 14 — `js/75-leitura.js` (era `app/ferramentas/navegador-sk/js/30-leitura.js`, 35 linhas)

```text
Crie js/75-leitura.js. Ele faz: Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura).
No app original ele tinha estas funções/partes: limpa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 15 — `js/80-pagina.js` (era `app/ferramentas/navegador-sk/js/40-pagina.js`, 120 linhas)

```text
Crie js/80-pagina.js. Ele faz: Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitura), com tradução.
No app original ele tinha estas funções/partes: modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 16 — `js/85-guardar.js` (era `app/ferramentas/navegador-sk/js/50-guardar.js`, 78 linhas)

```text
Crie js/85-guardar.js. Ele faz: Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮.
No app original ele tinha estas funções/partes: favs, pintarFavs, textoAtual, titulo, precisa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 17 — `js/90-inicio.js` (era `app/ferramentas/navegador-sk/js/90-inicio.js`, 22 linhas)

```text
Crie js/90-inicio.js. Ele faz: Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada).
No app original ele tinha estas funções/partes: pintarModo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 18 — `js/91-ia.js` (era `app/js/10-ia.js`, 250 linhas)

```text
Crie js/91-ia.js. Ele faz: Assistente Jurídico — 10-ia.js Fala com a IA. Principal: Google Gemini (chave grátis, AIza… ou AQ.…). Reserva: Groq (grátis, chave gsk_…) — se o Gemini der "limite", troca sozinho. O modelo antigo (gemini-1.5-flash) foi desligado pelo Google: era um dos.
No app original ele tinha estas funções/partes: cfg, salvar, sistemaBase, textoDeErro, gFetch, corpoGemini, gemini, groq, ollamaPedir, ollama, ollamaInfo, compat, claude, modelosOpenRouter, gerar, modelos.
Ele chamava estes endereços: /proxy/ia, https://corsproxy.io/?, https://api.anthropic.com/v1/messages, https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 19 — `js/92-online.js` (era `app/js/12-online.js`, 123 linhas)

```text
Crie js/92-online.js. Ele faz: SK Jurídico HTML — 12-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11) Com a nuvem ligada (Supabase com login OU o seu Neon), os documentos, modelos, ementas, conversas, regras e códigos ficam SÓ na nuvem — o aparelho (PWA/APK) não enche, e não existe mais "enviar e puxar": abriu em outro aparelho, está lá.
No app original ele tinha estas funções/partes: conta, ligado, neon, conn, limpaCache, nLista, nPega, nGrava, linhaDe, pendente, subirPendentes, liberar, subirOQueSoTemAqui, ocupa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 20 — `js/93-voz.js` (era `app/js/12-voz.js`, 167 linhas)

```text
Crie js/93-voz.js. Ele faz: Assistente Jurídico — 12-voz.js 🎤 Ditado (falar e virar texto) e 🔊 leitura em voz NATURAL. A voz é a do Gemini (gente de verdade, não robô) — usa a mesma chave grátis. Voz "de robô" do aparelho NUNCA é usada. No navegador Edge, as vozes.
No app original ele tinha estas funções/partes: noPC, cfg, audioFrancisco, francisco, limpar, pedacos, wav, audioGemini, parar, vozesNaturais, nat, falar, fim, ditar, botaoDitado.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 21 — `js/94-nuvem.js` (era `app/js/13-nuvem.js`, 393 linhas)

```text
Crie js/94-nuvem.js. Ele faz: SK Jurídico HTML — 13-nuvem.js · ☁️ NUVEM (Supabase) — 17/11 - O MESMO LOGIN e o MESMO Supabase do 💬 Meu Chat (entrou num, entrou no outro). - Tudo continua no aparelho (funciona sem internet); a nuvem COPIA e leva para o celular, o PC, outro aparelho.
No app original ele tinha estas funções/partes: MCK, lerMC, gravarMC, SQL_TABELAS, sqlCerto, temEmb, secreta, cfg, sessao, tipoNuvem, neonConn, ehNeon, logado, ligada, traduzir, auth, guardarSessao, token.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 22 — `js/95-entrada.js` (era `app/js/14-entrada.js`, 143 linhas)

```text
Crie js/95-entrada.js. Ele faz: SK Jurídico HTML — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11) Igual à Replit: abriu o app em qualquer aparelho (celular, PC, PWA, APK) → e-mail + senha → os seus processos aparecem. Ninguém cola endereço nenhum. 19/11: aparece sempre que você ainda não entrou (sem embutir nada): na 1ª vez.
No app original ele tinha estas funções/partes: conferirEmail, dentro, comConta, precisa, mostrar, msg, campos, recuperacao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 23 — `js/96-importar.js` (era `app/js/15-importar.js`, 60 linhas)

```text
Crie js/96-importar.js. Ele faz: Assistente Jurídico — 15-importar.js Lê arquivos: PDF, Word (.docx), TXT, MD, RTF, HTML. PDF e Word usam bibliotecas que vêm da internet só na 1ª vez. Foto/escaneado (precisa de OCR): use a ferramenta 🧹 Limpador.
No app original ele tinha estas funções/partes: pdf, docx, rtf, htmlParaTexto, lerArquivo, escolher.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 24 — `js/97-internet.js` (era `app/js/16-internet.js`, 51 linhas)

```text
Crie js/97-internet.js. Ele faz: Assistente Jurídico — 16-internet.js 🌐 Pesquisa na internet para QUALQUER IA (Ollama, Groq, Claude, OpenAI…). O Gemini pesquisa sozinho. As outras usam a SUA chave de busca (Serper, Tavily ou Brave, todas com uso grátis) e recebem os resultados junto.
No app original ele tinha estas funções/partes: cfg, buscar, lerLink, preparar.
Ele chamava estes endereços: https://google.serper.dev/search, https://api.tavily.com/search, https://api.search.brave.com/res/v1/web/search?count=8&country=BR&search_lang=pt-br&q=, https://r.jina.ai/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 25 — `js/98-banco.js` (era `app/js/17-banco.js`, 127 linhas)

```text
Crie js/98-banco.js. Ele faz: SK Jurídico HTML — 17-banco.js · 🗄 BANCO (23/11) — igual ao painel do Neon Abre por ⚙️ Config → ☁️ Nuvem → 🗄 Banco. Mostra, sem ir no site do Supabase: • 📐 o ESQUEMA: cada tabela, para que serve e as colunas; • 🔎 CONFERIR: quais tabelas existem e quais faltam, e quantas linhas cada uma tem;.
No app original ele tinha estas funções/partes: data, tabelas, linkSql, abrir, conferir, verLinhas, verConteudo, perguntar, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 26 — `js/98-texto.js` (era `app/js/18-texto.js`, 77 linhas)

```text
Crie js/98-texto.js. Ele faz: Assistente Jurídico — 18-texto.js Transforma o texto que a IA devolve (com ##, **negrito**, listas) em texto formatado de verdade — para mostrar na tela e para o Editor/Word.
No app original ele tinha estas funções/partes: inline, mdParaHtml, cel, htmlParaTexto, limparHtml, andar, textoParaHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 27 — `js/98-processar.js` (era `app/js/20-processar.js`, 139 linhas)

```text
Crie js/98-processar.js. Ele faz: Assistente Jurídico — 20-processar.js ⚡ Processar: cole/abra o texto do processo → escolha o que fazer → resultado formatado → Editor, Word, ouvir, salvar ou conversar sobre ele. As ações vieram do "Assistente Jurídico Pro" antigo (mesmos pedidos).
No app original ele tinha estas funções/partes: montar, pintarAcoes, conta, receber, executar, andamento, podar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 28 — `js/98-motor.js` (era `app/js/21-motor.js`, 67 linhas)

```text
Crie js/98-motor.js. Ele faz: SK Jurídico HTML — 21-motor.js · ⚙️ O MOTOR DO SEU JURÍDICO (17/11) Os textos abaixo vieram PALAVRA POR PALAVRA do servidor do SK Jurídico 1.7.x (server/routes/ai.ts: SYSTEM_PROMPT_BASE, ACTION_PROMPTS e os níveis de esforço). Agora rodam aqui no aparelho, sem servidor: o texto vai direto para a IA que você escolheu.
No app original ele tinha estas funções/partes: montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 29 — `js/98-drive.js` (era `app/js/22-drive.js`, 87 linhas)

```text
Crie js/98-drive.js. Ele faz: Assistente Jurídico — 22-drive.js ☁️ GOOGLE DRIVE DIRETO: manda e busca arquivos na SUA conta do Drive, numa pasta "Assistente Jurídico", sem precisar do app do Drive. Precisa de um "ID do cliente" (Client ID) do Google — é de graça, faz uma.
No app original ele tinha estas funções/partes: cfg, salvar, configurado, conectar, api, pasta, enviar, listar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 30 — `js/98-regras.js` (era `app/js/25-regras.js`, 126 linhas)

```text
Crie js/98-regras.js. Ele faz: Assistente Jurídico — 25-regras.js 📜 O "cérebro" do seu escritório, que cresce com o tempo, SEM mexer no código: - Regras: como a IA deve escrever e processar (cole quantas quiser; liga/desliga). - Memória: o que a IA deve saber (dados do escritório, preferências, casos).
No app original ele tinha estas funções/partes: adicionarPacote, tirarRepetidas, carregar, paraIA, montar, exportar, pintar, clique.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 31 — `js/98-editor.js` (era `app/js/30-editor.js`, 133 linhas)

```text
Crie js/98-editor.js. Ele faz: Assistente Jurídico — 30-editor.js ✏️ Editor com formatação de verdade (folha A4, padrão ABNT): negrito, itálico, sublinhado, títulos, citação recuada, alinhamento, recuo da 1ª linha, listas, fonte e tamanho. Baixa em Word (.docx) de verdade.
No app original ele tinha estas funções/partes: montar, voltarSelecao, estilizar, marcarMudou, html, texto, nomeArquivo, paginaHtml, abrir, salvar, iaNaSelecao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 32 — `js/98-docx.js` (era `app/js/35-docx.js`, 196 linhas)

```text
Crie js/98-docx.js. Ele faz: Assistente Jurídico — 35-docx.js ⬇ Word de VERDADE (.docx), feito aqui no aparelho, sem internet. Folha A4, margens ABNT (3/3/2/2 cm), Times 12, espaçamento 1,5, recuo de 2,5 cm na 1ª linha, citação recuada 4 cm em 10 pt,.
No app original ele tinha estas funções/partes: tamanhoMeioPonto, run, runs, paragrafo, alinhamento, corpo, bloco, filhos, despeja, timbrados, gerarComModelo, gerar, parTimbre, escolher, baixar, importarModelo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 33 — `js/98-conversa.js` (era `app/js/40-conversa.js`, 128 linhas)

```text
Crie js/98-conversa.js. Ele faz: Assistente Jurídico — 40-conversa.js 💬 Conversa com a IA sobre o caso — por texto ou por VOZ. 📎 Contexto: o documento do Editor, o texto do Processar ou um arquivo. 🔁 Modo voz: você fala → a IA responde em voz natural → escuta de novo.
No app original ele tinha estas funções/partes: nova, montar, definirContexto, pintarContexto, listar, pintar, guardar, enviar, escutar, alternarModoVoz, pintarModo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 34 — `js/98-documentos.js` (era `app/js/50-documentos.js`, 81 linhas)

```text
Crie js/98-documentos.js. Ele faz: Assistente Jurídico — 50-documentos.js 📁 Documentos salvos no aparelho + 🕐 histórico do que a IA fez. Abrir no Editor, baixar em Word, mandar ao Drive, duplicar, apagar. 💾 Backup de tudo num arquivo só (e restaurar em outro aparelho).
No app original ele tinha estas funções/partes: nomeArq, montar, casa, pintar, item, acao, backup, restaurar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 35 — `js/98-biblioteca.js` (era `app/js/55-biblioteca.js`, 87 linhas)

```text
Crie js/98-biblioteca.js. Ele faz: Assistente Jurídico — 55-biblioteca.js 📐 Modelos (peças prontas com [CAMPOS]) e 📚 Ementas (jurisprudência que VOCÊ guarda — a IA só usa as que você marcar; nada inventado). 🪄 Preencher modelo com o caso: a IA completa os [CAMPOS] com o texto do ⚡ Processar.
No app original ele tinha estas funções/partes: montar, pintarModelos, pintarEmentas, acao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 36 — `js/98-restaurar.js` (era `app/js/56-restaurar.js`, 55 linhas)

```text
Crie js/98-restaurar.js. Ele faz: SK Jurídico HTML — 56-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11) Escolha QUALQUER arquivo dos seus apps (backup do SK Jurídico, do Meu Chat, o ⬇ backup do 🗄 Banco/Neon, o banco antigo do SK Jurídico 1.7 da Replit…). Ele RECONHECE sozinho o formato, mostra o que achou e traz para o lugar certo. Sempre JUNTA (não apaga nada do que já está aqui).
No app original ele tinha estas funções/partes: lerArquivo, janela, abrirArquivo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 37 — `js/98-codigos.js` (era `app/js/60-codigos.js`, 135 linhas)

```text
Crie js/98-codigos.js. Ele faz: Assistente Jurídico — 60-codigos.js 🧪 MEUS CÓDIGOS: playground que GUARDA. Para os seus códigos jurídicos (calculadoras, modelos em HTML, ferramentas antigas…). Cole ou importe (vários de uma vez, inclusive .zip), rode ao vivo.
No app original ele tinha estas funções/partes: humano, tipoDe, chaveDe, jaTem, tirarRepetidos, ant, playground, montar, guarda, carregar, pintar, abrir, modo, rodar, fechar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 38 — `js/98-ferramentas.js` (era `app/js/70-ferramentas.js`, 141 linhas)

```text
Crie js/98-ferramentas.js. Ele faz: Assistente Jurídico — 70-ferramentas.js 🧰 As ferramentas que já funcionam, cada uma no seu arquivo (ferramentas/), abertas aqui dentro. Ficam "vivas": trocar de aba não apaga o que estava sendo feito nelas.
No app original ele tinha estas funções/partes: montar, meus, abre, nuvem, lerTexto, pintarMeus, abrirMeu, passarChave, abrir, mandarAIStudio, enviar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 39 — `js/98-config.js` (era `app/js/80-config.js`, 315 linhas)

```text
Crie js/98-config.js. Ele faz: Assistente Jurídico — 80-config.js ⚙️ Chave da IA (Gemini grátis + Groq de reserva), voz, seus dados e regras do escritório (a IA segue sempre). Tudo fica só neste aparelho.
No app original ele tinha estas funções/partes: montar, pintarOutra, salvarO, pintarProv, salvarDr, preencherOl, olMsg, mostra, pega, rodarProg, msg, ensina, manda, espera, bindCp, pintarCat, guardarChave, linkBusca.
Ele chamava estes endereços: ollama/, ollama/faxina-termux.sh, ollama/faxina-pc.bat, ollama/arrumar-tudo-termux.sh, ollama/arrumar-tudo-pc.bat, ollama/consertar-ollama-termux.sh, ollama/consertar-ollama-pc.bat, kits/voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 40 — `js/98-conta-neon-embutida.js` (era `app/js/conta-neon-embutida.js`, 16 linhas)

```text
Crie js/98-conta-neon-embutida.js. Ele faz: 🐘 CONTA NO NEON EMBUTIDA (26/11) — igual à Replit: abriu em qualquer aparelho → e-mail + senha → tudo lá. O que vai aqui é o endereço do SEU banco Neon com um usuário LIMITADO ("sk_app"). Esse usuário NÃO lê nem apaga tabela nenhuma: ele só consegue chamar as funções sk_… (entrar, listar e gravar SÓ as coisas da conta que entrou com e-mail e senha). É público de propósito, como a chave "publishable".
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 41 — `js/98-janela-pc.js` (era `app/js/janela-pc.js`, 20 linhas)

```text
Crie js/98-janela-pc.js. Ele faz: 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara de celular → 📟 média → 🖥 tela cheia, e voltar. Só aparece no programa .exe.
No app original ele tinha estas funções/partes: ler, por, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 42 — `js/98-conta-neon.js` (era `app/js/lib/conta-neon.js`, 246 linhas)

```text
Crie js/98-conta-neon.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ativa, conn, sessao, guardarSessao, traduzir, sk_, chamar, token, lista, pega, grava, trazerPrefs, mandarPrefs, b64, deB64, cadeado, trazerChaves, mandarChaves.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 43 — `js/98-nuvem-neon.js` (era `app/js/lib/nuvem-neon.js`, 75 linhas)

```text
Crie js/98-nuvem-neon.js. Ele faz: 🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML. Você cola o endereço do banco (a "connection string" postgresql://…) e pronto: o app cria a tabela SOZINHO (não precisa rodar nada em inglês no site do Neon). ⚠ Esse endereço tem a SENHA do banco: fica só no seu aparelho (como uma chave de IA),.
No app original ele tinha estas funções/partes: traduzir, preparar, upsert, listar, conv, consulta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 44 — `js/98-playground-replit.js` (era `app/js/lib/playground-replit.js`, 198 linhas)

```text
Crie js/98-playground-replit.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ESC, App, completo, limparDoc, detectar, preJSX, docHTML, docReact, documento, doZip, pasta, junta, achar, abrir, aviso, guardarLocal, abas, info.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 45 — `js/98-reconhecer.js` (era `app/js/lib/reconhecer.js`, 126 linhas)

```text
Crie js/98-reconhecer.js. Ele faz: ♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Banco. Recebe QUALQUER coisa que veio dos seus apps e diz sozinho O QUE É e PARA ONDE VAI: - backup do Meu Chat (.json) · backup do SK Jurídico HTML / Assistente Jurídico (.json) - o "⬇ backup" do 🗄 Banco (todas as tabelas) ou o próprio banco lido direto (Neon).
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 46 — `js/98-segredos.js` (era `app/js/lib/segredos.js`, 47 linhas)

```text
Crie js/98-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 47 — `js/98-nuvem-embutida.js` (era `app/js/nuvem-embutida.js`, 11 linhas)

```text
Crie js/98-nuvem-embutida.js. Ele faz: ☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail.com, chave publishable) Estas duas informações são PÚBLICAS de propósito (todo site que usa Supabase tem elas dentro). Quem protege os seus dados é o LOGIN (e-mail e senha) e a regra "cada um vê o seu" da tabela. Com elas aqui dentro, em qualquer aparelho o app abre a tela de login: e-mail + senha e pronto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 48 — `js/98-tema.js` (era `app/js/tema.js`, 44 linhas)

```text
Crie js/98-tema.js. Ele faz: 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escuro (o de sempre) · Claro · Alto contraste (letra bem branca no preto) · Papel (sépia, cansa menos a vista). Cada app diz quais são as cores dele (window.TEMA_APP) e onde fica o botão 🎨. Fica guardado neste aparelho. Não muda nada do projeto, só as cores da tela.
No app original ele tinha estas funções/partes: ler, aplicar, menu, fora, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 49 — `js/98-voz-francisco.js` (era `app/kits/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 50 — `js/98-montar.js` (era `scripts/montar.mjs`, 12 linhas)

```text
Crie js/98-montar.js. Ele faz: npm run build → copia o app (pasta app/) para dist/, sem precisar instalar nada. Tira o que não deve ir para o ar (chaves, .env, kits de terminal) e confere se o index.html está lá.
No app original ele tinha estas funções/partes: contar.
O original usava as bibliotecas node:fs, node:path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 51 — `js/98-servir.js` (era `scripts/servir.mjs`, 9 linhas)

```text
Crie js/98-servir.js. Ele faz: npm start → abre a pasta dist num servidorzinho (http://127.0.0.1:5173).
O original usava as bibliotecas node:http, node:fs, node:path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 52 — `js/98-banco-neon.js` (era `app/ferramentas/ai-studio/ferramentas/banco-neon.html`, 579 linhas)

```text
Crie js/98-banco-neon.js. Ele faz: Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11.
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro, ver, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 53 — `js/98-chat-rapido.js` (era `app/ferramentas/ai-studio/ferramentas/chat-rapido.html`, 1104 linhas)

```text
Crie js/98-chat-rapido.js. Ele faz: Chat IA Pro — Saulo — Chat IA Pro.
No app original ele tinha estas funções/partes: detectProvider, getSysPrompt, applyPreset, saveSystemPrompt, initSysPanel, toggleFeedback, addFeedbackBar, saveFeedback, openDB, dbPut, dbGetAll, dbGet, dbDelete, boot, restoreUI, autoSave, scheduleSave, autoSaveDraft.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 54 — `js/98-desmontador-backup.js` (era `app/ferramentas/ai-studio/ferramentas/desmontador-backup.html`, 634 linhas)

```text
Crie js/98-desmontador-backup.js. Ele faz: Restaurador Universal — ♻️ Restaurador Universal v21/11-A.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 55 — `js/98-dividir-juntar.js` (era `app/ferramentas/ai-studio/ferramentas/dividir-juntar.html`, 1 linhas)

```text
Crie js/98-dividir-juntar.js. Ele faz: Mesa: Divisor-22.html + Juntador-2.html.
No app original ele tinha estas funções/partes: processarArquivo, processarZip, dividir, dividirEmSecoes, renderPartes, selecionarParte, mudarTab, atualizarVisual, baixarParte, baixarParteId, baixarTudo, baixarIndice, copiarParte, lerTexto, addLog, limparTudo, formatBytes, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 56 — `js/98-gerenciador-chaves.js` (era `app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html`, 198 linhas)

```text
Crie js/98-gerenciador-chaves.js. Ele faz: Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11.
No app original ele tinha estas funções/partes: aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar, testar, hoje, baixar.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 57 — `js/98-imagem.js` (era `app/ferramentas/ai-studio/ferramentas/imagem.html`, 1 linhas)

```text
Crie js/98-imagem.js. Ele faz: Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html.
No app original ele tinha estas funções/partes: fmt, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar, trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 58 — `js/98-leitor-backup.js` (era `app/ferramentas/ai-studio/ferramentas/leitor-backup.html`, 1262 linhas)

```text
Crie js/98-leitor-backup.js. Ele faz: 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 59 — `js/98-markdown.js` (era `app/ferramentas/ai-studio/ferramentas/markdown.html`, 778 linhas)

```text
Crie js/98-markdown.js. Ele faz: Visualizador de Markdown — Visualizador de Markdown.
No app original ele tinha estas funções/partes: loadFile, readFile, render, buildTOC, bindCodeCopies, copySection, copySectionMD, extractText, extractMarkdownSection, exportHTML, toggleSearch, clearSearch, doSearch, walkAndHighlight, searchKey, toggleTOC, escapeHTML, escapeAttr.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 60 — `js/98-navegador-sk.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html`, 70 linhas)

```text
Crie js/98-navegador-sk.js. Ele faz: Navegador SK.
Ele usa o que já foi criado em: js/10-base.js, js/15-busca.js, js/20-traducao.js, js/25-leitura.js, js/30-pagina.js, js/35-guardar.js, js/40-inicio.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 61 — `js/98-ai-studio.js` (era `app/ferramentas/ai-studio/index.html`, 1925 linhas)

```text
Crie js/98-ai-studio.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: est, uid, isMobile, escapeHtml, copyText, AMBIENTE, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon, load, aplicar.
Ele usa o que já foi criado em: js/45-guia-maikon.js, js/55-segredos.js, js/50-pc-extras.js (pelo APP).
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 62 — `js/98-banco-neon.js` (era `app/ferramentas/banco-neon.html`, 579 linhas)

```text
Crie js/98-banco-neon.js. Ele faz: Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11.
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro, ver, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 63 — `js/98-calculadora-sentenca.js` (era `app/ferramentas/calculadora-sentenca.html`, 1408 linhas)

```text
Crie js/98-calculadora-sentenca.js. Ele faz: Calculadora de Sentença — Modelo Geral (v25/11-A) — Auditoria Financeira — Calculadora de Sentença · Geral v25/11-A.
No app original ele tinha estas funções/partes: setClock, log, avisar, fmtBRL, fmtPct, fmtFator, toNum, parseDateBR, dateToYM, listMonths, ymToLabel, mesNome, numU, anoU, lerTabelaMeses, lerColunasPorMes, tipoTabela, buscarSerie.
Ele chamava estes endereços: https://api.bcb.gov.br/dados/serie/bcdata.sgs., /api/tjmg/fatores?startYear=. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 64 — `js/98-colador.js` (era `app/ferramentas/colador.html`, 797 linhas)

```text
Crie js/98-colador.js. Ele faz: Colador de Links — 🔗 Colador de Links.
No app original ele tinha estas funções/partes: uid, ler, gravar, nomeLista, nomeDe, pintar, fixar, tirar, mover, recarregar, pintarJanela, iniciar, montar, salvar, daLista, contar, pintarListas, caixaDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 65 — `js/98-colecionador.js` (era `app/ferramentas/colecionador.html`, 1672 linhas)

```text
Crie js/98-colecionador.js. Ele faz: Colecionador de Comandos.
No app original ele tinha estas funções/partes: req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, esc, semAcento, uid, toast, ler, salvar, copiar, adivinhar, desenharFiltros, desenhar, cartao, lembrete.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 66 — `js/98-comparador.js` (era `app/ferramentas/comparador.html`, 389 linhas)

```text
Crie js/98-comparador.js. Ele faz: Comparador de Versões — ⚖️ Comparador de Versões.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 67 — `js/98-comunicacoes.js` (era `app/ferramentas/comunicacoes.html`, 362 linhas)

```text
Crie js/98-comunicacoes.js. Ele faz: Comunicações Processuais — ⚖️ Comunicações Processuais.
No app original ele tinha estas funções/partes: esc, PAI, carregarDados, iso, periodo, limpar, fData, parse, paraData, sessao, soDig, lerClientes, cols, contaCli, clienteDo, aviso, blocoRobo, chave.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 68 — `js/98-conversor-indices.js` (era `app/ferramentas/conversor-indices.html`, 293 linhas)

```text
Crie js/98-conversor-indices.js. Ele faz: Conversor de Índices — Conversor de índices.
No app original ele tinha estas funções/partes: num, ano, mesDe, chave, fmtMes, ler, pos, lerColunasPorMes, proxMes, tipoAuto, converter, saida, grafico, calcular, render, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 69 — `js/98-datajud.js` (era `app/ferramentas/datajud.html`, 165 linhas)

```text
Crie js/98-datajud.js. Ele faz: Processos e Jurisprudência (CNJ) — Processos e jurisprudência.
No app original ele tinha estas funções/partes: esc, ler, gravar, mascara, tribunal, chamar, dataBR, render, ultimaMov, consultar, lista.
Ele chamava estes endereços: https://api-publica.datajud.cnj.jus.br/api_publica_. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 70 — `js/98-desmontador-backup.js` (era `app/ferramentas/desmontador-backup.html`, 634 linhas)

```text
Crie js/98-desmontador-backup.js. Ele faz: Restaurador Universal — ♻️ Restaurador Universal v21/11-A.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 71 — `js/98-desmontador-codigo.js` (era `app/ferramentas/desmontador-codigo.html`, 356 linhas)

```text
Crie js/98-desmontador-codigo.js. Ele faz: Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar.
No app original ele tinha estas funções/partes: esc, texto, frasesJS, pulaTexto, fecha, usaNome, analisar, abrirArquivos, pintarLista, cam, escolherCodigo, renderVista, guardarPasso, mudou, elAtual, lerValores, elDoCaminho, descreve.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 72 — `js/98-extrator-regras.js` (era `app/ferramentas/extrator-regras.html`, 205 linhas)

```text
Crie js/98-extrator-regras.js. Ele faz: Extrator de Regras — 🧩 Extrator de Regras.
No app original ele tinha estas funções/partes: nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm, processar, visiveis, pintar, pega, resumir, levar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 73 — `js/98-extrator.js` (era `app/ferramentas/extrator.html`, 265 linhas)

```text
Crie js/98-extrator.js. Ele faz: Extrator de Sites — 🛠️ Extrator de Sites.
No app original ele tinha estas funções/partes: esc, LEITOR, hist, salvarHist, renderHist, status, buscar, absoluto, analisar, addRec, extrair, realce, conteudoAba, mostrar, copiar, baixar, nomeBase, CRC.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 74 — `js/98-gerenciador-chaves.js` (era `app/ferramentas/gerenciador-chaves.html`, 198 linhas)

```text
Crie js/98-gerenciador-chaves.js. Ele faz: Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11.
No app original ele tinha estas funções/partes: aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar, testar, hoje, baixar.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 75 — `js/98-juntador.js` (era `app/ferramentas/juntador.html`, 437 linhas)

```text
Crie js/98-juntador.js. Ele faz: Juntador de Arquivos — 🧩 Juntador de Arquivos.
No app original ele tinha estas funções/partes: esc, uid, toast, ext, lang, isTexto, bytesFmt, linhas, decode, pareceBinario, b64, unb64, inflate, lerZip, CRC, crc32, escreverZip, textoDocx.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 76 — `js/98-limpador.js` (era `app/ferramentas/limpador.html`, 778 linhas)

```text
Crie js/98-limpador.js. Ele faz: Limpador de Processos — Limpador de Processos.
No app original ele tinha estas funções/partes: esc, fmt, linhasDaPagina, lerPdf, lerTxt, progresso, adicionar, regrasAtivas, minhasRegras, normLinha, acharRepetidas, limparPagina, indexarPecas, montarPecas, textoIndice, paginaFora, processar, montarRegras.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 77 — `js/98-montador-simples.js` (era `app/ferramentas/montador-simples.html`, 385 linhas)

```text
Crie js/98-montador-simples.js. Ele faz: Montador Simples (v25/11-B) — Montador simples.
No app original ele tinha estas funções/partes: esc, lerPref, gravarPref, mesNome, num, anoU, consertarLetras, separador, colunas, csv, cel, tabelaHtml, lerColunasPorMes, tira, tipoData, achar, plano, mostrarPecas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 78 — `js/98-montador.js` (era `app/ferramentas/montador.html`, 1011 linhas)

```text
Crie js/98-montador.js. Ele faz: Montador Universal — 🧩 Montador Universal.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 79 — `js/98-navegador-sk.js` (era `app/ferramentas/navegador-sk/index.html`, 70 linhas)

```text
Crie js/98-navegador-sk.js. Ele faz: Navegador SK.
Ele usa o que já foi criado em: js/60-base.js, js/65-busca.js, js/70-traducao.js, js/75-leitura.js, js/80-pagina.js, js/85-guardar.js, js/90-inicio.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 80 — `js/98-organizador-codigos.js` (era `app/ferramentas/organizador-codigos.html`, 255 linhas)

```text
Crie js/98-organizador-codigos.js. Ele faz: Organizador de Códigos — 🗂 Organizador de Códigos.
No app original ele tinha estas funções/partes: fmtB, esc, u16, bytes, indice, dadosDe, texto, tipoDe, tituloDe, funcoesDe, fnv, assinatura, parecido, adicionar, lerZip, analisar, raiz, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 81 — `js/98-organizador.js` (era `app/ferramentas/organizador.html`, 558 linhas)

```text
Crie js/98-organizador.js. Ele faz: Organizador de Documentos — 📑 Organizador de Documentos.
No app original ele tinha estas funções/partes: esc, tipoDe, compDe, numDe, moedaPorData, lerPdf, organizar, deTexto, moldeDe, bate, aplicar, camposUsados, status, tudo, renderLinhas, escolherRegra, renderRegras, fmtComp.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 82 — `js/98-perito.js` (era `app/ferramentas/perito.html`, 1142 linhas)

```text
Crie js/98-perito.js. Ele faz: Perito de Metadados — Perito de Metadados.
No app original ele tinha estas funções/partes: EMBUTIDO, esc, latin1, deLatin1, juntar, utf8, decTexto, tamanhoTxt, sha256js, sha256, inflar, inflarZlib, mkData, dataPdf, dataExif, dataIso, difTxt, num.
Ele chamava estes endereços: https://nominatim.openstreetmap.org/search?format=json&limit=1&countrycodes=br&q=. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 83 — `js/98-raio-x-zip.js` (era `app/ferramentas/raio-x-zip.html`, 201 linhas)

```text
Crie js/98-raio-x-zip.js. Ele faz: Raio-X de ZIP — 🩻 Raio-X de ZIP.
No app original ele tinha estas funções/partes: fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar, raioX, status, visitar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 84 — `js/98-testar-ia.js` (era `app/ferramentas/testar-ia.html`, 118 linhas)

```text
Crie js/98-testar-ia.js. Ele faz: Testar chave de IA — 🔌 Testar chave de IA.
No app original ele tinha estas funções/partes: prov, pintarProv, passo, motivo, chamar.
Ele chamava estes endereços: /proxy/ia, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 85 — `js/98-transcrever.js` (era `app/ferramentas/transcrever.html`, 195 linhas)

```text
Crie js/98-transcrever.js. Ele faz: Transcrever Áudio — 🎙 Transcrever Áudio.
No app original ele tinha estas funções/partes: chavesDoApp, lerLocal, gravarLocal, chave, pintarChave, tamanho, relogio, sha256, duracao, tipoDe, pintar, transcrever, groq, gemini, texto, baixar.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 86 — `js/98-verificador-citacoes.js` (era `app/ferramentas/verificador-citacoes.html`, 256 linhas)

```text
Crie js/98-verificador-citacoes.js. Ele faz: Verificador de Citações.
No app original ele tinha estas funções/partes: esc, linksPara, numeroEstranho, cnjConfere, verificar, add, temLinkPerto, pintar, aviso, carregarScript, tenta, lerDocx, lerPdf, rodar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 87 — `js/98-versao-netlify.js` (era `app/ferramentas/versao-netlify.html`, 54 linhas)

```text
Crie js/98-versao-netlify.js. Ele faz: Minha versão no Netlify.
No app original ele tinha estas funções/partes: ler, gravar, arrumar, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 88 — `js/98-app.js` (era `app/index.html`, 89 linhas)

```text
Crie js/98-app.js. Ele faz: SK Jurídico HTML.
Ele usa o que já foi criado em: js/91-ia.js, js/98-segredos.js, js/98-nuvem-embutida.js, js/98-nuvem-neon.js, js/98-conta-neon-embutida.js, js/98-conta-neon.js, js/98-reconhecer.js, js/92-online.js, js/94-nuvem.js, js/95-entrada.js, js/98-banco.js, js/93-voz.js, js/97-internet.js, js/98-drive.js, js/96-importar.js, js/98-texto.js, js/98-regras.js, js/98-motor.js, js/98-processar.js, js/98-editor.js, js/98-docx.js, js/98-conversa.js, js/98-documentos.js, js/98-biblioteca.js, js/98-restaurar.js, js/98-playground-replit.js, js/98-codigos.js, js/98-ferramentas.js, js/98-config.js, js/98-tema.js, js/98-janela-pc.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 89 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-base.js, js/15-busca.js, js/20-traducao.js, js/25-leitura.js, js/30-pagina.js, js/35-guardar.js, js/40-inicio.js, js/45-guia-maikon.js, js/50-pc-extras.js, js/55-segredos.js, js/60-base.js, js/65-busca.js, js/70-traducao.js, js/75-leitura.js, js/80-pagina.js, js/85-guardar.js, js/90-inicio.js, js/91-ia.js, js/92-online.js, js/93-voz.js, js/94-nuvem.js, js/95-entrada.js, js/96-importar.js, js/97-internet.js, js/98-banco.js, js/98-texto.js, js/98-processar.js, js/98-motor.js, js/98-drive.js, js/98-regras.js, js/98-editor.js, js/98-docx.js, js/98-conversa.js, js/98-documentos.js, js/98-biblioteca.js, js/98-restaurar.js, js/98-codigos.js, js/98-ferramentas.js, js/98-config.js, js/98-conta-neon-embutida.js, js/98-janela-pc.js, js/98-conta-neon.js, js/98-nuvem-neon.js, js/98-playground-replit.js, js/98-reconhecer.js, js/98-segredos.js, js/98-nuvem-embutida.js, js/98-tema.js, js/98-voz-francisco.js, js/98-montar.js, js/98-servir.js, js/98-banco-neon.js, js/98-chat-rapido.js, js/98-desmontador-backup.js, js/98-dividir-juntar.js, js/98-gerenciador-chaves.js, js/98-imagem.js, js/98-leitor-backup.js, js/98-markdown.js, js/98-navegador-sk.js, js/98-ai-studio.js, js/98-banco-neon.js, js/98-calculadora-sentenca.js, js/98-colador.js, js/98-colecionador.js, js/98-comparador.js, js/98-comunicacoes.js, js/98-conversor-indices.js, js/98-datajud.js, js/98-desmontador-backup.js, js/98-desmontador-codigo.js, js/98-extrator-regras.js, js/98-extrator.js, js/98-gerenciador-chaves.js, js/98-juntador.js, js/98-limpador.js, js/98-montador-simples.js, js/98-montador.js, js/98-navegador-sk.js, js/98-organizador-codigos.js, js/98-organizador.js, js/98-perito.js, js/98-raio-x-zip.js, js/98-testar-ia.js, js/98-transcrever.js, js/98-verificador-citacoes.js, js/98-versao-netlify.js, js/98-app.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
