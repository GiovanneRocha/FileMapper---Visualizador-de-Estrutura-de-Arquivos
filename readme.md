📂 FileMapper - Visualizador de Estrutura de Arquivos
Um mapeador de pastas simples, visual e leve que roda inteiramente no navegador. Visualize a estrutura dos seus diretórios locais como um fluxograma interativo.

📋 Sobre o Projeto
O FileMapper é uma ferramenta front-end desenvolvida para ler e renderizar visualmente a estrutura de pastas e arquivos de um diretório local. O foco do projeto é oferecer uma visualização em árvore (tree view) elegante e uma funcionalidade de busca rápida, sem a necessidade de enviar arquivos para um servidor (processamento 100% client-side).

✨ Funcionalidades
Upload de Diretório: Selecione uma pasta inteira do seu computador para mapear.

Visualização em Árvore: Exibição hierárquica com linhas conectoras estilo fluxograma (feitas puramente com CSS).

Busca em Tempo Real: Filtre arquivos ou pastas instantaneamente; a árvore expande automaticamente para mostrar o caminho do resultado.

Modo Escuro: Interface moderna com paleta de cores confortável para leitura (Dark Theme).

Privacidade: Nenhum arquivo é enviado para a nuvem. Tudo acontece na memória do seu navegador.

🚀 Tecnologias Utilizadas
HTML5: Uso da API webkitdirectory para leitura de pastas.

CSS3: Variáveis (:root), Flexbox e pseudo-elementos (::before, ::after) para desenhar as linhas da árvore.

JavaScript (Vanilla): Lógica recursiva para converter caminhos de arquivo (path/to/file) em objetos aninhados e manipulação do DOM.

📦 Como Usar
Não é necessária nenhuma instalação de dependências (npm, yarn, etc). O projeto é stand-alone.

Baixe o arquivo index.html.

Abra o arquivo no seu navegador de preferência (Chrome, Edge, Firefox, Brave).

Clique no botão "Selecionar Pasta".

Confirme a permissão de leitura do navegador.

Navegue pela estrutura ou use a barra de busca no topo para encontrar arquivos específicos.

🛠️ Estrutura do Código
O projeto foi concebido para ser portátil, contendo toda a lógica em um único arquivo (index.html), mas pode ser separado para melhor organização:

Parsing de Dados: O JS converte a lista plana de caminhos webkitRelativePath em uma estrutura de dados JSON (Árvore).

Renderização Recursiva: Uma função percorre o objeto JSON e cria os elementos HTML <ul> e <li> dinamicamente.

Estilização de Linhas: O CSS utiliza as bordas dos pseudo-elementos dos itens da lista para criar o efeito de conexão visual.

⚠️ Compatibilidade
Este projeto utiliza a API webkitdirectory.

Suportado: Google Chrome, Microsoft Edge, Firefox (Desktop), Opera.

Limitações: A maioria dos navegadores móveis (Android/iOS) não suporta a seleção de pastas inteiras devido a restrições do sistema operacional.

🤝 Contribuindo
Sinta-se à vontade para fazer um fork deste projeto e propor melhorias! Algumas ideias para o futuro:

[ ] Adicionar funcionalidade de "clicar para colapsar/expandir" pastas.

[ ] Mostrar o tamanho dos arquivos.

[ ] Exportar a estrutura visualizada como imagem ou PDF.

📄 Licença
Este projeto está sob a licença MIT. Sinta-se livre para usá-lo e modificá-lo.