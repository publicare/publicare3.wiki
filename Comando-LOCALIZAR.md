Localiza objetos conforme parâmetros passados. Gera um laço com o conjunto resultado.  
**Utilização**:  
```<@localizar nome=[{variavel}] classes=[{string}] condicao=[{string}] ordem=[{string}] pai=[{numero}] niveis=[{numero}] like=[{string},{string}] ilike=[{string_minuscula},{string_minuscula}] tags=[{string},{string}] @>```  
**Fechamento**:  
```<@/localizar@>```  
**Parâmetros**:  
- nome: Nome do conjunto de objetos retorno.
- classes: Prefixo das classes que devem ser filtradas. Separado por vírgula.
- condicao: String com condição de busca. Ex: "cod_objeto>10 && propriedade=valor".
- ordem: Ordem dos objetos no conjunto retorno.
- pai: Código do objeto que será usado como pai na busca. Buscará objetos abaixo do identificado aqui.
- niveis: Profundidade de busca a partir do objeto pai identificado.