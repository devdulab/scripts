# Histórico de versões

## Boletim Interno
- 1.1.0 — o boletim volta a ser gravado no SEI depois da mudança do editor do SEI (SEI 5), que dava "Endereço de
  salvamento do editor não encontrado"; o editor antigo continua funcionando.
- 1.0.1 — lingueta e destaques do painel com a cor da área e a sigla do script (azul, BI), para identificar cada script na lateral.
- 1.0.0 — primeira versão DevDu: painel padrão com abas na lateral, marca e atualização automática.
  Captura o relatório "Afastamentos a Serviço" no SCDP e gera o Boletim de Concessão de Diárias no SEI
  (documento público, CPF mascarado, conferência do documento salvo).

## Cadastro de Diárias
- 1.2.0 — aba Auxílio na janela do SEI: lista de servidores com auxílio-alimentação diferenciado (colada do Excel, com
  nome e órgão) e espaço para o valor mensal de cada um. Quem está na lista sem valor fica em Revisar; com o valor, ele
  entra no desconto da alteração e no cadastro do zero.
- 1.1.0 — botão "Editar período" na janela do SEI: altera as datas de ida e volta de um viajante (ou corrige um
  período não reconhecido) antes de consultar e enviar ao SCDP.
- 1.0.1 — lingueta e destaques do painel com a cor da área e a sigla do script (azul, CD), para identificar cada script na lateral.
- 1.0.0 — primeira versão DevDu (antes "SEI → SCDP | Cadastro de diárias", até a 0.21.2): painel padrão com abas na
  lateral no SEI e no SCDP, aviso de andamento ao lado da lingueta, marca e atualização automática.

## Consulta Viagens SCDP
- 1.0.4 — lingueta e destaques do painel com a cor da área e a sigla do script (azul, CV), para identificar cada script na lateral.
- 1.0.3 — órgãos fora do primeiro nível da árvore do SCDP (caminho com ">" na tabela de equivalência).
- 1.0.2 — período não vai mais para a coluna da unidade; reconhece "1º a 3 OUT 26".
- 1.0.1 — leitura dos documentos do SEI corrigida (não repete mais o primeiro viajante nos documentos seguintes nem
  dá "Nenhum viajante encontrado" por ler o quadro errado).
- 1.0.0 — primeira versão DevDu (antes "SEI → SCDP | Solicitações de diárias", até a 0.10.1): painel padrão com abas na
  lateral no SEI e no SCDP, marca e atualização automática.

## Comparador de Faturas
- 2.0.4 — o número da fatura (e emissão, valor e vencimento) volta a aparecer quando o PDF quebra a data da capa, como
  na fatura de seguro.
- 2.0.3 — seguro só casa com seguro e bilhete só com bilhete (pela coluna Tipo do SCDP e pelo tipo da fatura); número
  do bilhete com barra no SCDP ou com separador na fatura também é reconhecido; aviso quando a planilha vem sem a coluna Tipo.
- 2.0.2 — casamento com a planilha do SCDP corrigido: bilhete escrito com hífen (235-…), nº do seguro com outros
  separadores e PCDP com zero a menos agora são reconhecidos; bilhete cobrado junto com o seguinte na fatura (ida e volta)
  é somado; o relatório aponta bilhete em duplicidade e RAV igual à taxa no SCDP.
- 2.0.1 — leitura da planilha do SCDP corrigida: passageiros que dividem o mesmo localizador (Azul, sem nº de bilhete)
  são casados cada um com a sua linha, pela PCDP e pelo nome (antes eram somados e davam "repetido"); bilhete com 10
  dígitos, sem o prefixo da companhia, é reconhecido; remarcação (REMARC) que o SCDP lança na tarifa não dá mais divergência.
- 2.0.0 — primeira versão DevDu (antes "Comparador de Faturas × SCDP", até a 1.7.0, aberto pelo menu do Tampermonkey): abre no
  SCDP pelo painel padrão (lingueta azul CF) e atualiza sozinho. Agrupamento por empenho só com nota de empenho, SIORG, centro
  de custo e valor; inclusão de uma nota de empenho ou de uma exceção de centro de custo por vez, na Config.; nomes comparados
  com variações de grafia (Sousa/Souza, Thiago/Tiago, Mattos/Matos). Para levar a configuração da versão antiga: Exportar
  configuração na antiga e Importar na nova.

## Faturamento SCDP
- 1.1.2 — o botão Parar interrompe a coleta (antes a etapa em andamento desfazia a parada e a coleta seguia);
  Continuar retoma de onde parou.
- 1.1.1 — primeira versão publicada. Lingueta azul (FS). Para uma lista de órgãos (árvore do topo do SCDP) e UGRs num
  período, abre o Relatório de Conferência da Fatura, escolhe a primeira Unidade Responsável com o código da UGR e
  pesquisa cada empenho com cada agência de viagem (todas, ou as escolhidas em Config.). No fim baixa o Excel: aba
  Faturamento (um bilhete por linha, com órgão solicitante, PCDP, proposto e valores) e aba Resumo (cada pesquisa,
  com os totais da fatura e a conferência da soma).

## Prestação de Contas SCDP
- 2.1.3 — primeira versão publicada. Lingueta azul (PC). Para uma lista de órgãos, lê a lista da Prestação de Contas,
  abre cada PCDP e, se o "Solicitado por" for de alguém da lista (aceita Souza/Sousa, nome cortado pelo SCDP e um erro
  de digitação), preenche a data prevista de publicação (31/12 do ano) e a justificativa de prestação fora do prazo
  ("FINALIZADA NESTA DATA", na aba Complemento) e encaminha. Opção "Eu clico em Encaminhar" para conferir cada uma;
  a lista do painel acompanha a PCDP em andamento.

## Conferência GEROP
- 1.5.1 — correção na consulta do Simples: o resultado só é gravado se o CNPJ da página da Receita for o consultado
  (antes, um resultado que ficava na tela podia ser gravado no CNPJ seguinte da fila); se for outro, consulta de novo.
  Quando a última consulta falha, os dados antigos aparecem esmaecidos, com "consulta anterior", e o painel avisa se
  a Consulta Optantes estiver aberta em mais de uma aba consultando ao mesmo tempo.
- 1.5.0 — OPs em Conferência manual ou Com pendência ficam na lista mesmo depois de sair da GEROP (com a etiqueta
  "Fora da GEROP" e filtro próprio) até serem marcadas Conferido ou desmarcadas; Despesa a Anular lida pelos campos
  reais (valor incluído, cancelado e atual, e os itens do PCO relacionados); dados bancários do pré-doc de cada
  favorecido (tipo de OB, banco, agência e conta) no detalhe e no extrato do termo. As OPs já coletadas são lidas de
  novo uma vez, na próxima consulta, sem perder as marcações.
- 1.4.0 — extração compartilhada: quem coleta a GEROP e consulta o Simples exporta um arquivo .json, com o responsável de
  cada OP (equipe cadastrada na Config.), e os colegas importam e conferem só as OPs deles, sem precisar entrar na GEROP
  nem consultar a Receita; as marcações de cada um ficam com cada um.
- 1.3.4 — Termo de Conformidade: o conteúdo do termo é lido de onde o editor novo do SEI o guarda.
- 1.3.3 — Termo de Conformidade gravado pelo editor novo do SEI (SEI 5), que salva de outro jeito; o termo que ficou
  criado sem preencher é preenchido no mesmo documento.
- 1.3.2 — sem o alerta "optante do Simples com retenção" quando o credor está na lista de exceções da Config. e o DARF é
  recolhido por outro CNPJ; Termo de Conformidade: o endereço de salvar do editor do SEI é procurado em mais formatos, e
  se não for achado a aba Termos SEI permite baixar a página do editor para análise.
- 1.3.1 — a aba Simples lista também os recolhedores das deduções; termo que ficou criado sem preencher no SEI é
  preenchido no mesmo documento (o editor passa a ser aberto também pelo termo na árvore); somas corretas na tela da
  GEROP (documentos de origem e total do PCO).
- 1.3.0 — tique em cada nota fiscal e em cada dedução (o Conferido só libera com todos marcados); conferência das deduções
  (DDF050: código 1162 e 11% ou 3,5% da base; DDF055: códigos e percentuais da tabela da Config.; recolhedor igual ao
  credor, salvo os CNPJs liberados na Config.; DDR001 em vermelho), com o valor esperado no detalhe; recolhedores
  também consultados no Simples; no SEI, reabre o processo concluído na unidade antes do termo e conclui o processo
  depois de incluir o termo no bloco; Recoletar tudo apaga a memória da UG e coleta de novo.
- 1.2.1 — correção: ao recarregar a página com o painel aberto (no SEI, por exemplo), a aba de OPs dava erro e a
  lista vinha vazia.
- 1.2.0 — primeira versão publicada. Na GEROP do SIAFI, consulta as OPs pendentes de assinatura (NP) da UG logada e
  coleta os dados de cada NP (dados básicos, PCO, despesa a anular, deduções e pagamento); conferência por OP
  (Conferido, Manual, Com pendência), processos editáveis e alertas (soma dos documentos de origem, processos, favorecido,
  total do PCO, Simples × retenção IN 1234, bem patrimonial DSP201/DSP216). Na Consulta Optantes da Receita, consulta em
  lote o Simples Nacional dos credores (o captcha é resolvido por você; vale 30 dias, em janeiro e fevereiro só no dia).
  No SEI, gera o Termo de Conformidade de cada processo com as OPs conferidas: UG, documentos de pagamento (DIROF) que
  citam a NP, extrato do SIAFI e apontamentos, no bloco de assinatura e com o nome da Config. de cada operador.

## Inclui Nota de Empenho
- 1.1.0 — tudo pela aba do SEI: o botão **▶ Processar** busca os PDFs (SIAFI e Contratos, com as sessões abertas em
  outras abas) e inclui no SEI. Nova marca **Contrato tipo empenho**: para essas NEs, no Contratos.gov.br, o script
  define a minuta como substitutivo de contrato (se ainda não for), gera o PDF e converte a NE em contrato (Criar
  Contratos do tipo Empenho), com a troca de UG no Contratos quando preciso e a volta à UG de antes. PDF que não sai
  (NE ainda não assinada) deixa a NE aguardando para o próximo ▶ Processar; NE que não está na lista de conversão
  aparece como "empenho não encontrado". O botão do SIAFI continua como alternativa para as demais NEs.
- 1.0.2 — primeira versão publicada: no SEI, anote o processo, a NE e a UG emitente (e, se houver, o documento externo
  já aberto para o PDF); no SIAFI, o script imprime cada NE na CONNE pela UG emitente, sem trocar de UG (NE ainda sem
  assinatura fica para depois); de volta ao SEI, inclui o PDF no documento indicado ou num documento externo novo
  (Nota de Empenho, nº 26NE1256, data de emissão, nato-digital, público), sem criar dois para a mesma NE. Documentos em
  pastas fechadas (processos com vários volumes) são achados pelo próprio número SEI.

## NPs Pendentes
- 1.0.0 — primeira versão publicada: no CONDH do SIAFI, lê as NPs pendentes de realização da UG (o ano atual e os 5
  anteriores) e gera o relatório das que têm pagamento pendente (favorecido não pago por inteiro ou sem favorecido), em
  HTML com ordenação por qualquer coluna e em CSV, com processo, credor, datas de lançamento e de ateste e valor. Nas
  rodadas seguintes só relê os dados de pagamento das NPs alteradas (pelo rodapé "Alterado por … Data") e volta à lista
  pelo botão Retornar do SIAFI, sem pesquisar de novo.

## Apropria Folha de Pagamento
- 1.5.1 — limite de 100 linhas de contabilização do SIAFI (ER0896): a Despesa a Anular vai em registros de até 15 linhas
  (eram 25). Se o limite aparecer mesmo assim, o script reconhece que nada foi registrado, divide a rodada em duas e
  espera o **Refazer a rodada**. **Continuar o FL…** desconta as linhas já registradas, mesmo se o limite mudou.
- 1.5.0 — **relatório do auxílio moradia** (imprimir ou salvar em PDF): resumo, cada favorecido com nome, matrícula,
  CPF, valor e o FL e a NS da alteração em que entrou, e quem ficou fora do lançamento. Campo **Processo** na aba
  Auxílio moradia; o processo e os CPFs de cada alteração passam a ser guardados.
- 1.4.1 — auxílio moradia: quando o relatório vem sem os totais (ou com total diferente da soma), a caixa "Conferi os
  valores por fora" libera o lançamento; pessoa sem CPF ou com CPF inválido continua bloqueando.
- 1.4.0 — **Relatório dos lançamentos** (botão na conferência; imprimir ou salvar em PDF): totais × relatório Todos,
  **onde está a diferença** (cada classificação do Todos × o que vai ser lançado, apontando a que está sem correlação na
  tabela ou com valor diferente), **necessidade de reforço de empenho** por natureza (PCO × saldo de todas as NEs da
  natureza na consulta), lançamentos por situação, saldos por NE e os registros no SIAFI. O painel também mostra a
  diferença por classificação e o quadro de reforço.
- 1.3.0 — auxílio moradia: a tabela mostra quem já foi registrado no FL e o botão lança só os que faltam; "Limpar o
  controle" apaga esse registro. Se o SIAFI não encontrar um CPF, o script para para você fazer o cadastro e tenta de
  novo ao clicar em Continuar.
- 1.2.1 — auxílio moradia: até 50 LDV014 por registro (configurável) e sem passar pelo Detacustos, que esse lançamento
  não tem.
- 1.2.0 — aba **Auxílio moradia** (no lugar do "Ressarcimento de cedidos", que estava vazio): base de nomes e CPFs
  (carregada de um .txt, com inclusão à mão), leitura da relação da rubrica 83086 do SIAPE (PDF, rendimentos e descontos),
  cruzamento por matrícula/nome com o valor de cada pessoa (rendimentos − descontos) e inclusão de um LDV014 por CPF nos
  Outros Lançamentos de um FL já registrado (o script pergunta o número do FL e altera o documento pelo CONDH). O LDV014
  saiu da aba Folha de pagamento.
- 1.1.1 — Outros Lançamentos: o campo "Normal/Estorno" (obrigatório, vem vazio na PRV002 e na LPA386) é marcado como
  Normal.
- 1.1.0 — aba **Outros Lançamentos**: provisões de 13º e férias (PRV001/PRV002, duas contas) e baixa contábil das férias
  (LPA386) com os valores dos totais dos relatórios A e E, a natureza detalhada preenchida no centro de custo; e o
  **LDV014** (controle do auxílio-moradia) por CPF, com a lista carregada de um PDF (ou colada) e a conta
  8.9.9.9.1.07.00. Os Outros Lançamentos são registrados depois da Despesa a Anular, até 40 itens por registro.
- 1.0.0 — primeira versão publicada. Lingueta vinho (FP). Lê os 5 relatórios DDP do mês (níveis A, E e Todos; EST16 e
  EST35) e a consulta de saldos de empenho, calcula a PCO e a Despesa a Anular pela tabela de correlações (editável na
  Config.), com divisão pelo saldo a liquidar das NEs e compensação da Despesa a Anular; confere os totais com o relatório
  Todos e lança o documento FL no SIAFI (Dados Básicos com documento de origem, registros de até 40 linhas de PCO e
  depois de 25 de Despesa a Anular, cada um com o centro de custo). Modo teste: preenche o 1º registro e para antes de
  registrar.

## Realização SECOM
- 1.0.0 — primeira versão pública. Busca as NPs no CONDH pelas notas (documentos de origem) ou pelo número; inclui o DARF e
  o DAR dos honorários, o DARF dos veículos e um DAR de ISS por veículo, só o que faltar em cada NP; preenche os dados
  bancários do favorecido; realiza os compromissos no GERCOMP com a vinculação da fonte; e completa no SEI o documento
  de pagamento, com bloco de assinatura e conclusão do processo.

## Tributos Pendentes SECOM
- 1.3.1 — nota fatura de serviços de comunicação eletrônica (rádio e TV): lê o "Valor total NFF" em vez do "Valor bruto",
  que é o valor antes do desconto da agência. Os valores já lidos são descartados e os PDFs, lidos de novo.
- 1.3.0 — fornecedor do Simples só aparece na janelinha se for de DF, Salvador, Manaus ou Fortaleza (pelo cadastro) e o
  nome não tiver rádio, revista, televisão/TV ou jornal. Sem cadastro carregado, ou CNPJ fora do cadastro, continua aparecendo.
- 1.2.0 — a janelinha pode ser arrastada pela faixa do título e fica no lugar escolhido; duplo clique volta ao canto
  inferior esquerdo.
- 1.1.0 — a janelinha mostra o nº da nota da agência de cada pendente ("NF agência …"), lido da página da nota.
- 1.0.1 — os anexos das notas voltam a ser lidos: o pedido da lista de anexos vai como a própria tela do SECOMWEB faz
  (dava "anexos HTTP 403"); se o SECOMWEB recusar de novo, a janelinha diz o que fazer.
- 1.0.0 — primeira versão DevDu (antes "SECOM - Tributos pendentes", até a 2.7): ícone, marca e atualização automática.
  Janelinha âmbar (TP) fixa no canto inferior esquerdo, sem a lingueta da direita, para não cobrir a tabela de
  tributos; versão no rodapé. Na tela de alíquotas do memorando, lista as subcontratadas que faltam marcar, com o valor
  da nota do fornecedor lido do PDF anexado (soma as notas do mesmo fornecedor) e o município pelo cadastro carregado
  (DF, Salvador, Manaus e Fortaleza em vermelho). Cadastro, itens dispensados e valores já lidos da versão antiga
  continuam valendo. Desinstale o antigo no Tampermonkey, senão as duas janelinhas aparecem juntas.

## Conferência de Hospedagem
- 1.2.0 — leitura do extrato digitalizado cerca de 3× mais rápida (de ~21 s para ~6 s por página no teste) e com menos
  erros nas colunas curtas (SGL/DBL, apto): motor de OCR mais rápido e outro modelo do idioma português. Na primeira
  leitura depois de atualizar, o idioma é baixado de novo (~1,9 MB).
- 1.1.0 — Config. → "Exportar a conferência" salva tudo (processos, faturas, tabelas dos extratos, documentos e
  situações) num arquivo .json, e "Importar conferência" carrega o arquivo de volta para ajustar depois, sem digitar de novo.
- 1.0.0 — primeira versão publicada. Faturas de hotel com nº, hotel e valor; leitura inicial da tabela do extrato em PDF no
  SEI (texto ou OCR do digitalizado) e editor da tabela em tela grande, com o extrato ao lado, para completar e corrigir
  (hóspedes, apto, entrada, saída, SGL/DBL, diárias, diária, ISS e total, com a conta de cada linha); conferência dos
  hóspedes em ordem alfabética com o nº SEI e o processo do documento aberto num clique; situação de cada um (Conferido,
  Divergente, Não encontrado, Outro); listas com e sem nomes, com todos os processos, para colar no SEI.

## Empenho Suprimento
- 1.3.1 — se o Contratos.gov.br mudar o endereço de uma consulta (tirando o "/api/", como fez com a lista de itens em
  18/12/2026), o script acha o endereço novo sozinho em vez de parar com erro 404.
- 1.3.0 — o despacho de retorno volta a ser gravado no SEI depois da mudança do editor do SEI (SEI 5), que dava
  "Endereço de salvamento do editor não encontrado"; o editor antigo continua funcionando.
- 1.2.1 — corrige "Documento … não está na árvore do processo": o documento é achado pelo número SEI mesmo dentro
  de pasta da árvore ou com nome fora do padrão.
- 1.2.0 — emissão que já tem nota de empenho registrada pode ser emitida de novo (ex.: NE cancelada direto no
  Contratos): caixa "emitir de novo" na linha, com alerta da NE já registrada antes de executar; gera um despacho novo.
- 1.1.0 — na emissão, o crédito (célula orçamentária) respeita o plano interno do pedido: pedido sem PI usa só célula sem PI;
  com PI (tabela "PLANO INTERNO | ..." ou texto "Plano Interno: ..."), só a célula daquele PI. PI editável no painel.
- 1.0.1 — lingueta e destaques do painel com a cor da área e a sigla do script (verde-azulado, ES), para identificar cada script na lateral.
- 1.0.0 — primeira versão DevDu (antes "Empenhos de Suprimento de Fundos", até a 1.7.0): painel padrão com abas
  na lateral, marca e atualização automática. Emissão, reforço e anulação de empenhos no Contratos.gov.br, despacho
  de retorno e bloco de assinatura.

## Concessão Suprimento
- 1.4.1 — o CPF do despacho de retorno do empenho é lido também quando foi digitado à mão ("no CPF: ...", com espaço no
  número); antes o credor do SF virava a UG. Se o despacho cita um CPF que não dá para ler, a concessão fica com erro.
- 1.4.0 — o despacho de devolução volta a ser gravado no SEI depois da mudança do editor do SEI (SEI 5), que dava
  "Endereço de salvamento do editor não encontrado"; o editor antigo continua funcionando.
- 1.3.0 — cada concessão tem a caixinha "enviar" (com marcar/desmarcar todas): a desmarcada fica fora da fila; "Limpar" no SEI limpa também a fila do SIAFI; no painel do SIAFI, ✕ para tirar um SF da fila e botão "Limpar fila".
- 1.2.1 — despacho de devolução: o mês de referência ("do mês de …/aaaa") passa a ser o mês do fim do período de aplicação (antes, o do início).
- 1.2.0 — solicitação com várias linhas da mesma natureza (ex.: 339039 hotéis + restaurantes): os valores são somados; período de aplicação escrito por extenso ("de 26 de setembro a 25 de outubro de 2026") é reconhecido; crédito e saque de cada natureza podem ser corrigidos no cartão, e crédito + saque diferente do total da solicitação é apontado como erro.
- 1.1.0 — reforço: cada concessão tem a escolha Concessão/Reforço (o script sugere) e, no reforço, os campos do nº do SF e da UG do SF, para digitar quando o despacho de devolução não for encontrado; o reforço não pede mais o período.
- 1.0.2 — quando o empenho foi emitido em favor da UG, o credor dos Dados Básicos do SF passa a ser a UG (antes ia o CPF).
- 1.0.1 — lingueta e destaques do painel com a cor da área e a sigla do script (verde-azulado escuro, CS), para identificar cada script na lateral.
- 1.0.0 — primeira versão DevDu (antes "SIAFI – Concessão de Suprimento de Fundos", até a 0.5.1): painel padrão com
  abas na lateral, marca e atualização automática. Emissão e reforço de SF no SIAFI e despacho de devolução no SEI.

## Prestação de Contas Suprimento
- 1.5.7 — período de aplicação que termina no ano seguinte (ex.: janeiro/2027 num SF de 2026): o Detacustos usa o último
  mês do exercício do SF (12/2026), que é o que o SIAFI aceita; o despacho continua com o mês do fim do período.
- 1.5.6 — relacionamento com a PCO: quando as linhas da mesma NE (e da mesma categoria) não cobrem a anulação, completa
  com as linhas das outras NEs da janela, inclusive de material permanente (antes, essas eram puladas e dava erro).
- 1.5.5 — saldo diferente do valor a anular no Contratos: anula o saldo todo sem uma segunda pergunta (a pergunta da
  1.5.3 podia fechar sozinha e a NE ficava sem anular); o cartão mostra o saldo anulado.
- 1.5.4 — relacionamento da Despesa a Anular com a PCO: o script lê todas as linhas da janela (parava na primeira linha
  que faltasse), pula caixinha desabilitada e, se ainda não cobrir, a mensagem lista as linhas vistas.
- 1.5.3 — anulação no Contratos: saldo **maior** que o valor a anular (empenho com saldo além da concessão) não dá mais
  erro; o script pergunta e anula o saldo todo. O despacho mostra o valor anulado de fato.
- 1.5.2 — correção: SF com os Outros Lançamentos já completos parava com "Botão desabilitado: abaDespesaAnularId" (a
  aba já estava aberta).
- 1.5.1 — o botão **Gerar despachos no SEI** pergunta se gera o despacho dos processos com NE não anulada no Contratos.
- 1.5.0 — despacho final sem esperar a anulação no Contratos: link **gerar sem a anulação** no cartão; a linha
  "Anulação de Empenhos" leva só as NEs anuladas (as outras ficam para preencher à mão).
- 1.4.0 — SF com o detalhamento ou a anulação feitos pela metade: o script lê o que já está nos Outros Lançamentos e na
  Despesa a Anular e lança só o que falta (pelo botão Incluir). Anulação a mais numa NE: **Cancelar Item** na linha e
  inclusão do valor certo. Detacustos só nos itens sem centro de custo. No Contratos, saldo menor que o valor a anular
  (parte já anulada antes): pergunta e anula o saldo.
- 1.3.0 — débito por NE (ISS, GRU de fatura ou outro valor que já saiu do empenho): marcador **debitar** na linha da
  NE do cartão, com o valor; sai da anulação no SIAFI (ASP003) e da anulação da NE no Contratos, e o despacho final ganha
  a linha "Débito (ISS/GRU de fatura/outro)".
- 1.2.4 — material permanente (4.4.90.52) sem Detacustos: as linhas SPN023 não recebem centro de custo e, com só
  material permanente no processo, o centro de custo não é pedido e a aba Detacustos não é aberta. A caixa dos números
  do SEI cresce com as linhas e mostra quantos processos serão lidos (com 5 ou mais, as últimas linhas ficavam escondidas).
- 1.2.3 — anulação das NEs no Contratos mais rápida: o script consulta o SIAFI 3 vezes; se a anulação continuar "EM
  PROCESSAMENTO", avisa e segue para a próxima (o SIAFI conclui depois), e o despacho no SEI já pode ser gerado. Clicar
  em "Anular" de novo mais tarde confirma a emissão, sem anular duas vezes.
- 1.2.2 — se o Contratos.gov.br mudar o endereço de uma consulta (tirando o "/api/", como fez com a lista de itens em
  18/12/2026), o script acha o endereço novo sozinho em vez de parar com erro 404.
- 1.2.1 — SIORG do Detacustos junto com o centro de custo: coluna SIORG na tabela UG / suprido / centro de custo,
  campo no cartão e SIORG padrão na Config. (sem ele, o do documento no SIAFI).
- 1.2.0 — centro de custo do Detacustos por UG e por suprido (tabela na Config.: para a UG, um centro de custo; se o
  suprido tiver linha, vale o dele); material permanente (4.4.90.52) detalhado com SPE023/SPN023 e a classificação
  1.2.3.1.1.01.20 e anulado com ASP003; processo sem detalhamento (nº do processo no lugar do PDF): o valor todo das NEs
  vai para a anulação.
- 1.1.0 — o despacho final volta a ser gravado no SEI depois da mudança do editor do SEI (SEI 5), que dava
  "Endereço de salvamento do editor não encontrado"; o editor antigo continua funcionando.
- 1.0.0 — primeira versão publicada (antes de uso interno, até a 0.7.3). Lê no SEI o relatório "Despesas do Servidor
  por Item" (PDF) e o despacho de devolução; no SIAFI (CONDH), lança no SF o detalhamento (SPE003/SPN003), a anulação do
  saldo (ASP003, com o relacionamento com a PCO) e o Detacustos; no Contratos, confere o saldo e anula o saldo das NEs;
  no SEI, gera o despacho final da prestação de contas e o inclui no bloco de assinatura.

## Reinf Envio em Lote
- 1.0.1 — lingueta e destaques do painel com a cor da área e a sigla do script (âmbar, RE), para identificar cada script na lateral.
- 1.0.0 — primeira versão DevDu (antes "Reinf Web — Envio em lote", até a 2.8.1): painel padrão com abas na lateral,
  marca e atualização automática. O CNPJ do contribuinte passa a ser capturado na página inicial do e-CAC (perfil em
  uso) ou informado no painel, e planilhas com estabelecimento de outro CNPJ ficam bloqueadas com alerta.

## Instrumento de Cobrança (Planilha)
- 1.3.0 — botão **⏹ Parar** durante o envio: a nota em andamento termina e as seguintes não são processadas.
- 1.2.3 — volta a cadastrar: a
  lista de itens do contrato mudou de endereço no Contratos.gov.br (todas as notas davam "HTTP 404 em
  /api/listaitensparainstrumentocobranca"); se outras consultas mudarem do mesmo jeito, o script acha o endereço novo sozinho.
- 1.2.2 — empenho de cada nota buscado pelo número, como a tela do Contratos faz, em vez de ler a lista inteira de
  empenhos do contrato (que dava "HTTP 403" nos contratos com muitos empenhos); se o Contratos bloquear o acesso (403),
  o envio para e pede para recarregar a página.
- 1.2.1 — nota que o Contratos recusa por número repetido ("O campo Número já está sendo utilizado") conta como
  já existente, e não como erro, no log e no resumo do fim do envio.
- 1.2.0 — notas de vários contratos num envio só: na tela de Contratos do contratos.comprasnet.gov.br, o botão
  "Capturar contratos da UG" guarda o número e o id de cada contrato; no cadastro, "Todos os contratos" lança cada nota
  no contrato do seu número, sem abrir o contrato e sem a coluna contrato_id na planilha.
- 1.1.1 — não fica mais parado quando o Contratos não responde: cada consulta espera até 60 s e a gravação até
  3 min; depois disso a nota fica com erro e o log diz em que etapa parou (na gravação, pede para conferir na lista
  do contrato antes de mandar de novo).
- 1.1.0 — aceita também a planilha de entrada extraída do outro sistema: converte para o formato arquivosecom
  (uma linha por nota e empenho, tema e valor do processo) e oferece "Baixar no formato arquivosecom", para usar
  também na Liquidação Contratos SECOM. Contrato que o Excel transformou em data volta a ser mês/ano.
- 1.0.1 — lingueta e destaques do painel com a cor da área e a sigla do script (violeta, IP), para identificar cada script na lateral.
- 1.0.0 — primeira versão DevDu (antes "Contratos.gov.br – Instrumento de Cobrança em lote", até a 0.10): painel
  padrão com abas na lateral, marca e atualização automática.

## Instrumento de Cobrança (Gercont)
- 1.2.0 — botão **⏹ Parar** durante o envio: a nota em andamento termina e as seguintes não são processadas.
- 1.1.3 — volta a cadastrar: a
  lista de itens do contrato mudou de endereço no Contratos.gov.br (todas as notas davam "HTTP 404 em
  /api/listaitensparainstrumentocobranca"); se outras consultas mudarem do mesmo jeito, o script acha o endereço novo sozinho.
- 1.1.2 — no envio real, lança direto (sem ler antes os instrumentos já lançados: o Contratos recusa número repetido);
  a conferência fica só na simulação. Empenho de cada nota buscado pelo número, como a tela do Contratos faz, em vez
  de ler a lista inteira de empenhos do contrato (que dava "HTTP 403"); se o Contratos bloquear o acesso (403), o envio
  para e pede para recarregar a página.
- 1.1.1 — nota que o Contratos recusa por número repetido ("O campo Número já está sendo utilizado") fica como
  "Já existe", e não como erro.
- 1.1.0 — notas de vários contratos num envio só: na tela de Contratos do contratos.comprasnet.gov.br, o botão
  "Capturar contratos da UG" guarda o número e o id de cada contrato; no cadastro, "Todos os contratos" lança cada nota
  no contrato do seu número, sem abrir o contrato.
- 1.0.2 — o envio ficava parado antes da primeira nota: a conferência de nota já lançada buscava o número em todos os
  instrumentos do sistema e passava do limite de 100 s do Contratos. Agora lê a lista do próprio contrato uma vez por
  envio. E não fica mais parado quando o Contratos não responde: consulta espera até 60 s, gravação até 3 min, e o log
  diz em que etapa parou.
- 1.0.1 — lingueta e destaques do painel com a cor da área e a sigla do script (violeta, IG), para identificar cada script na lateral.
- 1.0.0 — primeira versão DevDu (antes "Gercont → Contratos.gov.br – Instrumento de Cobrança", até a 2.2): painel
  padrão com abas na lateral no Contratos e no Gercont, marca e atualização automática.

## Liquidação Contratos SECOM
- 1.3.0 — botão **☑ Marcar todas da página** (marca também as divergentes, que aparecem na confirmação do lote). A
  planilha baixada traz também a NP/NS das notas apropriadas pelo script em lotes anteriores, não só as do lote atual.
- 1.2.0 — documento de pagamento no SEI: volta a ser gravado depois da mudança do editor do SEI (SEI 5), que dava
  "Endereço de salvamento do editor não encontrado" (o editor antigo continua funcionando); quando o SEI recusa a criação, o painel mostra o motivo dado pelo SEI; sem
  texto padrão nem documento modelo, o documento é gerado com o modelo do próprio tipo ("DIROF - Documento de
  Pagamento", que já traz a tabela) e preenchido com valor, NP e empresa; falha de conexão com o SEI não cria
  documento em dobro (fica "conferir no processo", com "↻ gerar de novo").
- 1.1.5 — a caixinha do script na lista de instrumentos de cobrança mostra a sigla LS na cor do script (antes "DevDu"
  em verde, igual à da Liquidação Geral), para não confundir com a caixinha do outro script.
- 1.1.4 — primeira publicação: instalação pelo link e atualização automática. Lingueta violeta (LS).
  Apropria no Contratos.gov.br as notas marcadas na lista de instrumentos de cobrança, conferindo com a planilha xlsx
  da liquidação, e gera no SEI o documento de pagamento com a NP. Sem tributos e sem dados de pagamento.

## Liquidação Geral
- 2.2.1 — se o Contratos.gov.br mudar o endereço de uma consulta (tirando o "/api/", como fez com a lista de itens em
  18/12/2026), o script acha o endereço novo sozinho em vez de parar com erro 404.
- 2.2.0 — centro de custo com mais de um empenho: o script clica no "+" uma vez por linha da aba PCO (cada "+" traz
  uma linha) e confere o total; antes, só a 1ª linha entrava e a apropriação parava. Conta de contrato (D) em branco =
  despesa sem contrato: a aba PCO vai com "Tem contrato" = NÃO.
- 2.1.0 — o documento com a NP volta a ser gravado no SEI depois da mudança do editor do SEI (SEI 5), que dava
  "Endereço de salvamento do editor não encontrado"; o editor antigo continua funcionando.
- 2.0.0 — aba PCO montada pela tabela da janela: uma linha por empenho e subitem, com situação (sugerida pela natureza do
  empenho), VPD e valor editáveis; troca de empenho, inclusão de subitem ou de empenho e 🗑 para tirar uma linha; no máximo
  2 situações por NP; conta de contrato e do fornecedor da NP. Na Config., a tabela natureza/subitem → situação e VPD
  (aprende com o uso) e as situações que não vão para o centro de custo (padrão DSP101 e DSP201; só elas → aba vazia).
  Observação: variável {CNPJ} (do fornecedor) no modelo; a observação vai também no documento de pagamento do SEI, logo
  acima da tabela (dá para desligar na Config. do SEI).
- 1.8.1 — centro de custo refeito depois de mexer nos empenhos: cada item recebe o valor do item da aba PCO, e o
  centro de custo só é gravado se a soma fechar com a aba PCO (num uso real, o PCO tinha R$ 770 mil e o centro de custo
  foi com R$ 10 mil).
- 1.8.0 — saldo por subitem do empenho pela mesma consulta da tela de cadastro do instrumento de cobrança (saldo
  atualizado; só consulta, não cadastra nada), na janela e na conferência antes de apropriar.
- 1.7.0 — opção "não utilizar" na caixa de cada empenho indicado nas notas: o empenho não vai para o Contratos
  (sai da aba PCO) e a janela pede o valor de cada empenho que fica (é esse valor que vai para o PCO); funciona junto com
  "mais um empenho". Aviso do Gercont mais claro quando a pesquisa da nota não acha o link "Enviar para pagamento".
- 1.6.3 — Gercont: cada nota é pesquisada pelo número (a lista do Gercont vem em páginas de 10; as notas fora da
  1ª página ficavam sem a data).
- 1.6.2 — Gercont: quem decide se a nota precisa da data é o próprio Gercont (o script não pula mais a nota por
  registro próprio); data apagada no Gercont é lançada de novo.
- 1.6.1 — "mais um empenho" com campo para a conta VPD (A) do empenho novo (o passivo é o do grupo); caixinha em cada
  grupo e botão "✕ Tirar do lote os grupos marcados" (os outros grupos ficam como estão); painel reorganizado: marcar ou
  desmarcar todas as notas da página da lista do Contratos e "Limpar tudo" juntos, numa linha própria.
- 1.6.0 — data de envio para pagamento no Gercont: antes de apropriar (ou só pelo botão "📅 Data no Gercont", sem
  apropriar), o script lança a data de hoje em cada nota fiscal das notas marcadas no Gercont. Precisa estar logada no
  Gercont no navegador; dá para desligar a etapa automática na Config.
- 1.5.4 — centro de custo como na tela: depois de mexer no PCO (troca, mais um empenho, 2ª situação), ou se os centros
  de custo gerados não fecham com o PCO, o script exclui os gerados e inclui um só pelo "+", já com todos os empenhos.
- 1.5.3 — o "mais um empenho" registra cada passo e o alerta do fim do lote mostra a mensagem de cada erro; o saldo
  por subitem trava só quando confere com o saldo do empenho (diz o valor máximo no subitem), senão só avisa.
- 1.5.1 — mais um empenho por grupo: além de trocar o empenho indicado pelo gestor, dá para incluir mais uma nota de
  empenho da lista do contrato (com o saldo) e informar quanto vai em cada empenho; o script confere se a soma dos
  empenhos é igual ao total das notas (com glosa, total − glosa), cria o item no PCO como o botão "+" da tela, com as
  mesmas contas, e confere o saldo do empenho novo e do subitem antes.
  2ª situação por subitem: num empenho com mais de um subitem indicado, escolhe-se o subitem que vai para a 2ª situação;
  com o valor vazio, o item inteiro (empenho + subitem) sai da 1ª situação e vai para a 2ª.
  Glosa: a aba PCO passa a ficar com o total das notas menos a glosa (tirada do empenho da glosa).
  Saldo por subitem: a coluna do saldo é conferida com o saldo do empenho (restos a pagar mostravam zero e travavam a
  apropriação); quando não bate, o script só avisa.
- 1.4.0 — saldo a liquidar por subitem do empenho (Execução financeira → Empenhos → detalhado): no painel, abaixo de
  cada empenho; na apropriação, o subitem de cada item (o indicado pelo gestor na nota, ou o do empenho trocado) é
  conferido com o saldo do subitem antes de gravar — insuficiente ou empenho sem o subitem → erro, não envia.
- 1.3.8 — alerta quando o processo SEI do grupo é de ano anterior ao corrente (provavelmente o processo da
  contratação): aviso no painel, abaixo do campo do processo, e na confirmação do lote. Não impede a apropriação.
- 1.3.7 — a caixinha do script na lista de instrumentos de cobrança mostra a sigla LG na cor do script (antes "DevDu"
  em verde, igual à da Liquidação Contratos SECOM), para não confundir com a caixinha do outro script.
- 1.3.6 — documento "DIROF - Documento de Pagamento": o script passa a reconhecer a tabela do próprio tipo (sem
  cabeçalho) e preenche a linha "VALOR BRUTO:" com o valor e a NP, o nome da empresa e o processo no topo; demais linhas
  como estão. Opcional: documento modelo (nº SEI) na Config. do SEI; "↻ gerar de novo" para documento com erro ou a
  conferir.
- 1.3.5 — documento no SEI sem texto padrão: o documento nasce com o modelo do próprio tipo (que já traz a tabela NP ×
  valor) e o script preenche a tabela. Texto padrão na Config. passa a ser opcional. Tipo de documento padrão:
  "DIROF - Documento de Pagamento".
- 1.3.4 — "↻ Atualizar saldos": consulta de novo os saldos a liquidar dos empenhos (botão para todos os contratos marcados
  e link em cada grupo, com a hora da última consulta).
- 1.3.3 — botão "Limpar escolhas" no painel: desmarca as notas de todas as páginas e desfaz grupos, parâmetros
  editados e trocas de empenho (o histórico dos contratos e as notas apropriadas não mudam).
- 1.3.2 — primeira publicação: instalação pelo link e atualização automática. Lingueta violeta (LG).
  Notas de contratos diferentes, uma NP por grupo de notas do mesmo contrato, sugestões pelo histórico de cada
  contrato, troca de empenho e 2ª situação; no SEI, documento com a NP e o valor em cada processo. Sem tributos e sem
  dados de pagamento.

## Prazo pelo Termo de Recebimento
- 1.0.1 — lê a data dos termos assinados com Certificado Digital (ICP-Brasil), que antes ficavam como "termo sem
  assinatura".
- 1.0.0 — primeira versão DevDu (antes "Prazo pelo Termo de Recebimento - SEI/PR", até a 1.7): painel padrão,
  instalação pelo link e atualização automática. Lingueta violeta (PT). Coluna **Prazo** na lista do Controle de
  Processos (opção "Mostrar o prazo", dispensa a SEI Pro): data do marcador e há quantos dias, até 15 dias verde,
  16 a 30 amarelo, mais de 30 vermelho; clique no título para ordenar. Prazo pela data de assinatura do Termo de
  Recebimento, com empresa e valor (linha TOTAL) no marcador; CSV e relatório da página.

## lib/devdu-ui.js
- 1.1.0 — identidade por script: cor da família da área (suprimento: verde-azulado; diárias e viagens: azul;
  contratos e liquidação: violeta; tributos: âmbar) e sigla de 2 letras na lingueta; a cor vale também para a aba
  selecionada, o ponto do título e os botões. Script sem identidade continua verde DevDu.
- 1.0.0 — painel lateral padrão com abas na lateral, log, avisos e marca DevDu; opção `css` para o CSS de cada script.
