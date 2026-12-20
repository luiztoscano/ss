# Calendário de Aulas · Escola Eleva

Aplicação web em **um único arquivo HTML** (`calendario-escolar.html`) para montar a grade semanal e o calendário anual de aulas de uma escola. Não precisa de instalação, servidor nem internet: basta abrir o arquivo no navegador.

A identidade visual segue a da Escola Eleva: laranja `#f69324` / `#df7d27` / âmbar `#fcb140`, títulos em Libre Baskerville e textos em Hanken Grotesk (Google Fonts). Sem internet, as fontes são trocadas por Georgia / Arial e o resto funciona normalmente.

## Como usar

1. Abra `calendario-escolar.html` no Chrome, Edge, Firefox ou Safari.
2. Em **Importar / Exportar**, importe `exemplo-dados.json` (ou clique em *Carregar dados de exemplo*).
3. Escolha o ano letivo no **seletor do cabeçalho**. Ele vale para todas as telas. Depois cadastre ou ajuste **Matérias**, **Professores** e **Turmas** desse ano.

   Matérias, professores e turmas pertencem a um ano letivo. A tela **Anos letivos** mostra todos os anos. Clicar num card passa a usar aquele ano em todas as telas. *Novo ano letivo* começa vazio. **Duplicar** cria o ano seguinte a partir de um existente, com as datas avançadas um ano, e deixa escolher o que copiar: dias e horários, feriados e recessos, espaços físicos, matérias, professores, turmas, regras e grades semanais (todos marcados por padrão). A cópia é independente: mudar um ano não altera o outro. Excluir um ano exclui também o cadastro e os calendários dele.
4. Em **Grade semanal**, clique em **Gerar todas as turmas**. Ajuste à mão quando precisar:
   - **arraste** uma aula para um horário livre para movê-la, ou sobre outra aula para trocar as duas. Durante o arraste, os horários em verde não violam nenhuma restrição; os vermelhos mostram o motivo na barra acima da grade. As aulas movidas ficam fixadas (cadeado preto) e são mantidas ao gerar de novo;
   - **clique** numa célula para trocar a matéria ou o(a) professor(a), ou para fixar a aula;
   - **Desfazer** (ou Ctrl/Cmd+Z) volta a última mudança: arraste, edição ou geração.

   A aba **Professores**, ao lado da aba **Matérias** da turma, mostra a carga semanal de cada professor somando todas as turmas do ano letivo, inclusive as de outros segmentos. A barra separa esta turma das outras. Abaixo dela vêm: turmas, dias na escola, janelas (horários vagos entre aulas no mesmo dia) e aulas que ainda cabem. O filtro alterna entre *Desta turma*, *Habilitados* e *Todos*, e o painel se atualiza a cada mudança.
5. Em **Calendário anual**, veja a grade projetada sobre os dias letivos, descontados feriados e recessos.
6. Em **Importar / Exportar**, use *Exportar <ano>* para salvar só o ano selecionado ou *Exportar todos os anos* para salvar tudo.

Os dados ficam salvos no navegador (localStorage). Para levar a outro computador ou compartilhar, envie o HTML junto com o arquivo JSON exportado.

## Horários reservados

No cadastro do ano letivo, marque um horário da grade diária como **Reservado** e dê um nome (ex.: Almoço, Intervalo). Esses horários nunca recebem aulas: o gerador os ignora, arrastar uma aula para lá é recusado, e a grade mostra uma faixa com o nome. Eles também não contam como janelas dos professores nem na capacidade de aulas.

## Espaços físicos e eletivas

- **Espaços** (aba *Espaços*): ambientes únicos, como quadra ou laboratório. Uma matéria pode ter um espaço fixo, escolhido no cadastro da matéria. A lista de espaços mostra quais matérias usam cada um. Duas aulas de matérias com o mesmo espaço nunca ficam no mesmo horário, mesmo em turmas diferentes. Na *Grade semanal*, a visão **Espaço** mostra a ocupação de cada um.
- **Eletivas**: marque a matéria como *Eletiva*. Eletivas diferentes da mesma turma podem dividir o horário (cada aluno escolhe uma) e aparecem empilhadas na célula. O gerador tenta colocá-las juntas. Uma matéria comum não divide o horário com nada. Ao arrastar uma eletiva sobre outras eletivas, ela se junta a elas. Para incluir mais uma eletiva num horário, abra uma delas e use *+ Eletiva neste horário*.

## Regras e condições

Professores, matérias e turmas podem ter regras no estilo das regras de e-mail do Outlook:

> **Quando** [condições] → **fazer** [ação], **exceto se** [exceções]

- **Condições**: dia da semana, horário de início, faixa de horário, dia e horário específicos, turma, matéria, professor(a). As condições de um grupo valem juntas (E) e os grupos são alternativas (OU).
- **Ações**: permitir somente, bloquear (obrigatórias); preferir, evitar (preferências com peso); máximo de aulas por dia e máximo de aulas seguidas (limites).
- **Exemplo**: "Maria só pode dar aula às terças às 15h e às quintas às 17h" = *Permitir somente* quando *dia e horário* é Ter 15:00 ou Qui 17:00.

## Modelo de dados (JSON)

| Entidade      | Coleção       | Descrição |
|---------------|---------------|-----------|
| Ano Letivo    | `schoolYears` | período, dias letivos (`weekdays` 1–7), horários diários (`timeSlots`, com `reserved` e `label` opcionais), feriados (`holidays`) |
| Espaço físico | `rooms`       | `schoolYearId`, nome |
| Matéria       | `subjects`    | `schoolYearId`, nome, cor, `roomId` (opcional), `elective`, `rules` |
| Professor     | `teachers`    | `schoolYearId`, `subjectIds` habilitados, `maxWeeklyLessons`, `rules` |
| Turma         | `classes`     | `schoolYearId`, `requirements` (matéria, aulas/semana, professor opcional), `rules` |
| Calendário    | `calendars`   | um por turma e ano letivo, com `allocations` |
| Slot          | `slot`        | `{ weekday, timeSlotId }`: dia da semana + horário |
| Alocação      | `allocations` | slot + `subjectId` + `teacherId` + `locked` |

A aba *Importar / Exportar* mostra o esquema completo comentado.

Arquivos antigos, de antes de matérias e professores terem `schoolYearId`, são convertidos ao importar. Com um só ano, o cadastro passa a pertencer a ele. Com vários anos, o cadastro é copiado para cada ano.

## Gerador

O gerador respeita a ocupação da turma e do professor, as habilitações, a carga máxima semanal e as regras obrigatórias e de limite. Ele usa uma busca com retrocesso (backtracking) que começa pelas exigências mais restritas e se orienta pelas preferências, por espalhar a mesma matéria pela semana e por equilibrar a carga diária. Se a busca não fecha dentro do limite de passos, uma heurística gulosa com reinícios aloca o que for possível e informa o que faltou e por quê. Aulas fixadas e grades de outras turmas são mantidas.
