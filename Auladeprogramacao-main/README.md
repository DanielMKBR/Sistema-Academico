# Sistema Acadêmico Web

Interface web em Flask para cadastrar alunos, professores, disciplinas e
matrículas usando MySQL.

Se o MySQL não estiver instalado ou iniciado, a aplicação usa automaticamente
um banco SQLite local chamado `sistema_academico.sqlite3`, para permitir testar
a interface sem travar na conexao.

## 1. Criar o banco

No MySQL, execute:

```bash
mysql -u root -p < schema.sql
```

O script cria o banco `sistema_academico`, as tabelas e alguns dados iniciais.

## 2. Instalar dependencias

```bash
python3 -m pip install -r requirements.txt
```

## 3. Configurar conexao

Por padrão, a aplicação usa:

```text
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=
MYSQL_DATABASE=sistema_academico
```

Se precisar, defina as variaveis antes de iniciar:

```bash
export MYSQL_USER=root
export MYSQL_PASSWORD=sua_senha
export MYSQL_DATABASE=sistema_academico
```

## 4. Rodar a interface

```bash
python3 app.py
```

Depois acesse:

```text
http://127.0.0.1:5000
```

Para obrigar o uso do MySQL e desativar o modo SQLite local:

```bash
MYSQL_REQUIRED=1 python3 app.py
```

## 5. Configuração para produção

Em produção, defina uma chave secreta forte e mantenha o debug desligado:

```bash
export FLASK_ENV=production
export FLASK_SECRET_KEY=uma_chave_longa_e_segura
export FLASK_DEBUG=0
python3 app.py
```

O sistema só liga o debug quando `FLASK_DEBUG=1`, `true` ou `yes`.

## Arquivos adicionados

- `app.py`: rotas da aplicação Flask.
- `db.py`: conexao e funcoes simples para consultar o MySQL.
- `schema.sql`: criacao do banco e tabelas.
- `templates/`: telas HTML.
- `static/styles.css`: estilo visual da interface.
