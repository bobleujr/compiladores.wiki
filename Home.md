// ************************************************************//
		#JavaCC Lexer integrated with NetBeans Platform
// ************************************************************//


##Part 1 - Lexer (Analisador Léxico)
https://platform.netbeans.org/tutorials/nbm-javacc-lexer.html

A idéia do analisador léxico (lexer, tokenizer ou scanner) é de 
classificar todo código em tokens. 

O JavaCC é um gerador de analisadores lexicos e de analisadores sintaticos. 

No pacote org.visualg.jcclexer pode-se encontrar o arquivo java1.5.jj que é o
arquivo reconhecido pelo javacc para geração do analisador lexico.

Para compilar o arquivo java1.5.jj basta executar o javacc (encontrado em VisuAlg/javacc-5.0/bin)
por linha de comando colocando o java1.5.jj como parametro.

C:\(project_path...)\VisuAlg\src\org\visualg\jcclexer>C:(project_path...)\VisuAlg\javacc-5.0\bin\javacc Java1.5.jj

O javacc irá gerar um analisador lexico baseado nos parametros definidos no arquivo java1.5.jj.

TokenMgrError.java
ParseException.java
Token.java
JavaCharStream.java *(NAO deletar, esse arquivo é modificado para ser reconhecido pelo netbeans)
JavaParserConstants.java
JavaParserTokenManager.java

Ao modificar o arquivo java1.5.jj pode-se deletar os arquivos gerados pela ultima vez e compilar novamente para
obter o novo analisador. No java1.5.jj está definido o pacote, então ele automaticamente será reconhecido pelo projeto.


Ao executar o módulo do projeto ele irá abrir uma nova janela do NetBeans. Ao criar um novo projeto ele será capaz de
criar ou abrir arquivos ".alg" (extensão do VisuAlg) e esses arquivos serão reconhecidos e classificados (por cor) pelo
proprio netbeans usando o analisador lexico gerado pelo javacc.
( Para criar um novo arquivo .alg voce deve ir em novo arquivo (ctrl+n), escolher a categoria outros e selecionar o tipo ".alg"


A classe ALGLanguageHierarchy.java (org.visualg.lexer) define os tipos dos tokens gerados e encontrados no arquivo JavaParserConstants.java
ali é possivel definir a classificação dos tokens.

A idéia agora é modificar o arquivo java1.5.cc para gerar um analisador lexico mais proximo do VisuAlg, até agora ele está semelhante a um
analisador lexico do java porém eu modifiquei as palavras chaves e coloquei as do VisuAlg.

após isso vamos para parte 2, que é a construção e integração do analisador sintatico (Parser).

// ------------------------------------------------------------//

##Part 2 - Parser (Analisador Sintático) 
https://platform.netbeans.org/tutorials/nbm-javacc-parser.html



