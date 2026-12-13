# Sinew custom package template

A starting point for a [Sinew](https://barpos.github.io/Sinew) package that you publish from your own GitHub repository, without adding it to the [SinewPackages](https://github.com/BarPos/SinewPackages) registry. Anyone can install it with:

```sh
sinew add your-name/your-repo
```

## Start your package

1. Click **Use this template** on GitHub and create your repository.
2. In `sinew.toml`, set `name`, `description` and `licence`. The name is what people `use`: a package called `vat-tools` is used as `vat_tools`.
3. Put your code in `src/lib.snw`. Everything defined at top level is public, except names that start with `_`.
4. Change `use my_package` in `tests/` to your package's name, and write tests for your functions.
5. Put your own name in `LICENSE`, and replace this README with one about your package. The README goes into the archive people download.

## Layout

| Path | What it is |
| --- | --- |
| `sinew.toml` | the package's name, version and dependencies |
| `src/lib.snw` | the package's code |
| `tests/` | tests that `sinew test` runs |
| `.github/workflows/ci.yml` | checks and tests every push and pull request |
| `.github/workflows/release.yml` | publishes a version when you push a version tag |

## Test it

```sh
sinew test
```

A test file passes when every `expect` in it holds (`tests/percent.snw`). A test file with a `.out` file next to it must also print exactly what the `.out` file holds (`tests/greet.snw`). After a change in what a test prints, check the new output and record it with `sinew test --update tests/greet.snw` (with no file named, it records an `.out` file for every test).

Tests can `use` the package by name, because they run inside the package's own folder. To try it from a project on your computer, add it by path:

```sh
cd ../my-report && sinew add my-package --path ../my-package
```

## Publish a version

1. Raise `version` in `sinew.toml`, for example to `0.2.0`, and commit it.
2. Tag the commit with the same version and push the tag:

   ```sh
   git tag v0.2.0
   git push origin v0.2.0
   ```

The release workflow checks that the tag matches `sinew.toml`, runs the tests, packs the package with `sinew pack`, and creates a GitHub release with the archive (`my-package-0.2.0.zip`) attached. A tag that does not match `sinew.toml` stops the release.

To publish by hand instead, run `sinew pack` and attach `.sinew/build/<name>-<version>.zip` to a release tagged `v<version>`.

Published versions never change: to fix one, publish a new version.

## Install it

```sh
sinew add your-name/your-repo             # the newest version
sinew add your-name/your-repo@^0.2        # a version range
```

`sinew add` reads the repository's releases, picks the newest version that fits, checks the archive's SHA-256 against the one GitHub publishes for it, and records the source, version and SHA-256 in `sinew.lock`. In `sinew.toml` the dependency looks like this:

```toml
[dependencies]
my-package = { github = "your-name/your-repo", version = "^0.2.0" }
```

A package from GitHub can depend on registry packages and on other GitHub packages. Packages in the SinewPackages registry can only depend on registry packages.

GitHub allows 60 requests an hour without a token. If `sinew add` or `sinew install` hits that limit, set `GITHUB_TOKEN`.

## Licence

MIT. See [LICENSE](LICENSE).
