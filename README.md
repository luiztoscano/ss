# Calendário de Aulas · Escola Eleva

Aplicação web em **um único arquivo HTML** (`calendario-escolar.html`) para montar a grade semanal e o calendário anual de aulas de uma escola. Não precisa de instalação, servidor nem internet: basta abrir o arquivo no navegador.

A identidade visual segue a da Escola Eleva: laranja `#f69324` / `#df7d27` / âmbar `#fcb140`, títulos em Libre Baskerville e textos em Hanken Grotesk (Google Fonts). Sem internet, as fontes são trocadas por Georgia / Arial e o resto funciona normalmente.

## Como usar

1. Abra `calendario-escolar.html` no Chrome, Edge, Firefox ou Safari.
2. Em **Importar / Exportar**, importe `exemplo-dados.json` (ou clique em *Carregar dados de exemplo*).
3. Cadastre ou ajuste **Anos letivos**, **Matérias**, **Professores** e **Turmas**.
4. Em **Grade semanal**, clique em **Gerar todas as turmas**. Ajuste à mão quando precisar:
   - **arraste** uma aula para um horário livre para movê-la, ou sobre outra aula para trocar as duas. Durante o arraste, os horários em verde não violam nenhuma restrição; os vermelhos mostram o motivo na barra acima da grade. As aulas movidas ficam fixadas 🔒 e são mantidas ao gerar de novo;
   - **clique** numa célula para trocar a matéria ou o(a) professor(a), ou para fixar a aula;
   - **Desfazer** (ou Ctrl/Cmd+Z) volta a última mudança: arraste, edição ou geração.
5. Em **Calendário anual**, veja a grade projetada sobre os dias letivos, descontados feriados e recessos.
6. Use **Exportar JSON** para salvar ou compartilhar os dados.

Os dados ficam salvos no navegador (localStorage). Para levar a outro computador ou compartilhar, envie o HTML junto com o arquivo JSON exportado.

## Regras e condições

Professores, matérias e turmas podem ter regras no estilo das regras de e-mail do Outlook:

> **Quando** [condições] → **fazer** [ação], **exceto se** [exceções]

- **Condições**: dia da semana, horário de início, faixa de horário, dia e horário específicos, turma, matéria, professor(a). As condições de um grupo valem juntas (E) e os grupos são alternativas (OU).
- **Ações**: permitir somente, bloquear (obrigatórias); preferir, evitar (preferências com peso); máximo de aulas por dia e máximo de aulas seguidas (limites).
- **Exemplo**: "Maria só pode dar aula às terças às 15h e às quintas às 17h" = *Permitir somente* quando *dia e horário* é Ter 15:00 ou Qui 17:00.

## Modelo de dados (JSON)

| Entidade      | Coleção       | Descrição |
|---------------|---------------|-----------|
| Ano Letivo    | `schoolYears` | período, dias letivos (`weekdays` 1–7), horários diários (`timeSlots`), feriados (`holidays`) |
| Matéria       | `subjects`    | nome, cor, `rules` |
| Professor     | `teachers`    | `subjectIds` habilitados, `maxWeeklyLessons`, `rules` |
| Turma         | `classes`     | `schoolYearId`, `requirements` (matéria, aulas/semana, professor opcional), `rules` |
| Calendário    | `calendars`   | um por turma e ano letivo, com `allocations` |
| Slot          | `slot`        | `{ weekday, timeSlotId }`: dia da semana + horário |
| Alocação      | `allocations` | slot + `subjectId` + `teacherId` + `locked` |

A aba *Importar / Exportar* mostra o esquema completo comentado.

## Gerador

O gerador respeita a ocupação da turma e do professor, as habilitações, a carga máxima semanal e as regras obrigatórias e de limite. Ele usa uma busca com retrocesso (backtracking) que começa pelas exigências mais restritas e se orienta pelas preferências, por espalhar a mesma matéria pela semana e por equilibrar a carga diária. Se a busca não fecha dentro do limite de passos, uma heurística gulosa com reinícios aloca o que for possível e informa o que faltou e por quê. Aulas fixadas e grades de outras turmas são mantidas.
