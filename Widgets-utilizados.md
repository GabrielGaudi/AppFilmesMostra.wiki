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

## 1.4. IconButton:
Botão clicavel representado por um elemento visual.
```dart
            IconButton(icon: Image.asset("assets/bela_fera_principal.png"), onPressed: (){ 
              Navigator.push(
                context, 
                MaterialPageRoute(
                  builder: (context) => const GaleriaPagina()
                )
              );
            },),
```
```dart

        leading: IconButton(
          icon: Icon(Icons.arrow_back), 
          onPressed: (){
            Navigator.pop(context);
            }
        ),
```
- icon: o elemento que representa o botão. Pode ser uma imagem ou um ícone pronto do flutter.
- onPressed: função chamada sempre que o botão é pressionado.

## 1.5. ListView: 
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
- padding: Coloca uma margem interna, empurrando os conteúdos para dentro.
- EdgeInsets.only: coloca a margem apenas nos lados especificados (esquerda e direita), com os valores especificados.

# 2. Por página
## 2.1. Página principal
- ListView: coloca os cartazes dos filmes em uma lista que os mostra verticalmente. Seus parâmetros incluem, os elementos que estarão na list, a direção em qual ficarão orientados (vertical/horizontal) e se os itens são ordenados de baixo para cima.
- IconButton: cria um botão que recebe um ícone, aqui, cada cartaz de um filme é um botão diferente que leva a sua página separada. Cada botão possui um _icon_, que é a imagem do cartaz, um tamanho e uma função que determina o que acontece ao ser clicado.
- SearchBar: uma barra simples de pesquisa, com um ícone de lupa

## 2.2. Galeria
- AppBar/IconButton: 
Barra com o título 'Galeria de imagens' + o nome do filme e um botão para voltar à página anterior.
### MasonryGridView.builder
Cria uma grade, adicionando os item _filhos_ dentro dela, da esquerda para a direita e de cima para baixo. Permite com que os elementos filhos (imagens) tenham tamanhos diferentes e fiquem desalinhadas entre si.
```dart
      child: MasonryGridView.builder(
        padding: EdgeInsets.all(16.0),
        gridDelegate:SliverSimpleGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2),
        itemCount: 7,
        itemBuilder: (context, imgNumber) => Padding(
           
          padding: const EdgeInsets.all(7.0),
          child: Image.asset("assets/galeria/bela_fera_galeria${imgNumber + 1}.png"),
        ),
     )
```
- gridDelegate: SliverSimpleGridDelegateWithFixedCrossAxisCount; define que o formato da grade tem uma quantidade fixa de itens no eixo oposto (nesse caso, horizontal), com 2 itens.
- itemCount: quanto Widgets estarão presentes na Grid
- padding: margem interna entre os filhos na grade
- itemBuilder: método que gera o Widget inserido (aqui o Padding) várias vezes, preenchendo a grade até chegar no número de itens em 'itemCount'. O parâmetro 'imgNumber' é um índex que identifica o elemento atual, aumentando a cada geração. Cada imagem da galeria possui um número, de 1 a 7 no nome do arquivo, que é usado para adicioná-las em ordem.

## 2.3. Menu dos filmes
- AppBar/IconButton: 
Barra com o título 'Filmes' e um botão para voltar à página anterior.
### GridView.count
```dart
        child: GridView.count(
            crossAxisSpacing: 10,
            crossAxisCount: 2,
          children: [ /*botões*/
          ],
        ),
```
- crossAxisSpacing: determina o espaçamento entre items da direção contrária da página (no caso, horizontal)
- crossAxisCount: quantos items ficam na direção contrária (no caso, horizontal)


## 2.4. Páginas individuais dos filmes- 
- AppBar/IconButton: 
Botão na barra fixa superior para voltar à página anterior.

### GridView.builder: 
Organiza as imagens e o texto do elenco do filme com uma grade. Recebe uma lista com os elementos contidos, a quantidade de elementos por linha e o espaçamento entre eles.
```dart
  GridView.builder(

                primary: false,
                scrollDirection: Axis.vertical,
                shrinkWrap: true,
                itemCount: elenco.length,
                gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2, childAspectRatio: 1/1.1), 
                itemBuilder: (context, count){
                  final item = elenco[count];
                  return Column(
                    
                    children: [
                      Align(
                        alignment: Alignment.center,
                        child: Image.asset(item.linkImagem, width: 149,
                      ),
                      ),

                      Align(
                        alignment: Alignment.center,
                        child: Text(item.nomePersonagem, style: TextStyle(fontFamily: "Caudex", fontSize: 22), 
                      ),
                      ),
                      
                    ],
                  );
                },
              ),
```
- scrollDirection: a direção para qual a tela é expandida e a scrollbar vai para.
- shrinkWrap: faz o tamanho do GridView se encaixar com os elementos filhos. Impede que o tamanho da grade se torne infinito.
- gridDelegate: SliverGridDelegateWithFixedCrossAxisCount; define a quantidade de itens no eixo oposto (horizontal) da navegação pelo atributo crossAxisCount
- childAspectRatio: define a razão entre a largura e altura da 'caixa' que cada elemento filho ocupa na grade. Usado para impedir vazamento do conteúdo e alinhamento.

### Align
Widget que alinha o conteúdo dentro de si com o atributo alignment, aqui usado para centralizar as imagens e os textos
- itemBuilder: gera, repetidamente, pequenas colunas com uma imagem e o texto do nome do personagem, para que um fique embaixo do outro. Cada coluna ocupa um espaço na grade. A variável 'item' representa um objeto na lista convertida do json com as imagens e texto (abaixo), referente ao parâmetro 'count' do itemBuilder, que identifica o valor do elemento a ser criado com um índex, correspondente ao valor na lista.
```json
 [
        {
            "Nome": "Bela",
            "Imagem": "assets/bela_fera_sobre/bela_elenco.png"
        },
        {
            "Nome": "Fera",
            "Imagem": "assets/bela_fera_sobre/fera_elenco.png"
        },
        {
            "Nome": "Gaston",
            "Imagem": "assets/bela_fera_sobre/gaston_elenco.png" 
        },
        {
            "Nome": "Maurice",
            "Imagem": "assets/bela_fera_sobre/maurice_elenco.png" 
        },
        {
            "Nome": "LeFou",
            "Imagem": "assets/bela_fera_sobre/lefou_elenco.png"
        },
        {
            "Nome": "Lumière",
            "Imagem": "assets/bela_fera_sobre/lumiere_elenco.png"
        },
        {
            "Nome": "Relógio",
            "Imagem": "assets/bela_fera_sobre/relogio_elenco.png"
        },
        {
            "Nome": "Srª Samovar",
            "Imagem": "assets/bela_fera_sobre/sra_samovar_elenco.png"
        },
        {
            "Nome": "Chip",
            "Imagem": "assets/bela_fera_sobre/chip_elenco.png"
        }
    ]
```
Cada imagem e nome de personagem é guardado em uma lista, com um valor para cada, identificado pelo texto antes dos dois pontos. Quando a coluna é criada, 'item', que correponde a uma entrada na lista, é acessado, com o texto e a imagem sendo puxados pelo identificador.

## 2.5. Página de inspirações
* Label/IconButton: mesma função usada nas páginas individuais dos filmes.
* ListView: organiza as imagens dos filmes relacionadas aos jogos e os textos que as explicam.