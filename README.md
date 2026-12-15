# [nfse-publico]

Projeto em estudo, aberto em público. A intenção é construir uma biblioteca em Rust
para montar, validar e assinar a DPS da NFS-e Nacional.

> **Status: Fase 0 (documentação). Ainda não há código.**
> Projeto pessoal, experimental e não oficial. Sem vínculo com o governo.

## O que foi verificado

Ao acessar `adn.producaorestrita.nfse.gov.br` sem certificado de cliente
(verificado em 04/12/2026):

- O Firefox mostrou `SSL_ERROR_HANDSHAKE_FAILURE_ALERT` ao abrir o Swagger;
- `curl` terminou com erro de TLS (`SEC_E_ILLEGAL_MESSAGE`);
- `openssl s_client` mostrou que o servidor negocia TLS 1.3, pede certificado
  de cliente com uma lista de autoridades aceitas, entre elas da ICP-Brasil, e
  encerra a conexão com `handshake failure` (alert 40) quando não há certificado.

O host testado é o módulo de municípios do ADN. Segundo o manual (p. 11), esse
ambiente é voltado a municípios conveniados.

Outro host, `sefin.producaorestrita.nfse.gov.br`, respondeu `403 - Forbidden`
no navegador, o que é um comportamento diferente. Não investiguei além disso.

**Leitura do autor:** no ADN, parece ser mTLS com certificado ICP-Brasil. É uma conclusão minha a partir das evidências, não uma informação da documentação oficial. Não vale para o SEFIN, que não testei a fundo.

Evidências em [docs/evidencias](docs/evidencias/). Decisões em [docs/decisoes.md](docs/decisoes.md). Fontes em [docs/fontes.md](docs/fontes.md).

## O que já se sabe sobre a DPS

Pelo XSD oficial (v1.01, Produção Restrita), o elemento raiz é `DPS`, com o
atributo `versao` e, nesta ordem: `infDPS` (obrigatório) e `Signature`
(opcional segundo o XSD).

## O que ainda não se sabe

- O endpoint e o formato de envio da emissão da DPS (talvez seja outro host, não o módulo de municípios).
- O algoritmo de assinatura. As pistas se contradizem (RSA-SHA1 e RSA-SHA256) e nenhuma foi confirmada em fonte oficial.
- Se existe certificado de teste.
- Como este projeto se compara aos que já existem. Análise parcial no [ADR-002](docs/decisoes.md), feita só pelos READMEs, sem ler o código.

## Plano

## Projetos relacionados

- fiscal-nfse (Rust): https://crates.io/crates/fiscal-nfse
- dfe (Rust): https://crates.io/crates/dfe

Descritos só a partir dos READMEs. Não li o código.

| Fase | Objetivo | Precisa de certificado? |
|---|---|---|
| 0 | Escopo e leitura | Não |
| 1 | Montar a DPS e validar contra os XSD | Não |
| 2 | Assinar o XML | Não (certificado de teste local) |
| 3 | Enviar ao o servidor do ADN que acessei | Sim |
| 4 | CLI e interface | Não |

## Aviso fiscal

A responsabilidade pela nota emitida é de quem emite. Este projeto não substitui
o emissor oficial nem orientação contábil.

## Licença

MIT. Ver `LICENSE`.