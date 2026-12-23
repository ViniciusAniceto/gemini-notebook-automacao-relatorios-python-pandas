# Automação de relatórios em Excel com Python e pandas

Este notebook tem como objetivo aprender a usar Python e pandas para transformar planilhas em relatórios úteis e automatizar tarefas em rotinas administrativas.

## Notebook compartilhado

[Acessar o notebook](https://notebook.google.com/notebook/21125381-3e17-4436-bbe4-1de0148b1617?authuser=1)

## Fontes utilizadas

1. [Documentação oficial do pandas: leitura e escrita de dados](https://pandas.pydata.org/docs/getting_started/intro_tutorials/02_read_write.html). Foi escolhida por ser a referência oficial da biblioteca e explicar funções de leitura, inspeção e exportação de dados.
2. [Como Automatizar Planilhas do Excel usando Python e Pandas](https://www.youtube.com/watch?v=VZ1FZ9gxryU), do canal Programando Com Roger. Foi escolhido por apresentar uma demonstração prática de automação de planilhas, complementando a documentação oficial.

## Diretriz do notebook

> Comporte-se como um tutor de automação de relatórios com Python e pandas. Explique para iniciantes, use exemplos de rotinas administrativas e baseie as respostas nas fontes adicionadas. Cite as fontes e avise quando elas não tiverem informação suficiente.

[Ver a diretriz e a resposta inicial](diretriz-notebook.jpg)

## Pergunta e resposta

**Pergunta:** Como posso ler uma planilha Excel e salvar os dados em outro arquivo usando pandas? Quais cuidados devo tomar com o arquivo original?

**Síntese da resposta:** o notebook apresentou a leitura de uma planilha com `pd.read_excel()`, a inspeção dos dados com `head()`, `tail()`, `dtypes` e `info()`, e a exportação com `to_excel()`. Também mostrou `sheet_name` para escolher a aba e `index=False` para não gravar o índice como coluna. Esses procedimentos podem ser consultados na [documentação do pandas](https://pandas.pydata.org/docs/getting_started/intro_tutorials/02_read_write.html).

Para proteger o original, a resposta orientou salvar o resultado com outro nome e verificar os arquivos antes de gravar. A leitura e a exportação de dados podem não preservar formatações, fórmulas e gráficos da planilha original; o [vídeo](https://www.youtube.com/watch?v=VZ1FZ9gxryU) demonstra essa questão no exemplo apresentado.

[Ver a pergunta e a resposta: parte 1](pergunta-resposta-1.jpg) · [parte 2](pergunta-resposta-2.jpg)

**Fonte consultada no notebook:** [documentação pandas sobre leitura de dados](citacao-pandas-leitura.jpg) · [leitura de planilhas Excel](citacao-pandas-excel.jpg).

## Materiais gerados

- [Mapa mental completo](mapa-mental.jpg) · [leitura e exportação](mapa-leitura-exportacao.jpg) · [automação e processos](mapa-automacao-processos.jpg)
- [Apresentação de slides](apresentacao-automacao-python-pandas.pdf)
