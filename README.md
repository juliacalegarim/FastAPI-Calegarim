# API de Tutores e Pets

API desenvolvida com FastAPI e MySQL para cadastrar e gerenciar tutores e seus pets.

## Tecnologias

- Python
- FastAPI
- MySQL
- mysql-connector-python
- python-dotenv

## Estrutura do projeto

- `main.py`: aplicação FastAPI e endpoints.
- `database.py`: conexão e execução de comandos SQL.
- `database.sql`: criação do banco de dados e das tabelas.
- `.env`: configurações de conexão com o MySQL.
- `requirements.txt`: dependências Python.

## Configuração

1. Crie o banco e as tabelas executando o arquivo `database.sql` no MySQL.
2. Edite o arquivo `.env` e informe a senha correta do seu MySQL em `DB_PASSWORD`.
3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Inicie a API:

```bash
uvicorn main:app --reload
```

5. Acesse a documentação interativa em `http://127.0.0.1:8000/docs`.

## Endpoints

| Método | Rota | Função |
|---|---|---|
| GET | `/listartutores` | Lista todos os tutores |
| GET | `/listarpets` | Lista todos os pets |
| GET | `/consultartutor/{id}` | Consulta um tutor pelo ID |
| GET | `/consultarpet/{id}` | Consulta um pet pelo ID |
| POST | `/criartutor` | Cadastra um tutor |
| POST | `/criarpet` | Cadastra um pet |
| PUT | `/atualizatutor/{id}` | Atualiza um tutor |
| PUT | `/atualizapet/{id}` | Atualiza um pet |
| DELETE | `/excluitutor/{id}` | Exclui um tutor sem pets vinculados |
| DELETE | `/excluipet/{id}` | Exclui um pet |

## Exemplos de dados

Cadastro de tutor (`POST /criartutor`):

```json
{
  "nome": "Maria Silva",
  "telefone": "47999999999"
}
```

Cadastro de pet (`POST /criarpet`):

```json
{
  "nome": "Bidu",
  "especie": "Cachorro",
  "tutorId": 1
}
```
