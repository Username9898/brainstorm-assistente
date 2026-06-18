# Brainstorm Assistente IA

Aplicação web que utiliza a API Gemini para transformar ideias simples em propostas de negócio estruturadas.

## Tecnologias

* Python
* FastAPI
* Google Gemini API
* HTML
* CSS
* JavaScript
* uv

## Funcionalidades

* Geração automática de brainstorms
* Sugestão de nome para projeto
* Definição de público-alvo
* Lista de funcionalidades
* Próximos passos para validação

## Instalação

```bash
uv venv
uv pip install -r backend/requirements.txt
```

## Configuração

Crie um arquivo `.env`:

```env
GEMINI_API_KEY=sua_chave
```

## Execução

```bash
cd backend
uvicorn main:app --reload
```

## Autor

Roberto Ribeiro
