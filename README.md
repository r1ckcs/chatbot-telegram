# 🌤️ Chatbot de Clima no Telegram com n8n

Chatbot no Telegram, orquestrado no **n8n**, que recebe o nome de uma cidade brasileira no formato `Cidade,UF,BR`, consulta a API gratuita da **OpenWeather** e responde com a temperatura atual.

Desafio da Fase 2 — Pós-graduação em IA e Automação (Rocketseat).

---

## 📋 Índice

- [O que o bot faz](#-o-que-o-bot-faz)
- [Arquitetura do workflow](#-arquitetura-do-workflow)
- [Pré-requisitos](#-pré-requisitos)
- [Passo a passo](#-passo-a-passo)
  - [1. Obter a chave da OpenWeather](#1-obter-a-chave-da-openweather)
  - [2. Criar o bot no Telegram](#2-criar-o-bot-no-telegram)
  - [3. Subir o n8n via Docker](#3-subir-o-n8n-via-docker)
  - [4. Cadastrar as credenciais no n8n](#4-cadastrar-as-credenciais-no-n8n)
  - [5. Importar o workflow](#5-importar-o-workflow)
  - [6. Ativar e testar](#6-ativar-e-testar)
- [Variáveis de ambiente](#-variáveis-de-ambiente)
- [Detalhamento dos nós](#-detalhamento-dos-nós)
- [Nó opcional: Google Gemini](#-nó-opcional-google-gemini)
- [Como testar](#-como-testar)
- [Segurança — sem segredos no repositório](#-segurança--sem-segredos-no-repositório)
- [Troubleshooting](#-troubleshooting)
- [Decisões de projeto](#-decisões-de-projeto)
- [Estrutura do repositório](#-estrutura-do-repositório)

---

## ✅ O que o bot faz

| Etapa | Descrição |
|---|---|
| 1 | Recebe uma mensagem de texto no Telegram com a cidade (`Cidade,UF,BR`) |
| 2 | Normaliza o texto: `trim`, minúsculas, remoção de acentos e de espaços ao redor das vírgulas — grava na variável **`queue`** |
| 3 | Consulta a OpenWeather (`/data/2.5/weather`) usando `$env.OPENWEATHER_API_KEY` |
| 4 | Valida a resposta (status HTTP **e** presença do campo de temperatura) |
| 5 | Extrai `main.temp`, arredonda com `Math.round` e monta a mensagem |
| 6 | Responde no Telegram |

**Entrada:** `São Paulo, SP, BR` → normalizada para `sao paulo,sp,br`

**Resposta de sucesso:**

```
🌤️ A temperatura em Belo Horizonte é de 25°C.
```

**Resposta de erro** (cidade inexistente, texto exato do enunciado):

```
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

---

## 🧩 Arquitetura do workflow

```
Telegram Trigger  (updates: message)
      │
      ▼
Set "Normalizar Entrada (queue)"     ← trim + lowercase + sem acento → $json.queue
      │
      ▼
HTTP Request "OpenWeather"           ← fullResponse + neverError + onError: continueRegularOutput
      │
      ▼
IF "Cidade encontrada?"              ← statusCode == 200  AND  body.main.temp existe
      │
      ├── true ──► Code "Formatar Mensagem (fallback)"   ← Math.round + template determinístico
      │                 │
      │                 ▼
      │            Chain "Reescrever com Gemini (opcional)"  ← DESABILITADO por padrão
      │                 │        └── ai_languageModel ── "Google Gemini Chat Model" (temperature 0.1)
      │                 ▼
      │            Code "Consolidar Mensagem"            ← unifica os dois caminhos em $json.message
      │                 │
      │                 ▼
      │            Telegram "Enviar Sucesso"             ← appendAttribution: false
      │
      └── false ─► Telegram "Enviar Erro"                ← appendAttribution: false
```

---

## 🔧 Pré-requisitos

- **Docker** e **Docker Compose** instalados
- Uma conta gratuita na [OpenWeather](https://home.openweathermap.org/users/sign_up)
- Uma conta no Telegram (para falar com o [@BotFather](https://t.me/BotFather))

> **Por que Docker e não n8n Cloud?**
> O desafio exige `={{ $env.OPENWEATHER_API_KEY }}`. No **n8n Cloud o acesso a `$env` é bloqueado**, então a execução precisa ser **self-hosted**.

---

## 🚀 Passo a passo

### 1. Obter a chave da OpenWeather

> ⚠️ **Faça isto primeiro.** A chave leva de ~10 minutos a 2 horas para ativar.

1. Cadastre-se em <https://home.openweathermap.org/users/sign_up> e confirme o e-mail.
2. Copie a chave em <https://home.openweathermap.org/api_keys>.
3. Teste se já ativou:

```bash
curl "https://api.openweathermap.org/data/2.5/weather?q=rio%20de%20janeiro,rj,br&units=metric&lang=pt_br&appid=SUA_CHAVE"
```

Enquanto retornar `401 Invalid API key`, a chave ainda não propagou — aguarde.

### 2. Criar o bot no Telegram

1. No Telegram, abra o [@BotFather](https://t.me/BotFather) e envie `/newbot`.
2. Defina um **nome** e um **username** (o username **precisa terminar em `bot`**, ex.: `desafio_clima_bot`).
3. Copie o token retornado. **Nunca faça commit desse token.**

### 3. Subir o n8n via Docker

```bash
git clone https://github.com/<seu-usuario>/chatbot-telegram.git
cd chatbot-telegram

cp .env.example .env
# edite o .env e preencha OPENWEATHER_API_KEY e TELEGRAM_BOT_TOKEN

docker compose up -d
```

Abra <http://localhost:5678> e crie a conta de owner local do n8n.

#### 3.1 Expor o webhook com uma URL pública

O Telegram Trigger **não funciona em `localhost`**: o Telegram registra um *webhook* e precisa alcançar sua máquina por uma URL pública HTTPS.

> ⚠️ O n8n **1.x** tinha a flag `n8n start --tunnel`. Ela **foi removida no n8n 2.x** — passar `--tunnel` hoje é silenciosamente ignorado e você fica sem túnel nenhum. Por isso o `docker-compose.yml` sobe um serviço `cloudflared` (Quick Tunnel da Cloudflare: gratuito, sem conta).

Pegue a URL gerada:

```bash
docker compose logs cloudflared | grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com'
# ex.: https://bands-catherine-advice-trails.trycloudflare.com
```

Grave-a no `.env` e recrie o n8n para que ele assuma essa URL base:

```bash
echo "WEBHOOK_URL=https://sua-url.trycloudflare.com" >> .env
docker compose up -d n8n
```

Confirme que o n8n responde pela URL pública:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://sua-url.trycloudflare.com/rest/settings
# esperado: 200
```

> **A URL muda a cada restart do `cloudflared`.** Sempre que isso acontecer, repita os dois comandos acima e **reative o Telegram Trigger** para reregistrar o webhook. Para uma URL fixa, veja [Troubleshooting](#-troubleshooting).

### 4. Cadastrar as credenciais no n8n

As duas credenciais entram por caminhos **diferentes** — e isso é intencional.

#### 4.1 Telegram — credencial da UI

1. No n8n: **Credentials → Add credential → Telegram API**.
2. Cole o token do @BotFather no campo **Access Token**.
3. Salve com o nome `Telegram account`.

Depois de importar o workflow (passo 5), selecione essa credencial nos três nós que a usam: `Telegram Trigger`, `Enviar Sucesso` e `Enviar Erro`.

> O nó Telegram usa **essa credencial da UI**, não a variável `TELEGRAM_BOT_TOKEN` do `.env`. A variável serve para documentação, reprodutibilidade e para os comandos `curl` de diagnóstico deste README.

O n8n guarda a credencial criptografada no volume `n8n_data`, então **ela não aparece no JSON exportado** — o export carrega apenas `id` e `name`.

#### 4.2 OpenWeather — variável de ambiente (não é credencial da UI)

A OpenWeather **não** é cadastrada em *Credentials*. O desafio exige que a chave seja lida por expressão:

```
appid = {{ $env.OPENWEATHER_API_KEY }}
```

Por isso ela entra como variável de ambiente do container:

1. Coloque a chave no `.env`:

   ```dotenv
   OPENWEATHER_API_KEY=sua_chave_de_32_caracteres
   ```

2. O `docker-compose.yml` já a injeta no container e habilita o acesso a `$env`:

   ```yaml
   environment:
     - N8N_BLOCK_ENV_ACCESS_IN_NODE=false   # sem isso, $env retorna vazio
     - OPENWEATHER_API_KEY=${OPENWEATHER_API_KEY}
   ```

3. Recrie o container para que ele leia o `.env` atualizado:

   ```bash
   docker compose up -d n8n
   ```

4. Confirme que o n8n enxerga a variável:

   ```bash
   docker exec n8n printenv OPENWEATHER_API_KEY
   ```

> **Por que não uma credencial do n8n?** O n8n tem credenciais genéricas (*Query Auth*, *Header Auth*) que serviriam para a OpenWeather. Mas o enunciado do desafio pede explicitamente `={{ $env.OPENWEATHER_API_KEY }}` no nó HTTP Request, e `$env` só lê variáveis de ambiente — não credenciais. Daí a escolha, que também é o motivo de o projeto ser self-hosted ([`$env` é bloqueado no n8n Cloud](#-pré-requisitos)).

### 5. Importar o workflow

1. No n8n: **Workflows → Import from File**.
2. Selecione `workflow-chatbot-telegram.json`.
3. Abra os três nós que usam credencial e **selecione a credencial `Telegram account`** em cada um:
   - `Telegram Trigger`
   - `Enviar Sucesso`
   - `Enviar Erro`

   (O JSON traz um placeholder `TELEGRAM_CREDENTIAL_ID` justamente porque **nenhum segredo é versionado** — o vínculo é refeito na sua instância.)

4. Confira que `$env` resolve: abra o nó **OpenWeather**, clique no campo `appid` e verifique se o preview da expressão mostra sua chave. Se aparecer vazio, veja [Troubleshooting](#-troubleshooting).

### 6. Ativar e testar

1. Clique em **Active** (canto superior direito) para ativar o workflow — isso registra o webhook no Telegram.
2. Abra a conversa com o seu bot no Telegram e envie `/start` seguido de uma cidade.

---

## 🔑 Variáveis de ambiente

Definidas no `.env` (a partir do `.env.example`) e injetadas no container pelo `docker-compose.yml`:

| Variável | Onde é usada | Obrigatória |
|---|---|---|
| `OPENWEATHER_API_KEY` | Nó HTTP Request, via `={{ $env.OPENWEATHER_API_KEY }}` | ✅ |
| `TELEGRAM_BOT_TOKEN` | Documentação/reprodutibilidade e o `getWebhookInfo` do troubleshooting (o nó usa a credencial da UI) | ✅ |
| `WEBHOOK_URL` | URL pública do túnel — o Telegram entrega os updates aqui | ✅ |

Variáveis de infraestrutura já fixadas no `docker-compose.yml`:

| Variável | Valor | Motivo |
|---|---|---|
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | `false` | **Sem isso, `$env` retorna vazio** e a OpenWeather responde `401` |
| `N8N_SECURE_COOKIE` | `false` | Permite login via `http://localhost:5678` |
| `GENERIC_TIMEZONE` / `TZ` | `America/Sao_Paulo` | Fuso correto nas execuções |

---

## 🔍 Detalhamento dos nós

### `Telegram Trigger`
Configurado com `updates: ["message"]` — reage apenas a mensagens.

### `Normalizar Entrada (queue)` — Set node
Grava o texto normalizado na variável **`queue`** (nome exigido pelo enunciado):

```js
{{ $json.message.text.trim().toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/\s*,\s*/g, ',') }}
```

- `.trim()` → remove espaços das pontas
- `.toLowerCase()` → minúsculas
- `.normalize('NFD').replace(/[\u0300-\u036f]/g, '')` → decompõe os caracteres e remove os diacríticos (acentos)
- `.replace(/\s*,\s*/g, ',')` → compacta os espaços ao redor das vírgulas

`" São Paulo, SP, BR "` → `"sao paulo,sp,br"`

### `OpenWeather` — HTTP Request
`GET https://api.openweathermap.org/data/2.5/weather` com **Send Query Parameters**:

| Parâmetro | Valor |
|---|---|
| `q` | `={{ $json.queue }}` |
| `queue` | `={{ $json.queue }}` |
| `units` | `metric` |
| `lang` | `pt_br` |
| `appid` | `={{ $env.OPENWEATHER_API_KEY }}` |

**Options ativadas:**
- `Include Response Headers and Status` (`fullResponse: true`) — expõe `$json.statusCode` e `$json.body`, necessários para o IF
- `Never Error` (`neverError: true`) — um `404` não aborta a execução
- `onError: continueRegularOutput` no nó — segunda camada de proteção

> 📌 **Sobre o parâmetro `queue`:** o enunciado pede um query param chamado `queue`, mas a OpenWeather não conhece esse parâmetro — o parâmetro de busca de cidade é **`q`**. Enviamos **os dois**: `q` faz a chamada funcionar de fato e `queue` atende à leitura literal do checklist. Parâmetros desconhecidos são ignorados pela API, sem efeito colateral.

### `Cidade encontrada?` — IF
Combinador **AND**, duas condições:

1. `{{ $json.statusCode }}` **equals** `200` (number)
2. `{{ $json.body.main.temp }}` **exists** (number)

`typeValidation: loose` para que um `body.main` ausente (caso 404) avalie como falso em vez de lançar erro.

### `Formatar Mensagem (fallback)` — Code
Fallback determinístico, é o caminho padrão:

```js
const body = item.json.body ?? item.json;
const cidade = body.name;
const temperatura = Math.round(body.main.temp);
message = `🌤️ A temperatura em ${cidade} é de ${temperatura}°C.`;
```

Usa `body.name` (nome devolvido pela API, já acentuado e capitalizado — `"Belo Horizonte"`) em vez do texto normalizado do usuário, para a resposta sair com acentuação correta.

### `Consolidar Mensagem` — Code
Unifica os dois caminhos possíveis em um único campo `message`:
- Gemini **desabilitado** → o item chega intacto do fallback (`$json.message`)
- Gemini **habilitado** → a saída da chain vem em `$json.text` (JSON é parseado; se falhar, usa o texto cru)

### `Enviar Sucesso` / `Enviar Erro` — Telegram
- `chatId`: `={{ $('Telegram Trigger').item.json.message.chat.id }}` — referencia o nó pelo nome, porque no ramo de erro o `$json` corrente é a resposta de erro da API e não tem o chat id.
- `appendAttribution: false` nos dois — sem isso o n8n acrescenta *"This message was sent automatically with n8n"* e quebra a mensagem esperada.
- **Sem `parse_mode`** — em `MarkdownV2` caracteres como `.` e `-` exigiriam escape e o envio falharia.

---

## 🤖 Nó opcional: Google Gemini

**Onde está:** entre `Formatar Mensagem (fallback)` e `Consolidar Mensagem`, no ramo de sucesso.

São dois nós:

| Nó | Tipo | Papel |
|---|---|---|
| `Reescrever com Gemini (opcional)` | `chainLlm` | Recebe a mensagem do fallback e pede a reescrita |
| `Google Gemini Chat Model` | `lmChatGoogleGemini` | Modelo `gemini-2.5-flash`, **`temperature: 0.1`** |

**Estado padrão: desabilitado.** Um nó desabilitado no n8n repassa a entrada direto para o próximo nó, então o pipeline usa o **fallback determinístico** — a avaliação roda sem credencial Gemini e sem custo.

**Como ativar:**

1. Obtenha uma API key em <https://aistudio.google.com/app/apikey>.
2. No n8n: **Credentials → Add credential → Google Gemini(PaLM) Api** → cole a chave.
3. Abra o nó `Google Gemini Chat Model` e selecione essa credencial.
4. Clique com o botão direito em `Reescrever com Gemini (opcional)` → **Enable** (ou selecione o nó e pressione `D`).
5. Salve e teste.

**Como desativar de novo:** botão direito no mesmo nó → **Disable**. O fluxo volta ao fallback sem nenhuma outra alteração.

O prompt instrui saída **somente em JSON** no formato `{"message":"...","ok":true}`, em PT-BR, preservando cidade e temperatura exatamente como vieram (o modelo reescreve o tom, não recalcula o valor). `temperature: 0.1` está dentro da faixa exigida (0 a 0.2) para respostas determinísticas.

> Nenhuma chave do Gemini está no repositório — o JSON traz apenas o placeholder `GEMINI_CREDENTIAL_ID`.

---

## 🧪 Como testar

Com o workflow **Active**, envie estas mensagens ao bot no Telegram:

| # | Mensagem enviada | Resposta esperada |
|---|---|---|
| 1 | `São Paulo,SP,BR` | `🌤️ A temperatura em São Paulo é de N°C.` |
| 2 | `Belo Horizonte,MG,BR` | `🌤️ A temperatura em Belo Horizonte é de N°C.` |
| 3 | `Duque de Caxias,RJ,BR` | `🌤️ A temperatura em Duque de Caxias é de N°C.` |
| 4 | `Xyzabc,ZZ,BR` | `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).` |

Variações que também devem funcionar (a normalização cuida delas):

- `  são paulo , sp , br  ` → normalizada para `sao paulo,sp,br`
- `BELO HORIZONTE,MG,BR` → normalizada para `belo horizonte,mg,br`

**Testando a API isoladamente** (sem passar pelo n8n):

```bash
# sucesso
curl -s "https://api.openweathermap.org/data/2.5/weather?q=belo%20horizonte,mg,br&units=metric&lang=pt_br&appid=$OPENWEATHER_API_KEY" | jq '{name, temp: .main.temp}'

# erro (cidade inexistente) → HTTP 404
curl -s -o /dev/null -w '%{http_code}\n' "https://api.openweathermap.org/data/2.5/weather?q=xyzabc,zz,br&appid=$OPENWEATHER_API_KEY"
```

**Verificando `$env` dentro do container:**

```bash
docker compose exec n8n printenv OPENWEATHER_API_KEY
```

---

## 🔒 Segurança — sem segredos no repositório

- `.env` está no `.gitignore` — **nunca** é versionado.
- O `.env.example` documenta as variáveis com valores-placeholder.
- A chave da OpenWeather entra no workflow **apenas** via `={{ $env.OPENWEATHER_API_KEY }}`.
- O token do Telegram fica na **credencial do n8n**, que é criptografada no volume `n8n_data` e não sai no export.
- O bloco `credentials` do JSON exportado guarda apenas `id` e `name` — aqui, placeholders.

Verificação:

```bash
grep -nEi '[0-9]{8,10}:[A-Za-z0-9_-]{35}|[a-f0-9]{32}|api[_-]?key|token' workflow-chatbot-telegram.json
```

Os únicos resultados aceitáveis são as referências `$env.OPENWEATHER_API_KEY`, os placeholders `*_CREDENTIAL_ID` e os nomes de credencial.

---

## 🩺 Troubleshooting

| Sintoma | Causa | Solução |
|---|---|---|
| OpenWeather responde `401` e o preview de `$env` vem vazio | `$env` bloqueado (padrão em builds recentes) | Garanta `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` e recrie o container: `docker compose up -d --force-recreate` |
| OpenWeather responde `401` com a chave preenchida | Chave ainda não ativou | Aguarde (até ~2 h após o cadastro) e teste com o `curl` da seção 1 |
| O bot não responde a nada | Workflow não está `Active`, ou o webhook não foi registrado | Ative o workflow; cheque `getWebhookInfo` (abaixo) |
| O bot parou de responder após um restart | O Quick Tunnel gera uma URL nova a cada restart do `cloudflared` | Refaça o passo [3.1](#31-expor-o-webhook-com-uma-url-pública) e **reative** o Telegram Trigger |
| `n8n start --tunnel` não gera URL nenhuma | A flag foi **removida no n8n 2.x** | Use o serviço `cloudflared` do compose (já configurado) |
| Webhook registrado numa URL antiga | `WEBHOOK_URL` desatualizada no `.env` | Atualize o `.env`, `docker compose up -d n8n` e reative o trigger |
| Mensagem chega com *"This message was sent automatically with n8n"* | `appendAttribution` ligado | Desative **Append n8n Attribution** nos dois nós Telegram |
| Cidade homônima errada | A OpenWeather documenta o *state code* apenas para os EUA; no Brasil o `sp` pode ser ignorado | Comportamento da API, não do workflow — se necessário, use coordenadas |
| Erro de envio com emoji/pontuação | `parse_mode` em `MarkdownV2` | Deixe o `parse_mode` vazio nos nós Telegram |
| Não consegue fazer login em `http://localhost:5678` | Cookie seguro exigindo HTTPS | `N8N_SECURE_COOKIE=false` (já no compose) |

**Conferir o webhook registrado no Telegram:**

```bash
source .env
curl -s "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getWebhookInfo" | python3 -m json.tool
```

O campo `url` deve bater com a sua `WEBHOOK_URL` atual. `pending_update_count` alto ou `last_error_message` preenchido indicam que o Telegram está tentando entregar e falhando — normalmente o túnel caiu ou a URL mudou.

**URL fixa** (recomendado para uso prolongado, evita reativar o trigger a cada restart):

- **Cloudflare Tunnel nomeado** — exige conta Cloudflare e um domínio; troque o `command` do serviço `cloudflared` por `tunnel run --token <SEU_TOKEN>`.
- **ngrok** — o plano gratuito inclui um domínio estático. Substitua o serviço `cloudflared` por `ngrok/ngrok:latest` com `command: http n8n:5678 --url=seu-dominio.ngrok-free.app` e `NGROK_AUTHTOKEN` no `.env`.

Em ambos os casos, `WEBHOOK_URL` passa a ser fixa e você não precisa mais repetir o passo 3.1.

---

## 🧭 Decisões de projeto

1. **`q` + `queue` no HTTP Request** — o enunciado pede `queue`, mas a OpenWeather só entende `q`. Enviamos os dois: o requisito literal é atendido e a chamada funciona.
2. **Nome do arquivo** — o enunciado cita `workflow-telegram-chatbot.json` numa seção e `workflow-chatbot-telegram.json` em duas outras. O canônico é **`workflow-chatbot-telegram.json`**; uma cópia idêntica é publicada como `workflow-telegram-chatbot.json` para cobrir as duas leituras.
3. **`body.name` em vez do texto do usuário** — a API devolve o nome já acentuado e capitalizado, o que evita responder `sao paulo` ao usuário.
4. **Gemini desabilitado por padrão** — o requisito opcional está implementado e documentado, mas o caminho padrão é o Code node determinístico, que roda sem credencial e sem custo.
5. **`fullResponse` + `neverError` + `onError`** — três camadas para garantir que um 404 chegue ao IF em vez de abortar a execução.
6. **Self-hosted via Docker** — obrigatório, porque `$env` é bloqueado no n8n Cloud.
7. **`cloudflared` em vez de `--tunnel`** — o túnel embutido do n8n foi removido na versão 2.x; um Quick Tunnel da Cloudflare cumpre o mesmo papel, sem conta e sem custo.

---

## 📁 Estrutura do repositório

```
.
├── workflow-chatbot-telegram.json   # export do workflow do n8n (sem credenciais)
├── workflow-telegram-chatbot.json   # cópia idêntica, nome alternativo do enunciado
├── docker-compose.yml               # n8n self-hosted ($env habilitado) + cloudflared
├── .env.example                     # variáveis esperadas (sem segredos)
├── .gitignore                       # ignora .env e n8n_data/
└── README.md
```
