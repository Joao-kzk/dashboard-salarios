# Streamlit + Plotly Dashboard

Painel interativo construído com **Streamlit** e **Plotly** para visualização de dados e prototipagem rápida.

## Funcionalidades

- Visualizações dinâmicas com Plotly
- Interface simples com Streamlit
- Fácil execução local e deploy no Streamlit Cloud

## Como rodar (Windows PowerShell)

1. Clone o repositório:
   `git clone <repo-url>`
2. Vá para a pasta do projeto:
   `cd <repo-folder>`
3. Crie e ative o venv:
   `python -m venv .venv`
   `. .\.venv\Scripts\Activate.ps1`
4. Instale dependências:
   `python -m pip install -r requirements.txt`
5. Rode o app:
   `python -m streamlit run app.py`
6. Acesse: `http://localhost:8501`

## Deploy

- Publique no Streamlit Cloud conectando o repositório; garanta `app.py` e `requirements.txt` no root.

## Troubleshooting

- Erro ao ativar venv → verifique `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
- Pacote faltando → `python -m pip install <package>`

## Licença

Escolha uma licença (ex.: MIT) e adicione `LICENSE`.