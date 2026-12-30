# AGENTS.md: madbyf-web

Read in this order, then work only through the `job` skill.
1. Run `agent/find-central.sh`; it prints the folder of the central repo (`<central>` below).
2. `<central>/skills/README.md` and the skills: job, web, testing.
3. `agent/service.md`.
4. `agent/jobs/lists/`: take the next unfinished job only, and read its brief in `<central>`.

## Always
- Plan first and wait for `Status: approved` in `agent/jobs/plan-feedback/`.
- Never write in `agent/jobs/verification/`.
- Never edit the central repo from here, or a path in `agent/protected-paths.txt` outside an approved job (otherwise PROPOSE).
- Not decided yet? Put it under "Open questions" in the plan.
- API calls go through one client module with versioned paths.
- Tests are never deleted. Run the tests and the build before finishing a job.

## Git
- Never commit or push to `main` or `test`.
- One branch per job, from `test`: `<feature>/<ref>-<slug>`.
- Open a pull request into `test`. Only the owner merges, and only `test` goes into `main`.
- Never force-push a shared branch or change `.github/`.
