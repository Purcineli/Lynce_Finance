# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/);
versionamento [SemVer](https://semver.org/lang/pt-BR/).

## [1.0.0] — 2026-12-03

Primeira versão marcada como estável do dashboard. O app existia desde 2025 sem
release; esta tag congela o estado atual e passa a servir de referência para
comparação.

### Adicionado

- Dashboard multipágina em Streamlit: saldos, lançamentos, cartões de crédito,
  receitas × despesas, configurações e versão.
- Armazenamento em Google Sheets via `gspread`, com autenticação OAuth
  (`google-auth`).
- Gráficos interativos com Plotly e análise exploratória com Pygwalker.
- Página de análise assistida por IA usando a API da OpenAI.
- Interface em três idiomas (PT-BR, inglês e russo), escolhida em Configurações.
- Sessão persistente com `streamlit-cookies-manager`.

### Corrigido

- `requirements.txt` estava em **UTF-16 com CRLF**, o que faz o `pip install -r`
  falhar em Linux e macOS. Reescrito em UTF-8/LF, sem o caractere corrompido no
  primeiro pacote e com a versão do Streamlit fixada.

### Notas

- Requer credenciais próprias do Google Cloud (`credentials.json`, fora do
  repositório) e uma chave da OpenAI para a página de IA; sem elas, o app abre
  mas essas telas ficam inativas.
- O `gw_config.json` é o arquivo de especificação do Pygwalker; ele é gerado em
  tempo de execução e pode ficar vazio no repositório.
