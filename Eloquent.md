## Eloquent - Selecionando registros com find()
O método de busca find() espera como parâmetro a primary key
</p>
Exemplo: <code> $fornecedores = Fornecedores::find(1);</code>
</p>
 $fornecedores = Fornecedores::find([1,2]);
</p>

## Eloquent - Selecionando registros com where()
O método de busca where() diferente dos métodos all() e find() é na verdade um construtor. Ele permite que diversos outros métodos sejam utilizados em conjunto para construir a query adequada para seleção dos registros no banco.
