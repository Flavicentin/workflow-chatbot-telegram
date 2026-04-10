# 🌤️ Chatbot de Temperatura no Telegram com N8N

Chatbot no Telegram que informa a temperatura atual de qualquer cidade do Brasil em tempo real, integrando o N8N com a API da OpenWeather.

---

## 📋 Descrição

O usuário envia o nome de uma cidade para o bot no Telegram no formato `Cidade,UF` (ex.: `São Paulo,SP`) e recebe de volta uma mensagem amigável com a temperatura atual em graus Celsius. Em caso de cidade não encontrada ou formato inválido, o bot retorna uma mensagem de erro orientando o usuário.

**Fluxo resumido:**

```
Usuário envia mensagem → Telegram Trigger → Formatação da entrada (Set node) → 
Consulta OpenWeather (HTTP Request) → Validação (IF node) → 
Resposta de sucesso ou erro via Telegram
```

---

## 📁 Estrutura do repositório

```
chatbot-telegram/
├── workflow-chatbot-telegram.json   # Workflow exportado do N8N
└── README.md                        # Este arquivo
```

---

## 🚀 Como importar o workflow no N8N

1. Acesse sua instância do N8N (local ou em nuvem).
2. No menu lateral, clique em **Workflows** → **New Workflow**.
3. Clique no menu de opções (ícone `...` ou `⋮`) e selecione **Import from File**.
4. Selecione o arquivo `workflow-chatbot-telegram.json` deste repositório.
5. O workflow será carregado com todos os nós configurados.

---

## 🔑 Como configurar as credenciais

### Telegram Bot Token (`TELEGRAM_BOT_TOKEN`)

1. Abra o Telegram e procure por **@BotFather**.
2. Envie `/newbot` e siga as instruções para criar o seu bot.
3. Ao final, o BotFather fornecerá um **token de acesso** (ex.: `123456789:AAFxxxxxxxxxxxxxxx`).
4. No N8N, acesse **Settings → Credentials → New Credential**.
5. Selecione o tipo **Telegram API** e cole o token no campo correspondente.
6. Dê um nome à credencial (ex.: `clima-tempo-bot`) e salve.
7. No workflow, clique nos nós **Telegram Trigger** e **Send a text message** e selecione essa credencial.

### OpenWeather API Key (`OPENWEATHER_API_KEY`)

1. Crie uma conta em [https://home.openweathermap.org/users/sign_up](https://home.openweathermap.org/users/sign_up).
2. Confirme o e-mail de cadastro.
3. Acesse [https://home.openweathermap.org/api_keys](https://home.openweathermap.org/api_keys) e copie a sua chave.
4. No workflow, clique no nó **HTTP Request**.
5. Nos parâmetros de query, localize o campo `appid` e substitua o valor `OPENWEATHER_API_KEY` pela sua chave real.

> ⚠️ **Nunca suba sua chave de API ou token do Telegram no repositório.** Use as credenciais diretamente na interface do N8N.

---

## ▶️ Como executar o chatbot

1. Com o workflow importado e as credenciais configuradas, ative o workflow clicando no toggle **Active** no canto superior direito do N8N.
2. Abra o Telegram e procure pelo nome do seu bot.
3. Inicie uma conversa e envie uma mensagem no formato:

```
São Paulo,SP
```

4. O bot responderá com a temperatura atual, por exemplo:

```
🌤️ A temperatura em São Paulo é de 28°C.
```

### Exemplos de cidades para teste

| Mensagem enviada     | Resposta esperada                              |
|----------------------|------------------------------------------------|
| `São Paulo,SP`       | 🌤️ A temperatura em São Paulo é de 28°C.       |
| `Rio de Janeiro,RJ`  | 🌤️ A temperatura em Rio de Janeiro é de 31°C.  |
| `Curitiba,PR`        | 🌤️ A temperatura em Curitiba é de 18°C.        |
| `cidadeinexistente`  | ❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP). |

---

## 🛠️ Variáveis esperadas

| Variável              | Onde configurar                        | Descrição                          |
|-----------------------|----------------------------------------|------------------------------------|
| `TELEGRAM_BOT_TOKEN`  | Credencial Telegram API no N8N         | Token gerado pelo @BotFather       |
| `OPENWEATHER_API_KEY` | Parâmetro `appid` no nó HTTP Request   | Chave da API do OpenWeather        |

---

## 📌 Observações finais

- A API gratuita do OpenWeather pode levar alguns minutos para ativar a chave após o cadastro.
- O formato da mensagem deve ser `Cidade,UF` — o workflow adiciona `,BR` automaticamente e normaliza acentuação e capitalização antes de consultar a API.
- Certifique-se de que o workflow está com o status **Active** para que o Telegram Trigger funcione via webhook.
