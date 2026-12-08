# power

REST API (Spring Boot 2.2, Java 8+, Liquibase, MySQL/H2) do zarządzania elektrowniami i zadaniami (ubytki mocy), z importem danych XML (REMIT UMM).

## Konfiguracja

Profil `prod` (domyślny) wymaga MySQL i zmiennych środowiskowych:

- `DB_PASSWORD` — hasło do bazy (wymagane),
- `DB_USERNAME` — użytkownik (domyślnie `root`).

Profil `dev` używa H2 (`-Dspring.profiles.active=dev`).

## Budowanie

    ./mvnw package        # testy wymagają dostępnej bazy dla contextLoads

Projekt z 2020 r.; Spring Boot 2.2 jest po końcu wsparcia.
