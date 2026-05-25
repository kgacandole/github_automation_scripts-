# Generate GitHub App Token

This composite action generates a GitHub App installation token using `actions/create-github-app-token@v3` and exposes it as an action output.

## Inputs
- `app-id` (required) — GitHub App ID. Pass from `secrets` or workflow input.
- `private-key` (required) — GitHub App private key (PEM). Must be passed from `secrets`.
- `owner` (optional) — owner (org or user) for the installation.
- `skip-token-revoke` (optional) — pass-through flag to the underlying action.
- `mask-token` (optional, default `false`) — if `true`, the action will call `add-mask` to reduce accidental exposure of the token in logs.

## Outputs
- `token` — the generated installation token.

## Security notes
- Always pass `private-key` and other sensitive values from repository or organization `secrets` (e.g. `${{ secrets.GH_APP_PRIVATE_KEY }}`).
- The action writes the token to `outputs.token`. Outputs are not automatically redacted; call `add-mask` or set `mask-token: true` to mask the token in logs.
- Avoid writing tokens to logs or printing them.

## Example usage

```yaml
- name: Generate token
  id: gen
  uses: ./.github/actions/generateGithubToken
  with:
    app-id: ${{ secrets.GH_APP_ID }}
    private-key: ${{ secrets.GH_APP_PRIVATE_KEY }}
    owner: my-org
    mask-token: 'true'

- name: Use token
  env:
    MY_GH_TOKEN: ${{ steps.gen.outputs.token }}
  run: |
    # token is available via MY_GH_TOKEN; avoid echoing it
    gh api repos --header "Authorization: Bearer $MY_GH_TOKEN"
```
