## Sistema de Controle de Produtos — Programação Estruturada

Este é o projeto da disciplina **Programação Estruturada**.  
O sistema realiza o gerenciamento simples de produtos utilizando **vetores, structs, strings, funções e leitura de arquivos texto**.

---

## Funcionalidades do Sistema

O programa lê um arquivo `produtos.txt` ao iniciar e oferece o seguinte menu ao usuário:

| Opção | Função |
|-------|--------|
| 1 | Adicionar produto |
| 2 | Buscar produto por código |
| 3 | Listar todos os produtos |
| 4 | Ordenar por preço e listar |
| 5 | Sair do programa |

Cada produto possui os seguintes atributos:
- Código
- Nome
- Preço
- Quantidade

> O programa **não altera o arquivo** `produtos.txt`, apenas lê os dados na inicialização e trabalha com eles em memória.

---

##  Estrutura dos arquivos

A pasta contém:

projeto.c
produtos.txt

O arquivo `produtos.txt` segue o formato:

<codigo> <nome> <preco> <quantidade>

##  Como compilar e executar

###  Requisitos
- Compilador **GCC** (MinGW no Windows ou qualquer GCC no Linux/Mac)
- **VS Code** ou terminal de sua preferência

###  Compilação (Windows — MinGW)

```bash
gcc projeto.c -o projeto.exe
Execução:

projeto.exe

 Compilação (Linux / WSL)

gcc projeto.c -o projeto
./projeto

 Observações Importantes
✔ O arquivo produtos.txt esta na mesma pasta do executável.
✔ O programa não grava alterações no arquivo — apenas lê no início.
✔ Suporta até 30 produtos cadastrados (definido por MAX_PRODUTOS no código).

```

 ## Integrantes do Grupo

Heitor Lins de Morais Rabelo - 856283

Gabriel Vasconcelos Camarotti — 857126

João Felipe Pinto da Silva — 856082

