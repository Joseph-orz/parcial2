# AmigosDB - Proyecto Final (Esqueleto Web)

Arquitectura: PostgreSQL (Fuente de la verdad) + FastAPI (API / ETL control) + Neo4j (Grafo) + frontend estático.

Servicios incluidos:
- postgres (red_social_db)
- neo4j
- backend FastAPI (sirve API JSON y frontend estático)

Requisitos:
- Docker & docker-compose
- (Opcional) Python 3.10+ para ejecutar scripts localmente

Pasos rápidos (docker-compose):
1. Copia `.env.example` a `.env` y ajústalo si quieres.
2. Levanta servicios:
   docker compose up -d
3. Ejecuta el script inicial "sucio" y luego las migraciones (una vez Postgres esté listo):
   docker compose exec backend sh -c "psql -h postgres -U postgres -d red_social_db -f /app/migrations/initial_script.sql"
   docker compose exec backend sh -c "psql -h postgres -U postgres -d red_social_db -f /app/migrations/seed_data.sql"
   docker compose exec backend sh -c "psql -h postgres -U postgres -d red_social_db -f /app/migrations/normalize.sql"
   docker compose exec backend sh -c "psql -h postgres -U postgres -d red_social_db -f /app/migrations/stored_procs.sql"

4. Visita la app (frontend estático):
   http://localhost:8000/

API endpoints principales:
- GET /api/feed
  Devuelve la vista feed_noticias en JSON.
- GET /api/recomendar/{user_id}
  Recomienda "amigos de amigos" para user_id (excluye amigos directos y al propio usuario).
- POST /api/migrate
  Lanza la migración de datos de PostgreSQL a Neo4j (genera nodos Persona y relaciones AMIGO_DE).
- GET /api/export/json
  Exporta usuarios y amistades ACEPTADAS en JSON.

Notas:
- El flujo recomendado de uso está en "Pasos rápidos".
- He elegido ON DELETE CASCADE para posts/comentarios para facilitar pruebas.
- Las amistades se normalizan con columnas usuario_a, usuario_b y un UNIQUE(usuario_a, usuario_b) para evitar duplicados inversos.
- El stored procedure crear_amistad insertará con estado 'PENDIENTE' por defecto.

Siguientes pasos (puedo hacerlos si quieres):
- Convertir frontend a React/CRA/Vite si deseas React específico.
- Añadir autenticación JWT para endpoints.
- Añadir tests y CI.
