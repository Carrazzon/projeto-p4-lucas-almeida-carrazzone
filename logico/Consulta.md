# [P4-ETAPA-07] Implementação Lógica (Prolog)

## Arquivos

- `base.pl`: a base de fatos, com os 15 casos de `testes/casos.md`. Cada fato tem o caso como primeiro argumento (`c01` a `c15`):
  - `no(Caso, Id, Ip).`
  - `conexao(Caso, A, B).`
  - `pacote(Caso, Nome, Origem).`
- `codigo.pl`: as regras do problema.

## Como executar

Com o SWI-Prolog, na pasta `logico/`:

```
swipl codigo.pl
?- saida(c01).
```

`saida(Caso)` imprime o resultado no mesmo formato das outras implementações. Os 15 casos dão a saída esperada.

## Como o problema foi modelado

Em vez de descrever os passos da simulação, o programa descreve **o que precisa ser verdade**:

| Relação | É verdadeira quando... |
|---|---|
| `ligado(C, X, Y)` | existe conexão entre X e Y, em qualquer sentido |
| `mesma_rede(C, X, Y)` | X e Y têm o mesmo IP |
| `candidato(C, Atual, Anterior, Y)` | Y é vizinho de Atual, não é Anterior e está na mesma rede (R1) |
| `proximo(C, Atual, Anterior, Y)` | Y é candidato e **não existe** candidato maior (R2) |
| `trajeto(...)` / `rota(C, Nome, Caminho, Situacao)` | Caminho é o percurso do pacote, terminando `parado` (R3) ou `descartado` (R4) |
| `ocupa(C, Nome, T, No)` | o pacote está em No no instante T |
| `colisao(C)` | existe um instante T em que dois pacotes diferentes ocupam o mesmo nó (R5, R6) |

Como o movimento de um pacote não depende dos outros, a colisão não precisa de uma simulação passo a passo. Basta perguntar: **existe um instante e um nó ocupado por dois pacotes?** O Prolog busca essa resposta por backtracking.

## Recursos da linguagem usados

| Recurso | Onde |
|---|---|
| Fatos | `no/3`, `conexao/3`, `pacote/3` em `base.pl` |
| Regras | todas as relações de `codigo.pl` |
| Unificação | em todas as regras. Por exemplo, em `mesma_rede`, o mesmo `Ip` aparece nos dois fatos e só unifica se os IPs forem iguais |
| Recursão | `trajeto` chama a si mesmo a cada nó do caminho |
| Busca e backtracking | `candidato` gera todos os vizinhos válidos; `colisao` procura um instante e um par de pacotes que satisfaçam a regra |
| Corte (`!`) | em `proximo` (a conexão 3–4 declarada duas vezes geraria a mesma resposta repetida), em `colisao` (basta achar uma) e em `saida` e `imprimir` (escolher só um dos casos) |
| Negação por falha (`\+`) | em `proximo` ("não existe candidato maior"), em `trajeto` ("não existe próximo" e "o nó não foi visitado") |

## Consultas

### 1. Quais nós estão na rede de IP 50 no caso 08?

```prolog
?- no(c08, X, 50).
```

**Resultado:** `X = 4 ; X = 5 ; X = 6.`
**Explicação:** consulta direta à base de fatos. A variável `X` unifica com cada nó que tem IP 50.

### 2. Quem está ligado ao nó 3 no caso 01?

```prolog
?- ligado(c01, 3, X).
```

**Resultado:** `X = 4 ; X = 2 ; X = 4 ; X = 5 ; X = 6.`
**Explicação:** a regra `ligado` olha as conexões nos dois sentidos. O 4 aparece duas vezes porque a conexão foi declarada como `3 55 4` e como `4 55 3`.

### 3. Os nós 3 e 6 do caso 01 estão na mesma rede?

```prolog
?- mesma_rede(c01, 3, 6).
```

**Resultado:** `false.`
**Explicação:** o nó 3 tem IP 55 e o nó 6 tem IP 12, então a variável `Ip` não consegue unificar com os dois valores.

### 4. Para onde um pacote no nó 3, vindo do 2, poderia ir no caso 01?

```prolog
?- candidato(c01, 3, 2, Y).
```

**Resultado:** `Y = 4 ; Y = 4 ; Y = 5.`
**Explicação:** por backtracking, o Prolog encontra todos os vizinhos válidos. O 2 fica de fora (é de onde o pacote veio) e o 6 também (IP diferente).

### 5. Para qual desses o pacote de fato vai?

```prolog
?- proximo(c01, 3, 2, Y).
```

**Resultado:** `Y = 5.`
**Explicação:** o 5 é o único candidato para o qual **não existe** candidato maior (negação por falha). O corte evita a resposta repetida.

### 6. Um pacote no nó 1, vindo do 2, tem para onde ir no caso 07?

```prolog
?- proximo(c07, 1, 2, Y).
```

**Resultado:** `false.`
**Explicação:** o único vizinho do nó 1 é o 2, de onde o pacote veio. Sem candidato, o pacote para (R3).

### 7. Qual é a rota do pacote do caso 01?

```prolog
?- rota(c01, package, Caminho, Situacao).
```

**Resultado:** `Caminho = [1, 2, 3, 5, 8], Situacao = parado.`
**Explicação:** `trajeto` monta o caminho recursivamente, aplicando `proximo` a cada nó até não haver mais para onde ir.

### 8. Quais são as rotas de todos os pacotes do caso 02?

```prolog
?- rota(c02, Nome, Caminho, Situacao).
```

**Resultado:**
`Nome = test, Caminho = [1, 2], Situacao = parado ;`
`Nome = important, Caminho = [4, 5, 6, 3], Situacao = parado.`
**Explicação:** com `Nome` livre, o Prolog encontra por backtracking uma resposta para cada pacote. Cada um fica restrito à sua rede.

### 9. Existe algum pacote descartado em toda a base?

```prolog
?- rota(Caso, Nome, Caminho, descartado).
```

**Resultado:** `Caso = c15, Nome = package, Caminho = [1, 3, 2].`
**Explicação:** a mesma relação é usada "ao contrário": fixamos a situação e deixamos o Prolog descobrir o caso, o pacote e o caminho. No caso 15, o próximo nó depois do 2 seria o 1, que já está no caminho (R4).

### 10. Quem ocupa o nó 2 no instante 1 do caso 13?

```prolog
?- ocupa(c13, Nome, 1, 2).
```

**Resultado:** `Nome = test ; Nome = interesting.`
**Explicação:** dois pacotes diferentes no mesmo nó no mesmo instante: é exatamente a condição de colisão.

### 11. Onde está cada pacote no instante 5 do caso 10?

```prolog
?- ocupa(c10, Nome, 5, No).
```

**Resultado:** `Nome = test, No = 3 ; Nome = interesting, No = 5 ; Nome = important, No = 6.`
**Explicação:** os três pacotes já pararam antes do instante 5, mas um pacote parado continua ocupando o último nó do seu caminho.

### 12. Há colisão nos casos 13 e 10?

```prolog
?- colisao(c13).
?- colisao(c10).
```

**Resultado:** `true.` e `false.`
**Explicação:** no caso 13, existe um instante (1) e um nó (2) com dois pacotes. No caso 10, nenhuma combinação de instante, nó e par de pacotes satisfaz a regra.

### 13. Quais casos da base têm colisão?

```prolog
?- pacote(Caso, _, _), colisao(Caso).
```

**Resultado:** `Caso = c13 ; Caso = c13 ; Caso = c14 ; Caso = c14.`
**Explicação:** o Prolog percorre os casos que têm pacotes e testa a colisão em cada um. Cada caso aparece duas vezes porque tem dois pacotes. O caso 14 colide já no instante 0 (mesma origem, R5).

### 14. Qual é a saída completa do caso 08?

```prolog
?- saida(c08).
```

**Resultado:**
```
"test" 3
1 2 3
"important" 4
6 5 4
```
**Explicação:** `saida` reúne as relações anteriores e imprime no formato do contrato. É o único ponto que interage com o mundo externo.

## Reflexão: de "quais passos executar?" para "quais relações precisam ser verdadeiras?"

Nas outras versões, eu descrevia **como** simular: um laço que move os pacotes um passo por vez e verifica colisão depois de cada passo. Em Prolog, descrevi **o que é verdade** sobre o problema:

- o próximo nó é um candidato para o qual não existe candidato maior;
- a rota de um pacote é o caminho em que cada nó é o próximo do anterior;
- há colisão se existe um instante em que dois pacotes ocupam o mesmo nó.

Não existe laço nem variável sendo alterada: quem faz a busca é o mecanismo de inferência do Prolog. Isso também deixou as relações reversíveis: a mesma `rota` serve para calcular o caminho de um pacote conhecido (consulta 7) e para descobrir quais pacotes foram descartados (consulta 9).
