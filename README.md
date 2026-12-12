# Brand New Box Drydock Orb

A CircleCI orb for the [Brand New Box](https://brandnewbox.com) workflow.

Based heavily on the [doctl orb](https://circleci.com/orbs/registry/orb/digitalocean/cli).

Check out all the details on [CircleCI](https://circleci.com/orbs/registry/orb/brandnewbox/drydock).

Everything below is required for setup. However you will have to manually add the 2 steps below.

# RspecJunitFormatter

By default, our test suite uses `--format RspecJunitFormatter` to make things look nice for CircleCI. Make sure you have added `gem 'rspec_junit_formatter'` to your Gemfile.

# Rails Credentials

We deploy our applications with secrets encrypted in Rails credentials. In order to unlock those credentials, make sure you set the `RAILS_CREDENTIALS_KEY` in your CircleCI project settings to the appropriate rails key for your deployment.

Everything that follows should already be added through the `DO_BNB_REGISTRY` context. Check out these notes to see how we got here.

# Accessing Your Private Registry

We are taking advantage of [CircleCI's ability to use auth credentials in the image configuration](https://circleci.com/docs/2.0/private-images/) to authenticate with a private registry:

>  If you’re in an environment that doesn’t have doctl or want to use an existing API token, you can simulate what doctl registry login does by using an API token string as the username and password when calling docker login.

To do this, we use two environment variables: `PRIVATE_REGISTRY_USERNAME` and `PRIVATE_REGISTRY_PASSWORD`. We recommend keeping these secure in a CircleCI context and passing that context to the `build-and-push-builder` and `build-and-push-final` jobs.

# Deploying to Digital Ocean Kubernetes Cluster

This orb supports deploying built images into Digital Ocean kubernetes clusters. In order to take advantage of this, your private registry must also be on Digital Ocean. You will also need an environment variable of `DIGITAL_OCEAN_ACCESS_TOKEN`. We recommend keeping this secure in a CircleCI context and passing that context to the `create-deployment` job.

# Running Migrations Before Deployments

Use `drydock/run-migrations` to run migrations once before rolling out your deployments. It creates a one-off Kubernetes Job named `rails-migrate-<sha7>` using the new image and the template deployment's pod spec (by default, `rails-puma-deployment`). It copies the first container's `env`, `envFrom`, and `resources`, along with the pod's `serviceAccountName` and `imagePullSecrets`. If migrations fail, the CircleCI job fails and the deployments don't run.

Add the following jobs to your production workflow, using the same pipeline parameters as your existing deployments and `brandnewbox/drydock@2.3.0` or later. Keep your existing `build-and-push-production` and `test` jobs, and apply the same production branch filters to all three jobs below.

```yaml
workflows:
  devops_flow:
    jobs:
      - drydock/run-migrations:
          name: migrate
          rancher-context: << pipeline.parameters.rancher-context >>
          rancher-namespace: << pipeline.parameters.rancher-namespace >>
          image: << pipeline.parameters.registry >>/<< pipeline.parameters.final-image >>:${CIRCLE_SHA1}
          credentials-key-env-var: RAILS_PRODUCTION_KEY
          context: DO_BNB_REGISTRY
          serial-group: << pipeline.project.slug >>/production-migrate
          requires: [build-and-push-production, test]
      - drydock/create-deployment:
          name: puma-deployment
          rancher-deployment: rails-puma-deployment
          rancher-container: rails-puma-container
          rancher-context: << pipeline.parameters.rancher-context >>
          rancher-namespace: << pipeline.parameters.rancher-namespace >>
          image: << pipeline.parameters.registry >>/<< pipeline.parameters.final-image >>:${CIRCLE_SHA1}
          should-update-credentials: false
          context: DO_BNB_REGISTRY
          requires: [migrate]
      - drydock/create-deployment:
          name: sidekiq-deployment
          rancher-deployment: rails-sidekiq-deployment
          rancher-container: rails-sidekiq-container
          rancher-context: << pipeline.parameters.rancher-context >>
          rancher-namespace: << pipeline.parameters.rancher-namespace >>
          image: << pipeline.parameters.registry >>/<< pipeline.parameters.final-image >>:${CIRCLE_SHA1}
          should-update-credentials: false
          context: DO_BNB_REGISTRY
          requires: [migrate]
```

Set `serial-group` where you invoke the job in your workflow. Overlapping pipelines take turns in the same group, so two migration runs never overlap. The orb can't build this in. Both jobs use the shared `setup-rancher-namespace` command to prepare registry access and credentials; the deployments set `should-update-credentials: false` because the migration job already refreshed the credentials.

The default `migrate-command` is `bundle exec rails db:migrate`, run through `/bin/sh -c "exec ..."`. For apps with tenant databases, override it on the `drydock/run-migrations` entry:

```yaml
migrate-command: bundle exec rails deploy:migrate
```

The migration deadline defaults to `timeout-seconds: 1800`. Keep `no-output-timeout` (default `"35m"`) above that deadline, because logs only print when the Kubernetes Job finishes. You can also set `template-deployment` to use a different deployment, and `should-update-credentials`, `credentials-key-env-var`, and `service-account` work the same way as on `create-deployment`.

Remove the `after_initialize` migrate block from your app's `config/environments/production.rb`. Write migrations that work with the code that's already running: old pods keep serving requests until the rollout finishes. See [#11](https://github.com/brandnewbox/drydock_orb/issues/11) for the earlier boot-time migration setup.

# Notifying Sentry of Deploys

`drydock/notify-sentry-deploy` creates a Sentry release for the commit, sets its commits, finalizes it and records a deploy. It installs Sentry's CLI (the `sentry` npm package) in `cimg/node:lts`. Give it the `SENTRY_RELEASE_CREDENTIALS` context, which holds `SENTRY_AUTH_TOKEN` and `SENTRY_ORG`.

The CLI version comes from, in this order:

1. The `sentry-cli-version` job parameter, for one app only (default empty).
2. The `SENTRY_CLI_VERSION` variable in the `SENTRY_RELEASE_CREDENTIALS` context, for all apps.
3. The default pinned in the orb (`4.6.0`).

To move all apps to a new CLI version, set `SENTRY_CLI_VERSION` in the context. No orb release is necessary.

# CircleCI Credits (2.5.0)

Version 2.5.0 changes three things to use fewer CircleCI credits. To get them, change the orb version in your app to `brandnewbox/drydock@2.5.0`.

## Build cache: inline cache, no Docker layer caching

`build-and-push` no longer turns on Docker layer caching (DLC). DLC costs 200 credits for each build job, which is about 85% of the cost of a typical build. The build uses the BuildKit inline cache instead:

- It builds with `BUILDKIT_INLINE_CACHE=1`, so the pushed image holds its own cache data. No extra registry storage is necessary.
- It uses `--cache-from` with these images: the image that the default branch last pushed (`<image>:<cache-tag>`, for example `brandnewbox/APP-builder:main`), the images of the commit's parents (`<image>:<parent SHA>`), and the images in `cache-from`. Images that do not exist are ignored.
- On the default branch, the job also pushes `<image>:<cache-tag>`. `cache-tag` is empty by default, which means the name of the default branch.

For a `production` target that copies from a builder stage, give the builder image of the same commit:

```yaml
- drydock/build-and-push:
    name: build-and-push-production
    built-image: << pipeline.parameters.registry >>/<< pipeline.parameters.final-image >>:${CIRCLE_SHA1}
    build-target: production
    cache-from: << pipeline.parameters.registry >>/<< pipeline.parameters.builder-image >>:${CIRCLE_SHA1}
```

The build log ends with `Inline cache: N cached of M build steps`. The first build after the upgrade has no cache data to use, so it is slower. The builds after it use the cache.

The inline cache costs time: the build downloads the cached layers from the registry, and the push is slower than with DLC. In the integrity-truck pilot, a builder job took about 4–5 minutes on `medium` (about 45 credits), not about 2 minutes on `large` with DLC (about 240 credits).

If a repo needs DLC, set `docker-layer-caching: true` on its `build-and-push` jobs.

## Skip when only Terraform, GitHub settings or docs change

The orb's jobs first compare the commit with what is already built or deployed. If every file changed since then matches `skip-paths`, the job stops at once with success (`circleci-agent step halt`). The default `skip-paths` is `terraform/ .github/ docs/ *.md`:

- An entry that ends in `/` matches every file below that directory, at the root of the repository.
- Other entries are shell patterns for the full path. `*` also matches `/`, so `*.md` matches Markdown files in all directories.

What each job compares with:

| Job | Compared with |
|---|---|
| `build-and-push` | The nearest earlier commit (first parents, at most 50) that has an image in the registry (`<image>:<sha>`). |
| `run-migrations` | The commit that `template-deployment` runs now (the tag of its first container's image). |
| `create-deployment` | The commit that `rancher-container` in the workload runs now. |
| `notify-sentry-deploy` | The newest Sentry release of the project whose last deploy is in `sentry-environment`. |
| `default-test-steps`, `default-test-steps-parallel` | Nothing on the default branch: the tests never skip there, because an image in the registry does not show that its tests passed. |

On other branches than the default branch, each job also compares with the merge base of the default branch, so a branch skips only when the whole branch changes only skip paths. The test steps on a branch compare only with the merge base.

Because each job compares with what is built or deployed, the changes of an earlier pipeline that failed or that was not run (for example several commits pushed at once) are never left out: the next pipeline builds and deploys them, even when its own commit changes only Terraform.

A job never skips when:

- the registry lookup fails, or no earlier commit has an image;
- the deployed image tag is not a commit SHA, or the commit is not in the repository;
- the diff cannot be computed (no git, a shallow clone, no merge base, the default branch is not known);
- no file changed. So an empty commit always runs the full pipeline.

Renames count as two changes (the old path and the new path).

Which jobs skip, and how:

- `build-and-push`: it does not build. It tags the image of the commit it compared with as this commit's image, so that jobs that use the image (for example your `test` job) can start. If that fails, it builds as usual.
- `run-migrations`, `create-deployment`, `notify-sentry-deploy`: they log in, check out the code, read the deployed commit, compare and halt. So a Terraform-only merge to `main` does not redeploy the same code.
- `default-test-steps` and `default-test-steps-parallel`: on a branch, they check out the code to `/tmp/drydock-src` and halt. Put them first in your `test` job. The test image must have `git`; if it does not, the tests run as usual.
- `run-danger` does not skip.

Each job that halts is marked successful, and the jobs after it still start. That is why each job checks for itself.

To change the patterns, set `skip-paths` on the job (or on `default-test-steps`). To turn the skip off, set `skip-paths: ""`. If the default branch cannot be found from `origin`, set `default-branch`.

The `halt-if-only-skip-paths-changed` command is available for your own jobs. Give it `image` or `deployed-commit-file` (see `check-changed-paths`), and `checkout: true` in a job that does not check out the code.

## Resource classes

| Job | Default `resource-class` |
|---|---|
| `build-and-push` | `medium` (the remote Docker engine is billed at the same class) |
| `run-migrations`, `create-deployment`, `notify-sentry-deploy`, `run-danger` | `small` |

Set `resource-class` on a job to change it.

# Test Jobs

We used to include a bunch of jobs in this orb to perform tests. But it turned into `test-with-x` and `test-with-y` and `test-with-z-but-not-a` over time. So we decided to move all tests to a local level configuration and keep this orb focused on S2I builds and deploying to K8S.

To help ease the transition, those jobs have been archived in [archived_test_jobs.yml](https://github.com/brandnewbox/drydock_orb/blob/master/archived_test_jobs.yml) for reference.

# Updating?

Don't forget to bump the version in `.circleci/config.yml` and in the example in `src/orb.yml` everytime, and add the changes to `CHANGELOG.md`!

Pushing a branch other than `master` publishes dev versions of the orb (`brandnewbox/drydock@dev:alpha` and `brandnewbox/drydock@dev:<first 7 characters of the commit SHA>`). Use one in an app branch to test a change before it is released. Merging to `master` publishes the version in `.circleci/config.yml`.
