# crypto-copy-trader

Laboratório de pesquisa orientado a dados para Solana: inteligência de carteiras, análise de risco, automação e paper trading.
Pesquisa de sinais em memecoins em modo **PAPER**: o bot só observa, decide e alerta — nunca executa ordem, nunca assina transação, nunca guarda chave privada. Nenhum dinheiro real passa por aqui.

> **Aviso de risco:** isto é um instrumento de coleta e pesquisa, não uma recomendação de investimento e não uma prova de que qualquer estratégia aqui dá lucro. Nenhum número deste repositório — passado, presente ou simulado — é promessa de retorno. Criptoativos, e memecoins em particular, são extremamente arriscados; nada aqui deve ser copiado para operar dinheiro real sem validação própria.

## Funcionalidades

O produto é `signals_mvp/`: um bot que acompanha pools recém-graduadas na Solana e:

- Filtra por segurança (GoPlus) e qualidade de dado
- Aplica detectores de regras versionados (V0 e V1 ativos; V2 e V3 também existem), cada um com config própria congelada por hash
- Envia alerta no Telegram — o operador decide e executa manualmente no simulador
- Registra, para todo sinal avaliado (enviado ou não), o que teria acontecido depois, para medir com dado se a regra separa sinal bom de ruído
- Cruza preços com uma segunda fonte (DexPaprika) e registra divergências, só como auditoria
- Roda 1.440 testes automatizados (6 pulados), incluindo testes de não-lookahead e idempotência em reinício, com CI a cada push/PR

## Stack

**Python • SQLite (WAL) • GeckoTerminal • DexPaprika • GoPlus • Telegram Bot API**

Python puro na parte que importa (biblioteca padrão + `requests`/`PyYAML`, sem framework pesado no bot). SQLite em modo WAL como fonte da verdade, com migração de esquema idempotente; cliente HTTP com rate limit adaptativo e backoff contra API pública real.

## Fluxo da aplicação

```text
Feeder (GeckoTerminal/GoPlus, com rate limit)
    ↓
Scheduler (ciclo, orçamento de chamadas, backoff adaptativo)
    ↓
Detector (regras V0/V1, gatilhos, stop/TP)
    ↓
Notifier (Telegram: alerta + botões + resumo)
    ↓
Store (SQLite WAL + CSV de formato estável)
```

- **Feeder**: `geckoterminal.py`/`goplus.py` — clientes HTTP com limitador adaptativo (AIMD) e parsers testados contra respostas reais de API
- **Scheduler**: `engine.py`/`worker.py`/`supervisor.py` — um ciclo por vez, orçamento de chamadas por minuto e reinício automático se o processo cair
- **Detector**: `triggers.py`/`scoring.py` + `pos_runner/` (versões da estratégia "pos-runner", cada uma com config/hash próprios)
- **Notifier**: `telegram.py`/`alerts.py` — alerta, botões de feedback e resumo diário; falha do Telegram nunca derruba o processo
- **Store**: `storage.py` — SQLite é a fonte da verdade; os CSVs são regenerados do banco de forma atômica
- **ChainAdapter**: `pos_runner/chain_adapter.py` — mesma lógica de regra em qualquer chain; cada chain declara a própria capacidade (BSC e Robinhood Chain começam desligadas até terem dado real suficiente)

## Modelagem e regras

A parte que mais importa aqui não é o detector — é a disciplina em volta dele, porque é fácil "descobrir" uma estratégia que só funcionou no passado por acaso:

- **Hipóteses pré-registradas**: antes de qualquer coleta que vai julgar uma regra, a regra fica congelada por hash e a decisão de validação é escrita antes de ver o resultado (`docs/pos-runner-v1/PROTOCOLO_VALIDACAO.md`, `docs/research-hypothesis-registry-v1-2026-10-04.md`)
- **Holdout selado**: a amostra que julga a hipótese do V0 foi fechada (hash do universo de pools) antes da descoberta rodar
- **Config congelada com hash**: mudar um parâmetro gera uma versão nova; estatísticas de versões diferentes nunca se misturam, e cada linha gravada carrega a versão que a gerou
- **Resultados negativos documentados**: hipótese que falha fica registrada, não escondida
- **Estatística aplicada**: bootstrap em blocos, incerteza de edge via distribuição Beta, frequência via Poisson/binomial negativa (`signals_mvp/analise/simulacao_bloco.py`)

O que já foi medido e dá para conferir no repositório:

- Três versões do detector congeladas por hash e pré-registradas: V1 (`279b79ffa3f0`, 2026-10-22), V2 (`d57b4331d51d`) e V3 (`56762db29cd6`, 2026-11-02)
- Plano de análise pré-registrado com hipóteses H1 a H14 (`docs/pos-runner-v1/PLANO_ANALISE_PREREGISTRADO.md`): só a H1 é confirmatória
- Segunda fonte de preços (DexPaprika) cruzando candles com o GeckoTerminal e registrando divergências (`docs/DEXPAPRIKA.md`)
- Nenhuma estratégia validada até aqui: a validação formal do V1 exige 30 operações fechadas e ainda está em coleta
- Os números de sinais e resultados ao vivo vivem no banco do operador, não neste repositório — por isso não há contagem de sinais aqui

## Estrutura

```text
crypto-copy-trader/
├── .github/            CI (suíte de testes a cada push/PR)
├── archive/            pesquisa anterior, pausada (ver archive/README.md)
├── benchmarks/
├── docs/               documentação ativa (V0/V1, protocolo de validação, hipóteses)
├── signals_mvp/        o bot (único código ativo do repositório)
├── .gitignore
├── CLAUDE.md
├── LICENSE
├── PROJECT_CONTEXT.md
├── README.md
└── requirements.txt
```

## Executando localmente

Passo a passo completo em `signals_mvp/README.md`; para a estratégia V1 ao vivo, ver `docs/pos-runner-v0/RUNBOOK_PARTE_B_WINDOWS.md`. Resumo:

```bash
git clone https://github.com/murilloalvz/crypto-copy-trader.git
cd crypto-copy-trader
python -m venv venv
```

Windows (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source venv/bin/activate
```

Depois, instale as dependências e rode as verificações (o arquivo `.env` guarda apenas o token e o chat do Telegram, nunca chave privada):

```bash
pip install -r signals_mvp/requirements.txt
# copie signals_mvp/.env.example para signals_mvp/.env e preencha TELEGRAM_BOT_TOKEN e TELEGRAM_CHAT_ID
python -m signals_mvp selfcheck    # testa tudo com dados falsos, sem rede
python -m signals_mvp teste-rede   # confirma as APIs reais, só leitura
python -m unittest discover -s signals_mvp/tests
```

No Windows, `signals_mvp\iniciar.bat` liga o bot (supervisor + worker).

## Status e roadmap

**Já funciona**

- V1 ("regras do professor") ao vivo em modo paper, config congelada no hash `279b79ffa3f0`, com validação formal em coleta (n=30, limite inferior de 90% da expectativa em R)
- Coleta, detecção, alerta e registro de desfecho de todos os sinais avaliados
- Suíte de 1.440 testes automatizados (6 pulados) com CI

**Em andamento / planejado**

- V0: backtest (Parte A) pausado por falta de amostra numa das 24 combinações testadas; a combinação principal segue o rito de validação do registro de hipóteses
- Fase 2b (BSC) depois de confirmar capacidade real de dado na chain
- Nenhuma conclusão de edge antes das 30+ operações fechadas que o protocolo exige

## Possíveis evoluções

- Novas chains via ChainAdapter, quando houver dado real suficiente para validar
- Novas versões de detector, sempre congeladas por hash e pré-registradas antes da coleta
- Análises estatísticas adicionais sobre as amostras já coletadas, sem retune silencioso de regra

## Autor

**Murillo Lourenço**
ADS — FATEC Sorocaba
