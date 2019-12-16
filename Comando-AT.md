O comando AT é utilizado para listar os metadados de uma tabela, como arquivos, campos e índices existentes.

## Formato AT

O formato para criação da tabela é a seguinte:

> AT tabela

tabela = nome da tabela que será exibida os metadados

## Código
A inicialização do comando é dado pelo seguinte código:
```c++
else if (palavra_chave == "AT") {
    string tabela = comando.retornaPalavraDeInput(input, ' ');
    if (tabela.length() > 0) {
      comando.resumoDaTabela(tabela);
    } else {
      cout << "Erro: entrada incompleta." << "\n";
    }
}
```