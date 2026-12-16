# Promotion

Code moves in one direction: **dev -> staging -> main**.

- Work lands on `dev` through a pull request.
- `staging` takes changes from `dev` by pull request only.
- `main` takes changes from `staging` by pull request only. `main` is production.
- No direct pushes to `staging` or `main`. No force-push. No branch deletion.
- Deploy from a stage only after its pull request merges. Check the live result at each stage before the next one.
- Never commit secrets. Run `gitleaks` before every push.
