Alicloud PolarDB MySQL MCP Terraform Module

================================================ 

# terraform-alicloud-polardb-mysql-mcp

English | [简体中文](https://github.com/alibabacloud-automation/terraform-alicloud-polardb-mysql-mcp/blob/main/README-CN.md)

Terraform module which creates a comprehensive PolarDB MySQL solution for MCP (Model Context Protocol) empowered visual OLAP intelligent agent applications on Alibaba Cloud. This module implements the infrastructure requirements for [MCP empowers visual OLAP intelligent agent applications](https://www.aliyun.com/solution/tech-solution/polardb-mysql-mcp), providing a complete database environment with VPC network isolation, PolarDB cluster setup, account management, and public endpoint configuration.

## Usage

This module creates a complete PolarDB MySQL environment suitable for MCP-enabled applications, including VPC, VSwitch, PolarDB cluster with public endpoint, database account, and application database.

```terraform
module "polardb_mysql_mcp" {
  source = "alibabacloud-automation/polardb-mysql-mcp/alicloud"

  common_config = {
    name_prefix = "my-mcp-app"
    environment = "production"
  }

  vpc_config = {
    cidr_block = "192.168.0.0/16"
  }

  vswitch_config = {
    cidr_block = "192.168.0.0/24"
  }

  polardb_config = {
    db_type           = "MySQL"
    db_version        = "8.0"
    creation_category = "SENormal"
    storage_space     = 100
    db_node_class     = "polar.mysql.g1.large.c"
    pay_type          = "PostPaid"
    storage_type      = "ESSDAUTOPL"
    security_ips      = ["192.168.1.0/24"]
  }

  account_config = {
    account_name     = "mcp_user"
    account_password = "YourSecurePassword123!"
    account_type     = "Super"
  }

  database_config = {
    db_name            = "mcp_database"
    character_set_name = "utf8"
  }
}
```

## Examples

* [Complete Example](https://github.com/alibabacloud-automation/terraform-alicloud-polardb-mysql-mcp/tree/main/examples/complete)

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->

## Submit Issues

If you have any problems when using this module, please opening
a [provider issue](https://github.com/aliyun/terraform-provider-alicloud/issues/new) and let us know.

**Note:** There does not recommend opening an issue on this repo.

## Authors

Created and maintained by Alibaba Cloud Terraform Team(terraform@alibabacloud.com).

## License

MIT Licensed. See LICENSE for full details.

## Reference

* [Terraform-Provider-Alicloud Github](https://github.com/aliyun/terraform-provider-alicloud)
* [Terraform-Provider-Alicloud Release](https://releases.hashicorp.com/terraform-provider-alicloud/)
* [Terraform-Provider-Alicloud Docs](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs)