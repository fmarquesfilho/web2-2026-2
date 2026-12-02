# Sistemática de Avaliação — DIM0547 Desenvolvimento de Sistemas Web II

**Período**: 2026.2 · **Docente**: Fernando Figueira Filho

---

## 1. Nota final

Média aritmética das três unidades. Não há listas de exercícios: o domínio técnico é verificado no projeto e na prova.

| Unidade | Componente | Peso |
|---------|-----------|------|
| U1 | Sprint 0 | 30% |
| | Sprint 1 | 70% |
| U2 | Prova | 100% |
| U3 | Sprint 2 (entrega final) | 100% |

São aplicadas duas provas: a prova escrita, obrigatória, e a prova de reposição, opcional e cumulativa. Vale a **maior das duas notas**, e é ela a nota da U2. A U1 fecha com a entrega da Sprint 1, e a nota da primeira prova sai antes da reposição, de modo que cada estudante conhece o próprio desempenho antes de decidir se vai refazer.

Esta divisão vale desde o ajuste de 03/10, que reduziu o semestre a três entregas: Sprint 0, Sprint 1 e Sprint 2 (ver [CRONOGRAMA.md](CRONOGRAMA.md)).

Datas de fechamento das unidades e de todas as entregas: [CRONOGRAMA.md](CRONOGRAMA.md#visão-geral).

Aprovação conforme o Regulamento dos Cursos de Graduação da UFRN: média igual ou superior a 5,0, nota igual ou superior a 3,0 em cada unidade e frequência mínima de 75%.

---

## 2. Nota de cada sprint

| Componente | Peso |
|------------|------|
| A. Entrega técnica, conforme [RUBRICAS.md](RUBRICAS.md) | 50% |
| B. Atividade no repositório | 30% |
| C. Comunicação: vídeo e *daily meeting* | 20% |

```
Nota do grupo   = 0,50·A + 0,30·B + 0,20·C
Nota individual = Nota do grupo × Fator de Participação × (1 + Bônus)   [máximo 10,0]
```

### 2.1 Ajustes aplicados na Unidade 1

Decididos pelo professor no fechamento da U1 (16 a 18/11), valem para as Sprints 0 e 1:

- **Nota mínima do grupo.** Nota do grupo entre 5,0 e 7,0 sobe para 7,0.
- **Nota mínima individual.** Se a nota do grupo pela rubrica é de pelo menos 5,0 e o fator de participação é maior que 0, a nota individual da sprint é a maior entre 7,0 e nota do grupo × fator.
- **Fator da Sprint 0.** Conta só as duas condições de commits (15% dos commits ou das linhas e commits em metade das semanas): as duas, 1,00; uma, 0,85; nenhuma, 0,50.
- **Prazo da Sprint 1.** Entregas até 20/10 foram aceitas sem desconto, e a participação foi contada até essa data.
- **O que não pôde ser conferido conta como cumprido.** Quando um item não pôde ser verificado por limitação de acesso (API fora do ar, quadro privado, vídeo que exige login), ele foi considerado atendido.
- **Docker Compose e CI opcionais na Sprint 0.** Conforme combinado com a turma, o `docker-compose.yml` e o CI deixaram de ser exigidos na Sprint 0: o critério *CI passando* e o indicador de CI verde do componente B saem do cálculo (o peso é redistribuído), e vale a maior entre a nota com e sem eles.
- **Grupos de uma pessoa.** Quem trabalhou sozinho tem fator de participação 1,00 nas duas sprints: o fator mede a divisão do trabalho no grupo, e o ritmo de commits e PRs já entra no componente B.
- **Nota da U1.** U1 = 0,3 × Sprint 0 + 0,7 × Sprint 1, arredondada para uma casa decimal. Quem teve fator maior que 0 em pelo menos uma das sprints fica com U1 de pelo menos 5,0.

Exemplo: grupo com 7,6 pela rubrica e integrante com fator 0,50 → 7,6 × 0,50 = 3,8 → nota individual 7,0. Integrante com fator 0,50 na Sprint 0 (nota 7,0) e fator 0 na Sprint 1 (nota 0) → U1 = 0,3 × 7,0 + 0,7 × 0 = 2,1 → U1 5,0.

---

## 3. Componente B — Atividade no repositório

O repositório deve permanecer público durante o semestre. Ao final de cada sprint são consideradas as métricas do período.

### 3.1 Saúde do repositório

| Indicador | Pontos |
|-----------|--------|
| CI verde na branch principal no prazo | 2,0 |
| Commits em pelo menos metade das semanas da sprint, sem concentração num único dia | 2,0 |
| Ao menos 1 pull request por integrante, integrado | 2,0 |
| Ao menos metade dos PRs com aprovação de outro integrante | 2,0 |
| Itens movimentados no quadro e vinculados a PRs | 2,0 |

Em grupos de um integrante, os dois últimos indicadores viram uso de PRs com descrição e checklist (2,0) e issues fechadas por PR referenciado (2,0).

### 3.2 Fator de Participação

Quatro condições por integrante, no período da sprint:

1. Autoria de ao menos 15% dos commits do grupo, ou de 15% das linhas líquidas alteradas
2. Commits em ao menos metade das semanas
3. Ao menos um pull request autorado e integrado
4. Ao menos uma revisão em PR de outro integrante

| Condições atendidas | Fator |
|--------------------|-------|
| 4 | 1,00 |
| 3 | 0,85 |
| 2 | 0,70 |
| 1 | 0,50 |
| 0 | 0,00 |

O fator não eleva a nota individual acima da nota do grupo.

### 3.3 Integridade

- Contribuições devem ser autoradas com o e-mail da conta GitHub declarada na Sprint 0.
- Pair programming deve usar `Co-authored-by:`.
- Contestações em até 1 semana após a divulgação da nota.

---

## 4. Componente C — Comunicação

### 4.1 Vídeo

Obrigatório em todas as sprints. Link não listado ou público no YouTube, registrado no `README.md`. Todos os integrantes devem falar.

### 4.2 Daily meeting

No fim de cada sprint, exceto na Sprint 0, o professor conversa com cada grupo no formato de uma *daily meeting*. Ela substitui as apresentações por coorte previstas no início do semestre; as coortes A e B deixam de valer.

É uma conversa rápida, **online, pelo Google Meet**. O grupo não precisa preparar nada: mostra o que fez e diz o que pretende fazer até a entrega. O professor chama os grupos um a um pelo Discord; não é preciso ficar na chamada antes da sua vez. O grupo que preferir conversar em sala avisa com antecedência e faz a sua *daily* na aula presencial anterior às sessões online.

As datas estão em [CRONOGRAMA.md](CRONOGRAMA.md#daily-meetings). As reuniões de 28 e 30/09 foram as *daily meetings* da Sprint 1.

C é a média entre o vídeo e a *daily meeting*. Na Sprint 0, C é a nota do vídeo. O docente pode dirigir perguntas a qualquer integrante sobre qualquer parte da entrega.

---

## 5. Bônus de integração

Grupos que integrarem este projeto com os de Sistemas Móveis (DIM0524) ou Processos de Software (DIM0510) recebem acréscimo de 15% na nota de cada sprint, limitado a 10,0.

Condições: declaração na Sprint 0; produto comum com repositórios vinculados nos READMEs; contribuição desta disciplina distinguível — o backend, os contratos e a infraestrutura são avaliados aqui; integração ativa durante toda a sprint avaliada.

---

## 6. Grupos

- De 1 a 4 integrantes. Cinco apenas mediante justificativa aprovada.
- Formação até a entrega da Sprint 0.
- Alterações de composição valem a partir da sprint seguinte, comunicadas antes do encerramento da sprint em curso.
- Não são aceitas alterações após a entrega da Sprint 1.

---

## 7. Provas escritas

| Prova | Data | Conteúdo |
|-------|------|----------|
| Prova escrita, obrigatória | 11/11, online (realizada) | Sprints 0 e 1: HTTP, cache, REST, arquitetura de serviços, Clean Architecture, Kotlin/Ktor ou Java/Quarkus, JPA/Exposed, Flyway, testes com Testcontainers, validação e *problem details* |
| Prova de reposição, opcional | 03 e 04/12, online | Cumulativa, Sprints 0 a 2: o conteúdo da prova escrita e mais Go, Protocol Buffers, gRPC e implantação em containers |

Ambas são individuais, com questões fechadas, online, no Multiprova. A prova escrita ficou disponível de 11/11, 10:00, a 12/11, 10:00, com 50 minutos a partir do início, para 20 questões (estava prevista presencial, em laboratório; a mudança foi avisada em 10/11). A prova de reposição tem 15 questões e fica disponível de 03/12, 10:00, a 04/12, 10:00, com 35 minutos a partir do início (adiada em um dia, por motivo de saúde do professor). Depois de iniciada, o cronômetro não pausa: comece com tempo suficiente antes do fim da janela.

A prova de reposição é aberta a qualquer estudante, inclusive a quem já obteve nota alta na primeira. Ela não substitui automaticamente a nota anterior: **vale a maior das duas**. Quem não comparecer permanece com a nota da primeira prova.

---

## 8. Prazos e revisão

- Entregas vencem às 23:59, nas datas do [cronograma](CRONOGRAMA.md#visão-geral).
- Atraso: 10% de desconto por dia corrido, até 3 dias. Após 72 horas a entrega não é aceita.
- Vale o estado do repositório no momento do prazo, pelo hash do último commit na branch principal.

---

## 9. Uso de ferramentas de IA

Permitido. Toda contribuição submetida deve ser compreendida pelo integrante que a submeteu, que pode ser questionado sobre qualquer trecho durante as *daily meetings*. Submeter conteúdo que não consegue explicar caracteriza fraude acadêmica.

O grupo mantém em `docs/uso-de-ia.md` o registro das ferramentas usadas e das tarefas em que foram aplicadas.