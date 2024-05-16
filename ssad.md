# PRINT
Para mostrar algo em VALE+, usa-se desta gramática:
### MOSTRA ( tiposInput , valorVar )

**MOSTRA**: Palavra reservada para o executar o comando.

**tiposInput**: Alguma das Palavras reservadas abaixo dependendo do que deseja mostrar.
|Palavras Reservadas|O que deseja mostrar|
|---|---|
|CHEIO|&d - INTEIRO|
|QUEBRADO|&f - FLOAT|
|ABCD|&s - STRING|

**valorVar**: A referencia do que será mostrado.
|Token |Referente a que|
|---|---|
|NUM|Numero Inteiro|
|FLOAT|Numero Decimal|
|Id|Alguma variável declarada|
|Texto|Texto entre " "|

|**EXEMPLO**:|
|---|
|CHEIO a = 1;<br>MOSTRA ( CHEIO , a )|
|MOSTRA ( CHEIO , 1 )|
|MOSTRA ( QUEBRADO , 1.5 )|
|MOSTRA ( ABCD , "QUALQUER TEXTO" )|

**NOTA**: É possível utilizar variável em todos os casos. Como no 1o caso, é necessário a declaração previa da variável com o tipo dela sendo o mesmo tipo no MOSTRA.
