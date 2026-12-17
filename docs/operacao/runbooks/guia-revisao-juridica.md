# Guia do consumidor: fluxo de revisão jurídica (APP-10)

O guia do consumidor (`GET /v1/guia` e `GET /v1/guia/{secao}`) é conteúdo
normativo. A plataforma oferece **o mecanismo**: o conteúdo é escrito,
conferido e aprovado por pessoas. Nenhuma afirmação sai pela API sem passar
por este fluxo.

## Estado de partida

O repositório sai com **zero itens aprovados**. A API responde 200 com as
quatro seções vazias, `estado: aguardando_revisao` e um `aviso`. Existem
três rascunhos opcionais (`db/conteudo/guia_rascunhos_app10.json` no núcleo),
copiados do que o app já exibe (canal ANP com telefone, Procon e IPEM). Eles
entram **sem referência**: as referências ficam a cargo do jurídico.

## Regras (a CLI e o banco aplicam)

| Regra | Onde é aplicada |
|---|---|
| Só sai `aprovado`; rascunho e item em revisão nunca saem | views `conteudo.guia_publico` e `conteudo.referencia_publica`; o papel da API não lê as tabelas |
| Aprovar exige ao menos uma referência | CLI e trigger |
| Quem aprova não escreveu: não editou o texto nem acrescentou referência | CLI e CHECK `item_guia_quatro_olhos` |
| Texto e referências só mudam em `rascunho`, então o que o jurídico leu é o que sai | CLI e trigger |
| URL de referência é `https` em `gov.br`, `leg.br`, `jus.br` ou `mp.br` | CLI e CHECK |
| Texto puro e fora do léxico bloqueado (`pic.politica`) | CLI ao criar, editar, enviar e aprovar, e a API de novo na saída |
| Quem escreveu, quem aprovou e quando ficam fora da borda pública | views; contrato com `additionalProperties: false` |
| Todo passo vira evento num livro só de acréscimo, com o `ator` declarado e o login do banco | `conteudo.evento_guia` |

## Passo a passo

A CLI precisa de `PIC_CONTEUDO_DATABASE_URL`, que aponta para o login
`pic_conteudo_<ambiente>`. Esse login é criado sem senha pela migração 028 e
recebe senha com `pic provisionar-papel --papel pic_conteudo_<ambiente>`.
O `--ator` identifica a pessoa e é gravado em minúsculas.

1. **Redação escreve** o item em rascunho (uma afirmação por item):
   `pic guia criar --id <id> --secao <secao> --ordem <n> [--uf <UF>] --texto-arquivo <arq> --ator <redator>`
2. **Quem conferiu a fonte acrescenta a referência**, depois de ler o texto
   legal na íntegra (uma busca não basta):
   `pic guia referenciar --id <id> --tipo norma|pagina_oficial --titulo ... [--numero ... --data-norma AAAA-MM-DD] [--artigo ...] --url https://... --conferida-em AAAA-MM-DD --ator <conferente>`
3. **Envio para revisão**, que congela o conteúdo:
   `pic guia enviar-revisao --id <id> --ator <redator>`
4. **Jurídico revisa** o texto e cada referência. Há duas saídas:
   - aprovar, o que publica na hora:
     `pic guia aprovar --id <id> --ator <advogado>`. O ator precisa ser
     diferente de todos que escreveram texto ou referência do item.
   - devolver com motivo:
     `pic guia devolver --id <id> --ator <advogado> --motivo "..."`.
     O item volta a rascunho.
5. **Retirar do ar**, por exemplo quando a norma muda ou a referência expira:
   `pic guia despublicar --id <id> --ator <quem> --motivo "..."`. A retirada
   vale na próxima requisição. Para publicar de novo, o fluxo recomeça no passo 3.

`pic guia listar [--estado ...]` mostra a visão interna, com autoria e
aprovação.

## O que o jurídico precisa fazer para a primeira publicação

1. Ler na íntegra cada norma citada pelo mockup (telas 24 a 27). As
   referências do mockup foram conferidas só por busca.
2. Fechar os pontos em aberto da pesquisa: a tolerância do teste de 20
   litros, o artigo exato do dever de fazer o teste a pedido e a vigência do
   Decreto 10.634/2021.
3. Para os canais por UF, conferir cada Procon e IPEM na página oficial e
   registrar a data da conferência em `--conferida-em`.
4. Indicar pelo menos duas pessoas, uma para escrever ou conferir e outra para
   aprovar, cada uma com o próprio `--ator`. O ideal é que cada uma tenha
   também o próprio login de banco.

## Limites conhecidos

- O `--ator` é declarado pela pessoa. A garantia dos quatro olhos vale tanto
  quanto a identidade declarada. O evento grava também `session_user`, e um
  login por pessoa fecha essa lacuna.
- `versao` é o hash do conteúdo servido. O app pode guardá-la e recarregar
  quando ela mudar.
