# secret-output

GitHub Action that encrypts or decrypts input data using a provided secret (or cache-backed key), allowing secure transmission of sensitive values between jobs. It accepts an operation type (`encode` / `decode` / `toml-decode` / `cleanup`), input data, and an optional secret for encryption/decryption. The encrypted result is returned as the output.

This solves the problem of GitHub scrubbing or exposing sensitive job outputs across jobs.

## How it works

1. **Obfuscate a secret output**: Use gpg to create an obfuscated output that cannot be read in the logs.
2. **Pass encrypted output as job output**: Use the obfuscated value as a job output.
3. **Decrypt job output and use in another job**: Decrypt the obfuscated output before use.
4. **Cleanup**: Remove cache-backed key material when finished.

## Usage

Include a workflow file in your repository. You can pass a secret via `input.secret`, or use the cache-backed secretless mode (remember to cleanup at the end).

```yaml
on: [push]

jobs:
  setup:
    runs-on: ubuntu-latest
    name: A job to test action to encode secret output
    outputs:
      out: ${{ steps.encode.outputs.out }}
    steps:
      - name: Cache secret
        uses: actions/cache@v4
        with:
          path: ${{ github.workspace }}/.cache_secret/.token
          key: token-secret-output

      - name: Encode secret
        uses: weni-ai/actions-workflows/secret-output@main
        id: encode
        with:
          in: "A LONG DEPLOY SECRETKEY GENERATE IN A STEP"

  another_job:
    runs-on: ubuntu-latest
    name: Another job how use a secret
    needs:
      - setup
    steps:
      - name: Cache secret
        uses: actions/cache@v4
        with:
          path: ${{ github.workspace }}/.cache_secret/.token
          key: token-secret-output

      - name: Decode
        uses: weni-ai/actions-workflows/secret-output@main
        id: decode
        with:
          op: decode
          in: ${{ needs.setup.outputs.out }}

      - name: IF Output decode is equal
        run: |
          if [ "${{ steps.decode.outputs.out }}" != "AAAAAAAA" ] ; then
            echo "Diff in output"
            exit 1
          fi

  cleanup:
    runs-on: ubuntu-latest
    needs:
      - another_job
    steps:
      - name: Cache secret
        uses: actions/cache@v4
        with:
          path: ${{ github.workspace }}/.cache_secret/.token
          key: token-secret-output
      - name: Cleanup Step
        if: always()
        uses: weni-ai/actions-workflows/secret-output@main
        id: decode
```

## Inputs

| Name | Type | Description |
|------|------|-------------|
| `op` | String | Type of operation: `cleanup`, `decode`, `toml-decode`, or `encode`. Defaults to `encode`. |
| `in` | String | Input data. |
| `secret` | String | Secret to encrypt/decrypt data. Optional if cache is used. |
| `log_level` | String | Log level used in action. Defaults to `INFO`. |

[modeline]: # ( vim: set fenc=utf-8 spell spl=en: )
