# SK Jurídico LEVE — projeto JS (01/12-C)

Versão enxuta: sem as cópias de chat e de terminal (Meu Chat, Laboratório, Banco + Chat IA, Caça-Bug e Estúdio ficaram de fora — continuam na versão completa e nos programas separados). O chat é o ⚡ AI Studio, e ele também é o único terminal (⌨️: no PC liga no computador, no celular no Termux).

É o mesmo jurídico de sempre, só que montado como os projetos da Replit:

- `app/` → o jurídico (os mesmos arquivos da versão HTML).
- `npm run build` → cria a pasta `dist/` (é ela que vai para o ar e para o APK). Não precisa instalar nada.
- `npm start` → abre a `dist` em http://127.0.0.1:5173.

## Publicar como página
No GitHub: **Settings → Pages → Source: GitHub Actions**. Depois **Actions → "Publicar como página" → Run workflow**.

## Gerar o APK
No GitHub: **Actions → "Gerar APK (Android)" → Run workflow**. Quando ficar verde, o APK está em **Artifacts** (SK-Juridico-APK).

## Netlify
Já vem o `netlify.toml` (comando `npm run build`, pasta `dist`).

Nenhuma chave vai junto: as chaves ficam só no seu aparelho.
