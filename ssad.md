# SCANF
Para mostrar algo em VALE+, usa-se desta gramática:
### ENTRA ( tiposInput , Id)

**ENTRA**: Palavra reservada para o executar o comando.

**tiposInput**: Alguma das Palavras reservadas abaixo dependendo do que deseja receber.
|Palavras Reservadas|O que deseja receber|
|---|---|
|CHEIO|INTEIRO|
|QUEBRADO|FLOAT|
|ABCD|STRING|

**Id**: Referente a variavel na qual deseja armazenar o dado entrado.


|**EXEMPLOS**:|
|---|
|CHEIO a = 0;<br>ENTRA ( CHEIO , a )<br>Variável 'a' recebe um INTEIRO que o usuário entrar.|
|QUEBRADO a = 0;<br>ENTRA ( QUEBRADO , a )<br>Variável 'a' recebe um FLOAT que o usuário entrar.|
|ABCD a = " ";<br>ENTRA ( ABCD , a )<br>Variável 'a' recebe um STRING que o usuário entrar.|

