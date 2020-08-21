## Classe
É um modelo ou especificação que define o tipo de objeto a ser criado. Através da definição de uma classe, descreve-se que propriedades o objeto terá.
As classes são usadas para criar objetos.

## Metadados
São os dados que todos os objetos possuem, independente da classe que pertencem.  
São informações que ficam guardadas na tabela de objetos.  
Os metadados são:

### titulo
O título do objeto.

### descricao
Descrição do objeto. Normalmente usado para metatag description. Até 200 caracteres. 

### data_publicacao
Data a partir do qual o objeto ficará visível para os usuários.

### data_validade
Data a partir do qual o objeto ficará invisível para os usuários do site.

### peso
Utilizado normalmente para ordenar os objetos através do comando localizar.

### cod_pele
O código da pele a qual o objeto pertence. Caso nenhuma pele seja definida utiliza a pele padrão.

### cod_classe
O código da classe ao qual o objeto pertence

### prefixo_classe 
O prefixo da classe do objeto.

## Objeto
Um objeto nada mais é do que uma página que possui atributos distintos, herdados através da classe escolhida na hora de sua criação.  
Um objeto pode conter outros objetos, sendo estes chamados de objetos filhos.

## Objeto Pai
O objeto no qual outro objeto reside.  
Um objeto pai implica relação.  
Por exemplo, uma pasta é um objeto pai no qual um arquivo, ou objeto filho, reside.  

Um objeto pode ser um objeto pai e também um objeto filho.  
Por exemplo, uma subpasta que contém arquivos é a pasta filho da pasta pai e a pasta pai dos arquivos.

## Objeto Filho
Objeto que reside em outro objeto.  
Um objeto filho implica relação.  
Por exemplo, um arquivo é um objeto filho que reside em uma pasta, que é o objeto pai. 

## Pele
Pele é um conjunto de templates com header e footer próprios.  
Ao ser aplicado a um objeto, todos os filhos recebem a mesma pele, recursivamente.

## Template
Template, ou script de exibição, é o modelo de exibição de um objeto. Define onde e como as propriedades e metadados serão exibidos.  
Cada classe tem o seu próprio template.  
Ao renderizar um objeto, o publicare verifica a qual classe pertence o objeto e procura o template correspondente, se não encontrar o arquivo correspondente renderiza usando o template ```view_basic.php```.  
Todo portal criado com o Publicare tem um template padrão, o ```<portal_root>/html/template/view_basic.php```, utilizado para exibir todas as propriedades do objeto.  
Os Templates ficam na pasta do portal /html/template. São arquivos PHP, que possibilitam mesclar a execução da linguagem PBL e PHP. 
