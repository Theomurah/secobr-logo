# APIs do governo brasileiro — referência para integração com LLM

> Nota de honestidade: esta sessão do Claude Code roda atrás de um proxy de egress
> que bloqueia domínios fora de uma allowlist (GitHub, registries de pacote etc).
> Testei chamar as 5 APIs abaixo (WebFetch e `curl` direto) e todas retornaram
> `EGRESS_BLOCKED` / falha de conexão. Não consegui validar payloads reais nesta
> sessão — o que segue é a documentação de cada API a partir de conhecimento geral
> (specs públicas), não de uma chamada testada agora. Ao implementar, valide os
> exemplos de resposta rodando localmente ou num ambiente com rede liberada.

## Resumo rápido

| API | Auth | Formato | Uso típico |
|---|---|---|---|
| Portal da Transparência | API key (header) | JSON | Gastos, contratos, servidores, benefícios sociais |
| SICONFI (Tesouro) | Sem auth | JSON | Finanças de estados/municípios |
| Câmara dos Deputados | Sem auth | JSON | Deputados, proposições, gastos de gabinete (CEAP) |
| Senado Federal | Sem auth | XML (padrão) / JSON (`?formato=json`) | Senadores, matérias legislativas |
| Banco Central (SGS) | Sem auth | JSON/CSV/XML | Séries temporais: Selic, câmbio, indicadores |
| IBGE (SIDRA/Agregados) | Sem auth | JSON | PIB, população, inflação (IPCA) |
| dados.gov.br (CKAN) | Sem auth | JSON | Catálogo geral de datasets |
| PNCP (Compras/Licitações) | Sem auth | JSON | Contratos e licitações públicas |

---

## 1. Portal da Transparência

- **Base URL:** `https://api.portaldatransparencia.gov.br/api-de-dados`
- **Auth:** header `chave-api-dados: <sua_chave>` — chave gratuita obtida em cadastro no portal (https://portaldatransparencia.gov.br/api-de-dados)
- **Rate limit:** aproximadamente 90 requisições/minuto para chaves gratuitas (varia)
- **Endpoints úteis:**
  - `/despesas/documentos` — documentos de despesa por órgão/ano
  - `/contratos` — contratos públicos
  - `/servidores` — quadro de servidores federais
  - `/bolsa-familia-por-municipio` — benefícios sociais
  - `/viagens` — viagens a serviço de servidores
  - `/sancoes` — empresas/pessoas sancionadas (CEIS, CNEP)
- **Parâmetros comuns:** `ano`, `mes`, `codigoOrgao`, `pagina`
- **Para o código:** a chave de API precisa ficar em variável de ambiente (`PORTAL_TRANSPARENCIA_API_KEY`), nunca hardcoded.

## 2. SICONFI (Tesouro Nacional)

- **Base URL:** `https://apidatalake.tesouro.gov.br/ords/siconfi/tt/`
- **Auth:** nenhuma
- **Endpoints úteis:** `rreo` (Relatório Resumido de Execução Orçamentária), `rgf` (Relatório de Gestão Fiscal), por ente federativo/exercício.

## 3. Câmara dos Deputados — Dados Abertos

- **Base URL:** `https://dadosabertos.camara.leg.br/api/v2`
- **Auth:** nenhuma
- **Formato:** JSON (padrão) ou XML via header `Accept`
- **Endpoints úteis:**
  - `/deputados` — lista de deputados (filtros: `siglaUf`, `siglaPartido`, `itens`)
  - `/deputados/{id}/despesas` — gastos de gabinete (CEAP) por deputado
  - `/proposicoes` — projetos de lei, PECs etc (filtros: `ano`, `tipo`, `keywords`)
  - `/votacoes` — votações em plenário e comissões
- **Paginação:** via `links` (`rel: next`) no corpo da resposta.

## 4. Senado Federal — Dados Abertos

- **Base URL:** `https://legis.senado.leg.br/dadosabertos`
- **Auth:** nenhuma
- **Formato:** XML por padrão; adicionar `?formato=json` na maioria dos endpoints força JSON
- **Endpoints úteis:**
  - `/senador/lista/atual` — senadores em exercício
  - `/materia/pesquisa/lista` — matérias legislativas
  - `/plenario/lista/votacao/{ano}` — votações no plenário

## 5. Banco Central — SGS (Sistema Gerenciador de Séries Temporais)

- **Base URL:** `https://api.bcb.gov.br/dados/serie/bcdata.sgs.{codigo_serie}/dados`
- **Auth:** nenhuma
- **Formato:** `?formato=json` (também aceita csv, xml)
- **Séries úteis (código):**
  - `11` — taxa Selic diária
  - `433` — IPCA mensal
  - `1` — dólar comercial (venda)
  - `4390` — taxa de câmbio PTAX
- **Parâmetros de período:** `/dados/ultimos/{n}` ou `/dados?dataInicial=DD/MM/AAAA&dataFinal=DD/MM/AAAA`

## 6. IBGE — API de Agregados (SIDRA)

- **Base URL:** `https://servicodados.ibge.gov.br/api/v3/agregados`
- **Auth:** nenhuma
- **Endpoints úteis:**
  - `/agregados/1737/periodos/-6/variaveis/63?localidades=N1[all]` — IPCA últimos 6 meses, Brasil
  - `/agregados/6784/periodos/-1/variaveis/9260?localidades=N1[all]` — PIB
  - `https://servicodados.ibge.gov.br/api/v1/localidades/municipios` — lista de municípios
- **Estrutura de resposta (esperada, não testada agora):** array de objetos por variável, contendo `resultados[].series[].serie` como mapa `{periodo: valor}`.

## 7. dados.gov.br (catálogo CKAN)

- **Base URL:** `https://dados.gov.br/api/3/action`
- **Auth:** nenhuma (algumas ações de escrita exigem token)
- **Uso:** descobrir datasets de qualquer órgão via `package_search?q=<termo>`

## 8. PNCP — Portal Nacional de Contratações Públicas

- **Base URL:** `https://pncp.gov.br/api/consulta`
- **Auth:** nenhuma
- **Uso:** licitações e contratos de todos os entes públicos, pesquisável por órgão/modalidade/data

---

## Arquitetura recomendada para o assistente (LLM + APIs do governo)

Padrão: **tool use** com a Claude API — uma tool por fonte de dado, o modelo decide qual(is) chamar
baseado na pergunta do usuário, e formula a resposta final em linguagem simples.

```
Pergunta do usuário
   → Claude (com tools registradas: consultar_ibge, consultar_camara, consultar_bcb, consultar_transparencia)
   → Claude decide quais tools chamar e com quais parâmetros
   → seu backend executa a chamada HTTP real à API do governo
   → resultado (JSON) volta pro Claude como tool_result
   → Claude sintetiza uma resposta em português simples
```

Pontos de atenção para a implementação:

1. **Chave da Portal da Transparência** é a única credencial necessária entre essas APIs — guardar em variável de ambiente, nunca no código.
2. **Cache**: várias dessas APIs (IBGE, BCB) mudam pouco — vale cachear respostas por algumas horas para reduzir latência e chamadas repetidas.
3. **Rate limits**: Portal da Transparência tem limite de requisições por minuto; implementar retry com backoff.
4. **Timeouts**: nem toda API do governo tem SLA alto — definir timeout curto (ex. 8-10s) e fallback ("não consegui buscar esse dado agora") em vez de travar a resposta do usuário.
5. **Validação de resposta**: sempre checar `response.status_code` antes de repassar o JSON pro modelo — essas APIs às vezes retornam 200 com corpo de erro.
6. Para o modelo Claude, usar `claude-opus-5` (ou `claude-sonnet-5` para tráfego de maior volume/custo mais baixo) com `tools` definidas em JSON Schema — ver `docs/gov-apis.md` combinado com a skill `claude-api` deste ambiente para os detalhes de request/response.
