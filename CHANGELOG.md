## [15.1.0.29]

**Novidades**

* [ODSML-37487](http://odoo.tecnospeed.local/odoo/project/40/tasks/37487) - Compatibilizando o componente CTe com a NT [2026.005](https://blog.tecnospeed.com.br/nt-2026-005-cte-simples-nacional/)

**Correções**

* [ODSML-38040](http://odoo.tecnospeed.local/odoo/project/40/tasks/38040) - Corrigido o nome do modo de contingência offline da propriedade ModoOperacao: de moNFCECOX para moCTECOX (OCX) e de moNFCECO para moCTECO (Delphi). O comportamento e o valor do modo continuam os mesmos. Quem usa o nome antigo no código precisa trocar para o novo ao atualizar.
* [ODSML-33534](http://odoo.tecnospeed.local/odoo/project/40/tasks/33534) - Corrigida a impressão do DACTE do CT-e Simplificado: agora exibe apenas Emitente e Tomador, o nome do emitente não sobrepõe mais o CNPJ/IE no cabeçalho, e o modelo Paisagem passou a mostrar corretamente o município de início da prestação.

## [15.1.0.27]

**[BETA]**

**Novidades**

* [ODSML-37066](http://odoo.tecnospeed.local/odoo/project/40/tasks/37066) - Compatibilizando o componente CTe com a NT [2026.005 v1.00 - Simples Nacional](https://blog.tecnospeed.com.br/nt-2026-005-cte-simples-nacional/)
* [ODSML-37061](http://odoo.tecnospeed.local/odoo/project/40/tasks/37061) - Compatibilizando o componente CTe com a NT [2026.004 v1.01](https://blog.tecnospeed.com.br/nt-rtc-2026-004-cte/)
* [ODSML-37487](http://odoo.tecnospeed.local/odoo/project/40/tasks/37487) - Compatibilizando o componente CTe com a NT [2026.005](https://blog.tecnospeed.com.br/nt-2026-005-cte-simples-nacional/)

## [15.1.0.18]

**Novidades**
* [ODSML-36053](http://odoo.tecnospeed.local/odoo/project/40/tasks/36053) - Compatibilizando o componente CTe com a NT [2026.004 v1.00](https://blog.tecnospeed.com.br/nt-rtc-2026-004-cte/).

## [15.1.0.13]

**Correções**

* [ODSML-14384](http://odoo.tecnospeed.local/odoo/project/40/tasks/14384) - Adicionada a coluna Série/NºDoc. na impressão dos documentos originários do DACTE em todos os modelos de impressão.
* [ODSML-14377](http://odoo.tecnospeed.local/odoo/project/40/tasks/14377) - Corrigindo geração de XML destinatário para ser utilizado nos métodos de impressão.
* [ODSML-17753](http://odoo.tecnospeed.local/odoo/project/40/tasks/17753) - Corrigindo emissão de EPEC para o CTe.

**Novidades**

* ODSML-32135 - Criando validações de CNPJ antes do envio.

## [15.1.0.8]

**Correções**

* [ODSML-27423](http://odoo.tecnospeed.local/odoo/project/40/tasks/27423) - Ajustes na geração de XML por JSON quando houver grupos com recorrência.

## [15.1.0.1]

**Novidades**

* [ODSML-30521](http://odoo.tecnospeed.local/odoo/project/40/tasks/30521) - Compatibilizando o componente CTe com a [NT 2026.002](https://blog.tecnospeed.com.br/nt-2026-002-reforma-tributaria-ct-e/).

## [14.1.1.30]

**Correções**

* [ODSML-31582](http://odoo.tecnospeed.local/odoo/action-527/351/project.task/31582) - Correção da regra de validação da chave de NF-e transportada para aceitar CPF com prefixo 000 que é o formato padrão da chave de acesso quando o emitente é pessoa física

## [14.1.1.28]

* [ODSML-28715](http://odoo.tecnospeed.local/odoo/project/40/tasks/28715) -  NT 2025.001 v 1.04 - Compatibilizando o componente CTe para aceitar CNPJ alfanumerico

## [14.1.1.24]

**Correções**

* [ODSML-29234](http://odoo.tecnospeed.local/odoo/project/40/tasks/29234) - Ajustando impressão do CTe Simplificado.

## [14.1.1.20]

**Novidades**

* [ODSML-14356](http://odoo.tecnospeed.local/odoo/project/40/tasks/14356) - Ajustes da Reforma Tributaria [2026.001](https://blog.tecnospeed.com.br/nt-2026-001-vinculacao-de-pagamento-cte/)
* [ODSML-27930](http://odoo.tecnospeed.local/odoo/project/40/tasks/27930) - Criação dos eventos de vínculo de pagamento e cancelamento do vínculo de pagamento
* [ODSML-28418](http://odoo.tecnospeed.local/odoo/project/40/tasks/28418) - Criação do campo referente a infDCe (Informações da Declaração de Conteúdo Eletrônica)
* [ODSML-27960](http://odoo.tecnospeed.local/odoo/project/40/tasks/27960) - Adequação NT 2025.001 V1.14a


## [14.1.1.17]

**Novidades**

* DSML-1982 - Compatibilizando o componente CTe com o Delphi 13 Florence

**Correções**

* DSML-2059 - Mapeando o campo vTotDFe_1621 no CTe Simplificado

## [14.1.1.6]

**Novidades**

* [DSML-1907](https://tecnospeed.atlassian.net/browse/DSML-1907) - Atualizando XSD's com a [NT 2025.001 V1.09](https://blog.tecnospeed.com.br/nota-tecnica-reforma-tributaria-ct-e/).
* [DSML-1928](https://tecnospeed.atlassian.net/browse/DSML-1928) - Compatibilizando o componente com a[ ](https://blog.tecnospeed.com.br/eventos-reforma-tributaria-nfe-nfce/)[NT 2025.001 v1.10](https://blog.tecnospeed.com.br/nota-tecnica-reforma-tributaria-ct-e/)

**Correções**

* [DSML-1923](https://tecnospeed.atlassian.net/browse/DSML-1923) - Corrigindo validações excessivas do tecnoaccount no CTe

## [14.1.0.1]


**Novidades**

* CLML-3149 - NT2025.001 - adequação a [revisão v1.07](https://forum.casadodesenvolvedor.com.br/topic/49350-%F0%9F%9A%A8-cte-e-cte-os-agora-possuem-nt-exclusiva-para-a-reforma-tribut%C3%A1ria-do-consumo-nota-t%C3%A9cnica-2025001-v106/#findComment-54786) 
* [DSML-1747](https://tecnospeed.atlassian.net/browse/DSML-1747) - Atualizando o componente com a [NT 2025.001](https://blog.tecnospeed.com.br/nota-tecnica-reforma-tributaria-ct-e/).

**Correções**

* DSML-1473 - Ajustes no RTM para a Razão Social não sobrepor o CNPJ na impressão
* DSML-1085 - Correção do preenchimento das propriedades de último log de envio/retorno
* [DSML-1671](https://tecnospeed.atlassian.net/browse/DSML-1671) - Alterando o link de QR-Code para o estado de Minas Gerais

## [13.1.75.67]

**Correções**

* [DSML-1778](https://tecnospeed.atlassian.net/browse/DSML-1778) - Correção na impressão em lote contendo os campos ObsCont
* [DSML-1455](https://tecnospeed.atlassian.net/browse/DSML-1455) - correção funcionamento do metodo GetValueTagFilho para que consiga capturar uma tag filho com mesmo nome da tag pai

## [13.1.74.63]

 **Correções**

* HOTFIX -  Correções nos RTMS com falha ao carregar;

## [13.1.74.62]

**Correções**

* 25.04.22 |DSML-1671 - Alterando o link de QR-Code para o estado de Minas Gerais

## [13.1.73.61]

25.04.01 | DSML-1670 - BUG - [Pugstorage] - [CTE] - [Externo] - [data e hora do CTE saindo em padrão americando]

## [13.1.72.59]

**Correções**

* DSML-1593 - Comp. CTe - Ajuste classe spdINI.pas componentes oAuth
* DSML-1438 - Análise/Ajuste - Componente - CTe - Validação excessiva tecnoaccount CTe
* DSML-1085 - Correção do preenchimento das propriedades de último log de envio/retorno


## [13.1.71.56]

**Novidade**

* DSP4G-1658 - Compatibilizado componente para o novo método de validação OAuth

## [13.1.69.54]

**Novidades**

* DSML-1517 - Atualizado URL's de produção para versão Simplificada.

## [13.1.68.52]

**Correções**

* 24.12.04 | DSML-1476 - correção do erro "arquivo XSD não encontrado" ao utilizar o CTeDataSetX via dll na versão simplificada.


## [13.1.69.48]

**Novidades**

* DSML-1236 - Compatibilização com a Nota Técnica 2024.002 – [CT-e Simplificado](https://blog.tecnospeed.com.br/ct-e-nota-tecnica-2024-002-ct-e-simplificado/)

**Correções**

* DSML-1351 - Cancelamento de Desacordo gerando xml com UF incorreta.



## [13.1.68.40]

 **Correções**

* DSML-1218 - DSP4G-1218 - Corrigido mapeamento dos campos do dataset para o vICMSDeson_530 e campo cBenef_531
* DSML-835 - Centralização da remoção dos namespaces em eventos que utilizam a SVSP

## [13.1.67.39]

**Novidades**

* DSML-1211 - habilitado envio EPEC para versão de manual 4.00;

**Correção**

* DSP4G-1505 - Movido validação do license do get da propriedade ambiente para a função que busca a url do webservice, pois só deve validar o license quando for comunicar com sefaz

## [13.1.66.36]

**Novidades**

- DSML-1014 - Compatibilizado intalador para o Delphi 12 Athenas

- DSML-1106 - Compatibilização com a [Nota Técnica 2024.001](https://blog.tecnospeed.com.br/ct-e-e-ct-e-os-nota-tecnica-2024-001-novos-campos-e-alteracao-das-regras-de-validacao/?asl_highlight=Nota+T%C3%A9cnica+2024.001&p_asid=1)

## [13.1.65.32]

**Novidade**

DSP4G-773 - integração por arquivo no formato JSON pelo novo metodo [GerarXMLPorJson](https://atendimento.tecnospeed.com.br/hc/pt-br/articles/20797383530263)

**Correções**

DSML-1088 - Implementado nova funcionalidade de [`Cancelamento do Evento Prestação do Serviço em Desacordo`](https://atendimento.tecnospeed.com.br/hc/pt-br/articles/20950465752855) na versão v4.00


## [13.1.64.27]

**Correções**

**DSML-890** - Ajustada a regra para gerar a tag IE vazia no grupo emiDocAnt apenas quando não houver valor no campo IE_286 e o campo UF_287 possuir valor.

**DSML-1030** - Correção da impressão do DACTE na versão 4.00 para imprimir a(s) chave(s) do CT-e complementado.

## [13.1.63.24]

**Correções**

**DSML-1006 - HOTFIX** - Correção do erro ao tentar cancelar um CTe com protocolo maior do que 15 caracteres. 

## [13.1.63.22]

DSML-900 - Atualizado Major version do produto.

## [12.1.63.20]

**Correção**

* DSML-809 - Melhorias no código de barras do Retrato.rtm da versão de manual 4.00
* DSML-815 - Correção do erro "The 'xmlns' attribute should not be specified" para o evento de Insucesso de Entrega/Cancelamento de Insucesso de Entrega no estado de São Paulo.
* DSML-832 - remoção do namespace para eventos que utilizam a Sefaz Virtual de São Paulo: AP, PE, RR; 

## [12.1.62.16]

**Novidades**

* DSML-696 -  Compatibilizado nova versão 4.00, cuja maior impacto foi a eliminação do modelo de envio assíncrono, confira todas as alterações:
https://blog.tecnospeed.com.br/ct-e-e-ct-e-os-manual-de-orientacoes-ao-contribuinte-versao-4-00/

## [12.1.61.2]

**Novidades**
* DSML-600 - implementação da nota técnica 2023.001

## [12.1.60.5317]

**Correções**
* DSML-484 - Dependências - Nome do produto após instalação.

## [12.1.60.5315]

#leiame

**Novidades**
* DSP4G-786 - Compatibilizado com atualizações do componente indy

**Correções**
* DSML-374 - correção do congelamento da aplicação ao imprimir uma nota utilizando a impressora, Microsoft Print to PDF, com C#.
* DSML-438 - Correção no modelo retrato.rtm e paisagem.rtm da versão 3.00 e 3.00a
* DSML-449 - CTe O arquivo de servidores informado não existe:C:\nodejs\xteServidoresProd.ini

## [12.1.60.5307]

**Correções**
- DSML-163 -  movendo  a chamada do método AtualizaDadosCTeEventos para os eventos
- DSML-358 - Impressão e exportação de CTE cancelado

## [12.1.60.5305]

- DSP4G-452 - adicionado propriedade CaracteresRemoverAcentos. Para mais detalhes acesse: https://atendimento.tecnospeed.com.br/hc/pt-br/articles/360006200994


## [12.1.60.5300]
**Novidades**
* DSP4G-66 - Adicionado método TestarEmailConfig para validar as configurações de email, para mais informações acesse: https://atendimento.tecnospeed.com.br/hc/pt-br/articles/8047751646487
* DSP4G-394 - Adicionado ao pacote de instalação do componente o arquivo "IDs_LIBs_CTe.ini" contendo os ID´s das OCXs.
* DSP4G-220 - Migrando os arquivos de templates para implementação "hardcoded".

**Correções:**
* DSP4G-345 - Implementado recurso de validação das chaves de NFe´s transportadas. O recurso funciona ao ativar a propriedade "ValidarEsquemaAntesEnvio".
* DSP4G-143 - Adicionado no menu do Windows a opção de desinstalação do pacote de dependências.

## [12.1.60.5296]
**Correções**
 - DSML-210 : Erro ao cancelar CTe com Tecnoaccount

## [12.1.60.5292]
**Correções**
 * DSML-126 - Método ConfigurarSoftwareHouse no envio do desacordo.

**Novidades**
 * DSP4G-49 Componente - CTe - NT 2022.001 v. 1.00 e 1.01 - 06/22

## [12.1.60.5285]
**Correções**
 * DSML-43 - Correção da exceção: 'Unable to create directory' ao utilizar componente dropando.

## [12.1.60.5282]
**Novidades**
 * DCIT-1061 - Adicionadas as propriedades de E-mail: QtdeTentativasEmail e UseTLS.

## [12.1.60.5261]
**Novidades**
* DCIT-1056 - Nova propriedade UseSecureBlackBox para envio de e-mail com SBB.

* DCIT-888 - Adicionadas as propriedades CnpjSoftwareHouse, TokenSoftwareHouse. Adicionada a propriedade DiagnosticMode no arquivo ini.

## [12.1.60.5253]        
**Correções**
*  DCIT-929  - corrigido Erro na impressão de unidade de medida na DACTE.
  
*  DCIT-1002 - correção na propriedade ModeloRetrato/ModeloPaisagem quando caminho informado é o mesmo do DiretorioTemplates

**Novidades**
  
  DCIT-954 - Alterar forma de configurar o modo SVC, agora é necessário informar se é SVCRS ou SVCSP.
             Para informações sobre envio com SVC acesse https://atendimento.tecnospeed.com.br/hc/pt-br/articles/360017029413
			 
  DCIT-992 - Adicionado campos LITRAGEM e MMBTU nos DACTE (Retrato.rtm/RetratoA5.rtm/Paisagem.rtm)
  
  DCIT-1005 - Alterar forma de configurar o modo EPEC para utilizar os ini's: cteServidoresProd.ini e cteServidoresHom.ini.
  
  DCIT-954  - Alterar forma de configurar o modo SVC, agora é necessário informar se é SVCRS ou SVCSP.
  
              Para informações sobre envio com SVC acesse https://atendimento.tecnospeed.com.br/hc/pt-br/articles/360017029413

## [12.1.60.5246]
**Correções**

  DCIT-839 - corrigido Codificação XML retorno do método TratarXMLRetornoDFe para UTF8

## [12.1.60.5245]
**Novidades**
  DCIT-778 - Novo license TecnoAccount

**Correções**
  DCIT-906 - Correção da Impressão DACTe diferente entre VersaoManual 3.00 e 3.00a
  
## [12.1.60.5243]
**Correções**
  DC-3719  - Evento de Cancelamento Comprovante de Entrega: A Sefaz de SP não aceita namespace no nó evCancCECTe.
  DC-3734  - Correção na impressão em lote, para exibir a informação da tarja cancelada para o cte correto
  DCIT-759 - Correção na impressão referente a tag qCarga para unidade Litros (Paisagem/Retrato/RetratoA5)
  
**Novidades**
  DCIT-704 - Compatibilizando o componente CTe para o Delphi 11 Alexandria.
LEIAME VS 12.1.60.5224 
**Correções**
  DC-3398 - Evento de Comprovante de Entrega para SP: remoção do namespace da tag evCECTe para evitar rejeição do evento.
  DC-3055 - No evento de Prestação de desacordo, a Sefaz de SP não aceita namespace no nó evPrestDesacordo. 

## [12.1.60.5222]
**Novidades**
  DC-1854 - Implementado tarja para indicar CTe cancelado na impressão do DACTE.

**Correções**
  DC-1154 - Alterar funções que estavam sem retorno padrão.






































