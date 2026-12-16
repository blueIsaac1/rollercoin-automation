# RollerCoin Automation

Projeto de automação para o RollerCoin, desenvolvido com foco em boas práticas de desenvolvimento, segurança e manutenibilidade.

## Visão Geral

Este projeto contém dois bots de referência clonados para validação:

| Bot | Local | Propósito | Tipo |
|-----|-------|-----------|------|
| HunterStile | `hunterstile-bot/` | Automação de mini-games (CoinClick, Hamster Climber, etc.) | Visão computacional |
| IndraYuda | `indyuda-bot/` | Automação de tarefas de conta (recompensas, tarefas, miners) | Via API |

## Estrutura do Projeto

```
rollercoin-automation/
├── hunterstile-bot/          # Bot de visão computacional (referência)
├── indyuda-bot/              # Bot via API (referência)
├── src/                      # Código-fonte próprio
├── tests/                    # Testes automatizados
├── docs/                     # Documentação
├── config/                   # Configurações de exemplo
├── scripts/                  # Scripts utilitários
├── .gitignore
├── AGENTS.md                 # Instruções para o Cline
└── README.md
```

## Começando

### Pré-requisitos
- Python 3.10+
- Git

### Instalação

```bash
# Crie um ambiente virtual
python -m venv venv
venv\Scripts\activate  # Windows

# Instale as dependências (quando houver requirements.txt)
pip install -r requirements.txt
```

### Configuração

1. Copie `config.example.json` para `config.json` e ajuste os valores.
2. Copie `.env.example` para `.env` e preencha com seus dados (nunca commite este arquivo).

## Boas Práticas

- **Commits:** siga [Conventional Commits](https://www.conventionalcommits.org/) (ex: `feat:`, `fix:`, `docs:`).
- **Branching:** `main` é para código estável. Use `feature/`, `fix/`, `refactor/` para trabalho.
- **Segurança:** nunca commite tokens, senhas ou chaves de API. Use `.env`.

## Aviso Legal

Este projeto é para fins educacionais. O uso de bots pode violar os Termos de Serviço do RollerCoin e resultar em banimento da conta. Use por sua própria conta e risco.

## Licença

MIT License