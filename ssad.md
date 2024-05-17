# FOR

### LOOP ( declaração , cond , expressao ) { ... }

**LOOP**: Palavra reservada para iniciar uma estrutura de repetição (FOR).

[**Declaração**:](https://github.com/EnzoSanchez23/Linguagem-VALE/wiki/4.Documenta%C3%A7%C3%A3o#declara%C3%A7%C3%A3o-de-vari%C3%A1vel) Mesma gramática de declaração de uma variável mas desta vez sem utilizar o ";" no final.

[**cond**:](https://github.com/EnzoSanchez23/Linguagem-VALE/wiki/4.Documenta%C3%A7%C3%A3o#id-operador-valorvar) Mesma gramática que a do XESQ(IF).

**expressão**: Define uma expressão aritmética. Usa-se da gramática:

### Id = expMatematica
**NOTA**: O uso do ";" dentro do laço LOOP não é necessário, porem fora do laço é obrigatório o uso do ";" no final do comando/linha.

**expMatematica:** Defini uma expressão podendo ser uma operação entre 2 atributos ou apenas uma atribuição de valor. Usa-se da gramatica:
### ( valorVar operdador valorVar ) | valorVar

**valorVar**:
|Token |Referente a que|
|---|---|
|NUM|Numero Inteiro|
|FLOAT|Numero Decimal|
|Id|Alguma variável declarada|

**operador**:
|Símbolo|Função|
|---|---|
|+|Soma|
|-|Subtração|
|*|Multiplicação|
|/|Divisão|

**NOTA:** O uso dos "()" é obrigatório para operações aritméticas, não é necessário quando for apenas para atribuição.

|**EXEMPLOS**:|LOOP |
|---|---|
|LOOP ( CHEIO a = 0 , a < 10 , a = a + 1 ) {<br>...<br>}|Exemplo onde 'a' vai de 0 ate 9|



|**EXEMPLOS**|expMatematica|
|---|---|
|CHEIO a = 5;<br>CHEIO b = 5;<br>CHEIO soma = 0;<br>soma = ( a + b );|Somando a + b|



