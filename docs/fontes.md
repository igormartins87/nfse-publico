# Fontes

Este arquivo registra os documentos consultados e separa fontes oficiais de
informações de terceiros. Os XSD e PDFs baixados não são versionados neste
repositório.

## Fontes oficiais

**Origem:** [Portal Nacional da NFS-e](https://www.gov.br/nfse), página
"Documentação Técnica (Homologação/testes)".
**Data de acesso registrada:** 03/12/2026.

Para reproduzir a pesquisa, procure os documentos abaixo na página oficial:

| Documento usado | Versão registrada |
|---|---|
| Esquemas XSD — Produção Restrita | 20261124 |
| Anexo I: DPS/NFS-e — Produção Restrita | 1.01 (20261124) |
| Manual dos Municípios — API ADN | 2.1 (20261123) |

### Trechos citados

**Manual dos Municípios, API ADN, v2.1**, seção 1.6 (Ambiente de Produção Restrita), p. (confirmar no PDF):

> Foi disponibilizado um ambiente destinado a realização de testes das API´s do ADN por parte dos municípios conveniados:
> Link para produção restrita Swagger: https://adn.producaorestrita.nfse.gov.br/municipios/docs/index.html


Uso neste projeto: indica que o ambiente de testes do ADN é voltado a
municípios conveniados. Não diz, por si só, qual endereço quem emite a DPS deve usar.

**Limite:** este arquivo registra o nome da página, mas ainda não contém sua
URL direta nem os nomes exatos dos arquivos baixados. Esses dados podem ser
acrescentados após conferência.

## Fontes secundárias (pistas a verificar)

As fontes abaixo descrevem outros projetos, não estabelecem os requisitos
oficiais da NFS-e Nacional. Não li o código nem executei esses projetos.
Antes de adotar uma afirmação como requisito, é preciso confrontá-la com a
documentação oficial ou com um teste reproduzível.

### fiscal-nfse

**Origem:** [documentação do crate fiscal-nfse 0.1.2](https://crates.io/crates/fiscal-nfse/0.1.2).
**Data de consulta registrada:** 04/12/2026.

| Afirmação encontrada | Situação neste projeto | Próxima verificação |
|---|---|---|
| Assinatura envelopada com referência a `<infDPS>` | Pista. O XSD permite `Signature` como elemento irmão de `infDPS`, mas isso, sozinho, não confirma qual elemento deve ser assinado. | Manual oficial ou exemplo oficial de XML assinado |
| Uso de RSA-SHA-1 | Pista; há outra hipótese, RSA-SHA256, ainda sem confirmação oficial. O `xmldsig-core-schema.xsd` do pacote XSD (importado por `DPS_v1.01.xsd`) não fixa o algoritmo: pesquisado por `sha1`, `sha256`, `rsa-sha` e `c14n`, não traz nenhum; os atributos `Algorithm` são `anyURI` obrigatório, sem valor fixo ou padrão (verificado em 18/12/2026). Ou seja, o XSD não resolve a questão. | Procurar `sha1`, `rsa-sha`, `SignatureMethod` e `Algorithm=` no manual e nos anexos (ainda não feito) ||
| Compressão gzip antes do envio | Pista | Manual da API de emissão, ainda não localizado |
| Chave de acesso de 50 dígitos | Pista | Anexo I |
| Transporte REST | Pista | Manual da API de emissão |

**Conflito em aberto:** RSA-SHA-1 é mencionado pela documentação do
`fiscal-nfse`; RSA-SHA256 apareceu em um resumo genérico de IA. O resumo
não é fonte oficial. Nenhum dos dois algoritmos foi confirmado aqui como
requisito da NFS-e Nacional.

### dfe

**Origem:** [documentação do crate dfe](https://crates.io/crates/dfe).
**Data de consulta registrada:** 04/12/2026.

| Afirmação encontrada | Situação neste projeto | Próxima verificação |
|---|---|---|
| O projeto usa libxml2 para validação XSD e menciona vcpkg no Windows | Descrição da solução adotada pelo `dfe`; não significa que toda implementação em Rust precise dessas ferramentas. | Spike de validação da Fase 1 |
| Certificados PFX antigos podem envolver RC2/3DES | Pista para investigar compatibilidade; não testada aqui. | Investigar apenas quando houver certificado e necessidade na Fase 3 |
| A documentação aborda convênio do município e o erro 403 na Produção Restrita | Pista; o conteúdo dessa página ainda não foi lido. | Ler a página específica de NFS-e na documentação do `dfe` |
| O projeto menciona SHA-1 em XMLDSig no contexto de NF-e | Não confirma o algoritmo da NFS-e Nacional. | Manual ou exemplo oficial da NFS-e Nacional |

## SEFIN Nacional — Produção Restrita

**Endereço testado:** https://sefin.producaorestrita.nfse.gov.br/API/SefinNacional/docs/index

**Origem do endereço:** a associação com a página "APIs - Prod. Restrita e
Produção" do Portal Nacional da NFS-e ainda precisa ser conferida e
registrada com a URL direta da página. Não trato essa origem como confirmada.

**Data do teste registrada:** 04/12/2026.

**Observação:** ao abrir o endereço no Firefox, foi exibido
`403 - Forbidden: Access is denied`. Há um
[print em docs/evidencias](evidencias/).

**Interpretação limitada:** o navegador recebeu uma resposta HTTP 403,
diferente da falha de handshake observada no endereço do ADN. O motivo
da negativa não foi identificado. Esse teste não demonstra se a API de
emissão exige ou dispensa certificado de cliente.

**Status:** em aberto. Ainda não confirmei se esse é o endereço da API
de emissão da DPS, nem testei o host com `curl` e `openssl s_client`.