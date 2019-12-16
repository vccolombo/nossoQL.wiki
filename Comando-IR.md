O comando IR é utilizado para inserção de registros no arquivo correspondente a tabela.

## Formato IR

O formato para criação da tabela é a seguinte:

> IR tabela registro

tabela = nome da tabela em que os registros serão inseridos<br>
registro = dados a serem inseridos no banco de dados

## Código
A inicialização do comando é dada pelo seguinte código:
```c++
else if (palavra_chave == "IR") {
    string tabela = comando.retornaPalavraDeInput(input, ' ');
    input.erase(0, 1);
    string registro = comando.retornaPalavraDeInput(input, '\n', false);
    if (tabela.length() > 0 && registro.length() > 0) {
      comando.inserirRegistro(tabela, registro);
    } else {
      cout << "Erro: entrada incompleta." << "\n";
    }
}
```