# URI Online Judge — Beginner

Coleção de cinco soluções introdutórias em C para exercícios da categoria Beginner do URI Online Judge (atual Beecrowd).

## Exercícios incluídos

| Código | Arquivo | Tema indicado pelo nome |
|---|---|---|
| 1000 | `1000-Hello_World.c` | Hello World |
| 1001 | `1001-Extremely_Basic.c` | Extremely Basic |
| 1002 | `1002-Area_of_a_Circle.c` | Area of a Circle |
| 1003 | `1003-Simple_Sum.c` | Simple Sum |
| 1004 | `1004-Simple_Product.c` | Simple Product |

## Compilação

Cada arquivo contém um programa independente. Exemplo com GCC:

```bash
gcc 1000-Hello_World.c -o hello
./hello
```

Para o exercício de área do círculo, que utiliza `math.h`, pode ser necessário vincular a biblioteca matemática:

```bash
gcc 1002-Area_of_a_Circle.c -o area -lm
./area
```

Material de estudo. As soluções foram preservadas como estavam no repositório de origem; não foram submetidas a uma nova bateria de testes de aceitação.
