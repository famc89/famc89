# Discovery upstream — anotações do método

> Matéria-prima para as skills. Registrado a partir dos relatos de casos reais.
> Status: em construção.

## Definição (acordada)

- **Upstream:** descobrir *se existe* um problema que vale resolver e *qual*. Muita incerteza no início.
- **Downstream:** com objetivo e problema claros, descobrir *qual a melhor solução* e validá-la antes do delivery.
- Ciclo: Discovery (upstream → downstream) → Delivery → Teste/aprendizado → repete.
- Primeira etapa de qualquer projeto: **diagnosticar em que fase ele está.**

## Caso 1 — Liber: assinatura de termos de cessão (risco sacado)

**Pedido inicial:** criar uma feature de assinatura de termos de cessão.
**Contexto:** recém-chegado na empresa.

### O que foi feito (em ordem)

1. **Desk research** — documentação interna existente. Usada inclusive para montar o roteiro de entrevista.
2. **Entrevistas internas** com os times que operavam o processo.
3. **Mapeamento do processo** — service blueprint: etapas, atores, interno vs. externo, dependências (plataformas externas).
4. **Documento detalhado por etapa**, com os campos:
   - O que acontece
   - Envolvidos
   - Ferramentas
   - Tempo
   - Recursos
   - Card de **gargalo/problema** (quando houver)
   - **Oportunidades de melhoria** (inclusive sugestões de quem executa a etapa — registradas, não necessariamente adotadas; viram insumo para ideação)
5. **Validação do mapa com os entrevistados** — ajustes onde o entendimento inicial divergia.
6. **Perspectiva do usuário** (ideal): entrevistas, métricas, Hotjar, dados de acesso.

### Princípios que aparecem

- **Mapear o processo inteiro é essencial.** O objetivo é adquirir *e compartilhar* o máximo de entendimento: fluxo, etapas, atritos, gargalos.
- **Validar o mapa com quem vive o processo.** O primeiro entendimento quase sempre está um pouco errado.
- **Capturar ideias de quem executa sem se comprometer com elas.**
- **A ferramenta de mapeamento deve ser escolhida conforme o caso** — service blueprint é a preferida, mas a skill deve avaliar alternativas.

### Referências

- Livro com urso na capa sobre mapeamento — provavelmente *Mapping Experiences*, de Jim Kalbach (O'Reilly). **A confirmar.**

### Lacunas (perguntar)

- [ ] O mapeamento mudou o pedido original ("criar uma feature")?
- [ ] Como se foi do mapa para a escolha do problema? Critérios de priorização?
- [ ] Houve contato com o usuário final (cedentes/fornecedores) nesse caso?
- [ ] Qual foi o resultado e o que fez disso um sucesso?
- [ ] Quanto tempo levou, quem participou?
