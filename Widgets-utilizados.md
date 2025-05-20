## Todas as páginas
* ScrollBar: uma barra cinza no lado direito da tela que mostra ao usuário em qual parte da página ele está e pode ser usada para rapidamente subir/descer na página ao ser arrastada.
* NavigationBar: uma barra inferior com botões que trocam entre as 3 páginas principais do aplicativo. Os parâmetros incluem, uma lista de destinos, com as três partes principais, cada uma recebendo, um ícone de um livro, uma casa e uma estrela e uma legenda que será vaza; um índex, que guarda a página atual, e uma função que troca para a página correspondente ao botão pressionado.

## Página principal
* ListView: coloca os cartazes dos filmes em uma lista que os mostra verticalmente. Seus parâmetros incluem, os elementos que estarão na list, a direção em qual ficarão orientados (vertical/horizontal) e se os itens são ordenados de baixo para cima.
* IconButton: cria um botão que recebe um ícone, aqui, cada cartaz de um filme é um botão diferente que leva a sua página separada. Cada botão possui um _icon_, que é a imagem do cartaz, um tamanho e uma função que determina o que acontece ao ser clicado.
* SearchBar: uma barra simples de pesquisa, com um ícone de lupa

## Páginas dos filmes
* IconButton: um botão com ícone de uma seta para a esquerda, que retorna para a página principal.
* CarouselView: uma galeria com imagens do filme. Possui um controlador (que funciona do modo padrão caso não receba atributos), uma lista de filhos, que são as imagens do filme e uma largura para elas.
* GridView: organiza as imagens e o texto do elenco do filme com uma grade. Recebe uma lista com os elementos contidos, a quantidade de elementos por linha e o espaçamento entre eles.

## Página de inspirações
* IconButton: mesma função usada nas páginas dos filmes.
* GridView: organiza as imagens dos filmes relacionadas aos jogos e os textos que as explicam.