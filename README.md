# xrepo-release-source (repo A)

Demo source repo. Changing `VERSION` on `main` runs `.github/workflows/release.yml`, which:

1. validates `VERSION` (`X.Y.Z`, tag not already used),
2. builds `repo-a-<v>.tar.gz` (contains `VERSION`) and `repo-a-<v>.tar.gz.sha256`,
3. publishes release `v<v>` with both files,
4. mints a short-lived **sender app** token (only `actions:write`, only on the consumer repo) and
   runs `bump-from-a.yml` in `xrepo-release-consumer`.

Needs: repo variable `SENDER_APP_ID`, secret `SENDER_APP_PRIVATE_KEY`.
