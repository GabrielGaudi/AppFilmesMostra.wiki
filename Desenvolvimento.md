# 1. Construção de páginas
## 1.1. Pasta Lib
![image](https://github.com/user-attachments/assets/c9caef08-9ba3-4009-8998-37e15da76043)<br>
Criação de um arquivo para cada página na pasta 'lib'

## 1.2. Imagens e texto
![image](https://github.com/user-attachments/assets/40593f51-75ce-473c-9ba6-f342e473cb60)<br>
Criação da pasta assets e de subpastas nela para armazenar as imagens, de acordo com a página onde ficarão e das fontes do texto no aplicativo.

## 1.3. Configurando o arquivo 'pubspec.yaml'
![image](https://github.com/user-attachments/assets/b45f2317-9dc8-48bb-85bf-987233ca5432)<br>
Dentro de 'pubspec.yaml', adiciona-se uma dependência para o uso do pacote do Flutter 'Staggered grid view', com o Widget 'MasonryGridView.builder'.
Em 'flutter', inserimos todos os arquivos de fora que serão utilizados, como a pasta 'assets' e suas subpastas contendo as imagens e as fontes, pelo nome da família de fonte.

## 1.4. Imports
(Exemplo na página Galeria)
```dart
import 'package:flutter/material.dart';
import 'referencias.dart';
import 'package:flutter_staggered_grid_view/flutter_staggered_grid_view.dart';
import 'menu_filmes.dart';
import 'main.dart';
```
Criam um acesso para o arquivo mencionado na página.
Permitem com que os botões e NavigationBar acessem as classes das outras páginas para carregá-las e adicioná-las à [rota de páginas](https://github.com/GabrielGaudi/AppFilmesMostra/wiki/Desenvolvimento/_edit#32-navigatorpush).

## 1.5. Método main e criação de classe
```dart
void main() {
  runApp(const PaginaInicial());
}

class PaginaInicial extends StatelessWidget {
  const PaginaInicial({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: InicioPagina(),
    );
  }
}
```
Dentro do método 'main', o método RunApp renderiza a class/widget da página. Essa classe herda da classe do Flutter 'StatelessWidget', que configura uma página que não se altera dentro do aplicativo.
A marcação '@override' indica que o conteúdo substituirá os elementos na interface presente(no caso, a interface vazia na criação do app).
O 'Widget build' cria o elemento, que será adicionado à página, retornando(ou adicionando) um widget com as configuração da interface 'Material', com o parâmetro 'home' definindo que a página presente será a primeira a aparecer e será a primeira na rota de navegação.

# 2. Métodos Próprios
## 2.1 _Navegacao(index)
```dart
  void _navegacao(BuildContext context, int index) {
    switch(index){
      case 0:
      Navigator.push(
          context, MaterialPageRoute(builder: (context) => const MenuFilmes()));
      break
      case 1:
      Navigator.push(
          context, MaterialPageRoute(builder: (context) => const PaginaInicial()));
      break
      case 2:
      Navigator.push(
          context, MaterialPageRoute(builder: (context) => const ReferenciasFilmesPagina()));
      break
    }
  }
```

Utilizado em todas as páginas, esse método controla a navegação entra as três páginas principais do aplicativo pela bottomNavigationBar.
É chamado pelo método do Flutter 'onDestinationSelected', com o valor do índex do botão clicado como parâmetro.
No método '_navegacao', o valor do índex é utilizado para enviar o usuário para a página correspondente, o que é feito com um _switch-case_, que recebe o valor do índex e o compara com o número no 'case', realizando o método Navigator.push, com a página referente ao botão escolhido


# 3. Métodos do Flutter
## 3.1 onDestinationSelected:
```dart
labelBehavior: NavigationDestinationLabelBehavior.alwaysHide,
onDestinationSelected: (int index) {
          _navegacao(context, index);
        },
        selectedIndex: 1,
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
```
Sempre que um botão da NavigationBar é pressionado, esse método é chamado. Ele coloca o valor do índex desse botão, representado pela 'NavigationDestination, na lista 'destinations', na variável index. Abaixo do método, a propriedade 'selectedIndex' defina qual botão foi pressionado, deixando-o sombreado.

## 3.2 Navigator.push
```dart
Navigator.push(context,
  MaterialPageRoute(builder:
  (context) => const BelaFeraSobre()),
);},
```
Envia o usuário para outra página, criando uma rota de navegação pelo 'MaterialPageRoute', carregando a página especificada após o sinal '=>' e adicionando ela na rota.

## 3.3 Navigator.pop
```dart
Navigator.pop(context);
```
A rota criada pelo 'Navigator.push' guarda todas as páginas acessadas, em ordem, até a página de início. Esse método retorna para a última página dessa rota, anterior à atual.

# 4. Classes/construtores
## 4.1. ScrollBar
```dart
final ScrollController scrollController = ScrollController();
  return Scaffold(
      
    body: Scrollbar(
      controller: scrollController,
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

## 4.2. AppBar
Barra fixa que fica no topo da página. Aqui, inclui um botão para voltar à página anterior e um título.

## 4.3. TextSpan
Utilizado para permitir que o texto da AppBar possua 2 linhas

## 4.. Scaffold
Implementa o design Material na página

## 4.. Listview
Inserida dentro da scrollbar, permitindo com que o conteúdo ocupe espaço fora da página, que é mostrado ao arrastar.