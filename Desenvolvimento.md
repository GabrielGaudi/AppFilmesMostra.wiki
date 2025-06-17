# 1. Construção de páginas
## 1.1 Arquivos(.dart)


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
## 4.1. 
