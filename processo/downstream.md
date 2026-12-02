# Discovery downstream — anotações do método

> Começa com um tema do backlog priorizado do upstream.
> Status: em construção. O caso do Banco do Brasil (criação de um processo de discoveries para painéis analíticos) ainda será contado.

## Ideia central

**Tratar a proposta de solução como hipótese e testar se e como ela funciona.** Sair do macro (processo inteiro) para o micro (aquela parte do processo, aquela tela).

## Sequência (relato inicial)

1. **Entender o problema no detalhe** — escopo, gargalos, etc.
   - Desk research (inclui tudo o que saiu do upstream).
   - Tela atual e **métricas daquela tela**.
   - **Jornada do usuário naquela parte** (ex.: cadastro).
   - **Entrevistas focadas** naquela parte específica do processo.
2. **Levar o problema para o time** antes de qualquer wireframe.
3. **Desenho de solução com o time de tech.** Se houver muito debate, roda-se uma dinâmica parecida com a da ideação do upstream.
4. **Telas e wireframes.**
5. **Teste de usabilidade bem cedo.**
6. **Alta fidelidade** — pulando a média fidelidade, por velocidade.
7. **Saída:** feature madura, margem de erro menor, menos ajustes.

## Princípios

- **Devs participam do desenho da solução.** Eles veem o usuário, se relacionam com ele (**efeito da vítima identificável**), entendem o porquê e contribuem. "Ninguém melhor do que eles para pitacar." Resultado: muito feedback positivo do time.
- **Testar cedo**, ainda em wireframe.
- **Velocidade importa.** O discovery foi permitido porque a assertividade gera economia e, no longo prazo, reduz prazo (menos retrabalho e menos soluções inócuas). Demorar demais quebra esse argumento — por isso pular a média fidelidade.

## Processo de criação de discoveries (caso Banco do Brasil — relato inicial)

1. **Entendimento do problema.**
2. **Um grande objetivo.**
3. **Perguntas de discovery** derivadas do objetivo.
4. **Matriz CSD** (Certezas, Suposições, Dúvidas) a partir das perguntas.
   - **Certeza** → vira documentação.
   - **Suposição / dúvida** → vira **hipótese**.
5. **Cada hipótese ganha:** forma de validar + **métrica de sucesso**.
6. **Cada teste é encaixado numa etapa do double diamond** → sabe-se o que fazer, quando, quais hipóteses testar e como validar/invalidar.

Exemplo:

| Campo | Conteúdo |
|---|---|
| Dúvida | Qual a idade média do nosso usuário? |
| Hipótese | Nosso usuário tem entre 20 e 40 anos. |
| Teste | Entrevista com usuários / análise dos usuários cadastrados. |
| Métrica de sucesso | Validada se X% dos usuários estiverem nessa faixa. |

Princípio: **o plano do discovery é um plano de hipóteses.** Cada atividade existe para validar ou invalidar algo — nada é feito "porque sempre se faz".

### Respostas

- **Objetivo:** era algo como "resolver o problema levantado no upstream" ou "viabilizar a solução do backlog" (lembrança incerta). No BB o contexto era **top-down** — pouco espaço para debater o que seria entregue. **Formato a propor** (ver abaixo).
- **Etapa do double diamond:** "onde faz sentido". Teste de ideação entra na ideação.
  - Regra prática para a skill: hipóteses sobre o **problema** → primeiro diamante (descobrir/definir); sobre a **solução** → segundo diamante (desenvolver/entregar).
- **Hipótese invalidada = descobrimos uma forma de errar.** Dois desfechos:
  1. **A invalidação já traz a resposta** (ex.: descobrimos a faixa etária real) → vira **certeza** → documentação.
  2. **Não traz a resposta** → nasce **nova hipótese** (geralmente mais forte), novo teste, nova métrica → volta ao ciclo.

### Proposta de formato do objetivo (a validar)

> **Viabilizar [tema do backlog] para [quem é afetado], de modo que [resultado mensurável, a partir da linha de base do upstream], respeitando [restrições: prazo, tecnologia, regulação].**

Ex.: "Viabilizar a assinatura de termos de cessão para fornecedores e investidores, de modo que a operação do capital desk caia de 15–30 min para menos de 1 min por operação, respeitando as exigências documentais de cada investidor."

Em contexto top-down (objetivo imposto), a skill não discute o objetivo: o trabalho é **torná-lo mensurável** e **expor as suposições escondidas nele** (elas entram na CSD).

## Lacunas (perguntar)

- [ ] Validar o formato de objetivo proposto.
- [x] Quem participa da matriz CSD? **Idealmente o time todo** — quanto mais contextos e visões, melhor a matriz. Às vezes é inviável (ex.: BB); aí é **julgamento do designer** decidir quem chamar e como compensar.

## Princípio: onde a skill para e o designer decide

A skill propõe, estrutura e calcula. **Decisões que dependem de contexto (quem envolver, quando abrir mão do ideal, o que o ambiente político permite) ficam com o designer.** A skill deve sinalizar esses pontos explicitamente em vez de decidir sozinha.

- [ ] Caso Banco do Brasil.
- [ ] Como o teste de usabilidade era feito (quantos usuários, roteiro, critérios de sucesso)?
- [ ] Quanto tempo durava um downstream típico?
- [ ] O que era entregue para o delivery (handoff)?
