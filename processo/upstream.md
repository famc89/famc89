# Discovery upstream — anotações do método

> Matéria-prima para as skills. Registrado a partir dos relatos de casos reais.
> Status: em construção.

## Definição (acordada)

- **Upstream (macro):** descobrir *se existe* um problema que vale resolver e *qual*. Muita incerteza no início. **Termina num backlog priorizado e faseado de temas** — direções de solução em uma linha (ex.: "criar uma configuração no cadastro do investidor para personalizar a anexação de documentos"), não soluções detalhadas. Serve para saber **no que atuar e em que ordem**.
- **Downstream (micro):** pega um tema do backlog e trata a proposta como **hipótese**: entende o problema no detalhe (tela, métricas, jornada daquela parte, entrevistas focadas), desenha a solução com o time e testa cedo. **Termina numa feature madura**, com margem de erro menor e menos ajustes. Ver `downstream.md`.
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

### O que o mapeamento revelou

- A assinatura era a **última etapa** de um processo longo: cadastro → operação → assinatura.
- **Automação falsa:** a pessoa de capital desk operava a plataforma *se passando pelo fornecedor*. Parecia automatizado, mas era "um macaco girando a manivela". Trocas de e-mail, acionamento da secretaria por WhatsApp etc.
- **Variações do processo:** cada tipo de investidor (às vezes cada investidor) tinha um processo próprio, exigindo documentos diferentes.
- **Causa raiz:** o sistema não conhecia o *modelo de processo* de cada investidor. Isso estava no cadastro, não na assinatura.

### Reenquadramento e solução

1. **Cadastro passa a registrar o modelo de processo** do investidor (etapas, documentos necessários).
2. Com isso, **o sistema executa o que era feito manualmente** pelo capital desk.
3. Só com o processo automatizado **a assinatura passou a fazer sentido**.
4. **Efeito colateral necessário:** mudar a criação de borderôs — assinatura por **pacote de títulos**, pois assinar um a um era inviável.

### Usuários finais

- Foram ouvidos **fornecedores e investidores**. Detestavam a plataforma (muito xingamento — "faz parte quando você é a cara da empresa").
- A insatisfação externa confirmou o que o mapa interno mostrava.

### Convencimento

- Contato direto com o **diretor de produto**.
- **Apresentação dos resultados do discovery** + **plano de ação por etapas** mostrando o caminho até a assinatura.
- O reenquadramento foi apresentado como *o caminho para chegar ao que foi pedido*, não como recusa do pedido.

### Linha de base (medida no discovery)

- O documento por etapa tinha campo de **tempo**.
- O capital desk **cronometrou cada operação**: 15 a 30 min, variando por investidor.
- **Risco de conhecimento concentrado:** cada operador era especialista em certos investidores e não sabia operar os outros. Férias ou demissão travavam o processo.

### Resultado

- Operações de 15–30 min passaram a ser **instantâneas e padronizadas** — o sistema faz a customização, não o operador.
- Fim da dependência de quem "sabe operar" cada investidor.
- Tempo de processo caiu consideravelmente.
- Menos pessoas necessárias na operação.
- **Economia de ~R$ 300 mil/ano em folha** (custo das horas envolvidas).

### Princípios que aparecem

- **O pedido é uma hipótese, não uma ordem.** "Crie uma feature" era uma solução; o problema real estava antes, no processo.
- **O ponto pedido costuma ser o fim da cadeia ou o sintoma.** Rastrear para trás até a causa raiz.
- **Caçar trabalho manual escondido** — o que parece automático e é feito por gente.
- **Mapear as variações, não só o caminho feliz.** Tipos de ator/cliente diferentes = processos diferentes.
- **Uma solução puxa outras.** Mudar uma etapa pode exigir mudar outras (ex.: borderô em pacote).
- **Medir o resultado em termos de negócio** (horas, custo, pessoas, tempo de ciclo).
- **Medir a linha de base durante o discovery.** Cronometrar as etapas com quem executa; é o que permite provar o resultado depois.
- **Ouvir os dois lados: quem opera e quem é atendido.** A dor externa confirma (ou contradiz) o mapa interno. Aguentar as críticas faz parte.
- **Entregar o reenquadramento como um caminho até o pedido original.** Resultados do discovery + plano por etapas que termina no que foi pedido. Ninguém ouve "não"; ouve "assim chegamos lá".
- **Procurar conhecimento concentrado em pessoas.** "Só fulano sabe fazer isso" é um risco operacional e uma oportunidade: levar o conhecimento para o sistema.

- **Mapear o processo inteiro é essencial.** O objetivo é adquirir *e compartilhar* o máximo de entendimento: fluxo, etapas, atritos, gargalos.
- **Validar o mapa com quem vive o processo.** O primeiro entendimento quase sempre está um pouco errado.
- **Capturar ideias de quem executa sem se comprometer com elas.**
- **A ferramenta de mapeamento deve ser escolhida conforme o caso** — service blueprint é a preferida, mas a skill deve avaliar alternativas.

### Referências

- Livro com urso na capa sobre mapeamento — provavelmente *Mapping Experiences*, de Jim Kalbach (O'Reilly). **A confirmar.**

### Lacunas (perguntar)

- [x] O mapeamento mudou o pedido original? **Sim — a causa estava no cadastro.**
- [x] Resultado? **~R$ 300 mil/ano, processo mais rápido, menos gente.**
- [x] Como foi aprovado? **Apresentação ao diretor de produto + plano de ação por etapas até a assinatura.**
- [x] Usuário final? **Sim, fornecedores e investidores — detestavam a plataforma.**
- [x] Como a economia foi medida? **Cronometragem das operações pelo capital desk durante o discovery.**
- [ ] Quanto tempo levou, quem participou?

## Próximas etapas

Ver `priorizacao-e-ideacao.md`: ranqueamento de problemas, árvore de ideação, votação, matriz esforço × impacto e backlog.
