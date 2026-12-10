
# [P4-ETAPA-08] Comparação entre Funcional e Lógico

Análise comparativa entre `funcional/codigo.cpp` (C++17, estilo funcional) e `logico/codigo.pl` + `logico/base.pl` (Prolog). As duas implementações produzem a saída esperada nos 15 casos de `testes/casos.md`.

## 1. Representação

**Funcional:** os dados são **valores imutáveis**: `Rede` (IPs e vizinhos), `Pacote` (nome, caminho, nó anterior e situação) e `Entrada` (o que foi lido). O problema é representado como uma **sequência de transformações**:

```
Entrada → Rede + pacotes → simular → texto → cout
```

**Lógico:** os dados são **fatos** em `base.pl` (`no/3`, `conexao/3`, `pacote/3`), e o problema é representado como **relações** entre eles (`ligado`, `candidato`, `proximo`, `rota`, `ocupa`, `colisao`).

Duas diferenças concretas:

- **A situação do pacote.** No funcional, `parado` e `descartado` são um campo (`Situacao`) guardado dentro do `Pacote`. No lógico, não ficam guardados em lugar nenhum: são um argumento da relação `rota(Caso, Nome, Caminho, Situacao)`, deduzido quando a consulta é feita.
- **O tempo.** No funcional, o tempo é implícito: cada chamada de `simular` é um passo. No lógico, o tempo é um argumento explícito: `ocupa(Caso, Nome, T, No)` diz onde cada pacote está no instante `T`.

## 2. Controle

**Funcional: o programador define a ordem das transformações.** Em `simular`, eu decido explicitamente o que acontece primeiro:

```cpp
if (temColisao(pacotes)) return nullopt;      // 1. verifica colisão
if (!algumAtivo) return pacotes;              // 2. verifica se acabou
return simular(rede, rota, passo(...));       // 3. aplica um passo e repete
```

E em `resolver`, a composição `formatarResultado(simular(montarRede(e), ...))` fixa a ordem do pipeline.

**Lógico: o programador define relações e o Prolog decide como satisfazê-las.** Em `colisao`, eu só descrevo a condição ("existe um instante `T`, dois pacotes `A` e `B` diferentes e um nó `No` ocupado pelos dois"). Quem escolhe quais valores de `T`, `A` e `B` testar, e em que ordem, é o mecanismo de inferência.

Esse controle não é totalmente "invisível": **a ordem das cláusulas e os cortes influenciam a execução**. Em `trajeto`, as condições de cada cláusula são mutuamente exclusivas para que só uma se aplique, e em `proximo` o corte (`!`) impede respostas repetidas.

## 3. Busca

O problema tem duas buscas: **o melhor vizinho** (R2) e **uma colisão** (R5/R6).

| Busca | Funcional | Lógico |
|---|---|---|
| Melhor vizinho | `maiorIdMesmoIp` percorre os vizinhos com `accumulate` (fold), guardando o maior válido até o fim | `candidato` gera os vizinhos válidos por backtracking, e `proximo` escolhe aquele para o qual **não existe** candidato maior (negação por falha) |
| Colisão | `temColisao`: filtra
