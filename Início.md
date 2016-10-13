#AutomataTranslator

1. [O que é?](##O que é?)
2. [Como funciona?](##Como funciona?)

##O que é?

AutomataTranslator é um conversor de Autômatos, capaz de traduzir **A**utômatos **F**initos **N**ão Determinísticos em **A**utômatos **F**initos **D**eterminísticos. A aplicação foi desenvolvida com a linguagem Python e bibliotecas que suportam o formato JSON.

##Como funciona?

Os autômatos são representados no modelo JSON, o usuário poderá entrar com um autômato em JSON ou ainda com um arquivo JFLAP(.jff), que será traduzido para JSON. Na interface gráfica da aplicação, existem duas caixas de texto, uma destinada para a entrada do autômato finito não determinístico, e outra para o resultado da conversão, que será um autômato finito determinístico.

![Imagem da Tela Inicial](https://github.com/allexlima/AutomataTranslator/blob/master/screenshots/at_tela_inicial.png)

O usuário também pode importar um arquivo em JSON ou JFLAP já pronto, basta selecionar o formato na barra de menu que fica no topo da tela inicial. Informações sobre o projeto e a documentação se encontram no menu na opção 'Ajuda'. Na imagem a seguir temos o resultado de uma demonstração utilizando um dos exemplos padrões do aplicativo, no formato JFLAP.


![Conversão de AFN no formato JFLAP](https://github.com/allexlima/AutomataTranslator/blob/master/screenshots/at_conversao_jflap.png)

