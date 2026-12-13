# coolify-misc — stacks para Coolify (proyecto Misceláneos)

Subir estos 3 archivos a la raíz de un repo público de GitHub, ej.:
`ghurtadoarevalo/coolify-misc`

- `booklore.compose.yml`  → app Booklore (servicios booklore+mariadb, volúmenes externos existentes)
- `n8n.compose.yml`       → app n8n (imagen pinneada 2.32.7, volúmenes externos existentes)
- `portfolio.compose.yml` → app Portfolio (nginx sirviendo /home/repos/portfolio/dist)

Sin secretos: todas las variables van en Coolify (Environment Variables de cada app).
Booklore: sincronizar desde el .env viejo (APP_USER_ID, DATABASE_URL, DB_*, MYSQL_*, BOOKLORE_PORT, TZ=America/Santiago).
