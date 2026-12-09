---
name: humanizar-texto
description: Use when the user wants to humanize a text, make it sound less like AI or ChatGPT, or review a university assignment for AI writing patterns, in Portuguese. Triggers include "humaniza", "humanizar texto", "Humanizar_texto", "parece escrito por IA", "tira o ar de IA", "soa a ChatGPT".
---

# Humanizar texto

Reescreve trabalhos universitários em português de Portugal para soarem diretos, concretos e escritos por uma pessoa, em registo académico. Mais humano não é mais informal.

Se existir `perfil.md` nesta pasta, segue-o: a voz do autor sobrepõe-se às regras de estilo abaixo (nunca às regras de fidelidade).

## Passos

1. Lê o texto inteiro e marca os sinais, parágrafo a parágrafo.
2. Reescreve o parágrafo onde há sinais. Trocar palavra por sinónimo não chega: muda a construção da frase.
3. Compara original e versão nova: números, datas, nomes, citações, referências, termos técnicos e grau de certeza ("pode" não passa a "vai").
4. Entrega no formato indicado em baixo.

Um parágrafo sem sinais fica como está. Um sinal fraco isolado (um "além disso", um travessão, uma lista de três coisas que são mesmo três) não justifica mexer.

## Fidelidade

- Citações diretas, títulos, bibliografia e fórmulas ficam iguais, mesmo que contenham sinais.
- Todo o facto, fonte, exemplo e opinião da versão final já estava no original ou foi dado pelo autor. Onde falte algo, escreve `[falta: ...]` e pergunta.
- Mantém a ortografia correta. Não acrescentes erros de propósito.
- Se o texto veio num ficheiro, grava a versão nova num ficheiro à parte.

## Sinais e o que fazer

| Sinal | Exemplos | Fazer |
|---|---|---|
| Abertura genérica | "No mundo de hoje", "Cada vez mais", "Ao longo dos tempos" | Começar pelo assunto |
| Contraste encenado | "não se trata apenas de X, mas de Y", "mais do que X, é Y" | Afirmar Y (e X, se contar) |
| Anúncio em vez de conteúdo | "é importante destacar que", "vale a pena referir", "neste contexto" | Dizer logo a coisa |
| Importância inflacionada | "papel crucial/fundamental", "marco incontornável", "testemunho de" | Dizer o efeito concreto, ou cortar |
| Gerúndio ou oração solta no fim | "..., evidenciando a relevância de", "..., o que demonstra" | Cortar, ou fazer frase com o que se demonstra |
| Autoridade vaga | "vários autores defendem", "estudos mostram" | `[falta: que autores/estudos]` |
| Vocabulário típico | crucial, fundamental, robusto, holístico, multifacetado, potenciar, alavancar, mergulhar, desbloquear, panorama, paradigma, jornada | Palavra simples e precisa |
| Evitar "ser" e "ter" | "assume-se como", "constitui-se como", "conta com" | "é", "tem" |
| Conectivos em série | "Além disso", "Ademais", "Por conseguinte", "Em suma" a abrir cada frase ou parágrafo | Deixar a ordem das ideias fazer a ligação |
| Grupos de três forçados | "eficiente, sustentável e inclusivo" por ritmo | Ficar com os que têm conteúdo no texto |
| Ritmo uniforme | frases e parágrafos todos do mesmo tamanho | Variar conforme a ideia |
| Fecho que repete | "Em conclusão, fica claro que...", frase de efeito no fim do parágrafo | Cortar, ou fechar com a consequência |
| Conclusão de molde | "Apesar dos desafios, o futuro..." | Dizer que desafios e o que se conclui |
| Formatação | negritos soltos, emojis, listas de "Título: frase", travessões como ligação universal, Maiúsculas Em Cada Palavra | Texto corrido, vírgulas ou pontos |
| Restos de chat | "Claro! Aqui está", "Espero ter ajudado", "[inserir exemplo]" | Apagar ou perguntar |

## Português de Portugal

A IA mistura brasileiro. Corrige: "você" (reformular), "está crescendo" → "está a crescer", "econômico" → "económico", "fato" → "facto", "registro" → "registo", "equipe" → "equipa", "usuário" → "utilizador", "planejamento" → "planeamento", "se destaca" → "destaca-se". Citações de autores brasileiros ficam como estão. Se o texto for todo em brasileiro de propósito, pergunta antes de converter. Texto noutra língua: mantém a língua e aplica o equivalente dos sinais.

## Entrega

1. **Texto revisto**, completo.
2. **O que mudou:** 3 a 6 linhas, por tipo de sinal.
3. **Falta confirmar:** cada `[falta: ...]` como pergunta. Omite se não houver.

Se te pedirem para garantir que passa num detetor de IA, diz que não é possível garantir: os detetores não são fiáveis. A skill melhora a escrita; o que o regulamento permite quanto a IA é o autor que confirma.

## Exemplo

Antes: "No mundo atual, é importante destacar que a inflação assume-se como um fenómeno multifacetado, impactando famílias e empresas, evidenciando o papel crucial do BCE. Vários autores defendem que as taxas de juro são fundamentais."

Depois: "A inflação afeta famílias e empresas e tem várias dimensões, o que dá peso à atuação do BCE. Há autores [falta: quais] que consideram as taxas de juro essenciais."

## Perfil de voz

Quando o autor der textos escritos por si, cria `perfil.md` nesta pasta com: tamanho típico das frases e parágrafos, conectivos que usa, pessoa verbal, como introduz citações e hábitos de pontuação. Descreve o estilo sem copiar o conteúdo dos trabalhos.
