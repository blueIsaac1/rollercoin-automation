# RollerCoin Automation

Estudo de automação do RollerCoin, só com conta de teste e para fins educacionais.

## Visão Geral

O projeto guarda dois bots de terceiros como referência. Os dois estão versionados como snapshot e não devem ser editados.

| Bot | Pasta | Autor / origem | Propósito | Tipo |
|-----|-------|----------------|-----------|------|
| Auto-play RollerCoin | `hunterstile-bot/` | [HunterStile/Auto-play-Rollercoin-game](https://github.com/HunterStile/Auto-play-Rollercoin-game) | Mini-games (CoinClick, CoinFlip, 2048, Hamster, Fisher, CoinMatch, Flappy Rocket, Token Blaster) | Visão computacional |
| rollercoin | `indralawliet-bot/` | [IndraLawliet13/rollercoin](https://github.com/IndraLawliet13/rollercoin) | Tarefas da conta (daily reward, taps, tarefas, roleta, miners) | API com bearer token |

## Estrutura

```
rollercoin-automation/
├── hunterstile-bot/      # referência (snapshot, não editar)
├── indralawliet-bot/     # referência (snapshot, não editar)
├── requirements.txt      # dependências do ambiente local (Python 3.14)
├── .venv/                # ambiente virtual (ignorado pelo git)
├── AGENTS.md
└── README.md
```

O código próprio vai em `src/`, com testes em `tests/` e documentação em `docs/`. Essas pastas ainda não foram criadas.

## Começando

### Pré-requisitos
- Python 3.14 (testado) ou 3.10+
- Git

### Instalação (Windows)

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Use o `requirements.txt` da raiz. O `hunterstile-bot/requirements.txt` fixa `Pillow==10.2.0`, que não instala no Python 3.14.

### Testes do hunterstile-bot

```powershell
cd hunterstile-bot
..\.venv\Scripts\python -m unittest discover -s tests -v
```

São 86 testes offline, que usam os screenshots de `tests/fixtures/`.

### indralawliet-bot

O bot precisa do bearer token da conta de teste. Passe o token em `ROLLERCOIN_BEARER_TOKEN` (ou em um `.env`) ou num `token.txt` dentro da pasta do bot. Detalhes em `indralawliet-bot/docs/QUICKSTART.md`.

## Boas Práticas

- **Commits:** siga [Conventional Commits](https://www.conventionalcommits.org/) (ex: `feat:`, `fix:`, `docs:`).
- **Segurança:** nunca commite tokens, senhas, cookies ou chaves de API. Use `.env` ou `token.txt`, que estão no `.gitignore`.

## Aviso Legal

Este projeto é para fins educacionais. O uso de bots pode violar os Termos de Serviço do RollerCoin e resultar em banimento da conta. Use só com conta de teste, por sua própria conta e risco.

## Licença

MIT License. Os bots de referência mantêm as licenças MIT originais, que estão dentro de cada pasta.
