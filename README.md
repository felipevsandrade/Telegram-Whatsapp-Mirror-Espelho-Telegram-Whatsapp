# Sistema de Espelhamento Telegram → WhatsApp

## 📋 Descrição

Este sistema automatiza a sincronização de mensagens entre um canal do Telegram e múltiplos grupos/canais do WhatsApp. Todas as mensagens enviadas, editadas ou apagadas no canal do Telegram são automaticamente replicadas nos destinos do WhatsApp configurados.

## ✨ Funcionalidades

- ✅ **Sincronização automática** de mensagens novas
- ✅ **Suporte a edição** de mensagens (com limitações do WhatsApp)
- ✅ **Suporte a exclusão** de mensagens
- ✅ **Mensagens de texto** simples
- ✅ **Mensagens com imagem + texto** (caption)
- ✅ **Envio simultâneo** para múltiplos destinos
- ✅ **Sistema de retry** para falhas temporárias
- ✅ **Logs detalhados** de todas as operações
- ✅ **Configuração via variáveis de ambiente**
- ✅ **Tratamento robusto de erros**

## 🛠️ Tecnologias Utilizadas

- **Python 3.8+**
- **python-telegram-bot** - Interação com API do Telegram
- **aiohttp** - Cliente HTTP assíncrono
- **Whapi.cloud** - API do WhatsApp
- **loguru** - Sistema de logs avançado
- **pydantic** - Validação de configurações
- **Pillow** - Processamento de imagens

## 📦 Instalação

### 1. Clone o repositório
```bash
git clone <url-do-repositorio>
cd espelho-telegram-whatsapp
```

### 2. Instale as dependências
```bash
pip install -r requirements.txt
```

### 3. Configure as variáveis de ambiente
```bash
cp .env.example .env
```

Edite o arquivo `.env` com suas configurações:

```env
# Configurações do Telegram Bot
TELEGRAM_BOT_TOKEN=seu_token_do_bot_telegram_aqui
TELEGRAM_CHANNEL_ID=@seu_canal_telegram

# Configurações da Whapi
WHAPI_TOKEN=seu_token_whapi_aqui
WHAPI_BASE_URL=https://gate.whapi.cloud

# Configurações dos destinos WhatsApp (separados por vírgula)
WHATSAPP_CHANNEL_ID=120363123456789012@newsletter
WHATSAPP_GROUP_IDS=120363123456789012@g.us,120363987654321098@g.us

# Configurações gerais
LOG_LEVEL=INFO
MAX_RETRIES=3
RETRY_DELAY=5
```

## ⚙️ Configuração

### Telegram Bot

1. **Crie um bot no Telegram:**
   - Converse com [@BotFather](https://t.me/botfather)
   - Use o comando `/newbot`
   - Siga as instruções e obtenha o token

2. **Adicione o bot ao seu canal:**
   - Adicione o bot como administrador do canal
   - Certifique-se de que ele tem permissão para ler mensagens

3. **Obtenha o ID do canal:**
   - Use `@seu_canal` ou o ID numérico
   - Para obter o ID numérico, você pode usar bots como [@userinfobot](https://t.me/userinfobot)

### WhatsApp (Whapi)

1. **Crie uma conta na Whapi:**
   - Acesse [whapi.cloud](https://whapi.cloud)
   - Registre-se e obtenha seu token de API

2. **Configure sua instância do WhatsApp:**
   - Conecte seu número do WhatsApp
   - Obtenha os IDs dos grupos/canais de destino

3. **Formatos de ID do WhatsApp:**
   - **Grupos:** `120363123456789012@g.us`
   - **Canais:** `120363123456789012@newsletter`
   - **Contatos:** `5511999999999@c.us`

## 🚀 Uso

### Executar o sistema
```bash
python main.py
```

### Parar o sistema
- Pressione `Ctrl+C` para parar graciosamente

### Logs
- Os logs são exibidos no console e salvos em `logs/telegram_whatsapp_mirror.log`
- Rotação automática a cada 10MB
- Retenção de 30 dias

## 📁 Estrutura do Projeto

```
espelho-telegram-whatsapp/
├── main.py                 # Ponto de entrada da aplicação
├── config.py              # Configurações e validações
├── telegram_client.py     # Cliente do Telegram Bot API
├── whapi_client.py        # Cliente da API Whapi
├── message_sync.py        # Gerenciador de sincronização
├── utils.py               # Utilitários e helpers
├── logger.py              # Configuração de logs
├── requirements.txt       # Dependências Python
├── .env.example          # Exemplo de configuração
├── .env                  # Suas configurações (não commitado)
├── README.md             # Esta documentação
└── logs/                 # Diretório de logs (criado automaticamente)
    └── telegram_whatsapp_mirror.log
```

## 🔧 Configurações Avançadas

### Variáveis de Ambiente

| Variável | Descrição | Padrão | Obrigatório |
|----------|-----------|--------|--------------|
| `TELEGRAM_BOT_TOKEN` | Token do bot do Telegram | - | ✅ |
| `TELEGRAM_CHANNEL_ID` | ID ou @username do canal | - | ✅ |
| `WHAPI_TOKEN` | Token da API Whapi | - | ✅ |
| `WHAPI_BASE_URL` | URL base da Whapi | `https://gate.whapi.cloud` | ❌ |
| `WHATSAPP_CHANNEL_ID` | ID do canal WhatsApp | - | ❌* |
| `WHATSAPP_GROUP_IDS` | IDs dos grupos (separados por vírgula) | - | ❌* |
| `LOG_LEVEL` | Nível de log (DEBUG, INFO, WARNING, ERROR) | `INFO` | ❌ |
| `MAX_RETRIES` | Máximo de tentativas para falhas | `3` | ❌ |
| `RETRY_DELAY` | Delay entre tentativas (segundos) | `5` | ❌ |

*Pelo menos um destino WhatsApp deve ser configurado.

## 🚨 Limitações Conhecidas

### WhatsApp API (Whapi)
- **Edição de mensagens:** O WhatsApp tem limitações para editar mensagens. O sistema enviará uma mensagem de correção como fallback.
- **Exclusão de mensagens:** Nem sempre é possível deletar mensagens no WhatsApp. O sistema enviará uma mensagem indicando a remoção.
- **Rate limiting:** A API do WhatsApp pode ter limites de taxa. O sistema implementa retry automático.

### Telegram
- **Permissões:** O bot precisa ser administrador do canal para receber todas as mensagens.
- **Mensagens antigas:** O sistema só processa mensagens recebidas após o início da execução.

## 🐛 Solução de Problemas

### Erro: "TELEGRAM_BOT_TOKEN não configurado"
- Verifique se o arquivo `.env` existe e contém o token correto
- Certifique-se de que o token foi copiado corretamente do BotFather

### Erro: "Falha na conexão com Telegram"
- Verifique sua conexão com a internet
- Confirme se o token do bot está válido
- Verifique se o bot não foi bloqueado

### Erro: "Falha na conexão com WhatsApp"
- Verifique se o token da Whapi está correto
- Confirme se sua instância do WhatsApp está ativa
- Verifique se há créditos suficientes na conta Whapi

### Mensagens não são enviadas
- Verifique os IDs dos grupos/canais WhatsApp
- Confirme se o bot tem permissões no canal Telegram
- Verifique os logs para erros específicos

### Performance
- Para muitos destinos, considere aumentar o `RETRY_DELAY`
- Monitor os logs para identificar gargalos
- A Whapi pode ter limites de taxa dependendo do plano

## 📊 Monitoramento

### Logs Importantes
- `Sistema inicializado com sucesso` - Tudo configurado corretamente
- `Mensagem X enviada para Y destinos` - Sincronização bem-sucedida
- `Falha ao editar/deletar mensagem` - Limitações da API
- `Erro na API Whapi` - Problemas com o serviço

### Métricas
- Número de mensagens processadas
- Taxa de sucesso de envios
- Tempo de resposta das APIs
- Erros por tipo

## 🔒 Segurança

- **Nunca commite** o arquivo `.env` com tokens reais
- **Mantenha os tokens seguros** e não os compartilhe
- **Use HTTPS** sempre que possível
- **Monitor os logs** para atividades suspeitas
- **Atualize regularmente** as dependências

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 📞 Suporte

Para suporte e dúvidas:
- Abra uma issue no GitHub
- Consulte a documentação da [Whapi](https://whapi.cloud/docs)
- Consulte a documentação do [python-telegram-bot](https://python-telegram-bot.readthedocs.io/)

---

**⚠️ Aviso:** Este sistema é para uso educacional e pessoal. Certifique-se de cumprir os termos de serviço do Telegram e WhatsApp ao usar este sistema."# Telegram-Whatsapp-Mirror-Espelho-Telegram-Whatsapp" 
