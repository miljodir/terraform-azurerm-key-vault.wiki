<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->

<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.

```hcl
module "main" {
  source = "git@github.com:miljodir/terraform-azurerm-key-vault?ref=1.4.0"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.5 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.0, < 6.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.0, < 6.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_network_vars"></a> [network\_vars](#module\_network\_vars) | git@github.com:miljodir/cp-shared.git//modules/public_nw_ips | public_nw_ips/v1 |

## Resources

| Name | Type |
|------|------|
| [azurerm_key_vault.kv](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/key_vault) | resource |
| [azurerm_private_endpoint.kv_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_rg_name"></a> [rg\_name](#input\_rg\_name) | Resource Group name where resources will be deployed | `string` | n/a | yes |
| <a name="input_unique"></a> [unique](#input\_unique) | A unique string that will be used in the names of the resources. Must be 6 characters long | `string` | n/a | yes |
| <a name="input_dns_rg_name"></a> [dns\_rg\_name](#input\_dns\_rg\_name) | Resource Group name where DNS Zone will be deployed | `string` | `"p-dns-pri"` | no |
| <a name="input_enable_private_endpoint"></a> [enable\_private\_endpoint](#input\_enable\_private\_endpoint) | Enable or disable private endpoint for the key vault. Defaults to true. | `bool` | `true` | no |
| <a name="input_enable_rbac_authorization"></a> [enable\_rbac\_authorization](#input\_enable\_rbac\_authorization) | Boolean flag to specify whether Azure Key Vault uses Role Based Access Control (RBAC) for authorization of data actions. | `bool` | `true` | no |
| <a name="input_enabled_for_deployment"></a> [enabled\_for\_deployment](#input\_enabled\_for\_deployment) | Boolean flag to specify whether Azure Virtual Machines are permitted to retrieve certificates stored as secrets from the key vault. | `bool` | `false` | no |
| <a name="input_enabled_for_disk_encryption"></a> [enabled\_for\_disk\_encryption](#input\_enabled\_for\_disk\_encryption) | Boolean flag to specify whether Azure Disk Encryption is permitted to retrieve secrets from the vault and unwrap keys. | `bool` | `false` | no |
| <a name="input_enabled_for_template_deployment"></a> [enabled\_for\_template\_deployment](#input\_enabled\_for\_template\_deployment) | Boolean flag to specify whether Azure Resource Manager is permitted to retrieve secrets from the key vault. | `bool` | `false` | no |
| <a name="input_key_vault_name"></a> [key\_vault\_name](#input\_key\_vault\_name) | Override the name of the Key Vault | `string` | `null` | no |
| <a name="input_location"></a> [location](#input\_location) | location where resources will be deployed | `string` | `"norwayeast"` | no |
| <a name="input_network_acls"></a> [network\_acls](#input\_network\_acls) | Network rules restricing access to the storage account. | <pre>object({<br>    default_action = optional(string, "Deny"),<br>    bypass         = optional(string, "None"),<br>    ip_rules       = optional(list(string), []),<br>    subnet_ids     = optional(list(string))<br>  })</pre> | <pre>{<br>  "bypass": "None",<br>  "default_action": "Deny",<br>  "ip_rules": []<br>}</pre> | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Whether public network access is allowed for this Key Vault. | `bool` | `true` | no |
| <a name="input_purge_protection_enabled"></a> [purge\_protection\_enabled](#input\_purge\_protection\_enabled) | Is Purge Protection enabled for this Key Vault? | `bool` | `false` | no |
| <a name="input_sku_name"></a> [sku\_name](#input\_sku\_name) | The Name of the SKU used for this Key Vault. Possible values are standard and premium | `string` | `"standard"` | no |
| <a name="input_soft_delete_retention_days"></a> [soft\_delete\_retention\_days](#input\_soft\_delete\_retention\_days) | The number of days that items should be retained for once soft-deleted. This value can be between 7 and 90 days. | `number` | `90` | no |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | The ID of the subnet where the Private Endpoint will be deployed | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_key_vault"></a> [key\_vault](#output\_key\_vault) | n/a |
| <a name="output_key_vault_private_endpoint"></a> [key\_vault\_private\_endpoint](#output\_key\_vault\_private\_endpoint) | n/a |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 1.4.0 (2026-07-29)
* PR [#11](https://github.com/miljodir/terraform-azurerm-key-vault/pull/11) - Multi-repo update: support azurerm 5.0

```
Upgrades the module's constraints to work with azurerm 5.0
Fixes breaking changes in the upgrade (if any)
```

## 1.3.1 (2025-09-04)
* PR [#8](https://github.com/miljodir/terraform-azurerm-key-vault/pull/8) - Update deprecated attribute

```
Remove usage of deprecated attribute
```

## 1.3.0 (2025-02-04)
* PR [#7](https://github.com/miljodir/terraform-azurerm-key-vault/pull/7) - removes dns record from module

```
removes dns record from module and the configuration_aliases
```

## 1.2.0 (2025-01-28)
* PR [#5](https://github.com/miljodir/terraform-azurerm-key-vault/pull/5) - Rework logic for acls

```
This will require whoever is running terraform init to also have access to the repository containing the IPs which are to be whitelisted.
The idea is that SQL Servers prefixed "d-" get some automatic firewall openings from certain public IPs.
```

## 1.1.3 (2025-01-28)
* PR [#6](https://github.com/miljodir/terraform-azurerm-key-vault/pull/6) - ignore changes to ttl & tags on dns records

```
ignore changes to ttl & tags on dns records
```

## 1.1.2 (2025-01-15)
* PR [#4](https://github.com/miljodir/terraform-azurerm-key-vault/pull/4) - ignore changes to private_dns_zone_group

```
ignore changes to private_dns_zone_group in private endpoint resources
```

## 1.1.1 (2024-09-02)
* PR [#3](https://github.com/miljodir/terraform-azurerm-key-vault/pull/3) - Multi-repo update: Ensure terraform uses azurerm 4.0 provider

```
Preparation for 4.0 upgrade
```

## 1.0.0 (2023-11-30)
* PR [#1](https://github.com/miljodir/terraform-azurerm-key-vault/pull/1) - Add files for v1

```
Creates v1 tag for existing key vault module
```