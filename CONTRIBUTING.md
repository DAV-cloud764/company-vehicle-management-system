# Contributing Guidelines

These rules apply to all eight project members.

## 1. Branch policy

- `main` contains the stable, integrated version of the project.
- Do not commit or push directly to `main`.
- Create a separate branch for every task.
- Start from the latest `main` before creating a branch.

Branch naming examples:

```text
feature/frontend-dashboard
feature/frontend-vehicle-form
feature/backend-authentication
feature/backend-bookings-api
fix/booking-time-validation
test/vehicle-availability
docs/update-database-design
```

Use lowercase names and hyphens. Keep branches focused on one task.

## 2. Daily Git workflow

```bash
git switch main
git pull origin main
git switch -c feature/short-task-name

# Make and test your changes

git add .
git commit -m "Add vehicle registration form"
git push -u origin feature/short-task-name
```

Open a pull request on GitHub and set its base branch to `main`.

## 3. Commit messages

Use short, clear, present-tense messages. Examples:

- `Add vehicle registration form`
- `Create booking request endpoint`
- `Validate trip odometer readings`
- `Document booking workflow`

Avoid messages such as `updates`, `final work`, or `fix stuff`.

## 4. Pull request requirements

Every pull request must:

1. Explain what changed and why.
2. Link the GitHub issue being completed (for example, `Closes #12`).
3. State how the change was tested.
4. Pass the relevant CI checks once CI is enabled.
5. Receive at least one review from another team member.
6. Include documentation updates where behaviour, setup or shared interfaces changed.

The author should resolve review comments before requesting a final review.

## 5. Definition of Done

A task is complete only when:

- The acceptance criteria in its issue are met.
- The change runs in the agreed project environment.
- Relevant tests pass.
- No credentials, local environment files or generated build files are committed.
- The pull request is reviewed and merged.
- Required documentation and the member activity log are updated.

## 6. Shared files and integration

- Discuss changes to shared API contracts, database entities or application configuration before implementing them.
- Record important technical choices in `docs/DECISIONS.md`.
- Do not overwrite another member's work. Coordinate when two tasks need the same files.
- Keep pull requests small enough for a teammate to review carefully.

## 7. Secrets and environment files

Never commit passwords, API keys, access tokens, private keys or real production data. Keep local secrets in ignored `.env` files or local application configuration. Commit only safe example configuration such as `.env.example` with placeholder values.

## 8. Activity logs

Every member updates their own file under `activity-logs/` at least once per week. Include assigned work, completed work, pull requests, problems, solutions and next steps.
