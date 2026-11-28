# Linux System Health Toolkit

Um toolkit profissional de monitoramento e relatórios de saúde de sistemas Linux, projetado para demonstrar conhecimento prático de administração de sistemas, automação e observabilidade.

## Problema

Administradores de sistemas e equipes de TI precisam de visibilidade rápida sobre o estado de um servidor: uso de CPU, memória, disco, serviços falhos, falhas de autenticação e portas em escuta. Ferramentas comerciais são caras; este projeto oferece uma alternativa open-source, leve e fácil de implantar.

## Funcionalidades

- Coleta de métricas de CPU, RAM e disco
- Listagem de serviços ativos e falhos
- Detecção de falhas de autenticação (auth.log)
- Inventário de interfaces de rede e portas em escuta
- Relatórios em JSON, Markdown e HTML
- Agendamento via cron
- Configuração via arquivo YAML / variáveis de ambiente
- Logging estruturado

## Arquitetura

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  Coletores  │────▶│  Agregador   │────▶│ Relatórios  │
│  (CPU, RAM, │     │  (Health     │     │ (JSON, MD,  │
│   Disco,    │     │   Snapshot)  │     │  HTML)      │
│   Rede...)  │     └──────────────┘     └─────────────┘
└─────────────┘
```

## Tecnologias

- **Python 3.11+**: linguagem principal, tipagem estática
- **psutil**: coleta de métricas de sistema de forma portável
- **PyYAML**: configuração
- **Jinja2**: templates de relatórios HTML
- **pytest**: testes automatizados

## Instalação

```bash
git clone https://github.com/lcsmqt/Linux-Health-Toolkit.git
cd Linux-Health-Toolkit
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Configuração

Copie o arquivo de exemplo e ajuste:

```bash
cp .env.example .env
cp config/config.example.yaml config/config.yaml
```

Variáveis de ambiente (`.env`):

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `HEALTH_CONFIG` | Caminho do arquivo YAML | `config/config.yaml` |
| `HEALTH_LOG_LEVEL` | Nível de log | `INFO` |
| `HEALTH_OUTPUT_DIR` | Diretório de relatórios | `reports/` |

## Uso

```bash
# Relatório completo no terminal
python -m src.cli report

# Exportar JSON
python -m src.cli report --format json --output reports/health.json

# Exportar HTML
python -m src.cli report --format html --output reports/health.html

# Apenas métricas de CPU/RAM
python -m src.cli snapshot --section cpu,memory
```

## Testes

```bash
pytest -v
```

## Estrutura do Projeto

```
Linux-Health-Toolkit/
├── src/
│   ├── collectors/     # Coletores de métricas
│   ├── reports/        # Geradores de relatório
│   ├── config.py       # Carregamento de configuração
│   ├── cli.py          # Interface de linha de comando
│   └── models.py       # Modelos de dados
├── tests/
├── docs/
├── scripts/            # Scripts bash de agendamento
├── config/
├── .github/workflows/
├── requirements.txt
└── README.md
```

## Segurança

- Sem acesso remoto; executa apenas no host local
- Não coleta senhas nem conteúdo de arquivos de usuário
- Logs de autenticação são lidos em modo somente leitura
- Configuração nunca contém credenciais

## Roadmap

- [ ] Alertas por e-mail/webhook quando limiares são ultrapassados
- [ ] Exportação para Prometheus
- [ ] Dashboard web local (opcional)

## Lições Aprendidas

Este projeto demonstra coleta de métricas de SO, parsing de logs, geração de relatórios, configuração desacoplada e testes de código de infraestrutura.

## Autor

Lucas Mesquita  
GitHub: https://github.com/lcsmqt

## Últimas atualizações

<!-- UPDATES:START -->
- `2026-11-28` — fix: script de atualização do README e branches do workflow
- `2026-11-28` — docs: README completo e atualização automática das últimas mudanças
- `2026-10-21` — docs: corrige URL de clone e nome da pasta no README
- `2026-10-02` — Ordena os imports do teste de relatorio.
- `2026-10-02` — Corrige o lint e passa a versionar os geradores de relatorio.
- `2026-09-18` — fix: remove lixo binario (UTF-16) no final do README e padroniza titulo para H1
- `2026-09-18` — fix: corrige LICENSE e bug de regex na extracao de usuario/origem em auth.py
- `2026-09-16` — Modify project title header and fix encoding
- `2026-09-16` — first commit
- `2026-09-16` — Primeiro commit
<!-- UPDATES:END -->

_Esta lista é atualizada automaticamente a cada push na branch principal._
