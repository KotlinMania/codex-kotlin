# npm releases

Use the staging helper in the repo root to generate npm tarballs for a release. For
example, to stage the CLI, responses proxy, and SDK packages for version `0.6.0`:

```bash
./scripts/stage_npm_packages.sh \
  --release-version 0.6.0 \
  --package codex \
  --package codex-responses-api-proxy \
  --package codex-sdk
```

This downloads the native artifacts once, hydrates `vendor/` for each package, and writes
tarballs to `dist/npm/`.

If you need to invoke `codex-cli/scripts/build_npm_package.sh` directly, run
`codex-cli/scripts/install_native_deps.sh` first and pass `--vendor-src` pointing to the
directory that contains the populated `vendor/` tree.

These launchers run `CodexNpmPackages.java` through the repository's Gradle wrapper
and Java 21. Native decompression uses `zstd`; SDK staging uses `pnpm`, and packing
uses `npm`. Release artifact discovery and download use `gh`. The DotSlash manifest
is parsed directly by Java. Staging never publishes a package or changes Git.

Temporary artifacts and command files stay under `build/tmp/npm-packages/`;
`--keep-staging-dirs` retains those package staging directories for inspection.
Explicit staging and output paths must remain inside this repository. For example:

```sh
codex-cli/scripts/install_native_deps.sh --workflow-url "$WORKFLOW_URL" build/npm-native
codex-cli/scripts/build_npm_package.sh \
  --package codex --release-version 0.6.0 \
  --staging-dir build/npm-stage \
  --vendor-src build/npm-native/vendor \
  --pack-output dist/npm/codex-npm-0.6.0.tgz
```

The staging directory must be empty. Build, archive, or packaging failures stop the
command. `--help` lists the supported package and component controls.
