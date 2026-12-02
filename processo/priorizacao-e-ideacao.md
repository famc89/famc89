# Priorização de problemas, ideação e backlog — anotações do método

> Continuação de `upstream.md`. Etapas que vêm depois dos achados do mapeamento.
> Status: em construção. Prints do Figma e a dinâmica exata serão mostrados depois.

## Visão geral da sequência

1. **Ranquear os problemas** encontrados (usabilidade + produto) → escolher onde atuar.
2. **Enquadrar o problema** em forma propositiva (declaração de problema).
3. **Árvore de ideação:** problema → etapas do processo (galhos) → problemas da etapa como "Como poderíamos…?" (folhas) → ideias em forma de pergunta.
4. **Votação + defesa dos votos + decisor** escolhe as 3 melhores.
5. **Avaliação pelo time:** quanto cada ideia resolve + complexidade (scrum poker).
6. **Matriz esforço × impacto** com cálculo justificável.
7. **Resultado: backlog de produto.**

> "Essa é a primeira parte complicada de verdade": criar uma metodologia que, **com cálculos matemáticos**, categorize e ordene os principais problemas.

## 1. Ranqueamento de problemas

Dois olhares, feitos por pessoas diferentes:

### Usabilidade (designer) — grau de severidade

| Grau | Descrição |
|---|---|
| 1 | Impacta **poucos** usuários e/ou causa **pouco incômodo** ou atrasa **minutos** o processo. |
| 2 | Impacta **alguns** usuários e/ou é **bem incômodo** ou atrasa **horas a alguns dias**. |
| 3 | Impacta **vários** usuários e/ou atrasa **vários dias** ou **inviabiliza** o processo quando ocorre. |

Já aplicado em outros processos além da Liber.

### Produto (PM)

Critérios: tempo gasto, valor investido/perdido, atingimento de metas, impacto nas métricas.

## 2. Enquadramento do problema

Transformar o achado em declaração propositiva. Havia uma metodologia com **ordem específica**: o problema em si, a dor, os usuários afetados. (Lembrança parcial — a confirmar.)

Exemplo:
> "O fluxo de assinatura possui vários gargalos e etapas manuais. Isso impede que o usuário consiga assinar o termo de cessão, além de impactar o processo de capital desk, que gasta até 30 minutos em um processo manual."

## 3. Árvore de ideação

- **Raiz:** a declaração do problema.
- **Galhos:** cada etapa do processo ("Na parte de cadastro…").
- **Folhas:** cada problema da etapa, como pergunta — "Como poderíamos resolver X?"
- **Ideias:** também em forma de pergunta — "Será que poderíamos criar no cadastro uma ferramenta que transforma em boolean cada documento mapeado no processo?"
- Tempo de ideação por tema: **5 minutos**.

## 4. Votação e decisão

- Votação com número de votos proporcional ao número de participantes.
- **"Boca de urna":** cada pessoa defende seus votos.
- **Decisor** (tech lead, gerente de produto ou alguém da área afetada) escolhe as **3 melhores ideias**.
  - Autonomia total: pode seguir a maioria ou não.
  - **Precisa justificar cada escolha** — a pressão social de contrariar a maioria pesa, e a justificativa equilibra isso.

## 5. Avaliação pelo time (só o time de produto)

- **Nota de solução** por ideia: resolve **parcialmente**, **boa parte** ou **totalmente** o problema.
- **Complexidade** por scrum poker.

## 6. Matriz esforço × impacto

- **Impacto = severidade × nota de solução.**
- **Esforço = pontos do scrum poker.**
- Objetivo: **um cálculo justificável do que priorizar.**

## 7. Fases (dependências)

- Se uma solução é boa mas **depende de outra ser feita antes**, ela vai para uma **fase seguinte**.
- O **esforço dela é somado ao da fase anterior** (o custo real inclui o que a desbloqueia).
- Ex. Liber: cadastro com modelo de processo → automação do capital desk → borderô em pacote → assinatura.

## 8. Saída — fim do upstream

**Backlog priorizado e faseado de temas.** Cada item é uma direção de solução em uma linha, não uma solução detalhada. Isso é ainda **upstream**: decide *no que atuar e em que ordem*. O detalhamento é do downstream.

## Lacunas (perguntar)

- [ ] Ver no Figma: dinâmica da árvore, matriz, exemplos reais.
- [ ] Formato exato da declaração de problema (ordem: problema, dor, usuários afetados?).
- [ ] O decisor escolhe 3 ideias **por folha**, por galho ou no total?
- [x] O impacto de produto entrava? **Sim, com grande peso no impacto.** A fórmula exata não é lembrada → **vamos desenhar uma nova.**
- [ ] Definir a fórmula de impacto (usabilidade + produto, peso maior para produto) e as faixas de produto em 1–3.
- [ ] Severidade: separar "e/ou" em dimensões (alcance, intensidade, atraso)? Como combinar?
- [x] Onde termina o upstream? **No backlog priorizado e faseado de temas.**
- Obs.: o relato mistura processos de vários projetos — a skill combina o melhor de cada um.
- [ ] Valores numéricos da nota de solução (parcial/boa parte/total = 1/2/3?).
