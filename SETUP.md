# CI Setup Guide — GitHub Actions

This project ships with a GitHub Actions workflow that automatically **builds**,
**tests**, and **smoke-tests** the Conference Booking API every time you push or
open a pull request. This guide explains what the workflow does and how to run
and verify it.

---

## 1. What was added

| File | Purpose |
|------|---------|
| `.github/workflows/ci.yml` | The GitHub Actions workflow definition (the "pipeline"). |
| `SETUP.md` | This guide. |

GitHub automatically discovers any `*.yml` file under `.github/workflows/` and
turns it into a runnable workflow — no extra registration needed.

---

## 2. What the workflow does

The workflow defines **one job** (`build-test`) that runs on a fresh
Ubuntu virtual machine. Here is what each part means.

### Triggers — *when* it runs

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:
```

- **push** → runs whenever you push commits to `main`.
- **pull_request** → runs on PRs targeting `main` (so you see green/red before merging).
- **workflow_dispatch** → adds a **"Run workflow"** button in the Actions tab so you can trigger it by hand.

### Postgres service container — a real database

```yaml
services:
  postgres:
    image: postgres:16
```

Your API uses PostgreSQL and applies EF Core migrations + seeds data **at
startup**. So a build alone wouldn't prove much. The workflow starts a real
PostgreSQL 16 container on `localhost:5432`, and the smoke test boots the API
against it. If a migration is broken, **the workflow fails** — exactly what you want.

### Environment variables — supplying secrets to CI

```yaml
env:
  ConnectionStrings__DefaultConnection: "Host=localhost;Port=5432;..."
  Jwt__SecretKey: "ci-super-secret-key-..."
```

Locally these values come from `appsettings.Development.json`. In CI the app runs
as **Production**, so that file isn't loaded. .NET reads configuration from
environment variables too — the double underscore (`__`) maps to a nested config
key, so `ConnectionStrings__DefaultConnection` fills in
`ConnectionStrings:DefaultConnection`, and `Jwt__SecretKey` fills in `Jwt:SecretKey`.

> These are throwaway CI values, safe to keep in the file. For real secrets you
> would instead use **GitHub repository secrets** (`${{ secrets.MY_SECRET }}`).

### Steps — *what* it does, in order

1. **Checkout repository** — copies your code onto the runner.
2. **Setup .NET 10 SDK** — installs the SDK your project targets (`net10.0`).
3. **Restore dependencies** — `dotnet restore` (downloads NuGet packages).
4. **Build** — `dotnet build -c Release`. Fails on any compiler error.
5. **Run tests (if any)** — runs `dotnet test` only if a `*Tests.csproj` exists.
   You have no test project yet, so this prints a skip message. Add one named
   `*Tests.csproj` and it starts running automatically — no workflow edits needed.
6. **Smoke test** — actually starts the API, waits for it to serve the OpenAPI
   document at `/openapi/v1.json`, then shuts it down. This proves the app boots,
   connects to Postgres, and applies every migration successfully.

---

## 3. How to push it to GitHub

If this repo isn't on GitHub yet, create a repository there first, then:

```powershell
# From C:\Users\Xolisa\ConferenceBookingAPI
git add .github/workflows/ci.yml SETUP.md
git commit -m "Add GitHub Actions CI workflow"

# If you haven't linked a remote yet (replace with your repo URL):
git remote add origin https://github.com/<your-username>/ConferenceBookingAPI.git

git push -u origin main
```

If the remote already exists, just `git push`.

---

## 4. How to test it

### Option A — let a push trigger it (simplest)

1. Push to `main` (or open a PR against `main`).
2. On GitHub, open the **Actions** tab.
3. Click the most recent **CI** run.
4. Click the **build-test** job to watch each step live.
5. ✅ Green check = everything passed. ❌ Red X = open the failing step to read the logs.

### Option B — run it manually

1. Go to the **Actions** tab → select **CI** in the left sidebar.
2. Click **Run workflow** → choose `main` → **Run workflow**.
   (This button exists because of the `workflow_dispatch` trigger.)

### Option C — validate locally before pushing

You can reproduce most of what CI does on your own machine:

```powershell
dotnet restore
dotnet build --configuration Release --no-restore
```

To reproduce the smoke test you need a Postgres reachable at the connection
string in `appsettings.Development.json` (or set the env vars), then:

```powershell
dotnet run --project API
# In another terminal:
curl http://localhost:5000/openapi/v1.json    # or whatever port it prints
```

> Advanced: tools like [`act`](https://github.com/nektos/act) can run the entire
> workflow locally in Docker, but installing Postgres or using the real GitHub
> runners is usually simpler.

---

## 5. Reading the results

- **Each step** shows its own collapsible log. Click a step to expand it.
- A failed step stops the job and is marked ❌; later steps are skipped.
- The **smoke test** step prints `API is up...` on success, or an
  `::error::` annotation (shown at the top of the run) on failure.
- PRs show the workflow status inline, so you get a clear ✅/❌ before merging.

---

## 6. Common issues & fixes

| Symptom | Likely cause / fix |
|--------|--------------------|
| `dotnet-version 10.0.x not found` | The .NET 10 SDK feed wasn't available on the runner. Confirm the version string, or pin a specific patch (e.g. `10.0.100`). |
| Smoke test times out | App failed to reach Postgres or a migration threw. Open the smoke-test log; the API's startup error is printed there. |
| `Jwt:SecretKey` null error | The `Jwt__SecretKey` env var is missing/too short. HS256 needs a sufficiently long key (kept long in the workflow). |
| Port already in use | Only matters locally; the CI runner is clean each time. |

---

## 7. Next steps (optional)

- **Add a test project** (`API.Tests`) so step 5 starts exercising real tests.
- **Add a status badge** to your `README.md`:
  ```markdown
  ![CI](https://github.com/<your-username>/ConferenceBookingAPI/actions/workflows/ci.yml/badge.svg)
  ```
- **Stop committing build output** — your repo currently tracks `API/bin` and
  `API/obj`. Add a `.gitignore` (the standard .NET one) so CI artifacts and
  local builds don't get committed.
