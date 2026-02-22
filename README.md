# Desafio – Fase 2: Bot de Clima no Telegram com n8n

Este repositório entrega um **workflow do n8n** que cria um **bot de clima no Telegram**.
O bot recebe uma mensagem no formato **Cidade,UF**, consulta o **OpenWeatherMap** e responde com a **temperatura atual (°C)**.

Arquivos:
- `workflow-chatbot-telegram.json`
- `README.md`

---

## ✅ O que o workflow faz

1. Recebe uma mensagem no Telegram (ex.: `São Paulo,SP`)
2. Valida o formato **Cidade,UF**
3. Monta a consulta para o OpenWeatherMap (`Cidade,UF,BR`)
4. Faz a requisição HTTP para buscar o clima atual
5. Se a cidade for encontrada:
   - arredonda a temperatura
   - responde no Telegram com a temperatura em °C
6. Se ocorrer erro (formato inválido, cidade inexistente, erro de API):
   - envia uma mensagem orientando o formato correto

---

## 🧩 Visão geral dos nós do workflow

Nome do workflow: **FTR - Clima Bot**

- **Trg (Telegram Trigger)**: recebe a mensagem do usuário
- **Vars (Set)**: cria variáveis (cidade formatada, idioma, unidades, chat_id, API key)
- **Verifica Cidade,UF (IF)**: valida se o usuário enviou `Cidade,UF`
- **Busca Temperatura (HTTP Request)**: chama a API do OpenWeatherMap
- **Sucesso (IF)**: confere se o retorno contém os campos esperados (`main.temp` e `name`)
- **Arredonda Temp (Code)**: arredonda a temperatura e seleciona os campos de resposta
- **Envia Msg com Temperatura (Telegram)**: responde com a temperatura
- **Envia Msg de Erro (Telegram)**: responde com erro e instrução de uso

---

## 🔧 Pré-requisitos

- Conta no **n8n** (Cloud ou self-hosted)
- Um bot no Telegram criado via **@BotFather**
- Chave de API do **OpenWeatherMap** (Current Weather Data)

---

## 📥 Como importar o workflow no n8n

1. Abra o n8n
2. Vá em **Workflows → Import from File**
3. Selecione o arquivo `workflow-chatbot-telegram.json`
4. Clique em **Import**
5. Abra o workflow importado e clique em **Save**
6. (Opcional) Teste com **Execute Workflow**
7. Ative em **Active** quando estiver pronto

---

## 🔐 Como configurar o Telegram (credencial)

1. No Telegram, crie um bot via **@BotFather** e copie o **token**
2. No n8n, vá em **Credentials → New**
3. Selecione **Telegram API**
4. Cole o token do bot e salve a credencial
5. No workflow, selecione essa credencial nos nós:
   - **Trg (Telegram Trigger)**
   - **Envia Msg com Temperatura**
   - **Envia Msg de Erro**

> Dica: ao ativar o workflow, o **Telegram Trigger** precisa estar corretamente configurado
> para receber atualizações (o n8n cuida disso automaticamente quando a credencial está ok).

---

## 🌦️ Como configurar o OpenWeatherMap (API key)

O workflow espera a chave em **variável de ambiente**:

- `OPENWEATHER_API_KEY`

### Exemplo (Docker / self-hosted)

Ao subir o n8n:
```
-e OPENWEATHER_API_KEY=sua_chave_aqui
```

### No node `Vars (Set)`

O campo `APPID` deve usar:
```
={{ $env.OPENWEATHER_API_KEY }}
```

---

## 📲 Como usar (no Telegram)

Envie para o bot uma mensagem no formato:

```
Cidade,UF
```

Exemplos:
- `São Paulo,SP`
- `Campinas,SP`
- `Rio de Janeiro,RJ`

Resposta esperada:
```
🌤️ A temperatura em <cidade> é de <temp>°C.
```

---

## 🛠 Tratamento de erros

O workflow trata erros em camadas:

1. **Validação de entrada** (node `Verifica Cidade,UF`)
2. **Erros HTTP** (node `Busca Temperatura` com `continueErrorOutput`)
3. **Validação da resposta** (node `Sucesso` verifica campos essenciais)

Mensagem de erro enviada:
```
❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).
```

---

## ✅ Entregáveis

- `workflow-chatbot-telegram.json`
- `README.md`

---

Desenvolvido para o **Desafio – Fase 2 (Bot de Clima no Telegram com n8n)**.
