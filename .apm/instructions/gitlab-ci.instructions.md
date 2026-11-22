---
alwaysApply: false
applyTo: "**/.gitlab-ci.yml,**/.gitlab-ci.yml.*,**/.gitlab-ci.yaml,**/.gitlab-ci.yaml.*,**/.gitlab/**/*.yml,**/.gitlab/**/*.yml.*,**/.gitlab/**/*.yaml,**/.gitlab/**/*.yaml.*"
description: GitLab CI conventions
globs: ["**/.gitlab-ci.yml", "**/.gitlab-ci.yml.*", "**/.gitlab-ci.yaml", "**/.gitlab-ci.yaml.*", "**/.gitlab/**/*.yml", "**/.gitlab/**/*.yml.*", "**/.gitlab/**/*.yaml", "**/.gitlab/**/*.yaml.*"]
paths: ["**/.gitlab-ci.yml", "**/.gitlab-ci.yml.*", "**/.gitlab-ci.yaml", "**/.gitlab-ci.yaml.*", "**/.gitlab/**/*.yml", "**/.gitlab/**/*.yml.*", "**/.gitlab/**/*.yaml", "**/.gitlab/**/*.yaml.*"]
trigger: glob
---

# GitLab CI

Follow the [**GitLab** CI/CD YAML reference](https://docs.gitlab.com/ci/yaml/)
and the [**GitLab** CI/CD variables](https://docs.gitlab.com/ci/variables/) alongside these rules, which override them on any conflict.

## To Be Continuous

When a job needs a tool or workflow, use a [**To Be Continuous**](https://gitlab.com/to-be-continuous) component:

1. Pick the `{component}` among `ansible`, `aws`, `azure`, `bash`, `docker`, `gcloud`, `golang`, `gradle`, `helm`, `maven`, `node`, `pre-commit`, `python`, `renovate`, `rust`, `semantic-release`, `sonar`, `terraform`.
2. Take its `{template}`, the component name except `semrel` for `semantic-release`.
3. Read its `inputs` in `https://gitlab.com/to-be-continuous/{component}/-/raw/main/templates/gitlab-ci-{template}.yml`.
4. Include it as `$CI_SERVER_FQDN/to-be-continuous/{component}/gitlab-ci-{template}@<tag>`.

## Includes

- Include external templates with `include: - component:`, over `project:`, `remote:` and `template:`, passing params through `inputs:` and pinning the ref to a tag:

```yaml
- component: gitlab.com/org/template/job@1.5.0
  inputs:
    some-input: value
```

- Use `include: - local:` only for pipeline files in the same repository.

## Jobs

Order the keys like this, omitting the ones you don't need:

1. `extends`
2. `stage`
3. `image`
4. `environment`
5. `needs`
6. `dependencies`
7. `rules`
8. `variables`
9. `before_script`
10. `script`
11. `after_script`
12. `artifacts`
13. `cache`
14. `allow_failure`
15. `interruptible`

- Name jobs `kebab-case`, with `:` as the namespace separator (*e.g.* `semantic-release:dry-run`).
- Set `interruptible: true` globally through `default:`, and `interruptible: false` on release jobs.
- Name variables `SCREAMING_SNAKE_CASE`, and keep secrets in masked or protected CI/CD variables.

## Rules

- Write `rules:` with `if`/`when` pairs, over `only:`/`except:`.
- Block a case with an explicit `when: never`.
- End with `when: on_success` only when the job should run in every remaining context, and with `when: never` for an opt-in job (deploy, release), so it stays off in unmatched pipelines.

Always-on job, blocked on merge requests:

```yaml
rules:
  - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    when: never
  - when: on_success
```

Opt-in job, running only on the default branch:

```yaml
rules:
  - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
    when: on_success
  - when: never
```
