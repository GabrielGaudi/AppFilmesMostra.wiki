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
Permitem com que os botões e NavigationBar acessem as classes das outras páginas para carregá-las e adicioná-las à [rota de páginas](https://github.com/GabrielGaudi/AppFilmesMostra/wiki/Desenvolvimento#32-navigatorpush).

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
No método '_navegacao', o valor do índex é utilizado para enviar o usuário para a página correspondente, o que é feito com um _switch-case_, que recebe o valor do índex e o compara com o número no 'case', realizando o método Navigator.push, com a página referente ao botão escolhido.


## 2.2 _launchUrl(Uri url)
```dart
  Future<void> _launchUrl(Uri url) async {

    if (!await launchUrl(url)) {
          throw Exception('Could not launch $url');
      }
  }
```
```dart
onPressed:() => _launchURL(links[0].trailer),
```
Método 'Future' é assíncrono, sendo executado separadamente do resto da aplicação para não parar a execução dela enquanto tenta abrir o link. Usa o pacote 'url_launcher' para abrir link externo no navegador. Caso demore muito para abrir a página, ele cria uma exceção, informando que o encaminhamento falhou.
Aqui, o link chamado é obtido pela lista puxada do arquivo json, referenciada pelo índice 0 pois nos arquivos de link há apenas 1 objeto contendo os três links, chamados pelo nome do atributo definido na classe de conversão do json, mostrada abaixo.
<br>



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


# 4 Continuação do desenvolvimento (2º Semestre)
## 4.1. Alterações no pubspec.yaml

- Adição do pacote url_launcher para navegação externa
- Referências dos arquivos json nos assets

## 4.2 Métodos para conversão Json
### 4.2.1 Classes com métodos para converter o json em lista (Elenco, Links e Sobre)
```dart
class Elenco{
  late String nomePersonagem;
  late String linkImagem;

  Elenco(){
    nomePersonagem = "";
    linkImagem = "";
}

  Elenco.criar(this.nomePersonagem, this.linkImagem);

  Elenco.pegarJson(Map<String, dynamic> json)
  : nomePersonagem = json['Nome'] as String,
  linkImagem = json['Imagem'] as String;

  Map<String, dynamic> paraJson() =>{
    'nomePersonagem': nomePersonagem,
    'imagemPersonagem': linkImagem,
  };

}
```
Declara as strings que serão usadas no app no texto e links de imagem como late, pois receberão um valor depois da declaração, sendo inicializados vazios. 
O método 'pegarJson' atribui o valor correspondente a uma chave do json para cada variável em um elemento da lista. O mesmo processo acontece na classe Sobre.
<br>
```dart
class Sobre{
  late String sinopse;
  late String genero;
  late String diretor1;
  late String diretor2;
  late String empresa;
  late String lancamento;
  late Uri trailer;
  late Uri site;
  late Uri social;

  Sobre(){
  sinopse = "";
  genero = "";
  diretor1 = "";
  diretor2 = "";
  empresa = "";
  lancamento = "";
  trailer = Uri();
  site = Uri();
  social = Uri();
}

  Sobre.criar(this.sinopse, this.genero, this.diretor1, this.diretor2, this.empresa, this.lancamento);

  Sobre.pegarJson(Map<String, dynamic> json)
  : sinopse = json['Sinopse'] as String,
  genero = json['Gênero'] as String,
  diretor1 = json['Diretor1'] as String,
  diretor2 = json['Diretor2'] as String,
  empresa = json['Empresa/Studio'] as String,
  lancamento = json['Dados de lançamento'] as String,
  trailer = urlConverter(json['Trailer']),
  site = urlConverter(json['Site']),
  social = urlConverter(json['Rede Social']);

  Map<String, dynamic> paraJson() =>{
    'Sinopse' : sinopse,
    'Gênero' : genero,
    'Diretor1' : diretor1,
    'Diretor2' : diretor2,
    'Empresa' : empresa,
    'Lançamento' : lancamento,
    'Trailer': trailer,
    'Site': site,
    'Rede Social' : social

  };
  static Uri urlConverter(String link){
    final convert = Uri.parse(link);
    return convert;
  }
}
```
Do mesmo jeito, esse método pega os valores pela sua chave no json, mas antes de atribuí-los, converte os links em Uri no método 'UrlConverter' para serem usados como links na navegação externa. As outras informações são usadas como textos nos app.
O atributo 'diretor2' é usado apenas para a página de 'A Bela e a Fera', ficando vazio nos outros filmes para que o método possa ser usado em todos igualmente.


### 4.2.2 Método que carrega o json no flutter
```dart
List<Elenco> elenco = List.empty();

 Future<void> elencoJson() async {
    final String response = await rootBundle.loadString('assets/galeria.json');
    Iterable data = await json.decode(response);
    elenco =  List<Elenco>.from(data.map((model)=> Elenco.pegarJson(model)));

    setState(() {
      elenco;
    });
  }
```
Método assíncrono pois precisa esperar o retorno do arquivo json. Ele passa o conteúdo do json para uma String que é convertida para um mapa com o método da classe externa. SetState atualiza o aplicativo e o elemento para garantir que ele seja carregado. Isso é feito igualmente para todos os arquivos json, com as diferenças estando nas classes externas e seus métodos para conversão.

## 4.3. Import do arquivo com as classes que realizam a conversão do json

## 4.4 Páginas que utilizam o json transformadas em 'StatefulWidget' para atualizá-las com o carregamento do json
```dart
class BelaFeraSobre extends StatefulWidget {
  const BelaFeraSobre({super.key});

  @override
  BelaFera createState() => BelaFera();
}

class BelaFera extends State<BelaFeraSobre>{
[...]
  @override
   initState()  {
    super.initState();
       elencoJson();
        linksJson();
        sobreFilmeJson();
    }
[...]
}
```
'initState' chama os métodos de conversão assim que a página é carregada.