# Catálogo de Fontes de Dados

Um registro por fonte, no padrão do [Plano Diretor](../arquitetura/plano-diretor.md) (`docs/dados/catalogo-fontes/`). Campos fixos: o que traz, cadência, formato, acesso, papel no sistema, riscos conhecidos e cuidados de ingestão. O que ainda falta integrar, por órgão e empresa, está no [mapa de integrações](mapa-de-integracoes.md).

> [!warning] Verificação pendente antes da F0
> URLs, layouts e granularidade marcados com ⚠ precisam de confirmação na fonte oficial antes de escrever o conector — endereços de publicação de dado público brasileiro mudam sem aviso e sem redirect.

## Política de divergência de esquema (todos os conectores tabulares)

Decisão da F0-01, arbitrada de novo na verificação da F0-02: **tolerante a coluna nova, intolerante a coluna que some.**

- Coluna **extra** não declarada: ignorada e **reportada com alerta** (`colunas_novas`) — fonte pública acrescentar campo é rotina e não pode custar a janela de coleta.
- Coluna **esperada ausente**: quarentena — nada entra na base.
- O contrato de cabeçalho declara **todas** as colunas que o parser lê: coluna lida sem contrato é defeito (sumiria em silêncio como NULL em vez de ir à quarentena).

---

## F01 — ANP · Cadastro de revendedores

| Campo | Valor |
|---|---|
| O que traz | Postos autorizados: `CODIGOISIMP`, autorização, razão social, CNPJ, endereço, UF/município, bandeira, datas |
| URL vigente *(verificada em 2026-08-07)* | `https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/arquivos/arquivos-dados-cadastrais-dos-revendedores-varejistas-de-combustiveis-automotivos/dados-cadastrais-revendedores-varejistas-combustiveis-automoveis.csv` |
| Formato | CSV UTF-8, separador `;`, CRLF. Colunas: `CODIGOISIMP;AUTORIZACAO;DATAPUBLICACAO;RAZAOSOCIAL;CNPJ;ENDERECO;COMPLEMENTO;BAIRRO;CEP;UF;MUNICIPIO;BANDEIRA;DATAVINCULACAO` |
| Cadência | Atualização frequente (arquivo observado com data do próprio dia); coleta agendada. O HTTP **não envia `Last-Modified` nem `ETag`** |
| Semântica temporal | **Fonte-retrato sem data de referência** — armadilha nº 7 do [modelo bitemporal](modelo-bitemporal.md): `validade` inicia na data da coleta; histórico constrói-se da primeira coleta em diante. `DATAPUBLICACAO` é a data da **autorização** (2000→hoje), fica no payload e não retroage a validade |
| Acesso | Público |
| Papel | **Semente do universo**: define o conjunto de `posto_id` candidatos; espinha dorsal cadastral |
| Riscos | Endereço em texto livre; bandeira desatualizada; defasagem entre autorização e operação real |
| Cuidados | Geocodificar com tolerância; nunca usar como prova de operação ativa — é autorização, não atividade |

## F02 — ANP · PMQC (qualidade)

| Campo | Valor |
|---|---|
| O que traz | Linhas de ensaio vinculadas ao ponto publicado: data de coleta, produto, nome do ensaio, resultado, unidade e classificação triestado (`conforme`, `não conforme` ou `não classificado`) |
| Cadência | Mensal, com **defasagem de ~2 meses** observada (em 2026-08, o mês mais recente publicado era 2026-06) |
| URL observada *(2026-08)* | `…/dados-abertos/arquivos/pmqc/<AAAA>/pmqc_<AAAA>_<MM>.csv` — registro histórico da entrega direta, não regra permanente para descobrir competências |
| Formato | CSV direto no histórico; entrega observada em 2026-10 passou a ZIP contendo os dados tabulares. O conector atual sonda a convenção mensal ZIP e reconhece URLs CSV históricas, mas ainda não descobre automaticamente uma embalagem futura arbitrária; toda nova mudança exige detecção, validação e teste explícitos |
| Identidade da amostra/agrupamento | **A fonte não publica identificador estável da amostra física.** A plataforma organiza a leitura por agrupamento derivado do identificador do ponto publicado, data, produto e coordenadas da coleta. O contrato público não expõe `amostra_id`, sequência nem chave técnica e não afirma que o agrupamento identifica uma amostra física. Nos raros casos sem coordenada, o desempate interno continua sensível à ordem das linhas — 10 em 62,6 mil em 2026-06 — e uma republicação reordenada pode alterar essa identidade técnica |
| Acesso | Público |
| Papel | Resultados laboratoriais oficiais do PMQC; evidência factual para a ficha pública e insumo restrito para modelos internos, sem converter o recorte público em avaliação do posto |
| Riscos | Amostragem **dirigida, não aleatória** — taxa de reprovação do PMQC ≠ prevalência real; identificação do posto por nome/endereço, não por chave estável; mudança de CSV direto para ZIP pode criar lacuna silenciosa se o coletor presumir extensão fixa |
| Cuidados | Registrar o desenho amostral junto do dado; preservar `true`/`false`/`null` sem coerção; toda estatística derivada declara o viés de seleção; reconciliação obrigatória antes de qualquer junção; comparar competências descobertas, carregadas e servidas e executar backfill explícito quando a embalagem mudar |
| Exibição pública | Organizar por agrupamento derivado, rótulo público canônico do produto e ensaio; mostrar `resultado`, `unidade`, triestado, data e fonte somente como publicados. A equivalência de rótulos é versionada e não altera o dado de origem. A faixa **Indicadores factuais do recorte** conta agrupamentos e ensaios exibidos, produtos canônicos, período e os três estados recontados a partir dos ensaios visíveis, sempre respeitando `truncado`; não é nota, taxa, índice, score, ranking nem classificação do posto. Ver [especificação da ficha](../produto/ficha-publica.md) |
| Situação operacional *(verificado em 2026-10-20)* | O PR #75 do núcleo passou a sondar e ingerir com segurança a convenção mensal ZIP, preservando ZIP e CSV derivado com hashes/proveniência, limites de pacote e membro, quarentena, idempotência e reprocessamento explícito. O backfill de `2026-05` leu 65.226 linhas, vinculou 64.425 fatos, deixou 801 pendências em 23 chaves e descartou zero linhas. O snapshot produtivo passou a três cargas F02 e 193.043 fatos PMQC |
| Proveniência do backfill `2026-05` | Deployment `50e3219a-51bd-4139-b651-cb5f4916c3a0`; SHA-256 do ZIP oficial `c675f9e654edb5625a4340b83b991d06187299f7991f71bb72b954f2f60b56cd`; SHA-256 do CSV extraído e registrado na carga `18ade9a457aea3c5bd28947a21a4be88d3fcaa92f7a6eb60739f6929d610206a`. Os localizadores das pendências apontam linha a linha para o hash do CSV, não para o contêiner ZIP |
| Auditoria das pendências *(2026-10-20)* | As 801 linhas pertencem a 23 CNPJs válidos e têm exclusivamente `cnpj_sem_posto`; nenhum aparece em alias ou fato F01 no histórico disponível, que começa em 08/08/2026, depois da coleta de maio. São 1,228% do arquivo, mas incluem 31 de 353 resultados `Não` conformes (8,782%). Dez têm candidato espacial forte de continuidade do endereço, porém troca de operador/CNPJ é provável e distância não autoriza vínculo automático. O desenho experimental [`f1-09-f02-contexto-v1`](../f1-09-pipeline-candidatos.md#contrato-contextual-experimental-f01f02), integrado ao `f1-12-v2`, já separa datas geográficas, prova hashes GEO, congela `proveniencias_usadas`, inclui o digest do envelope no fingerprint e recusa mistura F02/F03. O gate restante antes de produção é o dry-run reproduzível sobre todas as 801 linhas, com aprovação humana e prova de ausência de criação de posto, alias, fato ou decisão; até lá, expor cobertura 64.425/65.226 junto de qualquer indicador |
| Cobertura pública observada *(2026-10-20)* | A ficha `304d2b1e-e655-5f50-8db9-b8445179ce25` passou de vazio por lacuna de cobertura para 8 agrupamentos, 65 ensaios e 3 produtos no recorte de 18/05/2026, com `truncado: true`. A fonte tem 72 linhas associáveis ao posto antes do limite; os 65 ensaios descrevem somente os oito agrupamentos devolvidos. A diferença não prova perda, vínculo faltante nem total histórico |
| Revisões da fonte | O arquivo corrente de `2026-06` difere da versão histórica já carregada. Revisão retroativa não é substituída automaticamente: comparar hashes, linhas e impacto, registrar a decisão e só então reprocessar. O backfill de `2026-05` não autorizou reescrita implícita de outras competências |

## F03 — ANP · SLP (preços)

| Campo | Valor |
|---|---|
| O que traz | Preços coletados por posto, produto e semana |
| Cadência | Semanal. O calendário de semanas **não é publicado junto do dado** — convenção adotada: domingo–sábado (validada sem duplicata no grão em 2026-07); fonte oficial substituirá a convenção se existir |
| Nomes de arquivo | **Irregulares na origem** — exemplos reais de 2026: `02-cados-abertos-…` (typo da própria ANP), arquivo sem extensão, ano embutido no nome. O conector **descobre** a URL na página oficial casando prefixo do mês e família — nunca monta o nome por regra |
| Formato | CSV |
| Acesso | Público |
| Papel | Detecção de preço anômalo; série histórica por região |
| Riscos | Cobertura parcial (nem todo posto toda semana); municípios pequenos sub-representados |
| Cuidados | Anomalia sempre condicionada (região × produto × semana × bandeira); cobertura da semana publicada junto de qualquer agregado |

## F04 — ANP · Autuações e sanções

| Campo | Valor |
|---|---|
| O que traz | Processos administrativos e penalidades |
| Cadência | ⚠ irregular |
| Formato | ⚠ possivelmente PDF/HTML — extração necessária |
| Acesso | Público, granularidade a confirmar |
| Papel | Rótulo de conformidade; feature de reincidência |
| Riscos | Defasagem processual longa entre infração e decisão; identificação inconsistente |
| Cuidados | Registrar as duas datas (fato e decisão) — usar a errada no corte temporal é vazamento |

## F05 — Receita Federal · Dados Públicos CNPJ

| Campo | Valor |
|---|---|
| O que traz | `EMPRESAS`, `ESTABELECIMENTOS`, `SOCIOS` (QSA), situação, CNAE, endereço, telefone |
| Cadência | **Mensal — dump completo**; competências disponíveis de 2023-05 em diante (39 até 2026-07) |
| Formato | ~37 arquivos ZIP/mês, ~7,1 GB por competência; layout com histórico de mudanças |
| Acesso *(verificado em 2026-08-07)* | Público, via compartilhamento **Nextcloud** — descoberta por WebDAV `PROPFIND` em `https://arquivos.receitafederal.gov.br/public.php/webdav` (usuário = token público do share `YggdBLfdninEJX9`, senha vazia). As URLs antigas morreram: `dadosabertos.rfb.gov.br` não responde e `arquivos.receitafederal.gov.br/dados/cnpj/…` retorna 404 |
| Papel | Grafo societário (T1–T4); rotatividade; sucessão de fachada |
| Riscos | **É retrato do presente** — sócio que saiu desaparece do dump seguinte; **CPF mascarado** (`***XXXXXX**`); layout muda sem aviso |
| Cuidados | **Arquivar todo mês, começando já** — mês não capturado é história perdida em caráter irreversível; T3 sempre probabilístico com score; diff mensal gera os eventos `MudancaSocietariaDetectada` |

## F06 — Senacon / Procons · Sindec

| Campo | Valor |
|---|---|
| O que traz | Atendimentos registrados nos Procons, individualizados por fornecedor: `DataAtendimento`, `NumeroCNPJ`, tipo, assunto, grupo de assunto, problema, grupo de problema e UF |
| Cadência | **Trimestral** no portal; o conector sonda o catálogo semanalmente porque a data de publicação varia |
| Formato *(verificado em 2026-08-09)* | CSV. Recurso vigente observado: `da-fornecedor-t1-2026-01-01-a-2026-03-31.csv` |
| Acesso *(verificado em 2026-08-09)* | Público, catálogo CKAN da Senacon: [conjunto Sindec](https://dados.mj.gov.br/dataset/atendimentos-de-consumidores-nos-procons-sindec); [recurso 2026-T1](https://dados.mj.gov.br/dataset/atendimentos-de-consumidores-nos-procons-sindec/resource/359a4f79-629f-4e9e-ab79-ad1b6c0bfdb4) |
| Semântica temporal | Evento datado pela própria fonte: validade de um dia, `[DataAtendimento, DataAtendimento+1)` |
| Papel | **Sinal de contexto oficial** na linha do tempo; não é rótulo nem prova de responsabilidade do fornecedor |
| Riscos | Viés de cobertura e de quem procura o Procon; categorias podem conter linguagem acusatória; o portal pode remover ou substituir recursos; o arquivo aberto contém atributos do consumidor |
| Cuidados | Descobrir o recurso pelo catálogo, validar esquema e preservar a zona bruta; vincular **somente por CNPJ exato**, nunca por nome aproximado; persistir no fato apenas data e classificações do atendimento — sexo, faixa etária, CEP e texto de consumidor não entram; a borda pública aplica a política de linguagem |
| Situação *(verificado em 2026-09-14)* | `dados.mj.gov.br` **não resolve (NXDOMAIN)** desde pelo menos 2026-08-28; a agenda classifica a fonte como `indisponível`, sem contar como erro da execução. Candidato a substituto: os [dados abertos do consumidor.gov.br](https://www.consumidor.gov.br/pages/dadosabertos/externo/) (responde 200; layout e granularidade por CNPJ ainda **não verificados**) |

## F07 — IBGE / bases geográficas

| Campo | Valor |
|---|---|
| O que traz | Malha municipal, população, renda, logística viária |
| Cadência | Anual/estável |
| Formato | Shapefiles/CSV |
| Acesso | Público |
| Papel | Normalização territorial; denominadores de indicador; contexto de preço |
| Riscos | Baixos — fonte estável |
| Cuidados | Fixar versão da malha por ano de referência |

## F08 — Corpus normativo (ANP, Inmetro, DOU)

| Campo | Valor |
|---|---|
| O que traz | Resoluções, portarias, RTMs, consolidações — com vigência |
| Cadência | Contínua (Diário Oficial); varredura diária pelo Analista regulatório |
| Formato | HTML/PDF |
| Acesso | Público |
| Papel | RAG regulatório; vigência aplicável a cada fato (bitemporalidade da regra) |
| Riscos | Consolidação manual sujeita a erro; ato que altera ato exige encadeamento |
| Cuidados | Versionar por vigência, nunca sobrescrever; resposta do RAG sempre com citação + data; mudança de limite (ex.: E30/B15) dispara `AtoNormativoPublicado` → reavaliação de modelos |
| Recurso aberto do Inmetro *(verificado em 2026-09-14)* | **SIL** — `https://dados.inmetro.gov.br/sil/SIL.csv` (regulamentos metrológicos e de avaliação da conformidade) e `SIL-PAM.csv` (**Portarias de Aprovação de Modelo**; CSV UTF-16, `;`, 18,9 MB, diário): 8.344 portarias, **664 sobre bombas medidoras** (273 em vigor). É a dimensão marca/modelo de instrumento para quando a F09 chegar — detalhe em [fontes-inmetro](fontes-inmetro.md) |

## F09 — IPEM / Inmetro · Verificações metrológicas *(fase 2 — convênio)*

| Campo | Valor |
|---|---|
| O que traz | Aferições por bomba/bico: erro medido, aprovação/reprovação, lacres, datas |
| Cadência | Conforme convênio; alvo: carga histórica de 5 anos + incremental |
| Formato | A definir no convênio |
| Acesso | **Restrito — convênio** |
| Papel | **Gabarito metrológico** (rótulo F1) — a fonte mais valiosa do sistema; sem ela, detecção volumétrica não valida |
| Riscos | Instrumento jurídico demorado; qualidade/completude desconhecidas até a primeira carga |
| Cuidados | O pedido é específico: **série histórica com erro medido por bico**; modelar desde já o esquema-alvo para que a chegada seja carga, não redesenho |
| O que já é público *(verificado em 2026-09-14)* | Nada do gabarito. A consulta pública do PSIE cobre oito tipos de instrumento e **bomba medidora não está entre eles**; o dados.gov.br não tem verificação por estabelecimento; autos de infração, intervenções por instrumento e a relação posto ↔ oficina ficam no SGI, sigiloso pelo inventário do PDA. O que existe aberto é a candidata F11 (abaixo) e a dimensão SIL-PAM da F08 — [fontes-inmetro](fontes-inmetro.md) |
| Pedido do convênio, afiado pelo método de campo | Além do erro por bico: resultado, data, **oficina executora**, **ano de fabricação** e **número de intervenções** por instrumento, e os **preços registrados em campo no SGI** (existem e não são explorados). Em troca, a plataforma devolve o comparativo regional de preço que o SGI não produz |
| Pedido escrito no vocabulário do sistema *(2026-09-28)* | A wiki pública do Inmetro dá os nomes que o SGI usa, e o pedido passa a citá-los: espécie de instrumento `BO`; tipo de serviço `0` periódica / `2` reparo / `13` fiscalização; **resultado** `4` aprovado / `5` reprovado / `6` interditado / `7` apreendido / `10` não verificado / `11` excluído; documentos de selagem por código; vínculo da permissionária em `OF2010` (com **CNPJ/CPF**, data e motivo do descredenciamento — o que fecharia a lacuna da F11). Relatórios nomeados a pedir como série, em vez de extração nova: **`CPL5095`** (resultados de operações especiais, com o serviço subsequente do mesmo período como comparação), `CVR5070` (autos emitidos em verificação/fiscalização), `CVR5080` (instrumentos reparados), `COF5010` (credenciamentos de permissionária por UF, ano e tipo de instrumento). Detalhe e ressalvas em [fontes-inmetro](fontes-inmetro.md#dicionário-de-dados-do-sgi--a-wiki-pública-do-inmetro) |
| Janela institucional | O próximo Plano de Dados Abertos do Inmetro (dez/2026 – dez/2028) está em elaboração e tem consulta pública de priorização — pedir ali a abertura das verificações de bombas, agregada por CNPJ. Alternativa paralela: pedido via LAI de extração agregada |

## F10 — SEFAZ · NFC-e *(fase 3 — restrito)*

| Campo | Valor |
|---|---|
| O que traz | Cupons fiscais: volume, produto, valor, timestamp, emitente |
| Cadência | Contínua |
| Formato | XML/eventos |
| Acesso | **Restrito** — viabilidade jurídica e técnica a estudar |
| Papel | Registro autoritativo de venda; reconciliação declarado × observado |
| Riscos | Sigilo fiscal; volume alto (primeira fonte genuinamente streaming — gatilho do ADR-006 junto com telemetria) |
| Cuidados | Nenhuma ingestão sem base legal escrita; desenho de minimização antes do primeiro byte |

## F11 — Inmetro / RBMLQ-I · PSIE: oficinas permissionárias *(candidata)*

| Campo | Valor |
|---|---|
| O que traz | Por UF: razão social, endereço, CEP, município, telefone, e-mail, número de autorização, **credenciamentos por tipo de serviço com data de validade** e nomes dos mecânicos |
| Cadência | Mensal (metadados do PSIE); arquivos regenerados em 2026-06-17 |
| Formato *(verificado em 2026-09-14)* | JSON e XML — `https://servicos.rbmlq.gov.br/dados-abertos/{UF}/oficinas.json` |
| Acesso *(verificado em 2026-09-14)* | Público, sem chave; o diretório não lista (403), mas o arquivo responde para toda UF testada (SP, MG, RJ, PR, RS, BA) |
| Medido (SP) | 881 oficinas; **137 credenciadas em "BOMBA MEDIDORA DE COMBUSTÍVEIS LÍQUIDOS"** em 54 municípios; validades em 2026 (50) e 2027 (87) |
| Semântica temporal | Snapshot mensal com validade por credenciamento; a oficina **some** da lista quando a autorização é cassada — a ausência entre snapshots é o sinal, por isso bitemporal desde a primeira carga |
| Papel | Único dado aberto do Inmetro no nível de estabelecimento: universo, geografia e vigência de quem pode intervir em bomba medidora; cruzamento posto ↔ oficina executora quando a F09 chegar |
| Riscos | **Sem CNPJ** (chave: autorização + razão social + endereço → resolução de entidade por nome e endereço); nomes de mecânicos são dado pessoal de finalidade pública — não expor na borda pública |
| Cuidados | Guardar o JSON bruto com `sha256`; tratar `[]` como "órgão delegado não publica", não como "não há oficinas" (o anexo veículo-tanque, no mesmo host, vem vazio para SP, MG, RJ e BA) |
| O que fecharia a lacuna *(2026-09-28)* | A tela `OF2010` do SGI guarda **CNPJ/CPF do proprietário**, número de autorização, instrumentos autorizados e **data e motivo do descredenciamento** — chave fiscal e baixa explícita, que o JSON aberto não traz. Pedir junto com a F09, ou por LAI em separado |
| Anexos no mesmo host | `veiculotanque.json` (frota de veículos-tanque verificada — lado da distribuição, cobertura parcial) e o consolidado *Planejamento e Execução* por UF (R$ previsto × realizado em bombas — contexto, nunca feature por posto). Detalhe em [fontes-inmetro](fontes-inmetro.md) |

## F12 — Inmetro · PBE Veicular: consumo por modelo *(candidata — licença em avaliação)*

| Campo | Valor |
|---|---|
| O que traz | Por edição anual (com revisões REV01, REV05...): categoria, marca, modelo, versão, motor, transmissão, combustível e **consumo em km/l com etanol e com gasolina, na cidade e na estrada**. Estrutura descrita, **não confirmada** contra o arquivo real |
| Cadência | Anual, com várias revisões no ano *(não confirmado: datas e cadência das revisões)* |
| Formato | PDF. Exemplos de URL vistos por busca em 2026-12-17: `.../tabelas-de-eficiencia-energetica/veiculos-automotivos-pbe-veicular/pbe-veicular-2024-1.pdf` e, para 2026, `.../mascara-pbev-2026_19_jan-rev01.pdf/@@download/file`. **Não confirmado**: a rede da sessão de 2026-12-18 não alcançava gov.br e nenhum arquivo foi baixado. O endereço muda a cada revisão: o conector não tem URL padrão (`PIC_URL_PBE` ou arquivo local) |
| Acesso | Público, sem chave *(não confirmado nesta entrega)* |
| Licença | **EM ABERTO.** O rodapé do portal gov.br/inmetro declara **CC BY-ND 3.0** (sem derivações); a notícia oficial (Agência Gov, 02/03/2026) diz "reprodução gratuita desde que citada a fonte". Não está decidido se o cálculo de custo por km é obra derivada vedada pelo ND. **Publicação desligada** até parecer jurídico: a API responde `503 pbe_aguardando_liberacao` sem `PIC_PBE_PUBLICACAO_LIBERADA` |
| Semântica temporal | Bitemporal por edição: validade = ano da edição *(premissa não confirmada: o arquivo não declara vigência)*; revisão nova da mesma edição encerra a anterior no eixo de transação; revisão anterior à viva é preservada e não carregada |
| Identidade | A fonte **não publica identificador de modelo**. `modelo_id` derivado (marca, modelo, versão, motor, transmissão, combustível) e estável só dentro da edição; mesma chave com números diferentes = linha ambígua, fora da carga |
| Papel | Calculadora etanol × gasolina do app (APP-11): custo estimado por km de cada combustível com os preços F03 do posto na mesma semana. Sem recomendação, sem regra genérica de 70% |
| Riscos | Medição de **laboratório** com combustível de ensaio — não é consumo real, e a gasolina de ensaio não é a gasolina C comercial; **metodologia muda entre edições** (não comparar edições); PDF exige extração por coordenada, frágil a mudança de layout |
| Defesas de ingestão | Download só `https`, porta 443, host em `PIC_PBE_HOSTS_PERMITIDOS` (padrão `gov.br` e subdomínios), endereço resolvido público (sem privado, loopback ou link-local), no máximo 5 redirecionamentos (cada salto conferido), prazo total `PIC_PBE_PRAZO_DOWNLOAD_S` (300 s), `Content-Length` acima de `PIC_PBE_MAX_BYTES` recusado; `--sha256` opcional no CLI. Arquivo local lido em blocos com o mesmo teto. Extração em subprocesso com `RLIMIT_AS` (`PIC_PBE_LIMITE_MEMORIA_MB`, 1024), `RLIMIT_CPU` (`PIC_PBE_LIMITE_CPU_S`, 120), prazo `PIC_PBE_PRAZO_EXTRACAO_S` (180 s), no máximo `PIC_PBE_MAX_PAGINAS` (200) páginas e `PIC_PBE_MAX_FRAGMENTOS` (500 mil) fragmentos, descompressão do pypdf a 16 MB por stream; estouro vai para a quarentena. URL gravada sem userinfo nem query. Resíduo: o nome é resolvido de novo ao conectar (DNS rebinding não fechado) |
| Cuidados | Bruto preservado com `sha256`; layout não reconhecido, nenhuma linha válida ou descarte acima de 20% manda o arquivo inteiro à quarentena; cidade e estrada nunca viram média; veículo não flex é recusa explícita. **Conferir o primeiro arquivo real linha a linha** antes de pedir a liberação |
| Conector | `pic pbe --edicao AAAA --revisao N (--arquivo CAMINHO \| --url URL)`; fora da agenda |

---

## Matriz-resumo

| # | Fonte | Acesso | Cadência | Papel-chave | Fase |
|---|---|---|---|---|---|
| F01 | ANP cadastro | Público | Mensal | Universo de postos | v1 |
| F02 | ANP PMQC | Público | Mensal | Gabarito qualidade | v1 |
| F03 | ANP SLP | Público | Semanal | Preço anômalo | v1 |
| F04 | ANP autuações | Público ⚠ | Irregular | Reincidência | v1 |
| F05 | Receita CNPJ | Público | Mensal | Grafo societário | v1 — **arquivar já** |
| F06 | Sindec / Consumidor.gov | Público ⚠ *(host do Sindec fora do ar)* | Trimestral | Sinal precoce | v1 |
| F07 | IBGE | Público | Anual | Território | v1 |
| F08 | Normativo | Público | Diária | Vigências/RAG | v1 |
| F09 | IPEM | Convênio | — | Gabarito metrológico | 2 |
| F10 | SEFAZ NFC-e | Restrito | Contínua | Reconciliação fiscal | 3 |
| F11 | Inmetro PSIE · oficinas permissionárias | Público | Mensal | Quem intervém em bomba | candidata |
| F12 | Inmetro PBE Veicular · consumo por modelo | Público ⚠ *(licença em avaliação)* | Anual + revisões | Etanol × gasolina por modelo | candidata — **publicação desligada** |
