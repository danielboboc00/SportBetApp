# SportBetApp

A small web app for managing a list of sports matches and their betting odds. I built it as a university project in 2023 to practise Spring Boot.

## What it does

- Register an account and log in. Passwords are stored as BCrypt hashes.
- See the list of matches, with the odds for a home win, a draw and an away win.
- Add, edit and delete matches.
- Sort by team name. The list shows five matches per page.

It only manages the list. You can't place a bet, and there are no payments, balances or live odds. Every account has the same rights.

![Login page](https://user-images.githubusercontent.com/100337916/217174392-fa68960b-7edc-43c8-a6c8-08de7f5fb82d.jpg)
![Match list](https://user-images.githubusercontent.com/100337916/217174436-215ef344-1448-4e96-825f-00214b84a524.jpg)

## Built with

Java 8, Spring Boot 2.3 (Web, Security, Data JPA), Thymeleaf, Bootstrap, MySQL, Docker Compose.

## Run it

You need JDK 8, Maven and Docker.

```sh
mvn package
docker compose up --build
```

Then open http://localhost:9090 and register an account. The app may restart a few times while MySQL starts up.

The database password in `docker-compose.yaml` is a placeholder for local use.
