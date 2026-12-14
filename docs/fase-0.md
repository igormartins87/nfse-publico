# Fase 0: Escopo e leitura

**Objetivo:** entender o que a integração exige antes de escrever código.
**Status:** em andamento
**Última atualização:** 01/12/2026

## Resultado até agora
- No ADN (módulo municípios), o handshake é recusado sem certificado de cliente (ADR-001). Interpretação como mTLS ICP-Brasil: leitura do autor. SEFIN: 403, não investigado.
- Não possuo certificado. A Fase 1 não depende dele.
- O manual baixado é voltado a municípios e não descreve a emissão da DPS.

## Perguntas da fase

| # | Pergunta | Status | Confiança | Onde está |
|---|---|---|---|---|
| 1 | O ADN (municípios) aceita conexão sem certificado de cliente? | Respondida (só ADN) | Confirmado (handshake recusado); leitura como mTLS é do autor | ADR-001 |
| 2 | Existe certificado de teste/homologação? | Em aberto | Não encontrei no Manual ADN | ADR-003 |
| 3 | Qual o endpoint de emissão da DPS? | Em aberto | Não está no Manual ADN | fontes.md |
| 4 | Qual a URL base da API de emissão? | Em aberto | Swagger inacessível sem certificado | fontes.md |
| 5 | Formato do envio (JSON, GZip, Base64)? | Parcial | Hipótese | fontes.md |
| 6 | Qual elemento é assinado? | Em aberto | Verificar nos XSD | |
| 7 | Algoritmo de assinatura? | Em aberto | Hipótese: RSA-SHA256 | |
| 8 | Já existe algo parecido no crates.io? | Não iniciada | | ADR-002 |

## Próximas ações
- [ ] Procurar no PDF e no Anexo I: `rsa-sha`, `SignatureMethod`, `DigestMethod`, `Algorithm=`
- [ ] Procurar no gov.br a documentação da API de emissão (SEFIN Nacional)
- [ ] Abrir `DPS_v1.01.xsd` e anotar o elemento principal e o `Id`
- [ ] Pesquisar no crates.io e GitHub: `nfse`, `nfs-e`, `dps`
- [ ] Pesquisar opções de certificado A1 (sem comprar ainda)
- [ ] Ver no repositório do fiscal-nfse: data do último commit, licença, se tem validação XSD
- [ ] Procurar no manual e anexos: `sha1`, `rsa-sha`, `SignatureMethod`

## Critério para encerrar a Fase 0
- [ ] ADR-001 a ADR-003 com status definido (aceita, pendente ou descartada)
- [ ] Todas as fontes registradas com versão e data
- [ ] Perguntas em aberto listadas com o plano de resolução
- [ ] Pesquisa de crates registrada

Itens em aberto não impedem o encerramento, desde que estejam registrados como abertos.


## Parei aqui (01/12/2026)
- Estrutura da DPS confirmada no XSD: DPS > infDPS + ds:Signature (opcional no XSD).
- Próximo passo: ler em tiposComplexos_v1.01.xsd o atributo `Id` do TCInfDPS,
  e em tiposSimples_v1.01.xsd os valores aceitos de TVerNFSe e o targetNamespace.


- Existe ao menos um crate Rust para o leiaute nacional (fiscal-nfse). A comparação
  e a decisão de escopo estão em `docs/decisoes.md` (ADR-002).

  ## Parei aqui (04/12/2026)

- Feito: Fase 0 publicada, com evidências do ADN.
- Falta: analisar 4 READMEs (ADR-002), testar curl/openssl no SEFIN.
- Próximo passo técnico: Fase 1 (Id do TCInfDPS, TVerNFSe, targetNamespace, XML à mão, xmllint).