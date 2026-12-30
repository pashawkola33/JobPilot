# JobPilot

Finds entry-level software jobs you can apply to from Romania, scores them against your profile and shows them in Telegram. You apply yourself.

<p>
  <img src="mini-app/screenshots/review.png" width="240" alt="Review screen showing a vacancy with a score of 91 out of 100">
  <img src="mini-app/screenshots/job-details.png" width="240" alt="Vacancy details with the reasons it matched">
  <img src="mini-app/screenshots/applications.png" width="240" alt="List of applications with their statuses">
</p>

- Collects vacancies from Greenhouse, Lever, Ashby, Recruitee, SmartRecruiters and Workday
- Drops senior roles and the wrong locations, scores the rest from 0 to 100
- Tracks applications, interviews and follow-ups

## Run

```bash
git clone https://github.com/pashawkola33/JobPilot.git && cd JobPilot
cp .env.example .env    # change POSTGRES_PASSWORD
docker compose up --build
```

To see results, [connect a Telegram bot](docs/operations.md#telegram-setup).

## Docs

[Configuration](docs/configuration.md) · [How it works](docs/how-it-works.md) · [Operations](docs/operations.md)

Java 21, Spring Boot, PostgreSQL, React. [MIT License](LICENSE).
