<a href="https://tailcove.dev/docs/terraform"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tailcove/.github/main/profile/assets/packages/terraform-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tailcove/.github/main/profile/assets/packages/terraform-light.svg"><img alt="terraform-provider-tailcove: Tailcove Terraform provider. Version, runtime support, size and license." src="https://raw.githubusercontent.com/tailcove/.github/main/profile/assets/packages/terraform-dark.svg" width="100%"></picture></a>

## Introduction

The Tailcove provider manages your sources, uptime monitors and alerts as Terraform code. It goes through the same API as the app, with the same validation and plan limits. Download the archive for your platform from the [latest release](https://github.com/tailcove/terraform-provider-tailcove/releases/latest), point Terraform at the folder you unpacked it into, and set an API token from Settings → API tokens in `TAILCOVE_TOKEN`.

## Installation

```hcl
# ~/.terraformrc
provider_installation {
  dev_overrides { "tailcove/tailcove" = "/path/to/the/folder" }
  direct {}
}

# main.tf
terraform {
  required_providers {
    tailcove = { source = "tailcove/tailcove" }
  }
}

provider "tailcove" {}
```

## Official documentation

Setup, options and examples for Tailcove Terraform provider are in the [Tailcove documentation](https://tailcove.dev/docs/terraform).

## Contributing

Thank you for considering contributing to Tailcove Terraform provider! Please read the [contribution guide](https://github.com/tailcove/.github/blob/main/CONTRIBUTING.md) before you open a pull request.

## Code of conduct

To keep the Tailcove community welcoming to everyone, please review and follow the [Code of Conduct](https://github.com/tailcove/.github/blob/main/CODE_OF_CONDUCT.md).

## Security vulnerabilities

Please review [our security policy](https://github.com/tailcove/.github/blob/main/SECURITY.md) on how to report a security vulnerability. Don't open a public issue for one.

## License

Tailcove Terraform provider is open-source software licensed under the [MIT license](https://github.com/tailcove/terraform-provider-tailcove/blob/main/LICENSE).
