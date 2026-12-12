# Changelog

## 2.5.0

Changes to use fewer CircleCI credits. See "CircleCI Credits (2.5.0)" in the README.

### Changed

- `build-and-push`: Docker layer caching is off by default. The build uses the BuildKit inline cache: it builds with `BUILDKIT_INLINE_CACHE=1` and `--cache-from` the image that the default branch last pushed (`<image>:<cache-tag>`), the images of the commit's parents, and the new `cache-from` images. Default-branch builds also push `<image>:<cache-tag>`.
- `build-and-push`: it logs into the registry before the build (the cache images are pulled from the registry) and reads the password from stdin.
- `build-and-push` runs on `medium`. `create-deployment`, `run-migrations`, `notify-sentry-deploy` and `run-danger` run on `small`.
- `build-and-push`, `run-migrations`, `create-deployment`, `notify-sentry-deploy`, `default-test-steps` and `default-test-steps-parallel` halt with success when every file changed since the built or deployed commit matches `skip-paths` (default `terraform/ .github/ docs/ *.md`). `build-and-push` compares with the nearest earlier commit that has an image in the registry, and then tags that image as this commit's image, so that the test job can start. The deploy and migrate jobs compare with the commit that the workload runs now; `notify-sentry-deploy` with the last release deployed to its environment. On the default branch the test steps never skip. When a lookup or the diff fails, or no file changed, nothing skips.
- `run-migrations` and `create-deployment` now check out the code and read the deployed image (for the skip check). Set `skip-paths: ""` to stop this.

### Added

- `build-and-push` parameters: `docker-layer-caching` (default `false`), `cache-tag`, `cache-from`, `skip-paths`, `default-branch`, `resource-class` (default `medium`).
- `resource-class` parameter (default `small`) on `create-deployment`, `run-migrations`, `notify-sentry-deploy` and `run-danger`.
- `skip-paths` and `default-branch` parameters on `run-migrations`, `create-deployment`, `notify-sentry-deploy`, `default-test-steps` and `default-test-steps-parallel`.
- Commands `check-changed-paths`, `halt-if-only-skip-paths-changed`, `rancher-login` and `find-deployed-commit`. `setup-rancher-namespace` has a new `login` parameter (default `true`).

## 2.4.0 and earlier

See the git history.
