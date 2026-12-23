# Automação de relatórios em Excel com Python e pandas

Este repositório registra uma atividade de estudo realizada com o Gemini Notebook sobre o uso de Python e pandas em rotinas administrativas.

## Objetivo

Aprender a usar Python e pandas para transformar planilhas em relatórios úteis e automatizar tarefas em rotinas administrativas.

## Notebook

[Consultar o notebook compartilhado](https://notebook.google.com/notebook/21125381-3e17-4436-bbe4-1de0148b1617?authuser=1). O acesso pode exigir uma conta Google. A configuração de compartilhamento foi informada como “qualquer pessoa com o link”, mas ainda precisa ser testada por outra conta.

## Fontes usadas

1. [Documentação oficial do pandas: leitura e escrita de dados](https://pandas.pydata.org/docs/getting_started/intro_tutorials/02_read_write.html). Referência oficial para operações como `read_excel()` e `to_excel()`.
2. [Vídeo sobre automação de planilhas](https://www.youtube.com/watch?v=VZ1FZ9gxryU). Demonstração prática; é importante conferir os detalhes e versões usados no vídeo.

## Como o notebook foi usado

O notebook foi orientado a atuar como tutor para iniciantes, usar exemplos administrativos, basear as respostas nas fontes, apresentar citações e sinalizar quando elas não fossem suficientes.

Uma das perguntas exploradas foi como ler uma planilha Excel e salvar os dados em outro arquivo. A documentação apresenta `read_excel()` para leitura e `to_excel()` para exportação. As citações da resposta foram consultadas no notebook.

Também foram gerados um mapa mental e uma apresentação de slides. O conteúdo gerado foi revisado e a apresentação refeita após a identificação de pontos que precisavam de ajustes.

## Pontos de atenção na apresentação

A apresentação revisada ainda contém limitações e deve ser lida com as seguintes ressalvas:

- **Capa:** os nomes das colunas do código não correspondem aos da planilha ilustrada. O trecho não deve ser executado sem adaptar os dados e verificar as colunas.
- **Slide 4:** o registro na planilha de pagamentos está como “pendente”, o que não comprova que o pagamento tenha ocorrido. É preciso confirmar o pagamento antes de alterar o status.
- **Slide 6:** usar `.loc` não garante “precisão absoluta”: a condição pode selecionar nenhuma, uma ou várias linhas. É necessário verificar os registros selecionados e a coluna antes da alteração.
- **Slides 2 e 8:** as afirmações sobre perda de formatação, fórmulas e gráficos são generalizações. Na leitura e exportação de dados com pandas, esses elementos podem não ser preservados; isso depende do procedimento e das ferramentas utilizadas.

Em qualquer exemplo de conciliação, valor e vencimento iguais não bastam para concluir que dois registros sejam do mesmo boleto. Identificadores precisam ser validados. Trabalhar com cópias e backups ajuda a proteger os dados; mesmo com outro nome, um arquivo de saída pode ser sobrescrito numa execução posterior.

## Situação dos materiais

O mapa mental e a apresentação foram gerados no notebook, mas ainda não foram adicionados a este repositório. Antes de incluir os materiais e as capturas das citações, é importante conferir a legibilidade e remover quaisquer dados pessoais ou confidenciais.
