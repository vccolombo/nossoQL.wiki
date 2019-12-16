O comando CT é utilizado para criação de tabela. Ao utilizar este comando é criado um arquivo vazio associado ao nome informado após o comando e é registrado como ativo na base. 

## Formato CT

O formato para criação da tabela é a seguinte:

> CT tabela campos

tabela = nome da tabela a ser criada<br>
campos = lista de especificações dos campos que será composto o arquivo

## Código
A inicialização do comando é dada pelo seguinte código:
```c++
if (palavra_chave == "CT") {
    string tabela = comando.retornaPalavraDeInput(input, ' ');
    string *campos = comando.parseCampoCT(input);
    if (campos != NULL){
      return comando.criarArquivoComNomeTabela(tabela, campos);
    }
    else
      cout << "Campos Invalidos, tente novamente!" << endl;
}
```