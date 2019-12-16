O comando RT é utilizado para remoção de tabela. Neste comando é apagado seus metadados da base e as estruturas associadas.

## Formato RT

O formato para criação da tabela é a seguinte:

> RT tabela

tabela = nome da tabela a ser removida

## Código
A inicialização do comando é dado pelo seguinte código:
```c++
else if (palavra_chave == "RT") {
    string tabela = comando.retornaPalavraDeInput(input, ' ');
    if (tabela.length() > 0) {
      return comando.apagaArquivoComNomeTabela(tabela);
    } else {
      cout << "Erro: entrada incompleta." << "\n";
    }
}
```