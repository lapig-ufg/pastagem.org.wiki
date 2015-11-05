![](https://raw.githubusercontent.com/lapig-ufg/pastagem.org/master/src/images/cronograma.png)

### 1. Busca e Aquisição de Novos Dados Geográficos e Documentais:
Será realizado um novo processo de busca por dados atualizado em diversos portais provedores de dados, tais como: IBGE, MMA, ANA, periódicos CAPES, etc, com o intuito de encontrar dados relevantes para o assunto pastagem. Esses dados serão organizados e importados para a base de dados do porta.

### 2. Ferramenta de Análise de Séries Temporais:
A base de dados do Portal da Pastagem dispões de vários dados com séries temporais, tais como: focos de calor (2000-2013), índice de vegetação (2000-2013), precipitação (2000-2014), pastagem cultivada (1970-2006), entre outros. A ferramenta de Análises Históricas irá criar um efeito de animação para uma série temporal, apresentando todas as camadas que compõem a série em ordem cronológica, permitindo ao usuário visualizar e identificar padrões temporais online e em tempo-real.

### 3. Ferramenta de Camadas Geográficas:
Atualmente a ferramenta de navegação para consulta de dados geográficos não permite ao usuário buscar por dados utilizando palavras-chaves e não permite a pré-visualização de um dado, sem necessariamente carregá-lo no mapa interativo. Portanto será desenvolvida a Ferramenta de Camadas Geográficas, com as funcionalidades citadas anteriormente, com o intuito de substituir a ferramenta de navegação para consulta de dados geográficos e melhorar a interatividade do usuário com o Portal da Pastagem.

### 4. Ferramenta de Downloads de Dados Geográficos:
A ferramenta de download de dados geográficos não permite ao usuário adquirir mais de um dado geográficos utilizando apenas uma única requisição HTTP. Por exemplo, para adquirir os dados vetoriais “Limite do Arco do Desmatamento” e “Densidade de Focos de Calor – 2013”, o usuário precisa fazer duas requisições HTTP, uma para cada dado geográfico. Essa característica onera o Portal com requisições desnecessárias e dificulta a aquisição de dados por parte do usuário. Portanto será desenvolvido uma nova funcionalidade de download, baseado no mecanismo de “carrinho de compras” de sites de e-commerce, que permitirá aos usuários realizar o download de vários dados geográficos por meio de uma única requisição.

### 5. Ferramenta de Importação de Dados Geográficos Online:
Atualmente o processo de manutenção da base de dados geográficos depende de um especialista de T.I., responsável por executar rotinas de processamento diretamente no servidor. Para dinamizar esse processo será desenvolvida uma ferramenta de importação específica para dados geográficos. Essa ferramenta será executa diretamente em um navegador WEB, semelhante a ferramenta de importação de dados documentais, e permitirá que um usuário com treinamento básico seja capaz de inserir na base de dados, por exemplo, um shapefile, configurando seus metadados, sua projeção cartográfica e legenda.

### 6. Reestruturação de Conteúdo:
O texto da área de conteúdo “Apresentação” será modificado com intuito apresentar as novas perspectivas e alcance do Portal da Pastagem. Será criada uma nova área de conteúdo chamada “Parceiros”, com o intuito de apresentar as instituições que estão contribuindo direta e indiretamente no desenvolvimento do Portal. Serão desenvolvidas integrações com seguintes redes sociais: Facebook, Linkedin e Twitter. O termo de compromisso de utilização dos dados disponibilizados será reformulado de acordo com as necessidades do Portal.