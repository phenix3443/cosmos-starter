<!-- studio-header:start -->
<div align="center">

<a href="https://github.com/panghuli-studio"><img src="https://avatars.githubusercontent.com/u/314172019?v=4" alt="cosmos-starter" width="88" height="88"></a>

# cosmos-starter

**Cosmos project template.**

<a href="#overview">Overview</a> · <a href="#development">Development</a> · <a href="#license">License</a> · <a href="#support">Support</a> · <a href="https://github.com/phenix3443/cosmos-starter/issues">Issues</a>

<a href="https://github.com/phenix3443/cosmos-starter/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>

</div>
<!-- studio-header:end -->

<a id="overview"></a>
<a id="cosmos-starter"></a>

## Overview

cosmos project template

| Path                                         | Content                                            |
| -------------------------------------------- | -------------------------------------------------- |
| `proto/`                                     | Protobuf definitions (`greeter`), managed with Buf |
| `greeter/`                                   | Generated Go and gRPC code                         |
| `cmd/greeter_server/`, `cmd/greeter_client/` | Example gRPC server and client                     |

<a id="development"></a>

## Development

| Command                   | Purpose                                                         |
| ------------------------- | --------------------------------------------------------------- |
| `make proto-gen`          | `buf generate proto`                                            |
| `make proto-format`       | `buf format -w`                                                 |
| `make proto-format-check` | `buf format --diff --exit-code`                                 |
| `make build`              | Build `build/bin/greeter_server` and `build/bin/greeter_client` |
| `make lint`               | `golangci-lint run --fix`                                       |
| `make unit_test`          | `go test`                                                       |

`.github/workflows/lint.yml` runs golangci-lint and buf lint on pushes to `main` and `develop` and on pull requests.

<a id="license"></a>

## License

[MIT](LICENSE)

<a id="support"></a>

## Support

<!-- studio-support:start -->
<div align="center">

<a href="https://github.com/sponsors/panghuli-studio"><img src="https://img.shields.io/badge/GitHub-Sponsors-30363d?style=for-the-badge&amp;logo=githubsponsors&amp;logoColor=EA4AAA" alt="GitHub Sponsors" height="28"></a>
<a href="https://paypal.me/phenix3443"><img src="https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&amp;logo=paypal&amp;logoColor=white" alt="PayPal" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=wechat"><img src="https://img.shields.io/badge/WeChat-07C160?style=for-the-badge&amp;logo=wechat&amp;logoColor=white" alt="WeChat Pay" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=alipay"><img src="https://img.shields.io/badge/Alipay-1677FF?style=for-the-badge&amp;logo=alipay&amp;logoColor=white" alt="Alipay" height="28"></a>

</div>
<!-- studio-support:end -->
