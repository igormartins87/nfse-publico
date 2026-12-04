# [nfse-nacional]

Projeto em estudo, aberto em público. A intenção é construir uma biblioteca em Rust
para montar, validar e assinar a DPS da NFS-e Nacional.

> **Status: Fase 0 (documentação). Ainda não há código.**
> Projeto pessoal, experimental e não oficial. Sem vínculo com o governo.

## O que foi verificado

Ao acessar `adn.producaorestrita.nfse.gov.br` sem certificado de cliente
(verificado em 29/11/2026):

- `curl` terminou com erro de TLS (`SEC_E_ILLEGAL_MESSAGE`);
- `openssl s_client` mostrou que o servidor negocia TLS 1.3, pede certificado
  de cliente com uma lista de autoridades aceitas, todas da ICP-Brasil, e
  encerra a conexão com `handshake failure` (alert 40) quando não há certificado;

**Leitura do autor:** parece ser mTLS com certificado ICP-Brasil. É uma conclusão
minha a partir das evidências, não uma informação da documentação oficial.

Evidências em `docs/evidencias/`. Decisão em `docs/decisoes.md`.

## O que já se sabe sobre a DPS

Pelo XSD oficial (v1.01, Produção Restrita), o elemento raiz é `DPS`, com o
atributo `versao` e, nesta ordem: `infDPS` (obrigatório) e `Signature`
(opcional segundo o XSD).

## O que ainda não se sabe

- O endpoint e o formato de envio da emissão da DPS.
- O algoritmo de assinatura exigido (hipótese: RSA-SHA256, não confirmada).
- Se existe certificado de teste.
- Se já existe projeto equivalente em Rust.

## Plano

| Fase | Objetivo | Precisa de certificado? |
|---|---|---|
| 0 | Escopo e leitura | Não |
| 1 | Montar a DPS e validar contra os XSD | Não |
| 2 | Assinar o XML | Não (certificado de teste local) |
| 3 | Enviar ao ambiente de testes | Sim |
| 4 | CLI e interface | Não |

## Aviso fiscal

A responsabilidade pela nota emitida é de quem emite. Este projeto não substitui
o emissor oficial nem orientação contábil.

## Licença

MIT. Ver `LICENSE`.