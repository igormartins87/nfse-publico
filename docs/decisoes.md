# Registro de decisões

Formato: Contexto → Evidência → Decisão → Consequência.
Status possíveis: Aceita | Pendente | Descartada

---

## ADR-001: O ambiente de Produção Restrita exige mTLS com certificado ICP-Brasil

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

**Status:** Pendente


**Contexto:** o emissor oficial já é gratuito, então preciso de um diferencial.

**Proposta (não decidida):** biblioteca e CLI open source em Rust que monta, valida, assina e envia a DPS.

**Falta:** pesquisar no crates.io e GitHub se já existe algo equivalente. Registrar o que existe, a data da pesquisa e a diferença.

**Consequência:** só vira "Aceita" depois da pesquisa.

---

## ADR-003: Tipo de certificado digital

**Status:** Pendente


**Contexto:** não possuo certificado. Preciso saber qual tipo usar.

**Evidências:**
- Não encontrei menção a certificado de teste ou alternativa no Manual ADN v2.1 (busca por `certificado`).
- Isso não prova que não exista. O manual é voltado a municípios.

**Opções:**
- **A1** (arquivo `.pfx`): mais simples de automatizar.
- **A3** (token/cartão): mais seguro, mas exige PKCS#11 e driver.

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