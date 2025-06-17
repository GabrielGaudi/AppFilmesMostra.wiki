# 1. Gerais
## 1.1. ScrollBar: 
Uma barra cinza no lado direito da tela que mostra ao usuário em qual parte da página ele está e pode ser usada para rapidamente subir/descer na página ao ser arrastada.
```dart
final ScrollController controleBarra = ScrollController();
  return Scaffold(
      
    body: Scrollbar(
      controller: controleBarra,
      thumbVisibility: true,
      interactive: true,
      trackVisibility: true,
      child: ListView(/*conteúdo da página*/),
      ),
)
```
Antes da scrollbar, é declarado o seu controlador, aqui, um 'ScrollController' básico, sem configuração personalizada.
Dentro do body, entra a 'ScrollBar', envolvendo todo o conteúdo da página, fora a AppBar e a NavigationBar, pois elas são fixas e não arrastam com o resto. Na ScrollBar, atribuímos o controlador básico já criado.

-  thumbVisibility: define se a barra cinza fica visível sempre ou não.
-  interactive: define se a barra pode ser arrastada pelo usuário ou é apenas visual
-  trackVisibility: define se a barra mais clara no fundo fica visível.

## 1.2. NavigationBar e NavigationDestination: 
Barra inferior com botões que trocam entre as 3 páginas principais do aplicativo. Os parâmetros incluem, uma lista de destinos, com as três partes principais, cada uma recebendo, um ícone de um livro, uma casa e uma estrela sem legenda; um índex, que guarda a página atual, e uma [função](https://github.com/GabrielGaudi/AppFilmesMostra/wiki/Desenvolvimento#31-ondestinationselected) que troca para a página correspondente ao botão pressionado.
```dart
bottomNavigationBar: NavigationBar(
        labelBehavior: NavigationDestinationLabelBehavior.alwaysHide,
        onDestinationSelected: (int index) {
          _navegacao(context, index);
        },
        selectedIndex: 2,
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.book_outlined),
            label: 'Filmes',
          ),
          NavigationDestination(
            icon: Icon(Icons.home_outlined),
            label: 'Início',
          ),
          NavigationDestination(
            icon: Icon(Icons.star_border_outlined),
            label: 'Referências',
          ),
        ],
      ),
```
- label: texto indentificador do botão
- labelBehaviour: define como o texto indentificador de cada ícone aparece. Aqui eles estão invisíveis.
- icon: o elemento visual que representa o botão na barra de navegação.

## 1.3. AppBar:
```dart
      appBar: AppBar(
        leading: IconButton(
          icon: Icon(Icons.arrow_back), 
          onPressed: (){
            Navigator.pop(context);
            }
        ),
        title: Text(style: TextStyle(fontFamily: "Girassol", fontSize: 40),"Filmes"),
        centerTitle: true,
      ),
```
- AppBar: barra fixa que fica no topo da página, presente em todas as páginas, menos a inicial. Inclui um botão para voltar à página anterior e um título. 'Leading' coloca o objeto filho no canto esquerdo da AppBar, antes do título, 'centerTitle' centraliza o título horizontalmente e 'title' adiciona um texto de título nela. O [IconButton]() é uma seta que retorna para a página anterior.

## 1.4. ListView: 
Inserida dentro da scrollbar, permitindo com que o conteúdo ocupe espaço fora da página, que é mostrado ao arrastar. Coloca os cartazes dos filmes em uma lista que os mostra verticalmente. Seus parâmetros incluem, os elementos que estarão na list, a direção em qual ficarão orientados (vertical/horizontal) e se os itens são ordenados de baixo para cima.
```dart
        child: ListView(
          padding: EdgeInsets.only(left: 5.0, right: 7.5),
          children: [
            IconButton(icon: Image.asset("assets/bela_fera_principal.png"), onPressed: (){ 
              Navigator.push(context, MaterialPageRoute(builder: (context) => const GaleriaPagina()));},),

            IconButton(icon: Image.asset("assets/jumanji_principal.png"), onPressed: (){},),
            IconButton(icon: Image.asset("assets/harry_principal.png"), onPressed: (){},),
            IconButton(icon: Image.asset("assets/estomago_principal.png"), onPressed: (){},),
            IconButton(icon: Image.asset("assets/sociedade_poetas_principal.png"), onPressed: (){},),
          ],
        ),
```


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