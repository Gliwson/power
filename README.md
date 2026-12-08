# power

REST API (Spring Boot 2.2, JPA, Liquibase) do ewidencji elektrowni i zdarzeń (awarie, remonty)
z wyliczaniem dostępnej mocy. Rozbudowana wersja (Keycloak, Redis, RabbitMQ, frontend):
[Power-mic](https://github.com/Gliwson/Power-mic); środowisko Docker: [docerk-compose-power](https://github.com/Gliwson/docerk-compose-power).

Endpointy: `/powerstations`, `/tasks`.

## Uruchomienie

```bash
./mvnw -Pdev spring-boot:run            # H2 w pliku, konsola: /console
DB_USERNAME=... DB_PASSWORD=... ./mvnw spring-boot:run   # profil prod (domyślny), MySQL
./mvnw -Pdev verify                     # testy (profil dev nie wymaga MySQL)
```

Profil `prod` czyta `DB_URL` (opcjonalnie), `DB_USERNAME`, `DB_PASSWORD` ze zmiennych środowiskowych.
