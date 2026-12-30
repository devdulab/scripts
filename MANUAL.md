<!-- Este manual é gerado a partir de publico/MANUAL.md do repositório de trabalho: edições feitas direto aqui são apagadas na próxima publicação. -->
# Manual dos scripts DevDu

Guia rápido de cada script: **para que serve**, **o que deixar aberto antes de começar**, **o passo a passo** e os
**cuidados**. Para instalar, veja o [README](README.md).

## Antes de começar (vale para todos)

- **Onde fica o script:** ao abrir o sistema, aparece uma **lingueta colorida** no canto direito da tela, com o ícone
  DevDu e a **sigla** do script. Clique nela para abrir o painel. As abas ficam na lateral do painel.
- **Mesmo navegador:** quando o script passa de um sistema para outro (SEI → SIAFI, por exemplo), os sistemas precisam
  estar **logados no mesmo navegador**, cada um na sua aba. Os scripts conversam entre as abas sozinhos.
- **Janela principal:** no SEI, o painel aparece na janela principal (a tela com a lista de processos ou com a árvore do
  processo), não nas janelas que abrem por cima.
- **Teste primeiro:** os scripts que gravam alguma coisa começam em **modo teste/simulação**. Faça a primeira rodada
  assim, confira e só depois desligue.
- **Nada em dobro:** os scripts que registram (empenho, SF, NP, documento no SEI) guardam o que já fizeram. Se algo
  parar no meio, rode de novo: eles continuam de onde pararam. Quando o sistema não responde a um registro, o script
  **não repete sozinho**: confira no sistema e informe no painel se registrou ou não.
- **Dúvidas e problemas:** fale com a Dulce informando o nome do script e a versão (no rodapé do painel). Muitos
  scripts têm o botão **Copiar diagnóstico** ou **Copiar log**: mande junto.

## Resumo: onde cada script começa

| Script | Sigla | Comece em | Deixe também aberto |
|---|---|---|---|
| [Boletim Interno](#boletim-interno) | BI | SCDP, no relatório "Afastamentos a Serviço" em HTML | SEI, no processo do boletim |
| [Cadastro de Diárias](#cadastro-de-diárias) | CD | SEI, no processo das Solicitações de Diárias | SCDP |
| [Consulta Viagens SCDP](#consulta-viagens-scdp) | CV | SEI, no processo das Solicitações de Diárias | SCDP |
| [Faturamento SCDP](#faturamento-scdp) | FS | SCDP, qualquer tela | — |
| [Prestação de Contas SCDP](#prestação-de-contas-scdp) | PC | SCDP, qualquer tela | — |
| [Comparador de Faturas](#comparador-de-faturas) | CF | SCDP, qualquer tela | — (arquivos no computador) |
| [Conferência de Hospedagem](#conferência-de-hospedagem) | CH | SEI | — |
| [Empenho Suprimento](#empenho-suprimento) | ES | SEI | Contratos.gov.br |
| [Concessão Suprimento](#concessão-suprimento) | CS | SEI | SIAFI |
| [Prestação de Contas Suprimento](#prestação-de-contas-suprimento) | PC | SEI | SIAFI e Contratos.gov.br |
| [Instrumento de Cobrança (Planilha)](#instrumento-de-cobrança-planilha) | IP | Contratos.gov.br, no contrato aberto | — |
| [Instrumento de Cobrança (Gercont)](#instrumento-de-cobrança-gercont) | IG | Gercont, nas notas do contrato | Contratos.gov.br, no contrato aberto |
| [Liquidação Contratos SECOM](#liquidação-contratos-secom) | LS | Contratos.gov.br, na lista de instrumentos de cobrança | SEI |
| [Liquidação Geral](#liquidação-geral) | LG | Contratos.gov.br, na lista de instrumentos de cobrança | SEI e Gercont |
| [Prazo pelo Termo de Recebimento](#prazo-pelo-termo-de-recebimento) | PT | SEI, no Controle de Processos | — |
| [Conferência GEROP](#conferência-gerop) | CG | SIAFI, na transação GEROP | Consulta Optantes (Receita) e SEI |
| [NPs Pendentes](#nps-pendentes) | NP | SIAFI, na transação CONDH | — |
| [Inclui Nota de Empenho](#inclui-nota-de-empenho) | NE | SEI, no processo | SIAFI (CONNE) e Contratos logados em outras abas |
| [Apropria Folha de Pagamento](#apropria-folha-de-pagamento) | FP | SIAFI | — |
| [Realização SECOM](#realização-secom) | RS | SIAFI, na transação CONDH | SEI |
| [Tributos Pendentes SECOM](#tributos-pendentes-secom) | TP | SECOMWEB, no memorando → Informar alíquotas | — (arquivo do cadastro no computador) |
| [Reinf Envio em Lote](#reinf-envio-em-lote) | RE | e-CAC (página inicial) e depois o Reinf Web | Assinador SERPRO |

As duas "PC" não se confundem: a da Prestação de Contas SCDP só aparece no SCDP, e a da Prestação de Contas
Suprimento, no SEI e no SIAFI.

---

## Diárias e viagens

### Boletim Interno

**Para que serve:** pega o relatório de afastamentos do SCDP e gera no SEI o "Boletim de Concessão de Diárias", em
texto pesquisável e com o CPF mascarado.

**Abra antes:** no SCDP, o relatório **Afastamentos a Serviço** gerado em **HTML** (a lingueta só aparece nessa
página). Depois, no SEI, o **processo do boletim**.

**Passo a passo:**
1. No SCDP, gere o relatório em HTML. Na página do relatório, lingueta **BI** → **Capturar relatório**.
2. No SEI, abra o processo do boletim.
3. Lingueta **BI** → aba **Boletim**: confira o resumo, informe o **nº do boletim** (o script sugere o seguinte ao
   último) e clique em **Gerar boletim neste processo**.
4. Confira o documento criado. A aba **PCDPs** mostra a lista por unidade, para conferência.

**Cuidados:**
- O boletim é sempre **público** e com o **CPF mascarado**, com o relatório inteiro do período.
- O nº do boletim no SEI é diferente do nº do relatório no SCDP.
- Se o documento já tiver PCDPs desse relatório, o script recusa gravar de novo.
- Na aba **Outras**: carregar o arquivo HTML, gravar num documento já existente ou copiar para colar no editor.

### Cadastro de Diárias

**Para que serve:** lê as Solicitações de Diárias no SEI, consulta as PCDPs no SCDP e, para cada viajante, **altera a
prestação de contas** ou **cadastra a viagem**, anexando o ofício. Também exporta o Relatório > Viagem do SCDP para o
Excel.

**Abra antes:** o **SEI** com o processo das Solicitações de Diárias aberto e o **SCDP** logado em outra aba.

**Passo a passo:**
1. Na primeira vez, aba **Unidades SEI → SCDP**: preencha a equivalência entre a sigla da unidade no SEI e o órgão no
   SCDP (o botão **Copiar órgãos do SCDP**, no SCDP, ajuda) e salve.
2. No SEI, lingueta **CD** → aba **Extrair**: informe os números SEI das Solicitações de Diárias e clique em
   **Extrair dados**.
3. Confira a triagem de cada viajante (**Cadastrar**, **Alterar**, **Manual**, **Revisar**). Corrija o que for preciso
   com **Editar CPF** e **Editar período**.
4. No SCDP, lingueta **CD** → aba **Triagem**: **Consultar PCDPs** e depois **Alterar marcadas** ou **Cadastrar
   marcadas**.
5. Alguns cliques ficam com você, de propósito: **Pesquisar** do proposto, **Salvar** da aba Proposto e
   **Encaminhar**. Depois de encaminhar, clique em **Já encaminhei: próximo**.
6. Para o Excel: no SCDP, abra **Relatório > Viagem** e use a caixa do canto inferior esquerdo (**Coletar este
   relatório** → **Baixar Excel**).

**Cuidados:**
- PCDP que já tem diárias ou reembolso no SCDP vem desmarcada, com alerta vermelho.
- CPF repetido no documento é só alerta: marque a linha certa.
- Abas **Propostos** e **Auxílio**: dados por CPF para as exceções (função que não indica o posto, auxílio-alimentação
  diferenciado).
- Se uma etapa travar, use **Copiar diagnóstico** e mande para a Dulce.

### Consulta Viagens SCDP

**Para que serve:** confere no SCDP se cada viajante das Solicitações de Diárias tem PCDP e traz o nº, as diárias, as
passagens e o total, numa tabela para o Excel. Só consulta, não altera nada.

**Abra antes:** o **SEI** com o processo aberto e o **SCDP** logado em outra aba.

**Passo a passo:**
1. Na primeira vez, aba **Unidades SEI → SCDP**: cole a tabela de equivalência (sigla do SEI ; órgão do SCDP) e salve.
2. No SEI, lingueta **CV** → aba **Extrair**: informe os números SEI das Solicitações de Diárias e clique em
   **Extrair dados**.
3. No SCDP, lingueta **CV** → aba **Consulta** → **Consultar PCDPs**. O SCDP recarrega várias vezes: deixe a aba
   trabalhar.
4. Volte ao SEI: a tabela mostra o resultado de cada viajante. **Copiar tabela** e cole no Excel.

**Cuidados:**
- Só vão para o SCDP os viajantes com CPF, período e órgão do SCDP definidos.
- Resultado: **encontrada**, **divergente** (período diferente), **não cadastrada** ou **erro** (erro não quer dizer que
  a PCDP não existe).

### Faturamento SCDP

**Para que serve:** para uma lista de órgãos e UGRs num período, pesquisa o Relatório de Conferência da Fatura em cada
empenho e agência e junta tudo num Excel, um bilhete por linha.

**Abra antes:** o **SCDP**, em qualquer tela (o script abre o relatório sozinho).

**Passo a passo:**
1. Lingueta **FS** → aba **Faturamento**: informe a lista (por exemplo, `Órgão; 110001, 110002`, ou o órgão numa linha e
   as UGRs nas seguintes; `>` para órgão dentro de outro) e o período.
2. Clique em **Iniciar**. **Parar** interrompe e **Continuar** retoma.
3. No fim, o Excel é baixado (abas **Faturamento** e **Resumo**). **Baixar Excel** gera de novo.

**Cuidados:**
- Na **Config.**, informe as agências de viagem usadas (vazio = todas). Isso reduz bastante as pesquisas.
- O Resumo avisa quando a soma dos bilhetes não bate com o total da fatura.
- O Excel gerado serve de planilha para o **Comparador de Faturas**.

### Prestação de Contas SCDP

**Para que serve:** percorre uma lista de órgãos e **encaminha** as prestações de contas cujo **"Solicitado por"**
está na lista de nomes informada.

**Abra antes:** o **SCDP**, em qualquer tela.

**Passo a passo:**
1. Lingueta **PC** → aba **Prestação**: informe os órgãos (um por linha; vazio = o órgão do topo) e os nomes do
   **Solicitado por** (um por linha, obrigatório).
2. Clique em **Iniciar**. **Parar** interrompe e **Continuar** retoma.
3. Confira a lista de resultados: encaminhada, outro solicitante ou erro.

**Cuidados:**
- O script só escolhe e encaminha: não marca viagem realizada nem mexe em valores ou empenho.
- Se o SCDP pedir, ele preenche a **data prevista de publicação** vazia (31/12 do ano) e as justificativas (como a de
  prestação fora do prazo) com o texto da **Config.** (padrão "FINALIZADA NESTA DATA").
- **Config. → "Eu clico em Encaminhar"**: o script abre, confere e preenche, e você mesmo clica em Encaminhar.
- Órgão em que o seu perfil não tem acesso é pulado, com aviso.

### Comparador de Faturas

**Para que serve:** compara as faturas em PDF da agência de viagens com a planilha de faturamento do SCDP e mostra as
divergências, o quadro de tributação e o agrupamento por nota de empenho (SIORG e centro de custo) para o SIAFI.

**Abra antes:** o **SCDP**, em qualquer tela. Tenha no computador o **.zip da agência** (ou os PDFs soltos) e a
**planilha de faturamento do SCDP** (.xlsx, por exemplo a gerada pelo Faturamento SCDP).

**Passo a passo:**
1. Lingueta **CF** (ou **Ctrl+Shift+F**) → aba **Comparar**.
2. Arraste o .zip e a planilha para a área tracejada (ou clique nela para escolher os arquivos).
3. Clique em **Comparar** e confira o relatório. Se precisar, ajuste a nota de empenho de algum item.
4. Baixe o relatório em **Excel** ou **HTML**, ou copie o quadro de tributação para colar no Excel.

**Cuidados:**
- Os arquivos **não saem do computador**: tudo é feito no navegador.
- O leitor foi feito para o layout de fatura da agência atual. Se a agência mudar o PDF, avise.
- **Config.**: tabela de NE × SIORG e exceções de centro de custo por viajante. **Exportar/Importar** passa a mesma
  configuração para os colegas.

### Conferência de Hospedagem

**Para que serve:** confere as faturas de hotel com o extrato de hóspedes e os documentos do SEI e monta as listas
(com e sem nomes) para colar nos processos.

**Abra antes:** o **SEI** (os processos de qualquer unidade são abertos pela pesquisa rápida).

**Passo a passo:**
1. Lingueta **CH** → aba **Faturas**: informe o processo das faturas e o dos extratos. Inclua uma linha por fatura
   (**+ Fatura**: nº, hotel, valor e nº SEI do extrato). **Listar documentos** ajuda a achar os extratos.
2. **Ler o extrato**: o script faz uma leitura inicial (com OCR, se for digitalizado) e abre a **tabela** com o extrato
   ao lado. Complete e corrija na tabela (Enter desce; dá para colar do Excel).
3. Aba **Conferência**: os hóspedes aparecem em ordem alfabética. Abra no SEI o documento onde a pessoa aparece e
   **clique no campo nº SEI** do hóspede: o script pega o número e o processo do documento aberto. Marque a situação.
4. **Copiar lista com nomes** / **Copiar lista sem nomes** e cole no editor do SEI.

**Cuidados:**
- O OCR é só a leitura inicial: confira sempre a tabela com o extrato.
- **Config. → Exportar a conferência** guarda tudo num arquivo para retomar depois (**Importar conferência…**). O
  arquivo tem nomes de pessoas: guarde em local interno.
- Confira o **ano** na Config. (as datas do extrato costumam vir sem ano).

---

## Suprimento de fundos

A ordem é: **Empenho Suprimento** → **Concessão Suprimento** → **Prestação de Contas Suprimento**. Cada um lê os
despachos que o anterior deixou no processo.

### Empenho Suprimento

**Para que serve:** lê os despachos de pedido no SEI, faz **emissão, reforço ou anulação** dos empenhos de suprimento
no Contratos.gov.br e devolve ao processo o despacho com as NEs.

**Abra antes:** o **SEI** (janela principal) e o **Contratos.gov.br** logado em outra aba. Na primeira vez, o
Tampermonkey pede permissão para o script acessar o Contratos: permita.

**Passo a passo:**
1. Lingueta **ES** → aba **Execução**: informe os números SEI dos despachos de pedido e clique em **Ler documentos**.
2. Confira a tabela: operação, UG, CPF, naturezas, valores, UGR, PTRES, fonte, amparo legal e plano interno.
3. Clique em **Executar** e acompanhe o log.
4. O despacho de retorno é criado em cada processo (sem assinatura) e, se houver bloco na **Config.**, incluído nele.

**Cuidados:**
- Executar de novo só refaz o que faltou: o registro evita empenho e despacho em duplicidade.
- NE cancelada direto no Contratos: marque **emitir de novo** na linha.
- **Config.**: listas de UGR e PTRES, padrões por processo e bloco de assinatura.
- A caixa de números só esvazia pelo botão **Limpar**.

### Concessão Suprimento

**Para que serve:** lê as solicitações de concessão no SEI, **emite ou reforça os SF** no SIAFI e gera o despacho de
devolução no processo.

**Abra antes:** o **SEI** e o **SIAFI** logado em outra aba.

**Passo a passo:**
1. No SEI, lingueta **CS** → aba **Concessões**: informe o nº SEI de cada solicitação, um por linha (opcional: o 2º nº
   da linha é o despacho de retorno do empenho), e clique em **Ler documentos**.
2. Confira cada cartão: tipo, período, destino, câmbio, **Concessão** ou **Reforço**. Desmarque **enviar** no que não
   for agora.
3. **Enviar fila para o SIAFI**.
4. No SIAFI, lingueta **CS** → aba **Fila de SF**: confira e clique em **Emitir SFs**. Em **modo teste** (padrão), o
   script preenche e para antes do Registrar.
5. Com a aba do SEI aberta, o **despacho de devolução** é gerado sozinho quando os SF são registrados (ou pelo botão
   **Gerar despachos prontos**) e incluído no bloco de assinatura.

**Cuidados:**
- O SIAFI não tem ambiente de teste: faça a primeira rodada em modo teste.
- Moeda **numerário** ainda não é tratada: o script para e avisa.
- SF já registrado é pulado. Registro sem resposta: confira no SIAFI e use **Já está registrado: informar o nº e
  seguir** ou **Não foi registrado: registrar de novo**.

### Prestação de Contas Suprimento

**Para que serve:** a partir do relatório "Despesas do Servidor por Item" (PDF) e do processo no SEI, faz no SIAFI o
detalhamento e a anulação do saldo do SF (com o Detacustos), anula o saldo das NEs no Contratos.gov.br e gera o
despacho final no SEI.

**Abra antes:** o **SEI**, o **SIAFI** e o **Contratos.gov.br**, logados no mesmo navegador. O PDF do relatório
incluído no processo do SEI.

**Passo a passo:**
1. No SEI, lingueta **PC** → aba **Prestação de contas**: informe o nº SEI do PDF, um por linha (opcional: o 2º nº é o
   despacho de devolução), e clique em **Ler do SEI**. Também dá para carregar o PDF do computador.
   **Processo sem detalhamento** (nada gasto): informe o **nº do processo** no lugar do nº do PDF; no cartão, digite a
   devolução por GRU (se houver) e o mês de referência do despacho. O valor todo das NEs vai para a anulação.
2. Confira cada cartão: SF e UG (editáveis), centro de custo (o cartão mostra de onde veio: suprido, UG ou padrão),
   devolução por NE e a VPD de natureza nova, se pedir. **Débito** (ISS, GRU de fatura ou outro valor que já saiu do
   empenho): marque **debitar** na linha da NE e digite o valor – ele sai da anulação no SIAFI e no Contratos e aparece
   numa linha própria do despacho.
3. **Enviar para o SIAFI**.
4. No SIAFI, lingueta **PC** → **Lançar no SIAFI**. Em **modo teste** (padrão), o script para antes de registrar.
5. De volta ao SEI: **Consultar saldo das NEs no Contratos** e depois **Anular NEs no Contratos**.
6. **Gerar despachos no SEI**: o despacho final vai para o bloco de assinatura da Config.

**Cuidados:**
- A NE é anulada direto quando o saldo no Contratos é igual ao valor a anular. Saldo diferente (maior: o empenho tem
  saldo além da concessão; menor: parte já foi anulada antes): o script anula o saldo todo e mostra a diferença no log
  e no cartão. O despacho leva o valor anulado de fato.
- Anulação da NE que não deu certo no Contratos: **Gerar despachos no SEI** pergunta se gera assim mesmo (ou, no
  cartão, o link **gerar sem a anulação**); o despacho sai com o que já existe; a linha "Anulação de Empenhos" leva só as NEs anuladas (**esperar a anulação** desfaz).
- SF que já tem lançamentos (detalhamento ou anulação feitos pela metade): o script lança só o que falta. Se a Despesa a
  Anular de uma NE estiver a mais, ele usa **Cancelar Item** na linha e inclui o valor certo. Outros Lançamentos a mais
  do que o relatório = erro (o script não cancela essas linhas): confira no SIAFI.
- A tabela de VPD aprende com os lançamentos: a natureza nova digitada no cartão entra na tabela quando o SIAFI aceita.
- Config.: tabela **UG / suprido / centro de custo / SIORG** (o do suprido vale sobre o da UG; suprido com o nome como
  no relatório; o SIORG da linha vai junto com o centro de custo para o Detacustos) e as **situações do material permanente (4.4.90.52)**: SPE023/SPN023, a classificação 1.2.3.1.1.01.20 e
  a anulação ASP003 já vêm preenchidas. O material permanente não tem centro de custo: só a despesa corrente vai para o
  Detacustos.
- Registro sem resposta: confira no SIAFI antes de tentar de novo.

---

## Contratos e liquidação

### Instrumento de Cobrança (Planilha)

**Para que serve:** cadastra no Contratos.gov.br os instrumentos de cobrança (notas fiscais) de uma planilha, sem
cliques.

**Abra antes:** o **Contratos.gov.br**, com o **contrato aberto** na tela de instrumentos de cobrança.

**Passo a passo:**
1. Lingueta **IP** → aba **Cadastrar**: **Baixar planilha modelo** (na primeira vez) e preencha.
2. Escolha o arquivo da planilha e confira o contrato no seletor.
3. Rode com **Simular** marcado, confira o log, desmarque e clique em **Cadastrar notas**.

**Cuidados:**
- Use este **ou** o Instrumento de Cobrança (Gercont), não os dois ativos ao mesmo tempo.
- Aceita também a planilha de entrada do outro sistema e a converte (**Baixar no formato arquivosecom**, que serve para
  a Liquidação Contratos SECOM).
- Nota já cadastrada no contrato é pulada. A soma dos empenhos tem de bater com o valor líquido.
- **⏹ Parar** (aparece durante o envio): a nota em andamento termina e as seguintes não são processadas.

### Instrumento de Cobrança (Gercont)

**Para que serve:** você marca as notas no Gercont e o script cadastra os instrumentos de cobrança no Contratos.gov.br
(também aceita planilha).

**Abra antes:** o **Gercont**, na lista de notas do contrato, e o **Contratos.gov.br** com o mesmo contrato aberto na
tela de instrumentos de cobrança.

**Passo a passo:**
1. No Gercont, marque as notas na coluna **Lançar** (acrescentada pelo script) e envie pela aba **Enviar** do painel
   **IG**.
2. No Contratos.gov.br, lingueta **IG** → aba **Cadastrar**: as notas recebidas já aparecem.
3. Rode em **modo simulação**, confira, desligue a simulação e cadastre.

**Cuidados:**
- Use este **ou** o da planilha, não os dois ativos ao mesmo tempo.
- Nota com crédito no Gercont é pulada (lançar à mão). A soma dos vínculos tem de bater com a liquidação.
- **⏹ Parar** (aparece durante o envio): a nota em andamento termina e as seguintes não são processadas.

### Liquidação Contratos SECOM

**Para que serve:** apropria (liquida) no Contratos.gov.br as notas marcadas na lista, conferindo com a planilha xlsx
da liquidação, e gera no SEI o documento de pagamento com a NP. Sem tributos e sem dados de pagamento (ficam no SIAFI).

**Abra antes:** o **Contratos.gov.br** na **lista de instrumentos de cobrança** e o **SEI** logado em outra aba, na
**unidade** em que os processos estão abertos.

**Passo a passo:**
1. Lingueta **LS** → aba **Liquidação**: carregue a planilha da liquidação.
2. Cada nota da lista ganha uma etiqueta (**confere**, **divergente**, **fora da planilha**, **apropriada**). Marque o lote
   na **caixinha LS do script**, não na do Contratos. **☑ Marcar todas da página** marca de uma vez todas as que podem
   entrar (também as divergentes); "só as que conferem" deixa as divergentes de fora.
3. Clique em **▶ Apropriar marcadas** e confirme. Uma nota com erro não para as outras.
4. No fim, **Baixar planilha** traz a NP/NS de cada nota na coluna *apropriado*, inclusive as de lotes anteriores
   apropriados por este script.
5. Com a aba do SEI aberta, os documentos de pagamento são gerados sozinhos (ou pelo botão **Gerar documentos
   pendentes**).

**Cuidados:**
- Na primeira vez, configure o **tipo de documento** na **Config.** do painel do SEI. Sem isso, o script não gera e
  avisa.
- A confirmação do lote mostra em que unidade do SEI os documentos serão criados: confira.
- Com a Liquidação Geral também instalada, cada linha tem duas caixinhas: LS é esta.

### Liquidação Geral

**Para que serve:** apropria no Contratos.gov.br notas de contratos diferentes, **uma NP por grupo de notas do mesmo
contrato**, com situação, contas e centro de custo sugeridos pelo histórico de cada contrato. Lança a data de envio
para pagamento no Gercont e inclui no SEI o documento com a NP. Sem tributos e sem dados de pagamento (ficam no SIAFI).

**Abra antes:** o **Contratos.gov.br** na **lista de instrumentos de cobrança**, o **SEI** logado em outra aba e o
**Gercont** logado (para a data de pagamento).

**Passo a passo:**
1. Marque as notas na **caixinha LG** do script (pode misturar contratos; as marcações valem entre páginas).
2. Lingueta **LG** → aba **Liquidação**: confira os grupos. Para cada um, veja processo SEI, contas, centro de custo e a
   **tabela da aba PCO** (empenho, situação, subitem, VPD e valor). Separe ou junte notas se precisar.
3. Clique em **▶ Apropriar** e confirme. Antes de apropriar, o script lança a data no Gercont (ou use só o botão
   **📅 Data no Gercont**).
4. No SEI, lingueta **LG** → aba **Documentos SEI** → **▶ Incluir documentos pendentes** (ou automático, se ligado na
   Config.).

**Cuidados:**
- Processo de ano anterior ao corrente gera alerta amarelo: costuma ser o processo da contratação, posto por engano.
- Despesa sem contrato: deixe a **Conta de contrato (D)** em branco; a aba PCO vai com "Tem contrato" = NÃO.
- **↻ Atualizar saldos** relê o saldo dos empenhos e dos subitens.
- Grupo que não dá para liquidar agora: marque a caixinha do grupo e use **✕ Tirar do lote os grupos marcados**.
- Dedução, dados de pagamento e detalhamento de centro de custo continuam no SIAFI.

### Prazo pelo Termo de Recebimento

**Para que serve:** mostra a coluna **Prazo** no Controle de Processos do SEI (dispensa a extensão SEI Pro) e define o
prazo dos processos pela data de assinatura do Termo de Recebimento, com empresa e valor no marcador.

**Abra antes:** o **SEI**, no **Controle de Processos**.

**Passo a passo:**
1. Lingueta **PT** → aba **Prazos**: marque **Mostrar o prazo** para ver a coluna (verde até 15 dias, amarelo de 16 a 30,
   vermelho acima de 30). Clique no título da coluna para ordenar.
2. Para gravar os prazos: rode **Inspecionar o 1º** para conferir a leitura de um processo.
3. Com o **modo simulação** ligado, clique em **Processar a página** e confira. Depois desligue a simulação e processe
   de novo.

**Cuidados:**
- O prazo fica no **primeiro marcador** do processo (linha "Ate dd/mm/aaaa"). Sem marcador, o script usa o padrão da
  Config.
- O valor vem da **linha TOTAL** das tabelas do termo.
- Processo com muitos documentos (árvore em pastas) pode não ter o termo achado: defina o prazo à mão.

---

## SIAFI e tributos

### Conferência GEROP

**Para que serve:** confere as OPs pendentes de assinatura da UG logada na GEROP, com os dados da NP e o Simples
Nacional do credor, aponta alertas e gera no SEI o Termo de Conformidade de cada processo.

**Abra antes:** o **SIAFI** na transação **GEROP**. Depois, a página **Consulta Optantes** do Simples Nacional (Receita)
e o **SEI**, cada um na sua aba.

**Passo a passo:**
1. Na GEROP, lingueta **CG** → aba **OPs pendentes** → **Consultar** (leva uns 7 segundos por OP nova).
2. **Não clique mais na tela da GEROP depois da coleta** (o SIAFI derruba a sessão). Para conferir, use o painel na
   página da Receita ou no SEI.
3. Na Consulta Optantes, aba **Simples** → **Consultar pendentes**. Você resolve o captcha e o script segue.
4. Confira cada OP: marque os tiques de documentos e deduções, escreva os apontamentos e marque **Conferido**,
   **Conferência manual** ou **Com pendência**.
5. No SEI, aba **Termos SEI** → **▶ Gerar termos pendentes**: um termo por processo, com as OPs Conferidas, incluído no
   seu bloco de assinatura.

**Cuidados:**
- Na **Config.**, informe o seu bloco de assinatura, nome e cargo (cada operador tem os seus).
- Equipe: quem coleta usa **Exportar extração**. Os demais usam **Importar extração** e conferem as OPs atribuídas a
  eles.
- OPs em Conferência manual ou Com pendência ficam no painel mesmo depois de saírem da GEROP.

### NPs Pendentes

**Para que serve:** percorre no CONDH as NPs pendentes de realização da UG (o ano atual e os 5 anteriores) e gera o
relatório das que têm **pagamento pendente**: favorecido não pago por inteiro ou NP sem favorecido.

**Abra antes:** o **SIAFI** na transação **CONDH**.

**Passo a passo:**
1. Lingueta **NP** → aba **Pendências** → **Consultar**. **Parar** interrompe e **Continuar** faz só o que faltou.
2. No fim, **Baixar relatório** (HTML, com ordenação por coluna) ou **Baixar planilha (CSV)**.

**Cuidados:**
- Trabalhe no SIAFI com o **relatório baixado**, em outra aba: mexer na tela usada pela consulta derruba a sessão.
- Nas rodadas seguintes, só as NPs alteradas são relidas. **Ler tudo de novo** ignora essa memória.

### Inclui Nota de Empenho

**Para que serve:** imprime a nota de empenho na CONNE do SIAFI e inclui o PDF no processo do SEI, no documento externo
que você já abriu ou num documento externo novo. Para NE de **contrato tipo empenho**, gera o PDF no Contratos.gov.br e
converte a NE em contrato.

**Abra antes:** o **SEI**, no processo. Para processar, deixe o **SIAFI** (entre uma vez na CONNE) e o **Contratos**
logados em outras abas: o script usa essas sessões, sem você trocar de aba.

**Passo a passo:**
1. No SEI, com o processo aberto: lingueta **NE** → aba **Empenhos** → **Capturar** (pega o número do processo).
2. Informe a **nota de empenho** (2026NE001256 ou 26NE1256), a **UG emitente** e, se já abriu um documento externo
   para o PDF, o **número SEI** desse documento → **+ Anotar**. Para outra NE do mesmo processo, digite só a NE (e o
   documento) e anote de novo: cada NE vira um documento. Se a NE for de **contrato tipo empenho**, marque a caixa antes
   de anotar.
3. Quando as NEs estiverem assinadas (pode ser dias depois), no SEI: **▶ Processar**. O script:
   - contrato tipo empenho: no Contratos, muda para a UG da NE (se preciso), define a minuta como **substitutivo de
     contrato** (se ainda não for), gera o PDF da minuta e converte a NE em contrato (Criar Contratos do tipo Empenho);
     no fim, volta o Contratos para a UG de antes;
   - demais NEs: consulta cada uma na CONNE do SIAFI pela UG emitente (sem trocar de UG) e imprime;
   - inclui os PDFs no SEI: com documento informado, o PDF entra nele; sem, o script cria um documento externo
     **Nota de Empenho** (número 26NE1256, data de emissão da NE, nato-digital, público).
4. Alternativa para as NEs que não são de contrato: no SIAFI, lingueta **NE** → **▶ Buscar PDFs no SIAFI**; depois
   **▶ Processar** no SEI.

**Cuidados:**
- NE ainda sem assinatura do ordenador de despesa e do gestor financeiro fica **aguardando** e entra na próxima busca
  (dá para mudar na **Config.**).
- Se o processo já tem um documento com aquela NE, o script não cria outro: a linha fica **conferir**. Informe o número
  do documento e use ↺, ou marque ✔ se já estiver certo.
- Documento informado que já tem arquivo não é alterado (o script avisa).
- Contrato tipo empenho: se o Contratos não gerar o PDF, é porque a NE ainda não foi assinada: a linha fica
  **aguardando assinatura** e o próximo ▶ Processar tenta de novo (sem converter antes). Se a NE não estiver na lista de conversão do Contratos, a linha fica
  com erro **empenho não encontrado** (o PDF já gerado fica guardado; ↺ refaz). NE já convertida não é convertida de novo.
- Na primeira vez, o Tampermonkey pede licença para o script acessar o SIAFI e o Contratos: escolha **Sempre permitir**.
- A lista é a mesma no SEI e no SIAFI, e fica guardada no navegador. **Limpar incluídos** tira as já incluídas.

### Apropria Folha de Pagamento

**Para que serve:** a partir dos relatórios DDP da folha (PDF) e da consulta de saldos de empenho, calcula a PCO e a
Despesa a Anular pela tabela de correlações e lança o documento FL no SIAFI.

**Abra antes:** o **SIAFI**. Tenha no computador os **5 PDFs DDP** (nível A, nível E, EST16, EST35 e Todos) e a
**consulta de saldos de empenho** do Tesouro Gerencial, para colar.

**Passo a passo:**
1. Lingueta **FP** → aba **Folha de pagamento**: carregue os 5 PDFs e cole a consulta de empenhos.
2. **Calcular** e confira os totais com o relatório Todos. Se não conferir, o painel mostra **onde está a diferença**
   (a classificação sem correlação na tabela ou com valor diferente) e a **necessidade de reforço** de cada natureza.
   Ajuste na tabela o que for preciso (NE, VPD, valor, ✂ para dividir uma linha).
   **📄 Relatório dos lançamentos (PDF)** abre tudo numa página para imprimir ou salvar em PDF e conferir.
3. Preencha os Dados Básicos (processo, datas) e clique em **Lançar no SIAFI**. Em **modo teste** (padrão), o script
   para antes do 1º registro.
4. O lançamento vai em registros sucessivos: primeiro toda a PCO (até 40 linhas por registro), depois a Despesa a
   Anular (até 15), cada um com o Detacustos. Se o SIAFI recusar por passar de 100 linhas de contabilização (ER0896), o
   script divide a rodada em duas: clique em **Refazer a rodada**.
5. Nas pausas, corrija no SIAFI o que o painel pedir e clique em **Continuar**.

**Cuidados:**
- Linhas sem NE ou acima do saldo bloqueiam o lançamento: resolva na tabela antes.
- O cálculo usa o saldo de **todas** as NEs da natureza que estiverem na consulta colada: tire da consulta as NEs que
  não são da folha.
- O relatório abre numa janela nova: se o navegador bloquear, permita pop-ups para o SIAFI.
- Na **Config.**: tabela de correlações, compensações e **centro de custo**. Sem centro de custo, o script pausa no
  Detacustos.
- Mesma competência lançada de novo pede confirmação. **Continuar o FL…** retoma o próximo registro.

**Auxílio moradia (LDV014)** – depois que a folha foi lançada:
1. Aba **Auxílio moradia**: carregue uma vez a **base de nomes e CPFs** (.txt, uma pessoa por linha com nome e CPF; a
   matrícula SIAPE é opcional). Quem faltar pode ser incluído à mão (em "Ver a base / incluir à mão" ou digitando o CPF
   direto na tabela do cruzamento). A base fica só no seu navegador.
2. Carregue o **PDF da relação da rubrica 83086 – AUXILIO MORADIA** que vem do SIAPE (rendimentos e descontos).
3. Confira o cruzamento: totais iguais aos do relatório e todas as pessoas com CPF (valor = rendimentos − descontos).
   Se o relatório vier sem os totais (ou com total diferente) e você tiver conferido os valores por fora, marque
   **"Conferi os valores por fora"** para liberar o lançamento (vale só para o PDF carregado; CPF que falta continua bloqueando).
4. **Incluir no FL…**: informe o número do FL da folha (ex.: 2026FL000123). O script abre o documento pelo CONDH, altera
   e inclui um LDV014 por CPF nos Outros Lançamentos (até 50 por registro, sem Detacustos). Em modo teste, para antes de registrar.
5. Se o SIAFI não encontrar um CPF, o script para: faça o cadastro e clique em **Continuar** (ele tenta de novo). A
   tabela mostra quem já está no FL (**✔ registrado**); se algo ficou de fora, o botão inclui **só os que faltam**.
   Terminado o lançamento, **Limpar o controle** apaga esse registro.
6. **📄 Relatório do auxílio moradia (PDF)**: nome, matrícula, CPF, valor e o FL/NS de cada pessoa, com o processo
   (campo **Processo** da aba; vazio = o da folha). Tem CPF: é documento interno.

### Realização SECOM

**Para que serve:** leva o pagamento das notas da SECOM do CONDH até o SEI: inclui os tributos na NP, preenche os dados
bancários, realiza os compromissos no GERCOMP e completa o documento de pagamento no processo.

**Abra antes:** o **SIAFI**, na tela de pesquisa do **CONDH** (com uma NP aberta o painel não aparece), e o **SEI** logado
em outra aba, na unidade em que os processos estão abertos.

**Na primeira vez, na Config.:**
- **Fonte = vinculação de pagamento**, uma por linha. Fonte fora da lista: a NP não é realizada.
- **Domicílios bancários** dos credores: CNPJ; banco; agência; conta. Ficam só no seu navegador.
- **ISS dos veículos**: município; código do município; código da receita, para os municípios fora do DF.
- No painel do SEI: o tipo do documento de pagamento e o nº do bloco de assinatura (sem bloco, o processo não é concluído).

**Passo a passo:**
1. **Tributos** (se a NP ainda não os tem): lingueta **RS** → aba **Tributos**. Cole a tabela dos honorários, a dos veículos
   e a do ISS dos veículos (qualquer uma pode faltar), informe as datas e clique em **Lançar tributos**. O script para na
   primeira NP antes de gravar: confira e clique em **Registrar esta** ou em **Registrar e seguir sem parar**.
2. Aba **Notas**: cole as notas ou as NPs (2026NP000123) e clique em **1. Buscar NPs**. Só lê.
3. **2. Dados bancários**: inclui a conta da lista nas NPs que ainda não têm. A NP já preenchida não é alterada, só comparada.
4. **3. Realizar**: realiza todos os compromissos das NPs marcadas (OP, DARF e DAR). **Gera os pagamentos.**
5. No SEI, lingueta **RS** → **Preencher no SEI**: completa o documento de pagamento (ou cria um), põe no bloco e conclui o
   processo. O script não assina.

**Cuidados:**
- Enquanto o script trabalha, não clique na tela do SIAFI: isso derruba a sessão. No fim ele reabre o CONDH.
- Comece por **uma NP só** e confira no SIAFI antes de rodar a lista.
- Lançar os tributos de novo não duplica: ele lê a NP e inclui só o que falta. Se achar um lançamento parecido com outro
  valor, não mexe e avisa.
- Honorários 0,00 na tabela = nota só com veículos.
- Se o SIAFI recusar um recolhedor sem cadastro, o script pausa: faça o cadastro e clique em **Continuar**.
- **Confira no SIAFI**: a resposta da realização não veio. Veja a NP antes de repetir.

### Tributos Pendentes SECOM

**Para que serve:** na tela de alíquotas de um memorando do SECOMWEB, mostra numa janelinha as subcontratadas que
ainda faltam marcar os tributos, com o **valor da nota fiscal do fornecedor** lido do PDF anexado e o **município** do
fornecedor (DF, Salvador, Manaus e Fortaleza em vermelho).

**Abra antes:** o **SECOMWEB**, no memorando, tela **Informar alíquotas**.

**Passo a passo:**
1. A janelinha **TP** aparece sozinha no **canto inferior esquerdo**. Este script não usa a lingueta da direita, para
   a lista ficar sempre à vista ao lado da tabela. Para mudar de lugar, **arraste pela faixa azul do título**; o lugar
   fica guardado. **Duplo clique** na faixa volta ao canto inferior esquerdo.
2. Na primeira vez, clique em **📋 Carregar cadastro de fornecedores** no rodapé e escolha o arquivo (.txt, .csv ou
   .tsv) com as colunas **cnpj** e **municipio** (e **uf**, se houver). Serve o cadastro completo ou só a lista de
   atenção (CNPJs de DF, Salvador, Manaus e Fortaleza).
3. Cada pendente mostra, ao lado do nome, o **nº da nota da agência** (lido da página da nota) e, embaixo, o valor lido
   do PDF e a página (📄 abre o anexo). Clique no nome para ir até a linha.
4. Marque os tributos na tela. A linha sai da janelinha quando a observação é Isento, quando é Simples de rádio,
   revista, televisão/TV ou jornal, quando é Simples de fora de DF, Salvador, Manaus e Fortaleza (pelo cadastro carregado), ou
   quando "não cobra alíquota" é marcado. Sem cadastro, ou com CNPJ fora do cadastro, o Simples continua na lista. O **✓** tira da lista à mão (**mostrar de novo** desfaz).

**Cuidados:**
- Notas em imagem (por exemplo, geradas por "Microsoft Print to PDF") não são lidas: abra o anexo pelo 📄.
- **⚠ agência informa** aparece quando o valor citado na nota da agência é diferente do da nota do fornecedor.
- **↻** lê o PDF de novo. **▾** recolhe a janelinha.

### Reinf Envio em Lote

**Para que serve:** envia em lote, a partir de planilhas, os eventos R-4010, R-4020 e R-2010 da EFD-Reinf, e confere o
que já está no Reinf.

**Abra antes:** a **página inicial do e-CAC**, no perfil do órgão (o script lê o CNPJ ali). Depois, o **Reinf Web**.
Deixe o **Assinador SERPRO** aberto, com o token conectado.

**Passo a passo:**
1. Lingueta **RE**: confira no topo o CNPJ em uso. Se não aparecer, informe e clique em **Usar este CNPJ**.
2. Na aba do evento (**R-4010**, **R-4020** ou **R-2010**), **Baixar planilha modelo** (na primeira vez) e carregue a
   sua planilha.
3. **Validar** e confira os itens (inválidos e alertas ficam fora do envio).
4. **Enviar ao Reinf** e confirme a assinatura no Assinador (uma confirmação por bloco de eventos).
5. **Baixar planilha com recibos**: as linhas enviadas ficam marcadas e são puladas na próxima carga.
6. Aba **Conferência**: contagem por período ou conciliação planilha × Reinf.

**Cuidados:**
- O script **só inclui** eventos: exclusão e retificação são feitas à mão.
- Recarregar a página perde o andamento: a planilha com recibos é o registro.
- A consulta do Reinf traz no máximo 500 eventos por vez: acima disso, o painel avisa.
