O comando RR é utilizado para remover os registros da última busca feita.

## Formato RR

O formato para remoção dos registros da última busca é a seguinte:

> RR tabela

tabela = nome da tabela que será removidos os valores dos registros da última busca<br>

## Código
A inicialização do comando é dada pelo seguinte código:
```c++
else if (palavra_chave == "RR") {
    string tabela = comando.retornaPalavraDeInput(input, ' ');


    if (tabela.length() > 0) {
      if (tab_ultima_busca == tabela)
       comando.removeRegistrosUltimaBusca(tabela);
      else
        cout << "Erro: a ultima busca nao corresponde a tabela:" << tabela << endl;
    } else {
      cout << "Erro: entrada incompleta." << "\n";
    }
}
```