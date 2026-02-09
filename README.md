# tftest-action

GitHub Action to download and execute `tftest` for Terraform testing.

## Usage

See the [examples](#examples) section for working examples for reference:

```yaml
- name: Run tftest
  uses: kapetndev/tftest-action@v1
  with:
    version: v0.1.0
    working_directory: ./modules
```

## Examples

### Basic usage

```yaml
- name: Run tftest
  uses: kapetndev/tftest-action@v1
  with:
    working_directory: ./modules
```

### With specific version and format

```yaml
- name: Run tftest
  uses: kapetndev/tftest-action@v1
  with:
    version: v0.1.0
    format: json
    working_directory: ./modules
```

### Capture output

```yaml
- name: Run tftest
  id: tftest
  uses: kapetndev/tftest-action@v1
  with:
    additional_args: --out tftest-results.json
    format: json
    working_directory: ./modules
- name: Process results
  run: |
    cat tftest-results.json
```

## Inputs

| Name | Description | Default | Required |
|------|-------------|---------|:--------:|
| `additional_args` | Additional argument to `tftest` | - | no |
| `format` | Output format: `text` or `json` | - | no |
| `version` | Version of tftest to use | `latest` | no |
| `working_directory` | Base path from which to start testing | - | yes |

## Outputs

| Name | Description |
|------|-------------|
| `tftest-return-code` | Output from tftest execution |

## License

This project is licensed under the [MIT License](LICENSE).
