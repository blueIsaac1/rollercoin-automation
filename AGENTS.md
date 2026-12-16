# Instruções para o Cline - Projeto RollerCoin Automation

Este arquivo contém instruções fixas para o agente Cline sobre como trabalhar neste projeto.

## Visão Geral
Projeto de automação para o RollerCoin, contendo dois bots de referência clonados para validação:
- **hunterstile-bot/** — Automação de mini-games via visão computacional (CoinClick, Hamster Climber, CoinFlip, CoinMatch, etc.)
- **indyuda-bot/** — Automação via API (tarefas, recompensas, daily reward, energia, compra de miners)

## Stack Tecnológica
- **Linguagem:** Python 3.10+
- **Gerenciador de pacotes:** pip
- **Ambiente:** venv (Python virtual environment)
- **Versionamento:** Git (Conventional Commits)

## Estrutura de Pastas
```
rollercoin-automation/
├── hunterstile-bot/          # Bot de visão computacional (referência - não versionar alterações)
├── indyuda-bot/              # Bot via API (referência - não versionar alterações)
├── src/                      # Código-fonte próprio (criar conforme necessário)
├── tests/                    # Testes automatizados
├── docs/                     # Documentação
├── config/                   # Arquivos de configuração de exemplo
├── scripts/                  # Scripts utilitários
├── .gitignore                # Arquivos ignorados pelo Git
├── AGENTS.md                 # Este arquivo - instruções para o Cline
└── README.md                 # Documentação inicial do projeto
```

## Padrões de Commit (Conventional Commits)
Use o formato: `tipo: descrição curta`

Tipos permitidos:
- `feat:` — nova funcionalidade
- `fix:` — correção de bug
- `docs:` — documentação
- `style:` — formatação (sem mudança de lógica)
- `refactor:` — refatoração de código
- `test:` — adição ou correção de testes
- `chore:` — manutenção (build, CI, dependências)

Exemplos:
- `feat: adiciona suporte ao jogo CoinClick`
- `fix: corrige detecção de região de tela`
- `docs: atualiza README com instruções de instalação`

## Segurança
- **Nunca** commite tokens, senhas, chaves de API ou cookies reais.
- Use `.env` para variáveis de ambiente sensíveis (arquivo ignorado pelo git).
- Use `.env.example` como modelo para novos desenvolvedores.
- Arquivos `config.json`, `token.txt` e similares com dados reais devem estar no `.gitignore`.
- As pastas `hunterstile-bot/` e `indyuda-bot/` são referências externas — não commite alterações nelas.

## Como Trabalhar com o Cline
1. Antes de começar uma tarefa, leia o `AGENTS.md` e o `README.md`.
2. Divida tarefas grandes em passos pequenos e valide cada um.
3. Ao encontrar erros, forneça o stack trace completo.
4. Salve aprendizados importantes neste `AGENTS.md` ou em `docs/`.
5. Mantenha commits atômicos e descritivos.

## Comandos Úteis
```bash
# Ativar ambiente virtual (Windows)
venv\Scripts\activate

# Instalar dependências
pip install -r requirements.txt

# Executar testes
pytest
```

## Aviso Legal
Este projeto é para fins educacionais. O uso de bots pode violar os Termos de Serviço do RollerCoin e resultar em banimento da conta. Use por sua própria conta e risco.