# AI Football Predictions Backend

The Java and Spring Boot backend behind [AI Football Predictions](https://www.predictiifootball.com/). It serves the website and the mobile apps, and is built on the [AI Sports Predictions API](https://www.aisportspredictionsapi.com/), which collects the match data and runs the AI analysis.

This repository only presents the project. The source code is private.

## How it fits together

```mermaid
flowchart LR
    web[Website] --> backend[Spring Boot backend]
    apps[Android and iOS apps] --> backend
    backend --> api[AI Sports Predictions API]
    backend --> db[(MySQL)]
    backend --> mail[SendGrid]
    backend --> push[Firebase Cloud Messaging]
```

## What it does

* **Match data and analyses.** Fixtures, odds, league tables, team and player stats, injuries, lineups, past meetings and the AI analysis of each match.
* **AI daily ticket, bet of the day and statistics.** Today's picks, and how the past ones turned out.
* **Tickets with virtual coins.** Users place tickets, and the backend settles them when the matches end. The coins have no real value and cannot be cashed out.
* **Match archive.** Finished matches keep their score and analysis, so their pages stay online.
* **Accounts.** Sign up with email verification, login, password reset and account deletion.
* **Notifications.** Emails, push messages and an in-app inbox, in 12 languages.

## The AI

The analyses come from the AI Sports Predictions API. For each match, the AI gets all the data collected about it: match details, the league table, a full season of team stats, past meetings, squads and player stats, injuries and suspensions, the lineups once they are announced, and the odds. It works out its own probabilities first, then compares them with the odds.

**Match assistant (coming soon).** A chat about a single match, built with Spring AI. The assistant gets the same match data plus the finished analysis, so users can ask about it, disagree with it and talk through their own ideas. It only talks about that match, and it is told to say when something is missing from the data instead of guessing.

## Tech stack

| Area | Technology |
|---|---|
| Language and framework | Java 17, Spring Boot 4 |
| REST API | Spring MVC, Bean Validation |
| Security | Spring Security, JWT, BCrypt |
| Data | MySQL, Spring Data JPA, Hibernate, Flyway |
| AI | Spring AI |
| Mapping and boilerplate | MapStruct, Lombok |
| Caching and rate limiting | Caffeine, Bucket4j |
| Email and push | SendGrid, Firebase Cloud Messaging |
| Testing | JUnit, Mockito, Spring Boot Test |
| Deployment | Docker, Railway |

## Some design choices

* Fixtures and analyses are refreshed on a schedule and served from memory, so more visitors do not mean more calls to the API.
* Refresh tokens and password reset tokens are stored only as hashes.
* A ticket is paid out only once, even if settlement runs twice.
* Requests are rate limited by IP address and by user.
* Every database change is a versioned Flyway migration.

## Related

* [AI Football Predictions](https://www.predictiifootball.com/), the website
* [ai-football-predictions](https://github.com/gabrielpetrutbadicioiu/ai-football-predictions), the presentation of the website
* [aisportspredictions-api-docs](https://github.com/gabrielpetrutbadicioiu/aisportspredictions-api-docs), documentation and examples for the API

## Copyright

AI Football Predictions is proprietary software. All rights reserved.
