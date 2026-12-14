# Registro de decisões

Formato: Contexto → Evidência → Decisão → Consequência.
Status possíveis: Aceita | Pendente | Descartada

---

## ADR-001: O ADN (módulo municípios, Produção Restrita) recusa conexão sem certificado de cliente

**Status:** Aceita
**Data:** 01/12/2026

**Contexto:** preciso saber se consigo acessar o ADN de testes sem certificado.

**Evidências (confirmadas):**
- DNS e TCP funcionam; o host resolve para 189.9.177.22.
- `curl` falha com `SEC_E_ILLEGAL_MESSAGE` logo após enviar a requisição, sem que o cliente apresente certificado.
- `openssl s_client`: o servidor negocia TLS 1.3, apresenta certificado válido e anuncia a lista de ACs aceitas para certificado de cliente, todas ICP-Brasil. Sem certificado de cliente, responde `alert_handshake_failure(40)`.
- Firefox: `SSL_ERROR_HANDSHAKE_FAILURE_ALERT` ao abrir o Swagger (`/municipios/docs/index.html`).
- Arquivos: `evidencias/curl.txt`, `evidencias/openssl-s_client.txt`, `evidencias/firefox-handshake.png`

**Decisão:** tratar o endpoint como mTLS obrigatório com certificado ICP-Brasil.

**Consequências:**
- A integração real depende de certificado (Fase 3).
- Núcleo, validação e assinatura são desenvolvidos e testados localmente.
- Não consigo ler o Swagger oficial por enquanto.

---

## ADR-002: Escopo e diferencial do projeto

**Status:** Pendente (pesquisa parcial: 2 de 6 projetos analisados)
**Data:** 04/12/2026

**Contexto:** pelo que encontrei, existe um emissor oficial gratuito. Preciso saber
se há projeto equivalente em Rust e qual seria o diferencial deste.

**Pesquisa (realizada em 04/12/2026):**
- crates.io, termos: nfse, nfs-e, dps, nfe, icp-brasil
- GitHub, termos: nfse, nfs-e, nfse nacional, sefin nacional
- Encontrei 6 candidatos. Analisei 2, só pelos READMEs.

| Projeto | Linguagem | Última atividade | Padrão nacional? | Monta | Valida XSD | Assina | Envia |
|---|---|---|---|---|---|---|---|
| [fiscal-nfse 0.1.2](https://crates.io/crates/fiscal-nfse/0.1.2) | Rust | não verificado | Sim (DPS 1.01, com IBS/CBS) | Sim (XML como texto) | Não mencionado | Sim (segundo o README) | Sim (segundo o README) |
| [dfe 0.8](https://crates.io/crates/dfe) | Rust | não verificado | Parcial (foco em NF-e/NFC-e; NFS-e Nacional opcional, só MEI/Simples) | NFS-e: sim (segundo o README) | Sim, libxml2 (segundo o README) | NF-e: sim; NFS-e: "posterior" | NF-e: sim; NFS-e: não verificado |

**Fonte da tabela:** READMEs e documentação dos crates. Não li o código nem executei.

**Resultado parcial:** existe ao menos um crate em Rust para o leiaute nacional DPS 1.01
(fiscal-nfse). Pela documentação, ele cobre montagem, assinatura e envio, e não menciona
validação contra XSD. O dfe trata a NFS-e Nacional como recurso opcional.

**Decisão:** pendente. Opções:
1. Contribuir com um dos projetos existentes (por exemplo, validação XSD, se faltar).
2. Manter o projeto próprio, com diferencial claro.
3. Estudar o código dos dois para confirmar as pistas antes de decidir.

**Diferencial possível (não decidido):** foco exclusivo na NFS-e Nacional, com
validação contra o XSD oficial e assinatura documentadas passo a passo, testes que
rodam sem certificado real e registro das evidências de cada decisão.

**Limites da pesquisa:** busca por nome e descrição. Pode haver projetos com outros
nomes. Faltam 4 projetos por avaliar. Licença e data do último commit não foram verificadas.

**Consequência:** só passa para "Aceita" depois de analisar os 4 projetos restantes e
verificar licença, atividade e se há validação XSD.

---

## ADR-003: Tipo de certificado digital

**Status:** Pendente


**Contexto:** não possuo certificado. Preciso saber qual tipo usar.

**Evidências:**
- Não encontrei menção a certificado de teste ou alternativa no Manual ADN v2.1 (busca por `certificado`).
- Isso não prova que não exista. O manual é voltado a municípios.

**Opções:**
- **A1** (arquivo `.pfx`): mais simples de automatizar.
- **A3** (token/cartão): pista, não verificada. Pode exigir PKCS#11 e driver.

**Direção provisória:** A1 no projeto, A3 como item futuro no ROADMAP.

**Falta:**
- Pesquisar opções de A1 e custo, sem comprar ainda.
- Conferir se a cadeia da AC está na lista capturada no `openssl s_client`.

**Consequência:** a compra só é necessária na Fase 3.

---

## ADR-004: Desenvolvimento em fases, com o núcleo independente de certificado

**Status:** Aceita

**Contexto:** não tenho certificado, mas quero progredir.

**Decisão:** seguir as fases 0 a 4. Fases 1 e 2 funcionam sem certificado real e sem internet. O envio real fica na Fase 3.

**Consequência:** o projeto não fica bloqueado pela compra do certificado.