# IF / ELSE IF / ELSE

### XESQ ( cond ) { ... } | XESQDELE ( cond ) { ... } | DELE { ... }

**XESQ**: Palavra reservada para iniciar uma estrutura condicional (IF).

**XESQDELE**: Palavra reservada para iniciar uma estrutura condicional (ELSE-IF).

**DELE**: Palavra reservada para iniciar uma estrutura condicional (ELSE).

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
|XESQDELE ( a > 4.5 ) {<br>...<br>}|Exemplo utilizando ELSE IF|
|XESQDELE ( a == "QUALQUER TEXTO" ) {<br>...<br>}|Exemplo utilizando ELSE IF|
|XESQDELE ( a != b ) {<br>...<br>}|Exemplo utilizando ELSE IF|
|DELE {<br>...<br>}|Exemplo utilizando ELSE|