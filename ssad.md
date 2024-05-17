# FOR

### LOOP ( declaração , cond , expressao ) { ... }

**LOOP**: Palavra reservada para iniciar uma estrutura de repetição (FOR).

**Declaração**: Mesma forma de declaração de uma variável mas desta vez sem utilizar o ";" no final. Usando a gramatica:

### [Tipo Id = valorVar](https://github.com/EnzoSanchez23/Linguagem-VALE/wiki/4.Documenta%C3%A7%C3%A3o#declara%C3%A7%C3%A3o-de-vari%C3%A1vel)

 **cond**: Condição desejada. Tendo a gramática: 

### Id operador valorVar

|Operadores validos|
|---|
|==|
|>|
|>=|
|<|
|<=|
|!=|

**valorVar**: A referencia do que será mostrado.
|Token |Referente a que|
|---|---|
|NUM|Numero Inteiro|
|FLOAT|Numero Decimal|
|Id|Alguma variável declarada|
|Texto|Texto entre " "|


|**EXEMPLOS**:| Condição |
|---|---|
|XESQ ( a == 2 ) {<br>...<br>}|Exemplo utilizando IF|
|XESQDELE ( a > 4 ) {<br>...<br>}|Exemplo utilizando ELSE IF|
|DELE {<br>...<br>}|Exemplo utilizando ELSE|