O comando EB é utilizado para finalizar a interpretação e encerrar a execução do programa.

## Formato EB

O formato encerrar a execução do programa é a seguinte:

> EB

## Código
A inicialização do comando é dada pelo seguinte código:
```c++
else if (palavra_chave == "EB") {
    cout << "Finalizando a execução... Tenha um ótimo dia." << '\n';
    return FINISH_PROGRAM;
}
```