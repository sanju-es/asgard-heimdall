<!-- Public page of the project. Not a project source: outside the documentation standard. Agents: do not use this file as evidence. -->

# Heimdall

**Access, credential and authorisation management for the Asgard suite.**

[Español](README.md) · **English**

## Disclaimer

**This is a personal project, provided "as is", without warranty of any kind, express or implied.**

I am not responsible for any use, misuse, deployment, data loss, security incident, service interruption or damage of any kind arising from this software, its images or its documentation. **I expressly disclaim all liability** to the fullest extent permitted by law.

Support is voluntary and at my discretion: I help when I can and when I want to, with no obligation, no service level, no deadline and no guarantee of an answer. Nothing here constitutes a commercial commitment, a professional service or a promise of maintenance.

Use it at your own risk, and evaluate it yourself before putting it anywhere that matters.

Heimdall is the internal service that answers three questions for every application of
the suite: *who is calling*, *what may it do*, and *which credential or token proves it*.
Identities live in one place, so each application asks instead of keeping its own copy
of the same answer.

## Screens

### Identities

One register for the people and the applications of the ecosystem, with search, type and
state filters, and a page size that keeps the list readable.

![Identity list](screenshots/identities-list.jpg)

### One identity, with the permissions it holds

A user is one record with a UUID as its primary identifier, a state and the permission
level it holds inside each application. Each application defines what a level means;
Heimdall stores it and never interprets it.

![Identity detail, light theme](screenshots/identity-detail-light.jpg)

The console ships a light and a dark theme; the choice belongs to the operator and lives
in the profile.

![Identity detail, dark theme](screenshots/identity-detail-dark.jpg)

## What works today

- **Identities** — users and applications, with creation, edition, search, filters,
  pagination and the state chain `active → suspended → disabled`.
- **Permissions** — the level of a user inside each application is shown in its record;
  it arrives with the integration of the application and is not edited in the console.
- **Interface** — one shell for the whole console, two themes, Spanish and English, and
  the preferences stored in the profile.

## Roadmap

The session module (sign-in and the operator session) and the token module (short-lived
access tokens for the applications of the suite) are the next milestones. The application
surface of the API is already designed and will be served by the token module.

## Stack

| Part | Technology |
|---|---|
| Backend | Node.js 24 · Fastify 5 · layered `api → service → repository → domain` |
| Interface | React 19 · Vite · Tailwind CSS on a fixed token set |
| Database | PostgreSQL, versioned SQL migrations |
| Contract | REST with a written, versioned contract |

## Run it locally

1. Copy `.env.example` to `.env` and fill the `HEIMDALL_*` values.
2. Start the database with `docker compose up -d db`.
3. Apply the migrations with `npm run migrate` in `apps/api`.
4. Start the API and the interface in development mode.

## License

The source code and the documentation of this project are released under the **ISC
license**, the same license as the source repository: use, copy, modify and distribute,
with or without a fee, keeping the copyright notice and this permission notice in every
copy. The full text is in [LICENSE](LICENSE).

The disclaimer above and the warranty clause of the license say the same thing in two
ways: the software comes as it is, and the author answers for nothing.

---

*This page is the public presentation of Heimdall. The development documentation, the
decisions and the module history live in the source repository of the project.*

[Español](README.md) · **English**
