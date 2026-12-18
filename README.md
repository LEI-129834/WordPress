# WordPress — Curriculum Vitae (Rafael Silva)

Aplicação multi-contentor (WordPress, MySQL e phpMyAdmin) configurada com Docker Compose no âmbito da **Ficha Laboratorial n.º 6 de Engenharia de Software (ISCTE-IUL)**.

## Estrutura do Repositório

```text
WordPress/
├── docker-compose.yml   # Configuração dos contentores (db, phpmyadmin, wordpress) e rede
├── .env                 # Variáveis de ambiente da base de dados MySQL
├── db/
│   └── backup.sql       # Dump SQL da base de dados wordpress (mysqldump)
├── wp-content/          # Temas, plugins, traduções e uploads do WordPress
└── README.md            # Documentação, portas e credenciais de acesso
```

## Acesso e Credenciais (`wp-admin`)

- **URL do Site**: http://localhost
- **Consola de Administração (`wp-admin`)**: http://localhost/wp-admin/
- **Porta**: `80`
- **Utilizador**: `Rafael`
- **Password**: `@*T1TtX*EBz!bRgGc7`

### phpMyAdmin
- **URL**: http://localhost:8081/
- **Porta**: `8081`
- **Utilizador**: `root` (ou `wp_user`, conforme definido no `.env`)

## Como Executar

Na raiz do projeto, executar:

```bash
docker compose up -d
```
