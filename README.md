# WordPress — Curriculum Vitae

Projeto da parte C da Ficha 6 de Engenharia de Software.

## Executar localmente

1. Copia `.env.example` para `.env` e preenche as duas palavras-passe do MySQL.
2. Na pasta do projeto, executa `docker compose up -d`.
3. Abre o CV em <http://localhost/>. O WordPress usa a porta 80 e o phpMyAdmin está em <http://localhost:8081/>.

Na primeira inicialização com um volume MySQL vazio, o Compose importa `db/backup.sql`. A pasta `wp-content/` contém os temas, plugins e ficheiros enviados pelo WordPress.

## Administração do WordPress

O painel está em <http://localhost/wp-admin/>.

- **Porta** — `80`
- **Utilizador** — `user`
- **Palavra-passe** — `lE@ha!as9Juy5MpQYQ`

As credenciais do MySQL em `.env` servem para a ligação à base de dados.
