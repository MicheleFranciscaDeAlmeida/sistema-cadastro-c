# Sistema de Cadastro em C

Projeto desenvolvido para simular um sistema simples de cadastro de usuários, permitindo operações básicas de CRUD (Criar, Ler, Atualizar, Remover).

## Funcionalidades
- Cadastrar usuários  
- Listar usuários  
- Buscar usuário por nome  
- Remover usuário  
- Menu interativo em terminal  

## Conceitos aplicados
- Funções  
- Estruturas de decisão (`if/else`)  
- Laços de repetição (`for`, `while`)  
- Vetores  
- Structs (`Usuario`)  
- Modularização básica do código  

## Estrutura do projeto
sistema-cadastro-c
│
├── main.c          # Código principal com menu e funções
├── README.md       # Este arquivo com descrição e instruções
└── (futuro)        # Possível modularização em múltiplos arquivos .c e .h

## Como executar
1. Clone o repositório:
```bash
git clone <URL_DO_REPOSITORIO>
Compile o código:
gcc main.c -o cadastro
Execute o programa:
No Linux/Mac:
./cadastro
No Windows:
cadastro.exe

## Aprendizados
Organização do código em funções
Uso de struct para representar dados de usuários
Implementação de um menu interativo simples
Manipulação de vetores e busca/remoção de elementos
Desenvolvimento de um projeto “real” que pode ser expandido

## Próximos passos (diferenciais)
Modularizar o código em múltiplos arquivos (.c e .h)
Adicionar persistência em arquivo (salvar usuários mesmo após fechar o programa)
Implementar validações adicionais (como idade válida e nomes duplicados)
Criar versão com interface gráfica simples (opcional)
Como contribuir

Este projeto é um ótimo exercício para iniciantes. Você pode:
- Adicionar novas funcionalidades
- Melhorar a interface do menu
- Corrigir bugs e otimizar o código
