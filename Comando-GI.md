O comando GI parte do zero e, novamente, gera o índice de tabela referente à chave

## Formato GI

O formato gerar o índice de tabela referente à chave é a seguinte:

> GI tabela chave

tabela = nome da tabela que será gerada o índice relativo à chave<br>
chave = chave do índice a ser gerado

## Código
A inicialização do comando é dado pelo seguinte código:
```c++
else if (palavra_chave == "GI") {
    string tabela = comando.retornaPalavraDeInput(input, ' ');
    string chave = comando.retornaPalavraDeInput(input, ' ');
    if (tabela.length() > 0 && chave.length() > 0) {
      comando.geraNovoIndiceDeTabelaChave(tabela, chave);
    } else {
      cout << "Erro: entrada incompleta." << "\n";
    }
}
```