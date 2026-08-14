# Publicacao - Pai Fora da Caixa

Responsavel tecnico sugerido: Fernando Valetim.

## Conteudo do pacote

Este pacote e um site estatico pronto para subir em qualquer hospedagem comum.

Revisao de conteudo: 12/08/2026, com base no canal `@oficialpaiforadacaixa` e no feed RSS publico do YouTube.

Arquivos principais:

- `index.html`: pagina principal.
- `styles.css`: identidade visual e responsividade.
- `script.js`: interacoes do blog, modais, menu mobile e formularios locais.
- `assets/`: imagens, thumbnails do canal e biblioteca local de icones.
- `.htaccess`: configuracao opcional para hospedagem Apache/cPanel.

## Como publicar

1. Descompactar o arquivo `.zip`.
2. Enviar todo o conteudo da pasta para a raiz do dominio, normalmente `public_html`, `www` ou pasta equivalente.
3. Manter a pasta `assets` no mesmo nivel de `index.html`.
4. Acessar o dominio e testar:
   - menu desktop e mobile;
   - filtros do blog;
   - abertura de posts;
   - abertura de videos;
   - responsividade em celular.

## Requisitos

- Nao precisa de banco de dados.
- Nao precisa de Node, PHP ou backend para funcionar.
- O site usa HTML, CSS e JavaScript puro.
- As imagens, icones e fontes principais estao no proprio pacote ou usam fontes nativas do sistema.

## Observacoes importantes

- Os formularios atuais sao demonstrativos: newsletter e ideias ficam salvas apenas no navegador do visitante.
- Para capturar emails ou ideias de verdade, sera necessario conectar um backend, CRM, planilha, WordPress ou ferramenta de email marketing.
- Os videos abrem via embed do YouTube, entao dependem do YouTube estar acessivel.
- O arquivo `design-qa.md` nao e necessario para publicar; ele serve apenas como registro de qualidade da etapa de design.
