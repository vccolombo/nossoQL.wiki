O comando RI é utilizado para remover o índice relativo à chave, apaga todas as estruturas envolvidas e também realiza atualização dos metadados.

## Formato RI

O formato para remoção do índice relativo à chave é a seguinte:

> RR tabela chave

tabela = nome da tabela que será removidos o índice relativo à chave<br>
chave = chave do índice a ser removido

## Código
A inicialização do comando é dado pelo seguinte código:
```c++
else if (palavra_chave == "RI") {
    string tabela = comando.retornaPalavraDeInput(input, ' ');
    string chave = comando.retornaPalavraDeInput(input, ' ');
    if (tabela.length() > 0 && chave.length() > 0) {
      comando.removeIndiceChave(tabela, chave);
    } else {
      cout << "Erro: entrada incompleta." << "\n";
    }
}
```