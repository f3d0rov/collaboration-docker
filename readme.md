
# Collaboration for docker

This is a [docker-compose](https://docs.docker.com/compose/) application based on [COLLABORATION](https://github.com/f3d0rov/collaboration), a (relatively) old university project of mine. [University of Helsinki MOOC Center's amazing Docker course](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker) was a lot of help in making this.

# Deployment

```bash
docker compose up
```

Once the services start, you should be able to reach the application via `collab.colasloth.com`.

# Issues

Tons! This is not a project designed to be actually deployed, just something for me to train my docker skills with.
- SMTP is disabled so you can't really confirm your registration. Instead, once you created an account, you should go to the `collab-database` container (which is running PostgreSQL), attach to it, open `psql -U postgres`, and manually remove the relevant row from the `pending_email_confirmations` table.
- Database password is stored in 2 separate files (in plaintext no less!): `config/db-config.json` and `docker-compose.yml`. So if you want to change it, you have to change it in two places at once.
- The application itself is probably extremely insecure so exposing it to the internet is not a great idea.

