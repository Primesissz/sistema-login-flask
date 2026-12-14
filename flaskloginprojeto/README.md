# Sistema de Login com Python + Flask

Projeto simples de autenticação com cadastro, login, sessão e logout, usando Flask e SQLite.

## Requisitos
- Python 3.10 ou superior
- pip

## Como executar

1. Crie e ative um ambiente virtual:

   **Windows**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

   **Linux/macOS**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Defina uma chave secreta (recomendado):

   **PowerShell**
   ```powershell
   $env:SECRET_KEY = "coloque-uma-chave-aleatoria-aqui"
   ```

4. Inicie o servidor:

   ```bash
   python app.py
   ```

5. Abra http://127.0.0.1:5000 no navegador.

## Funcionalidades
- Cadastro de usuário
- Login e logout
- Senhas armazenadas com hash seguro (Werkzeug)
- Banco SQLite criado automaticamente
- Páginas protegidas por sessão

> Projeto didático. Antes de publicar em produção, desative o modo debug, configure uma SECRET_KEY forte por variável de ambiente e use HTTPS.
