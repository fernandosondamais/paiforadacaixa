# Publicacao - Pai Fora da Caixa

Responsavel tecnico sugerido: Fernando Valetim.

## Conteudo do pacote

Este pacote e um site estatico pronto para subir em qualquer hospedagem comum.

Revisao de conteudo: 12/08/2026, com base no canal `@oficialpaiforadacaixa` e no feed RSS publico do YouTube.

Arquivos principais:

- `index.html`: pagina principal. Sem este arquivo o Render fica Live, mas responde 404.
- `styles.css`: identidade visual e responsividade.
- `script.js`: interacoes do blog, modais, menu mobile e formularios locais.
- `assets/`: imagens, thumbnails do canal e biblioteca local de icones.
- `.htaccess`: configuracao opcional para hospedagem Apache/cPanel.

## Tipo de servico no Render

Manter **Static Site**. Nao migrar para Web Service.

Este projeto nao tem Node, PHP, Python nem banco de dados. Web Service so faria sentido se no futuro houver captura real de emails, login ou API.

No painel do Render:

- Tipo: Static Site
- Branch: `main`
- Build Command: deixar vazio
- Publish Directory: `.` (raiz do repositorio)

## Como publicar

1. Garantir na raiz do repositorio:
   - `index.html`
   - `styles.css`
   - `script.js`
   - pasta `assets` (com `assets/icons` e as imagens)
2. Enviar o commit para o GitHub. O Render redeploya sozinho.
3. Acessar `https://paiforadacaixa.onrender.com` e testar:
   - menu desktop e mobile;
   - filtros do blog;
   - abertura de posts;
   - abertura de videos;
   - responsividade em celular.

Se for publicar em cPanel/Apache: descompactar o `.zip` e enviar o conteudo para `public_html` ou `www`, mantendo a pasta `assets` no mesmo nivel de `index.html`.

## Requisitos

- Nao precisa de banco de dados.
- Nao precisa de Node, PHP ou backend para funcionar.
- O site usa HTML, CSS e JavaScript puro.
- As imagens, icones e fontes principais estao no proprio pacote ou usam fontes nativas do sistema.

## Observacoes importantes

- Os formularios atuais sao demonstrativos: newsletter e ideias ficam salvas apenas no navegador do visitante.
- Para capturar emails ou ideias de verdade, sera necessario conectar um backend, CRM, planilha, WordPress ou ferramenta de email marketing.
- Os videos abrem via embed do YouTube (`youtube-nocookie.com`), entao dependem do YouTube estar acessivel.
- O arquivo `.htaccess` reforca cabecalhos de seguranca em hospedagem Apache/cPanel. No Render Static Site ele nao e aplicado.
- O arquivo `design-qa.md` nao e necessario para publicar; ele serve apenas como registro de qualidade da etapa de design.
