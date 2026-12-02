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

## Lacunas (perguntar)

- [ ] BB: como era o objetivo (formato)? Quem participava da matriz CSD?
- [ ] BB: como se decidia em qual etapa do double diamond cada teste entrava?
- [ ] BB: o que acontecia quando uma hipótese era invalidada?

- [ ] Caso Banco do Brasil.
- [ ] Como o teste de usabilidade era feito (quantos usuários, roteiro, critérios de sucesso)?
- [ ] Quanto tempo durava um downstream típico?
- [ ] O que era entregue para o delivery (handoff)?
