# Twinfield web services (WSDL)

[![Sync](https://img.shields.io/github/actions/workflow/status/solvebeam/twinfield-wsdl/sync.yml?branch=main&label=sync)](https://github.com/solvebeam/twinfield-wsdl/actions/workflows/sync.yml)
[![Last commit](https://img.shields.io/github/last-commit/solvebeam/twinfield-wsdl)](https://github.com/solvebeam/twinfield-wsdl/commits/main)
[![License](https://img.shields.io/github/license/solvebeam/twinfield-wsdl)](LICENSE)

**See also:** [twinfield-openapi](https://github.com/solvebeam/twinfield-openapi) · [twinfield-php](https://github.com/solvebeam/twinfield-php) · [twinfield-js](https://github.com/solvebeam/twinfield-js)

The WSDL files of the Twinfield SOAP web services, formatted with `xmllint --format`. A daily GitHub Action
([`.github/workflows/sync.yml`](.github/workflows/sync.yml)) downloads them, like the REST API definitions in
[twinfield-openapi](https://github.com/solvebeam/twinfield-openapi).

| File | Source |
|---|---|
| `{host}/{service}.wsdl.xml` | `https://{host}.twinfield.com/webservices/{service}?wsdl` |

The files of `accounting` and `accounting2` only differ in the host. The services:

- `BankBookService.svc`
- `BankStatementService.svc`
- `BudgetService.svc`
- `CashBookService.svc`
- `declarations.asmx`
- `DeletedTransactionsService.svc`
- `DocumentService.svc`
- `ebankstatements.asmx`
- `finder.asmx`
- `hierarchies.asmx`
- `matching.asmx`
- `payandcollect.asmx`
- `PeriodService.svc`
- `processxml.asmx`
- `sbr.asmx`
- `session.asmx`
- `TransactionBlockedValueService.svc`
- `versions.asmx`

## Installation

```sh
composer require --dev solvebeam/twinfield-wsdl
npm install --save-dev @solvebeam/twinfield-wsdl
```

The files are in `vendor/solvebeam/twinfield-wsdl/` and `node_modules/@solvebeam/twinfield-wsdl/`. Pin a version or commit: the files change when Twinfield changes them.

## Used by

- [twinfield-php](https://github.com/solvebeam/twinfield-php), the PHP SDK for the Twinfield API
- [twinfield-js](https://github.com/solvebeam/twinfield-js), the JavaScript SDK for the Twinfield API

## License

The [MIT License](LICENSE) covers the files written by SolveBeam (README, workflows, package files). The WSDL files remain the property of Wolters Kluwer and are included for reference only.
