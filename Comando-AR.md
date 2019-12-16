O comando AR é utilizado para exibir os valores dos registros que foram exibidos na última busca

## Formato AR

O formato para exibição dos registros retornados pela última busca é a seguinte:

> AR tabela

tabela = nome da tabela que será exibidos os valores dos registros exibidos na última busca<br>

## Código
A inicialização do comando é dado pelo seguinte código:
```c++
else if (palavra_chave == "AR") {
    string tabela = comando.retornaPalavraDeInput(input, ' ');
    if (tabela.length() > 0) {
      comando.apresentarRegistrosUltimaBusca(tabela);
    } else {
      cout << "Erro: entrada incompleta." << "\n";
    }
}
```