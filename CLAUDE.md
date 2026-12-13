# linkthree

Página link-in-bio estática de Fabiano Barcellos Filho, publicada em links.fabianofilho.com (domínio no arquivo CNAME).
Um único index.html, sem build e sem dependências.

## Estado e turno da noite
- Estado: ler TODO.md (EM PROGRESSO, depois PROXIMOS PASSOS NA ORDEM) e BACKLOG.md na raiz antes de agir. A /stop atualiza o TODO.md.
- Turno da noite (/night-review): branch noite/AAAA-MM-DD, relatório NOITE-AAAA-MM-DD.md na raiz, só commit local.
- Push de branch própria e PR em rascunho, quando o Fabiano pediu o trabalho: ok. Push na main, merge, deploy, publicação e envio externo: só com ok explícito dele (no turno da noite, nada disso).
- Segredo, .env e dado de paciente nunca entram em TODO, BACKLOG, CLAUDE.md ou relatório.

## Comandos
- Visualizar: abrir index.html no navegador, ou `python3 -m http.server 8000` na raiz (sugestão, não rodei).

## Estrutura
- index.html: página única (HTML, CSS e JS inline, ícones SVG inline, paleta preto e branco).
- CNAME: links.fabianofilho.com.

## Decisões
- Paleta preto e branco minimalista, avatar por URL direta do GitHub, ícones como SVG inline (sem Font Awesome, sem emojis), acentuação correta em todo o texto (fonte: git log).
- Host do deploy não confirmado; o CNAME sugere GitHub Pages, então push ou merge na main provavelmente publica sozinho (inferido, não verificado).
