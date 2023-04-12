# Utilizando o Eloquent
Para termos acesso utilizaremo o Tinker.

O Tinker é uma ferramenta nativa do framework Laravel. O Tinker é um console que possibilita o acesso as classes do projeto através de linhas de comando 

Para acessa-lo entre no terminal e digite `php artisan tinker`

Através do Tinker podemos manipular as classes relativas aos Models do projeto, podemos por exemplo, estanciar essas classes e executar os métodos dos objetos estanciados e claro os métodos estáticos também. Mas mais que isso, através do Tinker nós podemos testar o mapeamento objeto relacional entre as classes relativas aos models do nosso projeto e o banco de dados relacional.

Num ambiente sem o tinker seria necessário realizar os testes do Models e também entre os models e o banco de dados diretamente na aplicação através da construção prévia de uma interface web ou de um script para este propósito.

## Eloquent - Selecionando registros com find()
O método de busca find() espera como parâmetro a primary key

Exemplo: 

`$fornecedores = Fornecedores::find(1); `

`$fornecedores = Fornecedores::find([1,2]); `


## Eloquent - Selecionando registros com where()
O método de busca where() diferente dos métodos all() e find() é na verdade um construtor. Ele permite que diversos outros métodos sejam utilizados em conjunto para construir a query adequada para seleção dos registros no banco.

Neste métodos podemos usar vários métodos de comparação. Estes conjuntos de operação podem ser conectados por conjuntos lógicos. Dentre os operadores estão estes: 

* Maior >
* Maior ou igual =>
* Menor <
* Menor ou igual <=
* Like

Exemplo:

```
use \App\Models\SiteContato;
//fazendo a busca de id maior que 1
$contatos = SiteContato::where('id', '>', 1)->get();

//Trazendo todos os registros cujo nome seja diferente de Maria
$contatos = SiteContato::whre('nome', '<>', 'Maria')->get();


//Trazendo os registros onde tenha a palavra detalhes em mensagens
//o % pode ser utilizado para verificar se pode ter algo a direita(no final) 
//a esquerda (no começo) ou entre os dois (no começo e no final)
$contatos = SiteContato::whre('mensagem', 'like', '%detalhes')->get();//no final 
$contatos = SiteContato::whre('mensagem', 'like', 'detalhes%')->get();//no começo
$contatos = SiteContato::whre('mensagem', 'like', '%detalhes%')->get();//em qualquer lugar
```

## Eloquent - Selecionando registros com whereIn() e whereNotIn()
O método de busca whereIn() realiza a busca em que os parâmetros seja um ou outro. Por exemplo realizar a busca de que o motivo_contato seja 1 ou 3:

```
use \App\Models\SiteContato;

$contatos = SiteContato::whereIn('motivo_contato', [1,3])->get(); //o IN e NotIn suportam comparações com valores numéricos, strings e datas
```

O método de busca whereNotIn() realiza a busca em que os parâmetros sejam diferentes. Por exemplo realizando uma busca onde os registros de motivo_contato seja diferente de 1 e 3:

```
use \App\Models\SiteContato;

$contatos = SiteContato::whereNotIn('motivo_contato', [1,3])->get(); //o IN e NotIn suportam comparações com valores numéricos, strings e datas
```

### Eloquent - Selecionamento registros com whereBetween() e whereNotBetween()
O método de busca whereBetween() realiza a busca em que os parâmetros seja um intervalo de valores. Por exemplo realziar a busca de que mutivo contato esteja entre 1 e 4:

```
use \App\Models\SiteContato;

$contatos = SiteContato::whereBetween('motivo_contato', [1,4])->get();
```

Já o metodo de busca whereNotBetween() retorna todos os valores que não estão entre aquele intervalo

### Eloquent - Selecionando registros com dois ou mais Wheres
Suponhamos que queiramos utilizar where com vários filtros. Por exemplo que site_contatos tem nomes diferentes de Fernando, motivo_contato seja 1 ou 3 e data criada esteja entre 08-01-2020 e 31-08-2020:

``` 
use \App\Models\SiteContato;


$contatos = SiteContato::where('nome', '<>', 'Fernando')
                        ->whereIn('motivo_contato', [1,3])
                        ->whereBetween('created_at', ['2020-08-01 00:00:00', '2020-08-31 23:59:59']);
```

O operador lógico que está sendo utilizando nestes wheres é o operador `and`

# Eloquent - Selecionando registros com orWhere()
Suponhamos que queiramos  utilizar uma busca no banco na tabela site_contatos onde o nome seja diferente de Fernando, ou motivo_contato seja 1 ou 3 ou a data criada esteja entre 08-01-2020 e 31-08-2020:

``` 
use \App\Models\SiteContato;


$contatos = SiteContato::where('nome', '<>', 'Fernando')
                        ->orWhereIn('motivo_contato', [1,3])
                        ->orWhereBetween('created_at', ['2020-08-01 00:00:00', '2020-08-31 23:59:59']);
```
