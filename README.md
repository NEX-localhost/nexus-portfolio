# NEXUS — Portfólio

Site estático feito com HTML, CSS e JavaScript puro.

## Como visualizar

1. Extraia a pasta `nexus-portfolio`.
2. Abra `index.html` no navegador.
3. Para editar o conteúdo, use um editor de código como VS Code.

Não há dependências de build ou instalação. A fonte DM Sans é carregada do Google Fonts; caso esteja sem internet, o navegador usa fontes alternativas locais.

## Estrutura

- `index.html` — página inicial e seções do portfólio.
- `projeto-template.html` — modelo para criar uma página individual para cada projeto.
- `styles.css` — identidade visual, layout e responsividade.
- `script.js` — menu mobile, ano automático e animações de entrada.
- `assets/img/nexus-logo.png` — logo NEXUS recortada e preparada com fundo transparente.

## Personalizações importantes

- Em `index.html`, troque `seuemail@exemplo.com` pelo seu e-mail no link `mailto:` da seção de contato.
- Troque os títulos e categorias dos três cartões de projeto pelos seus trabalhos.
- Para adicionar um projeto, duplique `projeto-template.html`, renomeie o arquivo (por exemplo, `projeto-financeiro.html`) e substitua os textos e imagens.
- Coloque os prints na pasta `assets/` e use caminhos como `assets/nome-do-print.png`.
- Para conectar cada cartão à página correta, altere o `href="projeto-template.html"` no cartão correspondente.

## Paleta

As variáveis CSS no início de `styles.css` usam a paleta enviada:

`#050505`, `#242424`, `#474747`, `#696969`, `#8A8A8A`, `#ADADAD`, `#C9C9C9`, `#E6E6E6`.
