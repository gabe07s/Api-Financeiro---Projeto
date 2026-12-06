# Api-Financeiro---Projeto

API para controle financeiro pessoal: registre receitas e despesas,
organize por categorias e acompanhe o saldo de cada mês.

![Screenshot da aplicação](docs/screenshot.png)

## ✨ Funcionalidades

- Cadastro, listagem, edição e exclusão de transações (receitas e despesas)
- Gerenciamento de categorias
- Resumo mensal com total de receitas, despesas e saldo
- Filtro de transações por mês e categoria
- Interface web simples para uso no navegador

## 🛠️ Tecnologias

- **Backend:** Python, FastAPI
- **Banco de dados:** SQLite
- **Frontend:** HTML, CSS e JavaScript
- **Testes:** pytest

## 🚀 Como rodar o projeto

Pré-requisito: Python 3.10 ou superior.


# 1. Clone o repositório
git clone https://github.com/seu-usuario/api-financeira.git
cd api-financeira

# 2. Crie e ative o ambiente virtual
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Inicie a API
uvicorn app.main:app --reload


A API ficará em `http://127.0.0.1:8000` e a documentação interativa
(Swagger) em `http://127.0.0.1:8000/docs`.

## 📚 Endpoints principais

| Método | Rota                       | Descrição                    |
|--------|----------------------------|------------------------------|
| GET    | `/categorias`              | Lista categorias             |
| POST   | `/categorias`              | Cria uma categoria           |
| GET    | `/transacoes`              | Lista transações             |
| POST   | `/transacoes`              | Cria uma transação           |
| PUT    | `/transacoes/{id}`         | Atualiza uma transação       |
| DELETE | `/transacoes/{id}`         | Remove uma transação         |
| GET    | `/resumo/{ano}/{mes}`      | Resumo financeiro do mês     |

## 🗂️ Estrutura do projeto

api-financeira/
├── app/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   └── schemas.py
├── frontend/
├── tests/
├── requirements.txt
└── README.md
```

## 🧪 Testes

```bash
pytest
```

## 🔮 Próximos passos

- [ ] Autenticação de usuários
- [ ] Gráficos de gastos por categoria
- [ ] Exportação para CSV

## 👤 Autor

**Seu Nome**  
[LinkedIn](https://linkedin.com/in/seu-perfil) · [GitHub](https://github.com/seu-usuario)
seu README com você.
