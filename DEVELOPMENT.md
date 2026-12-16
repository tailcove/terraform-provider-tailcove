# Development

## Build and test

Go 1.25 or newer.

```
git clone https://github.com/tailcove/terraform-provider-tailcove
cd terraform-provider-tailcove
go build -o ./bin/terraform-provider-tailcove .
go test ./... -count=1
```

The tests in `internal/provider` run the real Terraform CLI against an in-memory stand-in for the API
(`fakeapi_test.go`), so they need a `terraform` binary on `PATH` (or `TF_ACC_TERRAFORM_PATH`). They cover create,
update, refresh, import, drift (a thing deleted outside Terraform), validation errors, retained secrets and the data
sources. They do not replace a run against a real Tailcove stack; the stand-in must be kept in step with the API
(the OpenAPI document at https://tailcove.dev/docs/api/openapi.json).

To try a build without installing it, point Terraform at it in a CLI config:

```hcl
provider_installation {
  dev_overrides { "tailcove/tailcove" = "/path/to/dir/with/the/binary" }
  direct {}
}
```

## Releasing

A pushed `v*` tag runs `.github/workflows/release.yml`: the tests, then GoReleaser, which attaches the archives and
`..._SHA256SUMS` to a GitHub release (a `-rc` tag makes a pre-release).

**Signing, for the Terraform Registry.** The Registry only takes a release whose checksums file is signed with a GPG key
registered in it. The workflow signs it when the repository has two secrets, and leaves it unsigned (as it is today)
when it has none:

1. Make a key for releases only: `gpg --full-generate-key` (RSA 4096, no expiry or a long one, a passphrase), then
   `gpg --armor --export-secret-keys <KEYID>` for the private half and `gpg --armor --export <KEYID>` for the public half.
2. Add the repository secrets `GPG_PRIVATE_KEY` (the whole armoured private key) and `GPG_PASSPHRASE`
   (Settings, Secrets and variables, Actions). Keep the private key and its passphrase somewhere safe: a lost key means a
   new key and a new registration.
3. Sign in to the [Terraform Registry](https://registry.terraform.io) with GitHub, open **Publish, Provider**, choose this
   repository, and add the **public** key under your namespace's signing keys.
4. Tag a release. The release gets `..._SHA256SUMS.sig` beside `..._SHA256SUMS`, and the Registry picks it up through its
   webhook. The provider's source address then works as written: `source = "tailcove/tailcove"`.

Until then, install from a release archive as the README shows.

