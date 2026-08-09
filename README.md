# STACK — Aprende Layout no Framer

Jogo de 18 níveis que ensina flexbox através do painel **Layout / Stack** do Framer, em vez de código.
O aluno mexe nas propriedades reais do Framer (Direction, Distribute, Align, Wrap, Gap, Padding) até os
cartões encaixarem nos alvos tracejados. Depois de acertar, aparece o CSS equivalente.

Um único ficheiro: `index.html`. Sem build, sem dependências instaladas.

---

## 1. Pôr online no GitHub Pages

1. Cria um repositório novo (ex.: `stack-framer`).
2. Envia o `index.html` para a raiz.
3. **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
4. Ao fim de ~1 minuto fica em `https://<utilizador>.github.io/stack-framer/`.

Funciona já assim. Sem Firebase configurado, a classificação é **local** — cada aluno só vê a sua.
Para uma tabela partilhada por toda a turma, faz o passo 2.

---

## 2. Ligar o Firebase (classificação partilhada)

1. [console.firebase.google.com](https://console.firebase.google.com) → **Add project** (podes desligar o Analytics).
2. **Build → Firestore Database → Create database → Start in production mode** → escolhe a região `eur3 (europe-west)`.
3. No projeto: ícone **⚙ → Project settings → Your apps → `</>` (Web)** → regista a app → copia o objeto `firebaseConfig`.
4. Abre o `index.html`, procura `COLA_AQUI` (linha ~330) e substitui o bloco todo pelo teu:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "stack-xxxx.firebaseapp.com",
  projectId: "stack-xxxx",
  storageBucket: "stack-xxxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:1234:web:abcd"
};
```

5. **Firestore → Rules** → cola isto e publica:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /scores/{doc} {
      allow read: if true;
      allow create: if request.resource.data.score is number
                    && request.resource.data.score <= 1800
                    && request.resource.data.name is string
                    && request.resource.data.name.size() <= 28;
      allow update, delete: if false;
    }
  }
}
```

Só permite criar e ler. Ninguém apaga nem edita resultados de outros — nem sequer os seus.

6. **Firestore → Settings → Authorized domains** (ou Authentication → Settings): acrescenta
   `<utilizador>.github.io`.

Não te preocupes com a `apiKey` estar visível no código — no Firebase Web ela é um identificador
público, não um segredo. Quem protege é o bloco de regras acima.

### Limpar a tabela entre turmas
Firestore → coleção `scores` → selecionar documentos → apagar. Ou cria um projeto por ano letivo.

---

## 3. Pontuação

| | |
|---|---|
| Nível resolvido | 100 pontos |
| Cada "Verificar" falhado | −10 pontos (mínimo 30 por nível) |
| Nível saltado ou por resolver | 0 pontos |
| Máximo possível | 1800 |

Não há cronómetro. O aluno pode navegar livremente pelos números no topo, saltar um nível e voltar
mais tarde — saltar não bloqueia nada, só marca a amarelo. O ecrã final mostra resolvidos,
por resolver e tentativas falhadas, para veres onde a turma tropeçou.

---

## 4. O que cada nível cobre

| Nível | Foco | Em CSS |
|---|---|---|
| 1–2 | Direction | `flex-direction` |
| 3–6 | Distribute (start / center / end / between / around / evenly) | `justify-content` |
| 7–8 | Align no eixo perpendicular | `align-items` |
| 9–10 | As três propriedades combinadas; como Align muda de sentido num Stack vertical | — |
| 11–12 | Gap, sozinho e a competir com Distribute | `gap` |
| 13–14 | Padding uniforme e por lado (cadeado) | `padding` |
| 15–16 | Wrap e grelha improvisada | `flex-wrap` |
| 17 | Stack dentro de Stack — agrupar ícone + título | `<div>` com `display:flex` próprio |
| 18 | Dois grupos aninhados + Width Fit vs Fill | `align-self: stretch` |

Os níveis 17 e 18 abrem um painel de **Camadas** com os comandos **Stack selection** e **Ungroup**.
O aluno seleciona duas ou mais camadas (na lista ou no próprio frame) e agrupa-as, tal como no Framer.
São os únicos níveis em que mexer nas propriedades não chega — é preciso mudar a estrutura.

O nível 6 (Around vs Evenly) e o 18 (Fit vs Fill) são os que costumam gerar discussão. Vale a pena
parar a turma nesses dois. No 17, a pergunta boa a fazer antes de o resolverem é: *que propriedade
do Stack põe estes dois elementos lado a lado?* — a resposta é que não existe nenhuma, e é esse o
ponto do nível.

> O Framer não tem inversão de ordem (`row-reverse`). Por isso não há nenhum nível sobre isso —
> o jogo só ensina o que existe mesmo no painel.

---

## 5. Mexer nos níveis

Todos os níveis estão no array `LEVELS`, dentro do `index.html`. Cada um:

```js
{
  t:"Título",
  d:"Enunciado.",
  cards:[C("avatar",120,42), C("button",86,42)],  // tipo, largura, altura
  open:["dir","dist"],        // que linhas do painel ficam ativas
  init:{dir:"v"},             // estado de partida
  sol:{dir:"h",dist:"center"} // estado-alvo
}
```

Tipos de cartão: `avatar`, `button`, `image`, `text`, `line`.
Chaves de `open`: `dir`, `dist`, `align`, `wrap`, `gap`, `pad`, `size` (Width/Height Fit ou Fill).

Para um nível com stacks aninhadas, troca-se `sol` por `nested:true` e uma `tree` — os números são
índices do array `cards`:

```js
{
  t:"...", d:"...", nested:true,
  cards:[C("image",36,36,"Icon"), C("text",150,26,"Title"), C("line",340,10,"Texto")],
  open:["dir","align","gap"],
  init:{dir:"v",gap:14,pad:[32,32,32,32]},          // como o aluno começa (tudo plano)
  tree:{                                            // o alvo
    props:{dir:"v",gap:14,pad:[32,32,32,32]},
    kids:[ {name:"Header", stack:{dir:"h",align:"center",gap:16}, kids:[0,1]}, 2 ]
  }
}
```

Um Stack criado com **Stack selection** nasce sempre em `{dir:"h", gap:10, align:"start", w:"fit"}` —
convém desenhar o alvo a contar com isso, para o aluno ter mesmo trabalho a fazer.
O frame tem 460×345 unidades fixas e é escalado por CSS — se somares larguras acima de 460
sem `wrap`, os cartões transbordam (que é exatamente o que o nível 15 usa de propósito).

A verificação não compara propriedades nem estrutura, compara **posições dos cartões**. Se o aluno chegar ao mesmo
resultado visual por outro caminho — ou com um agrupamento diferente — conta como certo, tal como no
Flexbox Froggy.
Se acrescentares níveis, atualiza o `18` no cabeçalho (`<span>/18 · </span>`) e o limite
`score <= 1800` nas regras do Firestore.
