# Estruturas de Dados em C++

Implementações de pilha e fila feitas para estudo, cada uma com um menu no terminal para testar as operações.

## Conteúdo

| Pasta | Estrutura |
| --- | --- |
| `pilhas/` | Pilha com vetor de tamanho fixo |
| `try_pilha_vector/` | Pilha com `std::vector` |
| `fila/` | Fila |
| `fila_circular/` | Fila circular |

Na **pilha**, o último elemento a entrar é o primeiro a sair. Na **fila**, o primeiro a entrar é o primeiro a sair. A **fila circular** reaproveita as posições liberadas no início do vetor.

## Como executar

Pré-requisito: um compilador C++, como o g++.

```bash
git clone https://github.com/gus7avoh/Estrutura_de_dados.git
cd Estrutura_de_dados
```

| Estrutura | Comando, dentro da pasta |
| --- | --- |
| `pilhas` | `g++ main_pilha.c++ pilha.c++ -o programa` |
| `try_pilha_vector` | `g++ main_pilha.c++ pilha.c++ -o programa` |
| `fila` | `g++ main_fila.c++ fila.c++ complement.c++ -o programa` |
| `fila_circular` | `g++ main_circular.c++ circular.c++ complement.c++ -o programa` |

Depois, execute `./programa` no Linux e no macOS ou `programa.exe` no Windows. Os programas foram feitos no Windows; em outros sistemas, a limpeza da tela pode não funcionar.

## Problema conhecido

Compilados com versões recentes do g++, `fila` e `try_pilha_vector` podem ser encerrados com erro durante as operações, porque algumas funções não têm `return`.

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
