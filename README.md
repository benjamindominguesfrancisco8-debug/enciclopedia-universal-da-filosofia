# Enciclopédia Universal da Filosofia

Projeto estático em HTML, CSS e JavaScript. Não exige instalação de dependências nem build.

## Executar localmente
Abra `index.html` no navegador. Para testar como site, recomenda-se usar a extensão Live Server do VS Code ou executar um servidor local.

## Publicar gratuitamente no Cloudflare Pages
1. Crie um repositório no GitHub e envie todos os arquivos desta pasta.
2. No Cloudflare, acesse Workers & Pages > Create > Pages > Connect to Git.
3. Escolha o repositório.
4. Como o projeto é estático, deixe o comando de build vazio e use ` / ` como diretório de saída (ou a raiz do repositório, conforme a interface).
5. Publique e teste a URL fornecida.

## Estrutura
- `index.html`: página inicial
- `filosofo.html`: modelo de verbete individual
- `dados/filosofos.json`: catálogo de dados
- `assets/style.css`: identidade visual e responsividade
- `assets/app.js`: filtros, pesquisa e catálogo
- `assets/detail.js`: renderização dos verbetes

## Expandir o catálogo
Adicione objetos ao arquivo `dados/filosofos.json`, preservando os campos:
`slug`, `nome`, `datas`, `origem`, `tradicao`, `area`, `resumo`, `bio`, `ideias`, `obras`, `fontes`.

O `slug` deve ser único e seguro para URL. Inclua fontes verificáveis e não invente referências.

## Limitações desta versão
- O catálogo é uma amostra inicial, não uma lista exaustiva.
- O ranking semanal real ainda não foi implementado: exige armazenamento de eventos e uma API/serviço de dados.
- Não existe painel editorial ou sistema de login.
- As páginas são estáticas e não possuem contribuições públicas.
- Verifique todas as informações e referências antes de tratar os verbetes como conteúdo acadêmico revisado.

## Licença
Código original deste projeto disponibilizado para adaptação. Conteúdo factual e referências devem ser revisados; respeite os direitos autorais das obras e traduções citadas.
