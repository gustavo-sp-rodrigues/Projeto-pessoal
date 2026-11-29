# Roteiro de explicação — preencher_kpis() e media_categoria()

## 1. Onde as funções entram no projeto

As duas funções estão em `public/js/dashboard.js`.

Quando a página carrega, carregar_comentarios() faz uma consulta à API:

```text
GET /comentarios/por_local/:id_local
→ src/routes/comentarios.js
→ src/controllers/comentarioController.js
→ src/models/comentarioModel.js
→ MySQL
→ resposta JSON com avaliações
→ preencher_kpis(), desenhar_grafico() e listar_comentarios()
```

O banco fornece as avaliações. As médias são calculadas no JavaScript do navegador. As funções explicadas aqui não fazem INSERT nem alteram o banco.

KPI significa indicador-chave de desempenho. Neste projeto, os cartões mostram a nota média e a quantidade de avaliações do local.

## 2. Dados usados no exemplo

Uma lista é um vetor. Cada posição contém um objeto com os dados de uma avaliação.

```js
let lista_avaliacoes = [
    { nota_localizacao: "5", nota_estrutura: "4", nota_ambiente: "3" },
    { nota_localizacao: "3", nota_estrutura: "2", nota_ambiente: "5" }
];
```

O exemplo usa notas em texto porque as colunas do script atual são CHAR. A primeira avaliação está na posição 0 e a segunda na posição 1. lista_avaliacoes.length vale 2.

## 3. preencher_kpis(lista_avaliacoes)

### Código atual

```js
function preencher_kpis(lista_avaliacoes) {
    let soma = 0;
    let total_notas = 0;

    for (let indice = 0; indice < lista_avaliacoes.length; indice++) {
        let avaliacao = lista_avaliacoes[indice];
        soma += Number(avaliacao.nota_localizacao)
            + Number(avaliacao.nota_estrutura)
            + Number(avaliacao.nota_ambiente);
        total_notas += 3;
    }

    let media;
    if (total_notas > 0) {
        media = (soma / total_notas).toFixed(1);
    } else {
        media = "0.0";
    }

    document.getElementById("kpi_media").innerHTML = "nota média<br>" + media + "/5";
    document.getElementById("kpi_total").innerHTML = "avaliações recebidas<br>" + lista_avaliacoes.length;
}
```

### Explicação passo a passo

1. **Parâmetro:** lista_avaliacoes recebe a lista retornada pela API para o local escolhido.
2. **Acumuladores:** soma e total_notas começam em zero. Um guarda a soma dos valores; o outro conta quantas notas entram no cálculo.
3. **Repetição:** o for começa com indice igual a 0, continua enquanto indice for menor que o tamanho da lista e aumenta indice em 1 depois de cada volta.
4. **Acesso ao vetor:** lista_avaliacoes[indice] pega a avaliação da posição atual.
5. **Conversão:** Number() transforma o texto da nota em número. Sem isso, "5" + "4" produz "54", enquanto Number("5") + Number("4") produz 9.
6. **Acumulação:** soma += valor equivale a soma = soma + valor. As três categorias são somadas ao acumulador.
7. **Quantidade de notas:** total_notas += 3 porque cada avaliação contém três categorias.
8. **Média:** divide a soma pela quantidade de notas, quando essa quantidade é maior que zero.
9. **Formatação:** toFixed(1) arredonda e formata com uma casa decimal. Seu resultado é texto, apropriado para exibir no cartão.
10. **Lista vazia:** se não existem notas, a função mostra "0.0" e evita dividir por zero.
11. **Interface:** getElementById() encontra os cartões; innerHTML atualiza seu conteúdo. A tag br cria uma quebra de linha.

### Cálculo com os dados do exemplo

| Volta | Notas da avaliação | Soma acumulada | Total de notas |
|---|---|---|---|
| Primeira | 5 + 4 + 3 = 12 | 12 | 3 |
| Segunda | 3 + 2 + 5 = 10 | 22 | 6 |

```text
Média geral = 22 / 6 = 3,666...
Exibição com uma casa decimal = 3.7/5
Quantidade de avaliações = 2
```

**Atenção:** duas avaliações não são duas notas. Neste exemplo, são duas avaliações contendo seis notas.

### Fala sugerida para a banca

> “Esta função recebe as avaliações do local. Uso um for para percorrer o vetor, converto as três notas de cada avaliação em números e acumulo os valores. Como cada avaliação tem três categorias, acrescento três à quantidade de notas. Depois divido a soma pela quantidade, formato com uma casa decimal e atualizo os dois cartões. Se a lista estiver vazia, mostro zero sem dividir por zero.”

## 4. media_categoria(lista_avaliacoes, campo)

### Código atual

```js
function media_categoria(lista_avaliacoes, campo) {
    let soma = 0;
    let quantidade = 0;

    for (let indice = 0; indice < lista_avaliacoes.length; indice++) {
        let avaliacao = lista_avaliacoes[indice];
        let nota = Number(avaliacao[campo]);

        if (!isNaN(nota) && nota > 0) {
            soma += nota;
            quantidade++;
        }
    }

    if (quantidade == 0) {
        return 0;
    } else {
        return Number((soma / quantidade).toFixed(1));
    }
}
```

### Explicação passo a passo

1. **Dois parâmetros:** lista_avaliacoes é o vetor; campo é o nome da categoria, como "nota_estrutura".
2. **Acumuladores:** soma guarda os valores aceitos, e quantidade conta quantas notas passaram pela condição.
3. **Repetição:** o for percorre as avaliações, da mesma forma que na função anterior.
4. **Propriedade escolhida:** avaliacao[campo] acessa o campo cujo nome está na variável. Quando campo vale "nota_estrutura", é equivalente a avaliacao.nota_estrutura. Isso permite usar uma única função para três categorias.
5. **Conversão:** Number() transforma o valor da categoria em número.
6. **Condição:** isNaN(nota) verifica se o resultado é NaN, isto é, “não é um número”. O símbolo ! inverte esse resultado. O operador && exige que as duas condições sejam verdadeiras: a nota não pode ser NaN e precisa ser maior que zero.
7. **Contagem:** quantidade++ aumenta o contador em 1 somente quando a nota é aceita.
8. **Retorno:** se nenhuma nota for aceita, retorna 0. Caso contrário, divide a soma pela quantidade e arredonda com uma casa decimal.
9. **Número para o gráfico:** toFixed(1) produz texto. O Number() externo converte esse texto novamente em número, que será usado nos dados do gráfico.

### Chamadas feitas por desenhar_grafico()

```js
let medias = [
    media_categoria(lista_avaliacoes, "nota_localizacao"),
    media_categoria(lista_avaliacoes, "nota_estrutura"),
    media_categoria(lista_avaliacoes, "nota_ambiente")
];
```

| Categoria | Cálculo | Resultado numérico |
|---|---|---|
| Localização | (5 + 3) / 2 | 4 |
| Estrutura | (4 + 2) / 2 | 3 |
| Ambiente | (3 + 5) / 2 | 4 |

O vetor medias fica [4, 3, 4]. Cada posição corresponde a uma barra. Um número não mantém visualmente o zero decimal de “4.0”; esse detalhe depende da formatação do gráfico.

### Fala sugerida para a banca

> “Esta função calcula a média de uma categoria. Recebe a lista e o nome do campo que quero consultar. Com avaliacao[campo], reaproveito a mesma função para localização, estrutura e ambiente. Percorro o vetor e acumulo as notas que passam pela condição. Retorno zero se não houver notas aceitas; caso contrário, retorno a média arredondada como número. A função desenhar_grafico chama essa função três vezes para montar as barras.”

## 5. Diferença entre as funções

| Aspecto | preencher_kpis() | media_categoria() |
|---|---|---|
| O que calcula | Média das três categorias juntas | Média de uma categoria escolhida |
| Parâmetros | Lista de avaliações | Lista e nome do campo |
| Quantidade usada | Três notas por avaliação | Uma nota aceita por avaliação |
| Resultado | Atualiza os cartões no HTML | Retorna um número para o gráfico |
| Lista vazia | Mostra média 0.0 e total 0 | Retorna 0 |

## 6. Limitação real do código atual

preencher_kpis() soma todas as três notas e sempre conta três por registro. media_categoria() ignora notas zero, negativas e não numéricas, mas ainda aceita valores positivos acima de 5 e notas fracionárias.

Portanto, as condições atuais **não garantem notas inteiras entre 1 e 5**. Também não garantem consistência entre o KPI e as categorias quando os registros são inválidos.

Exemplo: em uma avaliação com notas 5, 0 e 5, o KPI geral mostra 3.3/5, enquanto a categoria Estrutura retorna zero por não ter notas aceitas. Nesse caso, zero significa ausência de nota aceita na categoria, não uma avaliação válida de zero estrelas.

A melhoria proposta em `docs/plano_melhorias_projeto.md` é validar a entrada no frontend e backend e adotar o mesmo critério nos dois cálculos. Esta explicação descreve o código atual; essa melhoria ainda não foi implementada.

## 7. Exercícios para demonstrar entendimento

1. Explique por que o índice começa em zero e por que a condição usa < em vez de <=.
2. Com uma avaliação 5/4/3, calcule manualmente o KPI geral e as três médias.
3. Com duas avaliações 5/4/3 e 3/2/5, explique por que o divisor do KPI é 6, e não 2.
4. Explique o resultado de cada função com uma lista vazia.
5. Explique a diferença entre innerHTML e return neste fluxo.
6. Mostre qual argumento mudar para calcular Estrutura em vez de Ambiente.
7. Explique por que Number() aparece antes da soma e depois de toFixed() na segunda função.
8. Identifique a limitação das notas inválidas e explique como uma regra de entrada pode preveni-la.

Use o roteiro como apoio e pratique com suas próprias palavras. A banca pode pedir uma alteração ao vivo, conforme o PDF do projeto individual.
