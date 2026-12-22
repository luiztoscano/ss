# Calendário de Aulas · Escola Eleva

Aplicação web em **um único arquivo HTML** (`calendario-escolar.html`) para montar a grade semanal e o calendário anual de aulas de uma escola. Não precisa de instalação, servidor nem internet: basta abrir o arquivo no navegador.

A identidade visual segue a da Escola Eleva: laranja `#f69324` / `#df7d27` / âmbar `#fcb140`, títulos em Libre Baskerville e textos em Hanken Grotesk (Google Fonts). Sem internet, as fontes são trocadas por Georgia / Arial e o resto funciona normalmente.

## Como usar

1. Abra `calendario-escolar.html` no Chrome, Edge, Firefox ou Safari.
2. Em **Configurações › Importar**, importe `exemplo-dados.json`, escolhendo o arquivo ou colando o conteúdo (ou use *Carregar dados de exemplo* em *Configurações › Manutenção*).
3. Escolha o ano letivo no **seletor do cabeçalho**. Ele vale para todas as telas. Depois cadastre ou ajuste **Espaços**, **Matérias**, **Turmas**, **Professores** e **Eventos** desse ano, nessa ordem. No cadastro do professor você indica as matérias e as turmas em que ele pode lecionar (*Todas as turmas*, ou só as marcadas). O gerador só usa o professor nessas turmas, inclusive dentro de uma agrupadora. Uma aula colocada à mão fora delas aparece como conflito.

   As cinco telas têm o mesmo formato. A tabela ocupa a altura da janela e rola por dentro, com o cabeçalho fixo. A barra acima do cabeçalho tem, à esquerda, a **pesquisa**, que ignora acentos e busca também nas matérias, professores, turmas e espaço de cada linha.

   - **Ordenar:** clique no título da coluna (crescente, decrescente, sem ordem).
   - **Filtrar:** o funil ao lado do título abre os valores existentes na coluna. Marque um ou mais; o funil ativo fica laranja e *Limpar filtros* desfaz a pesquisa e todos os filtros.
   - **Paginar:** à direita da barra ficam *Por página* (10, 25, 50, 100), os botões de primeira, anterior, próxima e última página (desabilitados quando não há para onde ir) e o botão *Novo*. O cabeçalho e o rodapé da tabela ficam fixos; só as linhas rolam. O rodapé tem a legenda à esquerda (cores das matérias normais, eletivas e agrupadoras, e os símbolos da tela) e, à direita, quantos itens estão na tela contra o total da lista (ex.: "10 de 16 professores"), em laranja quando a pesquisa, um filtro ou a paginação esconde parte da lista.

   O título de cada coluna mostra, ao passar o mouse, a descrição completa (ex.: *Aulas/sem.*: aulas por semana somando todas as turmas).

   Matérias, professores e turmas pertencem a um ano letivo. A tela **Anos letivos** mostra todos os anos. Clicar num card passa a usar aquele ano em todas as telas. *Novo ano letivo* começa vazio. **Duplicar** cria o ano seguinte a partir de um existente, com as datas avançadas um ano, e deixa escolher o que copiar: dias e horários, feriados e recessos, espaços físicos, matérias, professores, turmas, regras e grades semanais (todos marcados por padrão). A cópia é independente: mudar um ano não altera o outro. Excluir um ano exclui também o cadastro e os calendários dele.
4. Em **Grade**, use o menu **Gerar** (à direita do cabeçalho): *Gerar esta turma*, *Gerar todas as turmas* e a opção *Manter aulas fixadas*. Ao lado ficam **Desfazer** e o menu **Grade** da turma em foco (*Fixar todas as aulas*, *Desafixar todas as aulas*, *Limpar grade*). O menu **Exportar** abre a exportação da grade em foco (turma, professor, matéria ou espaço; veja *Exportar arquivo* abaixo), ou a imprime: só a grade, numa página A4 inteira em paisagem. Ajuste à mão quando precisar:
   - **arraste** uma aula para um horário livre para movê-la, ou sobre outra aula para trocar as duas. Durante o arraste, os horários em verde não violam nenhuma restrição; os vermelhos mostram o motivo na barra acima da grade. As aulas movidas ficam fixadas (cadeado preto) e são mantidas ao gerar de novo;
   - **clique** numa célula para trocar a matéria ou o(a) professor(a), ou para fixar a aula;
   - **clique no +** de uma célula vazia para criar uma aula, em qualquer visão. O editor tem *Turma*, *Matéria* e *Professor(a)*, nessa ordem; o campo da própria visão vem escolhido e travado (a turma na visão *Turma*, o(a) professor(a) na *Professor(a)*, a matéria na *Matéria*; na *Espaço*, nenhum). Fora da visão *Turma*, o campo *Turma* lista só as turmas livres no horário (sem aula nem evento), primeiro as que têm a matéria da visão; na *Professor(a)*, só as turmas em que ele(a) pode lecionar, e as matérias dele(a). O + só aparece onde há turma livre. A aula nova vem sem fixar (marque *Fixar esta aula* para mantê-la ao gerar de novo). Numa aula que já existe, a turma fica travada;
   - **Desfazer** (ou Ctrl/Cmd+Z) volta a última mudança: arraste, edição ou geração.
   - o painel ao lado da grade tem a aba **Conflitos (N)**, com os conflitos do ano letivo agrupados por turma (a turma em foco primeiro). Clicar num conflito abre a aula para corrigir. As aulas com conflito também ficam com borda vermelha na grade;
   - as visões **Turma**, **Professor(a)**, **Matéria** e **Espaço** mostram a semana de cada um. A visão **Matéria** junta as aulas da matéria em todas as turmas (inclusive dentro de agrupadoras) e mostra, por turma, as aulas alocadas, também as de dentro de cada agrupadora. Escolhendo uma agrupadora (ex.: *Flex*), ela mostra os horários dela em todas as turmas.

   A aba **Professores**, ao lado da aba **Matérias** da turma, mostra a carga semanal de cada professor somando todas as turmas do ano letivo, inclusive as de outros segmentos. A barra separa esta turma das outras. Abaixo dela vêm: turmas, dias na escola, janelas (horários vagos entre aulas no mesmo dia) e aulas que ainda cabem. O filtro alterna entre *Desta turma*, *Habilitados* e *Todos*, e o painel se atualiza a cada mudança.
5. Em **Calendário**, veja o ano letivo da escola dia a dia: a grade projetada sobre os dias letivos, descontados feriados e recessos. A tela cabe na janela: os indicadores ficam no painel acima dos meses, os meses rolam dentro do próprio painel e o painel lateral tem as abas Dia, Matérias, Feriados e Eventos. Dias com evento em datas (data única, quinzenal, mensal ou com período) ficam em lilás. As visões *Todos / Turma / Professor(a) / Matéria / Espaço / Eventos* funcionam como filtro: *Todos* mostra a escola inteira (todas as turmas); nas demais, escolha o item e ficam coloridos só os dias em que ele tem atividade (os outros ficam brancos). Feriados e recessos aparecem em todas as visões. Os indicadores, a aba Dia, as matérias e os eventos acompanham a visão; *Turma* mostra o calendário próprio da turma. O menu **Exportar** (arquivo ou impressão) segue o filtro: a escola inteira, uma turma, um(a) professor(a), uma matéria, um espaço, todos os eventos ou um só.
6. Em **Relatórios**, escolha um relatório no menu lateral, filtre e use *Imprimir* (ou salve como PDF na janela de impressão):
   - **Cumprimento da matriz**: por turma e matéria, aulas previstas e alocadas por semana, situação e aulas e horas no ano. Filtros por série, turma e *Só pendências*. O total da turma conta horários: uma aula de agrupadora conta uma vez.
   - **Carga docente**: por professor(a), aulas por semana, carga máxima, ocupação, dias na escola, janelas e aulas e horas no ano. Filtro por matéria.
   - **Ocupação dos espaços**: por espaço, horários ocupados na semana, ocupação, dia mais cheio e aulas e horas no ano.
   - **Grades para impressão**: as grades semanais das turmas ou dos professores escolhidos, uma por página.

   As horas usam a duração da aula definida em **Configurações › Parâmetros** (padrão 50 minutos). As aulas no ano vêm da projeção do calendário, sem feriados, recessos e aulas canceladas por eventos.
7. Em **Configurações › Exportar**, escolha *Somente <ano>* ou *Todos os anos letivos* e baixe o arquivo, ou copie o JSON para a área de transferência. Em **Configurações › Importar**, escolha um arquivo ou cole o JSON.
8. Em **Configurações › Prompts**, escreva o que quer mudar nos dados (ex.: "crie a turma 9A com as matérias da 8A") e use *Copiar prompt*. O prompt leva uma persona, o contexto, todos os dados, o modelo de dados, as regras de integridade, passos, formato da resposta e uma verificação final. Cole-o numa LLM e importe o JSON da resposta em **Configurações › Importar**, com *Substituir todos os dados*.

Os dados ficam salvos no navegador (localStorage). Para levar a outro computador ou compartilhar, envie o HTML junto com o arquivo JSON exportado.

## Calendários do ano letivo

Um ano letivo pode ter **vários calendários** (por exemplo, *Integral* e *Turno da tarde*), e cada turma escolhe qual seguir no cadastro da turma. Cada calendário tem seus dias letivos, seus horários (inclusive os reservados) e seus feriados e recessos.

No editor do ano letivo (*Anos letivos* → *Editar*):
- no topo ficam o nome e as datas de início e término das aulas;
- à esquerda, a lista de calendários, com *+ Novo calendário*;
- à direita, o calendário selecionado: nome, resumo (aulas por dia e por semana, dias letivos, turmas) e duas abas:
  - **Semana e horários**: dias letivos, linha do tempo do dia e tabela de horários com duração calculada. *+ Aula* e *+ Intervalo* acrescentam no fim do dia, e *Gerar sequência* cria a grade de uma vez. Horários sobrepostos ou com término antes do início ficam destacados e impedem salvar;
  - **Feriados e recessos**: *+ Feriados nacionais* inclui os feriados do período (inclusive Carnaval, Sexta-feira Santa e Corpus Christi). Também é possível copiar de outro calendário. Cada linha mostra quantos dias letivos se perdem.

Professores e espaços são compartilhados entre calendários: os conflitos são verificados pelo horário real. Assim, 13:50–14:40 de um calendário conflita com 14:00–14:50 de outro.

## Horários reservados

Em cada calendário, marque um horário do dia como **Reservado** e dê um nome (ex.: Almoço, Intervalo). Esses horários nunca recebem aulas: o gerador os ignora, arrastar uma aula para lá é recusado, e a grade mostra uma faixa com o nome. Eles também não contam como janelas dos professores nem na capacidade de aulas.

## Espaços físicos, eletivas e agrupadoras

- **Espaços** (aba *Espaços*): ambientes únicos, como quadra ou laboratório. Uma matéria pode ter um espaço fixo, escolhido no cadastro da matéria. A lista de espaços mostra quais matérias usam cada um. Duas aulas de matérias com o mesmo espaço nunca ficam no mesmo horário, mesmo em turmas diferentes. Na *Grade*, a visão **Espaço** mostra a ocupação de cada um.
- **Tipo da matéria**: no cadastro da matéria, *Normal*, *Eletiva* ou *Agrupadora*. A lista de Matérias mostra o tipo de cada uma. Eletiva é só uma marcação: a matéria funciona como uma normal, e as agrupadoras escolhem se a aceitam.
- **Agrupadora** (ex.: *Flex*): reserva horários da turma para outras matérias, escolhidas na grade. Tem nome, cor e regras (por exemplo, "Flex só às sextas"), não tem professor nem espaço, e tem a lista das **matérias que fazem parte dela**, escolhidas entre as normais, as eletivas ou ambas. A lista de Matérias mostra essas matérias junto da agrupadora. Ela entra no cadastro da turma com a quantidade de aulas por semana. Na *Grade*, ao clicar num horário dela, você escolhe as matérias que o compõem (só as aceitas), cada uma com seu professor. Cada matéria ocupa o tempo do professor e o espaço físico da matéria, como uma aula comum. Os conflitos aparecem para cada matéria no próprio editor e também nos conflitos da grade. Para criar um horário de agrupadora num horário vazio, clique nele e escolha a agrupadora como matéria. Ao incluir matérias, o horário fica fixado, e assim gerar a grade de novo não desfaz a composição. Pode haver várias agrupadoras no ano (ex.: *Flex* e *Eletiva*, esta só com eletivas).
- **Aulas dentro de uma agrupadora**: no cadastro da turma, cada agrupadora aparece com as matérias dela logo abaixo, e cada matéria diz quantas aulas tem dentro da agrupadora, além das suas aulas/semana (ex.: Matemática com 5 aulas/semana e, sob o Flex, 2 de 2). As matérias de uma agrupadora acontecem em paralelo nos horários dela, por isso cada uma tem no máximo as aulas da agrupadora. Uma matéria que só existe dentro de agrupadoras (como as eletivas) aparece só ali; com 0 aulas, ela sai da turma ao salvar. O(a) professor(a) de uma matéria que também tem aulas próprias é o(a) mesmo(a) das duas. O gerador cria os horários da agrupadora onde a maioria dos professores dessas matérias está livre (respeitando as regras dela) e distribui as matérias neles, com um professor livre naquele horário. Num horário fixado, ele mantém as matérias já escolhidas e só acrescenta as que faltam. Como a mesma matéria não aparece duas vezes no mesmo horário de uma agrupadora, o cadastro avisa quando uma matéria pede mais aulas do que a turma tem dessa agrupadora por semana. O painel *Matérias* da grade mostra o andamento na coluna *Agrup.*. Nas visões *Professor(a)* e *Espaço*, as matérias aparecem com o nome da agrupadora.
- Ao mudar o tipo de uma matéria em uso, o sistema pede confirmação: uma matéria que vira agrupadora deixa de ter professores e as aulas dela na grade ficam vazias, para escolher as matérias; uma agrupadora que vira normal perde as matérias escolhidas nos horários dela.

## Exportar arquivo

Em **Grade** e **Calendário**, *Exportar › Exportar arquivo…* exporta a visão que está na tela. Escolha:

- **Formato**: *Agenda (ICS)*, para importar no Google Agenda, no Outlook ou no Calendário da Apple (horário de São Paulo), ou *Dados (JSON)*. O JSON do *Calendário* é dia a dia; o da *Grade* é a semana, sem datas.
- **Incluir**: *Aulas*, *Eventos* e *Feriados e recessos* (na agenda, como eventos de dia inteiro). A visão *Matéria* não tem eventos, e a *Eventos* não tem aulas. Na agenda, ficam de fora as aulas substituídas por eventos e, na de um(a) professor(a), as que seguem com TA.
- **Período**: o ano letivo todo ou só um trecho.

O nome do arquivo diz a visão e o período (ex.: `agenda-turma-6a-2027.ics`). As escolhas ficam guardadas enquanto o app está aberto.

## Eventos

Eventos, como reuniões, assembleias e palestras, ocupam o horário dos professores e das turmas escolhidos e o espaço físico, se houver. No cadastro você define:

- **Repetição**:
  - *Data única*, com a data.
  - *Semanal*: a cada quantas semanas (1 = toda semana, 2 = quinzenal…) e em quais **dias**. Cada dia marcado ganha um horário; *Todos* marca todos os dias de aula, e o **+** do horário inclui outro no mesmo dia.
  - *Mensal*: a cada quantos meses, num dia do mês (ex.: dia 15) ou num dia da semana (ex.: primeira quarta-feira, última sexta-feira). Em meses mais curtos, o dia 31 vale como o último dia.
- **Período** (*De* / *Até*), nos eventos semanais e mensais: o ano letivo todo ou só um trecho dele. Feriados e dias sem aula são pulados. Nos eventos quinzenais, mensais ou com período, o cadastro lista as datas; clique numa delas para pular ou incluir.
- **Exceções**, nos eventos de toda semana: datas em que o evento não acontece (ex.: toda segunda, exceto 08/03). O horário continua reservado na grade, então a turma, os professores e o espaço ficam livres nesses dias, inclusive para um evento em datas.
- **Duração**: quantos horários de aula seguidos o evento ocupa. Ele não atravessa intervalo nem almoço.
- **Turmas, professores, espaço** e, com mais de um calendário, o **calendário** cujos horários o evento usa.
- **Horários**: escolhidos à mão, cada um com conflitos mostrados na hora, ou deixados para o gerador (*Automático* ou, nos semanais, o número de horários escolhidos pelo gerador). Um horário marcado como *Fixo* não muda ao gerar.
- **Regras**: as mesmas do editor de regras, só com condições de dia e horário (ex.: "Permitir somente quarta à tarde").

Só o evento de **toda semana do ano letivo inteiro** reserva o horário na grade; abaixo, é o *evento semanal*. Os demais (data única, quinzenais, mensais ou com período) são *eventos em datas* e funcionam, em cada data, como o de data única: substituem as aulas das suas turmas, e as aulas dos seus professores em outras turmas seguem com TA.

Ao gerar **todas as turmas**, o gerador escolhe primeiro os horários dos eventos semanais que não estão fixos, onde todos os participantes estão livres. Ele respeita as regras do evento e as regras de dia e horário (bloquear / permitir somente) dos professores e das turmas. Depois aloca as aulas em volta. Se alguma aula ficar de fora, ele tenta outros horários para os eventos e fica com o melhor resultado. O evento em datas é posicionado por último, nos seus dias, no horário que tira menos aulas das turmas. Ao gerar uma só turma, os eventos ficam onde estão.

Na *Grade*, os eventos semanais aparecem, com fundo listrado, nas visões *Turma*, *Professor(a)* e *Espaço*; clique para editar. Conflitos de eventos semanais aparecem no grupo *Eventos* da aba *Conflitos*, junto com os eventos semanais ainda sem horário. Os eventos em datas não entram nos conflitos da grade: os problemas deles (espaço ocupado por uma aula naquele dia, professor em outro evento, feriado, data ou horário a definir) aparecem na aba *Eventos* do *Calendário* e no selo *conflito* da lista de eventos. Professores de um evento em datas que têm aula naquele horário não geram conflito: a aula acontece com TA. No *Calendário*, o dia com conflito ganha borda vermelha. Os editores de aula e de Flex avisam, em *Em datas específicas*, quando um evento em datas vai usar o espaço da matéria naquele horário. No *Calendário*, o dia com evento em datas fica em lilás e o evento aparece na aba *Eventos*. Na aba *Dia*, o evento aparece entre as aulas, e as aulas da turma que ele substitui aparecem riscadas, fora dos totais. Um evento em datas só com professores não cancela aulas: o dia também fica em lilás, o evento aparece na aba *Eventos*, e as aulas desses professores continuam, com a observação *Aula com TA*. As aulas/semana da turma passam a contar os horários de eventos semanais. Um evento não conta na carga máxima de aulas do professor.

## Regras e condições

Professores, matérias e turmas podem ter regras no estilo das regras de e-mail do Outlook:

> **Quando** [condições] → **fazer** [ação], **exceto se** [exceções]

- **Condições**: dia da semana, horário de início, faixa de horário, dia e horário específicos, turma, matéria, professor(a). As condições de um grupo valem juntas (E) e os grupos são alternativas (OU).
- **Ações**: permitir somente, bloquear (obrigatórias); preferir, evitar (preferências com peso); máximo de aulas por dia e máximo de aulas seguidas (limites).
- **Exemplo**: "Maria só pode dar aula às terças às 15h e às quintas às 17h" = *Permitir somente* quando *dia e horário* é Ter 15:00 ou Qui 17:00.
- **Exceções**: quando uma exceção vale, a regra não se aplica àquela aula. Em *Permitir somente*, isso libera a aula. Exemplo do Flex no exemplo: uma regra da manhã (6A, 7A e 8A às 11:10) com exceção para a 6B, e outra da tarde (6B às 13:00) com exceção para as demais turmas. Sem as exceções, cada regra bloquearia o Flex das turmas da outra.

## Modelo de dados (JSON)

| Entidade      | Coleção       | Descrição |
|---------------|---------------|-----------|
| Parâmetros    | `settings`    | `lessonMinutes`: duração da aula em minutos (1 a 240, padrão 50), usada nas horas dos relatórios |
| Série         | `grades`      | `id`, `name`. Vale para todos os anos letivos; a ordem da lista é a ordem das séries. Sem tela de cadastro: edite no JSON. Arquivos sem `grades` começam com Infantil 1 a 5 e 1º a 12º ano |
| Ano Letivo    | `schoolYears` | nome, período, `calendars` (um ou mais) |
| Calendário    | `schoolYears[].calendars` | nome, dias letivos (`weekdays` 1–7), horários (`timeSlots`, com `reserved` e `label` opcionais), feriados (`holidays`) |
| Espaço físico | `rooms`       | `schoolYearId`, nome |
| Matéria       | `subjects`    | `schoolYearId`, nome, cor, `roomId` (opcional), `elective` (marcação de eletiva), `group` (só nas agrupadoras: `{ regular, elective, subjectIds }`, os tipos aceitos e as matérias que fazem parte), `rules` |
| Professor     | `teachers`    | `schoolYearId`, `subjectIds` habilitados, `classIds` habilitadas (`null` = todas), `maxWeeklyLessons`, `rules` |
| Turma         | `classes`     | `schoolYearId`, `calendarId`, `gradeId` (série, ou `null`; em arquivos sem o campo, vem do início do nome: "6º Ano A" → 6º ano), `requirements` (matéria, aulas/semana, professor opcional, `groupLessons`: aulas dentro de cada agrupadora, por id), `rules` |
| Evento        | `events`      | `schoolYearId`, nome, cor, `recurrence` (`weekly`, `monthly` ou `once`), `interval`, `perWeek`, `date`, `until`, `monthly` (`{ by: "day", day }` ou `{ by: "weekday", ordinal, weekday }`), `excludedDates`, `duration`, `calendarId`, `roomId`, `teacherIds`, `classIds`, `placements` (`{ weekday, timeSlotId, locked }`; em `once` e `monthly`, só `timeSlotId`), `rules` |
| Grade semanal | `timetables`  | uma por turma e ano letivo, com `allocations` |
| Slot          | `slot`        | `{ weekday, timeSlotId }`: dia da semana + horário |
| Alocação      | `allocations` | slot + `subjectId` + `teacherId` + `locked`; numa agrupadora, `items` com `subjectId` e `teacherId` de cada matéria |

*Configurações › Modelo de dados* mostra o esquema completo comentado (versão 3). Arquivos da versão 1 são convertidos ao importar: os dias, horários e feriados do ano viram o calendário principal, e `calendars` (as grades) passa a se chamar `timetables`.

Arquivos da versão 2 são convertidos ao importar: a Flex pré-cadastrada vira uma matéria agrupadora "Flex" (com a cor e as regras dela) que aceita normais e eletivas, e `flexLessons` vira `groupLessons`. Agrupadoras sem `subjectIds` ficam com as matérias já usadas nelas (nas turmas e na grade). Em arquivos anteriores ao Flex, as matérias eletivas de cada turma viram um Flex com a maior carga semanal entre elas, e os horários que elas dividiam viram aulas Flex com essas matérias.

Arquivos antigos, de antes de matérias e professores terem `schoolYearId`, são convertidos ao importar. Com um só ano, o cadastro passa a pertencer a ele. Com vários anos, o cadastro é copiado para cada ano.

## Gerador

O gerador respeita a ocupação da turma e do professor, as habilitações, a carga máxima semanal e as regras obrigatórias e de limite. Matérias com dias e horários obrigatórios (regra *Permitir somente* na matéria, ou na turma citando a matéria) são inegociáveis e entram primeiro, em um horário que a regra permita. Se o professor ou o espaço já estiver ocupado em outra turma, a aula é alocada assim mesmo, e o relatório aponta a inconsistência com um link para gerar a outra turma de novo. Só ficam de fora quando a regra libera menos horários do que as aulas semanais, ou quando a própria turma já usa esses horários; o relatório explica cada caso. Em seguida, ele usa uma busca com retrocesso (backtracking) que começa pelas exigências mais restritas e se orienta pelas preferências, por espalhar a mesma matéria pela semana e por equilibrar a carga diária. Se a busca não fecha dentro do limite de passos, uma heurística gulosa com reinícios aloca o que for possível e informa o que faltou e por quê. Aulas fixadas e grades de outras turmas são mantidas.
