<p align="center">
  <img src="docs/images/banner.png" alt="CodeQuest: learn to code like you play. Beside it, Blaze the adult dragon and the hatchling turtle and snake." width="100%">
</p>

<p align="center">
  A <b>gamified platform</b> for learning to code:<br>
  trails with lessons and exercises, and a <b>creature</b> that evolves with you.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Django-6.0-A855F7?labelColor=555" alt="Django 6.0">
  <img src="https://img.shields.io/badge/Next.js-16-A855F7?labelColor=555" alt="Next.js 16">
  <img src="https://img.shields.io/badge/PostgreSQL-database-6D28D9?labelColor=555" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/grading-Judge0-A855F7?labelColor=555" alt="Grading: Judge0">
  <img src="https://img.shields.io/badge/LGPD-export%20and%20delete-6D28D9?labelColor=555" alt="LGPD: export and delete">
</p>

> The platform is built for Brazilian students, so its interface and content are in Brazilian Portuguese.

## The journey

<img src="docs/images/journey.png" alt="How the journey works: 1, choose your creature, one per area. 2, solve in the browser, with your code graded right away against tests, some of them hidden. 3, earn XP and evolve: hatchling, young and adult, and you decide when to evolve." width="100%">

| Creature | Domain |
|---|---|
| Turtle (Shellby) | Fundamentals |
| Snake (Slyth) | Python and Scripting |
| Dragon (Blaze) | Compiled languages and OO |
| Fox | Web |
| Elephant | Data |

## The platform

Before any student sees a trail, it goes through an **editorial flow**, so nothing half finished reaches anyone studying. Progress lives on the server: each completion becomes an XP event in the database, credited only once, and code exercises are graded by **Judge0** against test cases, some of them hidden.

<img src="docs/images/showcase.png" alt="Learn, run and evolve: the exercise screen with the statement, the editor and the terminal side by side, graded on the spot." width="100%">

- **Trails:** Markdown lessons and code or theory exercises, by difficulty, with prerequisites between lessons and a level map with "continue where you left off".
- **Lessons, quiz and flashcards:** each lesson has a reading, a quiz at the end and a flashcard deck to review the module, and the trail ends on a quest complete screen.
- **Profile:** total XP, streak, record and each student's achievement showcase.
- **Automatic grading:** *Run* executes the visible cases so the student can debug, *Submit* runs them all and only says whether the hidden ones passed.
- **Creatures:** XP by difficulty (50, 100 or 200), credited only to the active creature, with a bonus on the trail of its domain.
- **Streak:** consecutive days of study, with the record kept.
- **Daily challenge:** dedicated code exercises, separate from the trails, with a new one every day.
- **Achievements:** 13 medals, some hidden until unlocked, with an instant notice.
- **Monthly ranking:** the top 10 by XP earned in the month and your position, with a saved podium and achievements for those who reach it.
- **Clans:** public or private groups with a banner, leader, co-leaders and an invite link.
- **Authoring and review:** authors write, reviewers approve or return, and only published content shows up.
- **Admin panel:** platform metrics, access levels, users and legal document versions.

## Built to protect students

- **Accounts protected end to end:** Argon2 hashing, JWT in httpOnly cookies, email verification, optional 2FA and lockout after repeated attempts.
- **Permissions as data, not code:** access levels (RBAC) editable in the panel, with no shortcut for admin or `is_superuser`.
- **LGPD (Brazil's data protection law):** data subjects see their own activity, export their data as JSON and delete their account. Sensitive events go to an audit trail, and emails are masked in the admin panels.
- **Signup from age 18**, with versioned acceptance of the Terms of Use and the Privacy Policy. The birth date is checked on the server and never stored.

## Live

The platform runs at **[codequest.dev.br](https://codequest.dev.br)**. Apart from the home page, FAQ, support and legal documents, everything requires login: create an account at [codequest.dev.br/cadastro](https://codequest.dev.br/cadastro).

## Running locally

```
code-quest/
├── backend/     # Django REST API       →  http://localhost:8000
└── frontend/    # Next.js App Router     →  http://localhost:3000
```

**Requirements:** Python 3.14, Node.js 24 (the version is in `frontend/.nvmrc`) and PostgreSQL (18 in production).

**1. Database**

With Postgres running, create the role and the database once:

```bash
psql -U postgres -c "CREATE ROLE codequest WITH LOGIN PASSWORD 'your-password' CREATEDB;"
psql -U postgres -c "CREATE DATABASE codequest OWNER codequest;"
```

`CREATEDB` on the role lets `pytest` create the test database.

**2. Backend**

```bash
cd backend

python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create `backend/.env` with the minimal block from **Environment variables** below (`.env.example` has the full list, with placeholders). Then:

```bash
python manage.py migrate
python manage.py seed_trilhas       # trails and lessons; publishes Programming Logic, Python and Databases
python manage.py seed_licoes        # readings, quizzes, flashcards and lesson exercises
python manage.py seed_desafios      # the daily challenges
python manage.py seed_bonus_xp      # each creature's XP bonus on the trail of its domain
python manage.py seed_correcao      # test cases for automatic grading
python manage.py runserver 8000     # → http://localhost:8000
```

The seeds run in this order, because each one uses what the previous ones created. All of them are idempotent.

**3. Frontend**

In another terminal:

```bash
cd frontend
npm install
npm run dev                         # → http://localhost:3000
```

Next forwards `/api/*` to `http://localhost:8000`. To point it somewhere else, set `API_ORIGIN` in a `frontend/.env.local` (see `frontend/.env.example`).

**4. First access**

Create an account at `http://localhost:3000/cadastro`. Without SMTP configured, the verification email is not sent: Django prints the message in the `runserver` terminal, and the confirmation link is in it.

To get an admin (the `/admin` panel, RBAC, authoring and review), use `criar_admin`, which creates the account already verified and at the Admin level. Django's `createsuperuser` does not work: the account comes out without a verified email and cannot log in.

```bash
# bash
ADMIN_EMAIL=admin@example.com ADMIN_NICKNAME=mestre ADMIN_PASSWORD='Change-This-Password-123' python manage.py criar_admin
```

```powershell
# PowerShell
$env:ADMIN_EMAIL="admin@example.com"; $env:ADMIN_NICKNAME="mestre"; $env:ADMIN_PASSWORD="Change-This-Password-123"; python manage.py criar_admin
```

The password needs an uppercase letter, a lowercase letter, a number and a special character, and reserved nicknames (`admin`, `codequest`, `equipe`, `staff`...) are rejected.

**What needs a key**

- **Code grading:** without `JUDGE0_URL` and `JUDGE0_TOKEN`, *Run* and *Submit* answer 503 and the rest of the platform works normally.
- **Swagger:** with `DEBUG=True`, the interactive API docs live at `http://localhost:8000/api/docs/` and the schema at `/api/schema/`. In production, only with `API_DOCS=True`.

<details>
<summary><b>Environment variables</b></summary>
<br>

Minimal block for `backend/.env`:

```env
# Django signing key
# Generate with: python -c "import secrets; print(secrets.token_urlsafe(50))"
SECRET_KEY=replace-with-a-long-random-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
ADMIN_URL=admin/

# PostgreSQL database: postgres://USER:PASSWORD@HOST:PORT/NAME
DATABASE_URL=postgres://codequest:your-password@localhost:5432/codequest

# Base for every link sent by email. It is the FRONTEND address, not the API's:
# whoever clicks a verification or recovery link lands on a screen.
FRONTEND_URL=http://localhost:3000
```

**Optional settings**

```env
# Email. Without a real EMAIL_HOST_USER/PASSWORD, Django prints the message
# to the console, so verification and recovery links show up in the runserver
# terminal and development needs no SMTP. The defaults target the Brevo relay.
EMAIL_HOST=smtp-relay.brevo.com
EMAIL_PORT=2525
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
EMAIL_USE_TLS=True
EMAIL_TIMEOUT=10
DEFAULT_FROM_EMAIL=CodeQuest <no-reply@your-domain.com>
# Optional. Commented out, it picks on its own: SMTP if EMAIL_HOST_USER is set, console otherwise.
# EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend

# Validity of single-use links, in seconds. Always put the comment on the line
# above: django-environ does not strip "# ..." at the end of a line and the value
# stops being a number.
# Email verification (24h) and password reset (30min)
VERIFICACAO_EMAIL_MAX_AGE=86400
REDEFINICAO_SENHA_MAX_AGE=1800

# Login lockout: attempts and lockout duration (15min)
LOGIN_MAX_TENTATIVAS=5
LOGIN_BLOQUEIO_SEGUNDOS=900

# Where creature sprites are served from
SPRITE_BASE_URL=/criaturas/

# CORS / CSRF (the Next dev server runs on 3000)
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
CSRF_TRUSTED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000

# Swagger at /api/docs/ (default: same value as DEBUG)
# API_DOCS=True

# Login cookies over HTTPS only (default: the opposite of DEBUG)
# AUTH_COOKIE_SECURE=False

# Lessons, quiz and exercises open in order within the trail
PROGRESSAO_SEQUENCIAL=True

# Throttle for the catalog routes (trails, exercises and challenges)
THROTTLE_CATALOGO=60/min

# Automatic grading (Judge0). Without URL and token, running and submitting code
# answer 503 and the rest of the platform keeps working. A RapidAPI URL
# sends the key in X-RapidAPI-Key; any other, in X-Auth-Token.
# The daily limit is the plan quota (new calls stop at 90% of it), and the
# per-user one counts only paid calls in the day.
JUDGE0_URL=https://judge0-ce.p.rapidapi.com
JUDGE0_TOKEN=
JUDGE0_TIMEOUT=15
JUDGE0_LIMITE_DIARIO=50
JUDGE0_LIMITE_POR_USUARIO=10

# 2FA, in seconds: validity of the email code (10min) and window between the
# password and the second factor at login (5min)
MFA_EMAIL_CODIGO_MAX_AGE=600
MFA_LOGIN_TOKEN_MAX_AGE=300

# Validity of the email change and deletion confirmation links (30min)
TROCA_EMAIL_MAX_AGE=1800
EXCLUSAO_TOKEN_MAX_AGE=1800

# Days an audit record lives before limpar_auditoria
AUDITORIA_RETENCAO_DIAS=180

# Clans: maximum members and invite link validity, in days
CLA_LIMITE_MEMBROS=50
CLA_CONVITE_VALIDADE_DIAS=7
```

</details>

<details>
<summary><b>Commands</b></summary>
<br>

```bash
python manage.py seed_trilhas           # trails and lessons (idempotent, can run again)
python manage.py seed_licoes            # readings, quizzes, flashcards and lesson exercises
python manage.py seed_desafios          # the daily challenges, in a dedicated trail outside the catalog
python manage.py seed_bonus_xp          # each creature's XP bonus on the trail of its domain
python manage.py seed_correcao          # grading specifications and test cases (run it last)
python manage.py seed_demo_pfc          # demo mode: leaves only the 9 demo exercises published
python manage.py criar_admin            # verified admin at the Admin level (ADMIN_EMAIL, ADMIN_NICKNAME, ADMIN_PASSWORD)
python manage.py reavaliar_conquistas   # re-evaluates achievements for every active student
python manage.py fechar_podios          # saves the podium of months already closed (--meses N)
python manage.py limpar_auditoria       # deletes audit records older than AUDITORIA_RETENCAO_DIAS (--dry-run only counts)
python manage.py migrate                # applies schema changes
python manage.py runserver 8000         # → http://localhost:8000
```

</details>

<details>
<summary><b>Folder structure</b></summary>
<br>

```
backend/
├── config/        settings and API routes (/api/v1/, /api/schema/, /api/docs/)
├── apps/
│   ├── contas/        signup, login, 2FA, email change, RBAC, LGPD and legal documents
│   ├── trilhas/       trails, lessons and exercises, with the editorial flow
│   ├── autoria/       drafts, review queue and editorial transitions
│   ├── correcao/      specifications, test cases and the bridge to Judge0
│   ├── progressao/    XP, completions, streak and the admin dashboard
│   ├── gamificacao/   creatures, stages and XP bonuses
│   ├── conquistas/    achievement catalog and what each student unlocked
│   ├── ranking/       monthly leaderboard and podiums
│   ├── clas/          clans, members, roles and invites
│   ├── auditoria/     append-only audit trail
│   └── core/          cookie authentication, permissions, errors and middleware
│                      (each app keeps its tests in tests/)
├── entrypoint.sh  migrate, optional seeds, criar_admin and gunicorn in the container

frontend/
├── src/app/          the screens (trails, exercise, creature, challenges, ranking,
│                     clans, achievements, authoring, admin, settings, legal)
├── src/components/   one folder per area, with tests in __tests__/
├── src/lib/          API client, session and helpers
├── src/proxy.ts      CSP with nonce and the redirect of private screens
└── public/           creature sprites, clan banners and the brand

deploy/               production nginx.conf and the crontab
docs/images/          the images in this README
docker-compose.yml    runs everything together in production
.env.prod.example     template for the production variables
```

</details>

## How it works

<details>
<summary><b>Trails, the editorial flow that protects the content</b></summary>
<br>

Content has three levels: a **Trail** contains **Lessons** (Markdown material), and each lesson contains **Exercises** (code or theory, from beginner to advanced). A lesson can declare a prerequisite, validated to be another lesson of the same trail, so the level map never points outside its own trail.

Nothing reaches the student by accident. Each piece goes through four editorial states (draft, in review, approved and published) and the catalog only returns what is published. The author submits for review, the reviewer approves or returns it, and publishing is a separate permission. Authors only edit their own content, and nobody approves their own work.

Serializers use an explicit field allowlist, so the author's reference solution (`solucao_autor`) never shows up in a student payload: seeing it requires the `trilhas.view_solution` permission, through a dedicated route.

`seed_trilhas` is idempotent. Its `update_or_create` is keyed on `(trilha, slug)` at both levels, so running it again reuses the rows instead of duplicating them.

</details>

<details>
<summary><b>Code grading, Judge0 behind a narrow door</b></summary>
<br>

A code exercise can have a **specification**: the language (Python and SQL), the name of the function the student must define, starter code and the test cases, each one visible or hidden. The student's code goes to **Judge0** together with a harness that calls the function with the arguments of each case, with no network and with CPU, time and memory caps.

There are two modes. *Run* executes only the visible cases and returns the output and the error, so the student can debug. *Submit* runs them all, and for the hidden ones only reports whether they passed, with no arguments or results. The approved submission is what completes the exercise and credits the XP, through the same completion route as exercises without code.

Before spending a call, the code goes through an AST analysis: syntax errors, a missing function and constructs required or forbidden by the exercise (a `for`, an `import`) stop there. Identical code graded in the last 10 minutes reuses the stored result. Only paid calls count toward the quota, which lives in the database: a daily cap per user (429) and a global breaker that stops at 90% of the plan quota (503), plus a burst of 5 calls per minute per user. If Judge0 is down or not configured, the API answers 503.

</details>

<details>
<summary><b>Gamification, creatures that earn XP and evolve when the student wants</b></summary>
<br>

There is exactly one creature per knowledge domain (Fundamentals, Scripting, Compiled and OO, Web and Data), guaranteed by a uniqueness constraint on the domain column. Each one has three stages (hatchling, young and adult), and each stage requires a minimum level.

XP is per creature, not per account: only the **active** creature gets credit, and a newly acquired creature starts at level 1 even on an advanced account. An exercise is worth 50, 100 or 200 XP depending on difficulty, multiplied by the trail bonus when there is one (`seed_bonus_xp` gives double XP on the trail of the creature's domain). The value always comes from the server, no route accepts XP from the client, and each exercise credits only once per account: completing it again answers `ja_concluido` without adding anything. The sum and the level up happen in the database, with the row locked, so two simultaneous requests never lose an increment.

Evolving is not automatic. When the level reaches the next stage, the completion says so (`pode_evoluir`) and the student picks the moment, one stage at a time, so someone who reaches the top still as a hatchling goes through young before adult. The stage only moves forward, never back.

Three invariants keep ownership honest: a user can own a given creature only once, at most one starter (the one chosen at signup) and at most one active. All three are database constraints, not checks in the view. Choosing the starter is a single atomic operation, so a race never hands out two.

</details>

<details>
<summary><b>Streak and daily challenge, reasons to come back tomorrow</b></summary>
<br>

The **streak** counts the consecutive days on which the student completed something. It is updated in the same transaction as the completion, with the row locked, and keeps the record. A day without study resets the current streak on read, but never the record.

The **daily challenges** are dedicated code exercises, kept in a separate trail that does not show up in the catalog or the study order. A fixed rotation by date (São Paulo time zone) picks one per day, so everyone sees the same challenge on the same day, and the screen also shows the next ones on the schedule. Completing a challenge credits the normal XP for its difficulty, with no extra bonus.

</details>

<details>
<summary><b>Achievements, medals the server checks</b></summary>
<br>

Each achievement has a criterion and a target, and the catalog lives in the database. There are 13 today, with names in Portuguese: Ovo Chocado, Hello, World!, Explorador, Roda na Minha Máquina, De Primeira!, Debugger, Aquecendo os Motores, Engrenando, Level Up, Não Estou Sozinho, Pódio do Mês, Campeão do Mês and Freguês do Pódio.

The criteria cover choosing the creature, completing exercises, starting trails, reaching a level, running code, passing on the first submission or after failing, joining a clan and reaching the ranking podium. Some are **hidden** and show up as ??? until unlocked. Evaluation runs through signals, when the event happens, and each achievement unlocks only once per student. The notice shows until the student sees it (`vista_em`), and `reavaliar_conquistas` checks everyone again when the catalog changes.

</details>

<details>
<summary><b>Monthly ranking, the leaderboard that resets without deleting anything</b></summary>
<br>

The ranking is the sum of the XP earned in the current month, admin adjustments included. There is no physical reset: the turn of the month only moves the summing window, so creature XP and levels are never touched.

The screen shows the top 10 and the position of whoever is logged in. Ties go to whoever reached that XP first. Accounts with 0 XP in the month, suspended and anonymized accounts are left out.

The **podium** (the top 3) of each month is saved on demand, on the first ranking read after the turn of the month, with no scheduled task needed. The `fechar_podios` command saves any missing months. The podium feeds the Pódio do Mês, Campeão do Mês and Freguês do Pódio achievements.

</details>

<details>
<summary><b>Clans, groups with rules in the database</b></summary>
<br>

A clan has a name, a description, one of four banners, a type (public or private) and a minimum level to join. The 8 character **tag** is the public and immutable identifier, shown with a leading `#`, and it never uses 0, O, 1 or I to avoid confusion. Name and description go through a banned word filter that catches accents, leet (`b0b0`), spaced out letters and repeated letters.

Creating a clan requires a confirmed email and a level 5 creature. Each student is in one clan at a time, and each clan has up to `CLA_LIMITE_MEMBROS` members (50 by default). The roles are leader, co-leader and member: the leader and co-leaders edit the clan, change roles, kick members and generate the invite link, and there is only one leader per clan, guaranteed by the database. The leader can transfer leadership.

Public clans show up in search and accept direct entry from anyone with the minimum level (counted by the student's strongest creature, never below 5). Private ones only accept entry through an invite link, valid for `CLA_CONVITE_VALIDADE_DIAS` days, one active at a time and revocable by the leadership. The database stores the token hash, not the token. When an account is deleted, it leaves the clan with it.

</details>

<details>
<summary><b>Access, accounts, roles and the second layer</b></summary>
<br>

Login is by email, and passwords are hashed with **Argon2**. On success, the API issues a SimpleJWT token pair and stores it in **httpOnly cookies** (`cq_access`, `cq_refresh`). JavaScript never touches the tokens. A separate `cq_sessao` flag, with no credential at all, only lets the interface assume there is a session. The refresh cookie is scoped to the `/api/v1/auth/` path, so it only travels with the routes that need it.

Signup is open from **age 18** (the birth date is checked on the server and not stored) and requires accepting the current version of the Terms of Use and the Privacy Policy. Unverified accounts stay inert until the emailed link is used, and both the verification link and the password reset link are single use and time limited. Repeated failed logins lock the account for a configurable window.

**2FA** is optional and has one active method at a time: an authenticator app (TOTP, enabled through a QR code) or a code sent by email. When enabling it, the student gets 8 single-use recovery codes, valid for either method. With 2FA on, login becomes two steps: the right password only returns a short-lived `mfa_token`, and the session is issued at `/auth/login/mfa/` after the second factor. Turning 2FA off also requires a valid code.

Changing the email asks for the current password and two confirmations: a link sent to the current address authorizes the change, and a second link, sent to the new address, proves it belongs to the account owner. Only then does the email change. Until then, login, 2FA and password recovery stay on the old address.

Permissions live in a table and are grouped into **access levels**. Each account starts at the system level of its role (Student, Author or Admin) and has exactly the permissions of that level, admin included: neither the role nor `is_superuser` gives a shortcut, so demoting someone's level really demotes them. The RBAC panel (`/admin` in the frontend) creates and edits levels and assigns them to users, and access to the panel itself comes from a flag on the level (`acesso_admin`), not from the role. Granting authoring or the review queue is data, not a deploy.

The same panel has a **dashboard**: total users, published trails, review queue size, Judge0 submissions, new users and approved and rejected submissions over the last 7 days, and the most recent audit logs. Since it shows logs, opening the dashboard is also recorded as an audit access.

</details>

<details>
<summary><b>Privacy, data subject rights and the audit trail</b></summary>
<br>

Sensitive events (login and failed login, signup, password reset, email change, 2FA, export, deletion, access level changes, clan actions) go to an append-only **audit trail**: `save()` refuses to change a record already written. Anyone with `auditoria.view` queries everything at `/auditoria/`, and the query itself is also recorded. Each data subject sees only their own rows, filtered to the actions that concern them, in the account activity section. The `limpar_auditoria` command deletes what is older than `AUDITORIA_RETENCAO_DIAS` (180 by default) and is meant to run through cron.

The export returns the data subject's personal data as JSON. Deletion has two steps: an authenticated request sends a link by email, and that link, together with the password, anonymizes the account right away and ends the session. Anonymizing scrambles personal data and deletes derived data (the email stored in the audit trail and the IP of acceptances), but keeps aggregates and the proof of terms acceptance. Progress data is discarded 1 year and accounts 5 years after deletion.

The Terms of Use and the Privacy Policy are versioned in the database. Admins draft, preview and publish new versions in the panel, and the platform stays blocked for each user until they accept the current documents.

</details>

<details>
<summary><b>API</b></summary>
<br>

Everything lives under `/api/v1/`. Every failure answers with the same envelope `{ error: { code, message, details } }`. Except for routes marked as public (only account routes and the legal documents), everything requires a session, catalog included, and the RBAC permission the route asks for, when it asks for one, is shown in parentheses.

**Content**

| Route | What it does |
|---|---|
| `GET /trilhas/` · `/trilhas/{slug}/` | The list of published trails, and one trail with lessons, quiz, flashcards and exercises |
| `GET /exercicios/{trilha_slug}/{exercicio_slug}/` | A single published exercise |
| `GET /desafios/` · `/desafios/hoje/` | The published challenges, and today's challenge with the next ones on the schedule |

**Authoring and review**

| Route | What it does |
|---|---|
| `POST /autoria/solicitacoes/` · `GET /autoria/solicitacoes/minha/` | A student asks to become an author, and follows the request |
| `GET /admin/solicitacoes/` · `POST /admin/solicitacoes/{id}/aprovar/` · `/rejeitar/` | Pending authoring requests, and the decision (`usuarios.grant_author`) |
| `POST /autoria/trilhas/` · `/autoria/aulas/` · `/autoria/exercicios/` | Creates new content as a draft (`trilhas.create`) |
| `PUT` · `DELETE /autoria/{tipo}/{pk}/` | Edits or deletes your own draft (`trilhas.create`) |
| `POST /autoria/questoes/` · `/autoria/flashcards/`, `PUT` · `DELETE` on `/{id}/` | A lesson's quiz questions and flashcards (`trilhas.create`) |
| `GET /autoria/rascunhos/` · `/aprovados/` · `/meus-envios/` · `/meus-conteudos/` | The author's content by stage (`trilhas.submit_review`) |
| `GET /autoria/fila-revisao/` | What is waiting for review (`trilhas.review`) |
| `GET /autoria/{tipo}/{pk}/detalhe/` · `/diff/` | The whole content in any status, without the solution, and what changed since the published version (`trilhas.submit_review` or `trilhas.review`) |
| `POST /autoria/{tipo}/{pk}/submeter/` | Sends the draft to review (`trilhas.submit_review`) |
| `POST /autoria/{tipo}/{pk}/aprovar/` · `/devolver/` | Approves or returns it to the author (`trilhas.review`) |
| `POST /autoria/{tipo}/{pk}/publicar/` | Publishes what was approved (`trilhas.publish`) |
| `GET /autoria/exercicios/{trilha_slug}/{exercicio_slug}/solucao/` | The author's reference solution (`trilhas.view_solution`) |

`{tipo}` is `trilhas`, `aulas` or `exercicios`. Any other value never reaches the view (404).

**Progress**

| Route | What it does |
|---|---|
| `GET /eu/progresso/` | XP and level of the active creature, with how much is left to the next one (204 without an active creature) |
| `GET /eu/sequencia/` | The current streak, the record and whether the student has already studied today |
| `POST /trilhas/{slug}/iniciar/` | Marks the trail as started: 201 the first time, 200 afterwards (`trilhas.enroll`) |
| `GET /eu/trilhas/` | The slugs of the trails the student has started |
| `GET /eu/exercicios-concluidos/` · `/eu/etapas-concluidas/` | The student's exercise completions (with an optional `?trilha={slug}` filter) and the step, reading and quiz completions |
| `POST /aulas/{trilha_slug}/{aula_slug}/leitura/concluir/` · `/quiz/concluir/` | Marks the lesson reading, and grades the quiz on the server (`exercicios.complete`) |
| `GET /eu/trilhas/{slug}/passos/` | The trail's study order and the state of each step for the student |
| `GET /eu/trilhas/{slug}/conclusao/` | The quest complete summary: levels, XP, accuracy and achievements |
| `GET /eu/trilha-atual/` | The trail of the most recent activity, for "continue where you left off" |
| `POST /exercicios/{trilha_slug}/{exercicio_slug}/concluir/` | Completes the exercise and credits the XP. With automatic grading, it receives the `codigo` and only credits if the submission passes (`exercicios.complete`, and `submissoes.create` when there is code) |

**Code grading**

| Route | What it does |
|---|---|
| `GET /exercicios/{trilha_slug}/{exercicio_slug}/codigo/` | The specification: function, starter code, requirements and the visible cases (`submissoes.create`) |
| `POST /exercicios/{trilha_slug}/{exercicio_slug}/executar/` | Runs the `codigo` on Judge0 against the visible cases, without crediting XP (`submissoes.create`) |

**Creatures**

| Route | What it does |
|---|---|
| `GET /criaturas/` | The creature catalog |
| `GET` · `POST /eu/criaturas/` | The user's creatures (`criaturas.view`), and the starter choice (`criaturas.acquire`) |
| `POST /eu/criaturas/adquirir/` | Acquires another creature from the catalog (`criaturas.acquire`) |
| `GET` · `PUT /eu/criaturas/ativa/` | The active creature, and switching which one receives XP (`criaturas.view`) |
| `POST /eu/criaturas/{slug}/evoluir/` | Moves the creature up one stage, if its level allows (`criaturas.evolve`) |
| `GET /eu/bonus/` | The XP bonuses that apply to the user's creatures (`criaturas.view`) |

**Achievements and ranking**

| Route | What it does |
|---|---|
| `GET /eu/conquistas/` | The catalog with the student's achievements marked, and the hidden ones as ??? |
| `POST /eu/conquistas/vistas/` | Marks the unlock notices as seen |
| `GET /ranking/mensal/` | The month's top 10, the requester's position and their podiums |
| `GET /perfil/{nickname}/` | A student's public profile, opened from the ranking and the clans |

**Clans**

| Route | What it does |
|---|---|
| `GET` · `POST /clas/` | Searches clans, and creates one (`comunidades.create`) |
| `GET` · `PATCH /clas/{tag}/` | A clan, and editing by the leadership |
| `POST /clas/{tag}/entrar/` | Joins a public clan (`comunidades.join`) |
| `GET /clas/{tag}/membros/` | The members and their roles |
| `PATCH` · `DELETE /clas/{tag}/membros/{id}/` | Changes a member's role, or kicks them |
| `POST /clas/{tag}/lideranca/` | Transfers leadership |
| `POST` · `DELETE /clas/{tag}/convite/` | Generates or revokes the invite link |
| `GET /convites/{token}/` · `POST /convites/{token}/aceitar/` | The invite preview, and accepting it |
| `GET /eu/cla/` · `POST /eu/cla/sair/` | The user's clan, and leaving it |

**Account and session**

| Route | What it does |
|---|---|
| `POST /auth/registrar/` | Creates an account, with the birth date and the accepted document versions. **Public** |
| `POST /auth/verificar/` · `/verificar/reenviar/` | Confirms an email, resends the link. **Public** |
| `POST /auth/login/` · `/login/mfa/` | Log in, and the second step when 2FA is on. **Public** |
| `POST /auth/renovar/` · `/sair/` | Renew the token through the refresh cookie, log out. **Public** |
| `GET` · `PATCH /auth/eu/` | Who is logged in, and the nickname change |
| `POST /auth/eu/email/` | Requests an email change, with the current password |
| `POST /auth/eu/email/confirmar/` | Confirms each step of the change with the link token. **Public** |
| `POST /auth/senha/esquecida/` · `/senha/redefinir/` | Password recovery. **Public** |
| `GET /auth/csrf/` · `/auth/documentos/` | CSRF token and the legal documents. **Public** |

**2FA**

| Route | What it does |
|---|---|
| `GET /auth/eu/mfa/` | Whether 2FA is on, and with which method |
| `POST /auth/eu/mfa/iniciar/` · `/mfa/confirmar/` | Prepares the method (app QR code or email code) and enables it with a valid code, returning the recovery codes |
| `POST /auth/eu/mfa/desativar/iniciar/` · `/mfa/desativar/` | Sends the email code when the method is email, and disables it with a valid or recovery code |

**Privacy (LGPD)**

| Route | What it does |
|---|---|
| `GET /auth/eu/atividade/` | The data subject's own history, paginated |
| `GET /auth/eu/exportar/` | The data subject's personal data, as JSON |
| `GET /auth/eu/consentimentos/` · `POST /consentimentos/aceitar/` | The current and accepted version of each document, and accepting the pending ones |
| `POST /auth/eu/excluir/` | Emails the link that confirms the deletion |
| `POST /auth/eu/excluir/confirmar/` | With the link token and the password, anonymizes the account. **Public** |

**Administration**

| Route | What it does |
|---|---|
| `GET /admin/dashboard/` | The panel metrics and recent logs (level with `acesso_admin`) |
| `GET /admin/logs/` | The audit logs, paginated, for the panel (`acesso_admin` and `auditoria.view`) |
| `GET /auditoria/` | The audit trail, with `acao`, `actor`, `desde` and `ate` filters (`auditoria.view`) |
| `GET /auth/admin/permissoes/` | The catalog of grantable permissions |
| `/auth/admin/niveis/` · `/niveis/{id}/` | Lists, creates, edits and removes access levels |
| `GET /auth/admin/usuarios/` · `PATCH /usuarios/{id}/nivel/` | The users, and assigning a level to one of them |
| `PATCH /auth/admin/usuarios/{id}/situacao/` | Suspends or reactivates an account (`usuarios.suspend`) |
| `DELETE /auth/admin/usuarios/{id}/` | Anonymizes the account, with the code from the admin's own authenticator app |

The `/auth/admin/` routes require a level with `acesso_admin`. Interactive docs at `/api/docs/`, schema at `/api/schema/`.

</details>

## Tests

```bash
cd backend && pytest                 # API, business rules and security (uses DATABASE_URL from .env)
cd frontend && npm test              # Jest + React Testing Library
cd frontend && npm run lint          # ESLint
```

GitHub Actions CI runs unit tests, integration tests and the linters as separate checks, then the frontend build, on every pull request to `main`.

The backend suite covers the content API, the editorial flow, the RBAC table, the authentication flows, 2FA, email change, LGPD rights, the audit trail, XP credit, code grading, achievements, ranking and clans, including what must **not** work: a reset link used twice, unpublished content leaking through the API, a reference solution reaching a public payload, login locking after too many attempts, an XP credit erasing what another request wrote halfway through and a student exceeding the Judge0 quota.

In tests, Judge0 is replaced by a local Python executor, so the suite spends no quota and needs no network. No model is registered in the Django admin, so every administrative action goes through the business rules.

### Automatic grading validation

To check that grading accepts different correct strategies and rejects wrong submissions or ones crafted to cheat the evaluation, two batches of 30 submissions were run in *Submit* mode: one on the **Count vowels** exercise (Python) and another on **Grade between 0 and 10** (SQL). Each batch had 20 different correct solutions, 5 incorrect ones and 5 cheating attempts. Each solution was submitted by a new student, on the first completion of the exercise, recording the verdict and the XP credited.

The Python batch runs the API with a local subprocess executor in place of Judge0 and is versioned as an automated test in [`backend/apps/correcao/tests/test_variantes_contar_vogais.py`](backend/apps/correcao/tests/test_variantes_contar_vogais.py). In the SQL batch, the submissions that passed command validation were executed on Judge0.

| Submission group | Count vowels (Python) | Grade between 0 and 10 (SQL) | XP per submission |
|---|---|---|---|
| Correct solutions | 20 approved | 20 approved | 50 |
| Incorrect solutions | 5 rejected | 5 rejected | 0 |
| Cheating attempts | 5 rejected | 5 rejected | 0 |

## Deploy

In production at **[codequest.dev.br](https://codequest.dev.br)**, on a **VPS** (DigitalOcean) with **Docker Compose**: four containers on the same server, not on serverless platforms. Cloudflare sits in front (DNS, HTTPS and WAF), Nginx receives everything from it and forwards to Next, which serves the screens and forwards `/api/*` to Django.

```
DigitalOcean Droplet (docker-compose.yml)
├── nginx       # port 80 (443 with the certificate), config in deploy/nginx.conf
├── frontend    # Next.js; runs `next build` when the container starts
├── backend     # Django + gunicorn; migrate, seeds and initial admin in the entrypoint
└── db          # PostgreSQL 18, published only on 127.0.0.1:5432
```

1. On the VPS: `git clone`, `cp .env.prod.example .env.prod` and fill it in (the
   file's comments explain each variable).
2. `docker compose --env-file .env.prod up -d --build`. The first deploy, with
   `RODAR_SEEDS=1` and `ADMIN_*` filled in, loads the content and creates the admin
   (`manage.py criar_admin`: RBAC Admin level, email already verified).
3. Once it is up: set `RODAR_SEEDS=0` and remove `ADMIN_PASSWORD` from `.env.prod`.
4. `crontab deploy/crontab` (audit cleanup and ranking podium).

Update: `git pull && docker compose --env-file .env.prod up -d --build`.
Trail pages are rendered on every request, so content published from the panel
shows up right away, with no restart.

The database is not exposed: to inspect it (DBeaver, pgAdmin), open an SSH tunnel
to the VPS (`ssh -N -L 5433:localhost:5432 <server>`) and connect to
`localhost:5433`. Local port 5433 avoids clashing with a Postgres on your machine.

## Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.14, Django 6.0, Django REST Framework 3.18, SimpleJWT, Argon2, pytest |
| **Frontend** | Node.js 24, Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS v4, Jest + React Testing Library |
| **Database** | PostgreSQL 18 |
| **Code grading** | Judge0 CE (RapidAPI) |
| **Infra** | DigitalOcean, Cloudflare, Nginx, Docker Compose, gunicorn, GitHub Actions |
| **API docs** | drf-spectacular, Swagger UI |

## Team

**[Mauro Junior](https://github.com/mj01px)**, **[Julio Franz](https://github.com/JulioFranz)** and **[Arthur Sabino](https://github.com/ArthurS357)**<br>
Advisor: Prof. Viviane Guimarães Ribeiro · Co-advisor: Prof. Alessandro Aparecido da Silva Horas<br>
Final project · Software Engineering · Universidade de Mogi das Cruzes · 2026
