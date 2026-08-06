# Sample repositories

Whole working projects. For a job you can paste straight into an existing pipeline, use the **[CI/CD templates](CI-CD-templates)** instead.

## WordPress

* [GitHub Actions](https://github.com/OnTheGoSystems/simple-wordpress-translations-with-ptc-cli) — `.pot` / `.po` / `.mo`

## Ruby on Rails

* [GitHub Actions](https://github.com/OnTheGoSystems/ptc-cli-github-actions-rails) — `config/locales/*.yml`

## JSON files (React, Vue, Angular, …)

* [GitHub Actions](https://github.com/OnTheGoSystems/simple-json-translations)

---

**GitLab users:** there is no public GitLab sample project yet. Use the GitLab job from **[CI/CD templates](CI-CD-templates)** — it is the same recipe `ptc-cli init` prints, and it covers the two things a GitLab pipeline needs that a GitHub one does not: an Alpine image with `bash`/`curl` installed (plus `git` for the push), and a push token that may write to the repository.
