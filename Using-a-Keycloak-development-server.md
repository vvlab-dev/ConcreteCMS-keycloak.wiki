You can test the Keycloak authentication by running a development instance of Keycloak via docker.

For example, to create a docker container with:
- container name: keycloak_ccm
- available at http://localhost:8080
- Administrator username: admin
- Administrator password: admin
- Keycloak server version: 26.2.5

You can run this command:

```
docker create --name keycloak_ccm --publish 8080:8080 --env KC_BOOTSTRAP_ADMIN_USERNAME=admin --env KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.2.5 start-dev
```

They you can start that container with

## Starting the Keycloak development server

Simply run

```
docker start keycloak_ccm
```

After a few seconds, you'll be able to access the Keycloak server at http://localhost:8080
