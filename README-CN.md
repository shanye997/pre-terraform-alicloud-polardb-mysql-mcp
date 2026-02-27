阿里云 PolarDB MySQL MCP Terraform 模块

================================================ 

# terraform-alicloud-polardb-mysql-mcp

[English](https://github.com/alibabacloud-automation/terraform-alicloud-polardb-mysql-mcp/blob/main/README.md) | 简体中文

在阿里云上为 MCP（模型上下文协议）赋能的可视化 OLAP 智能体应用创建完整 PolarDB MySQL 解决方案的 Terraform 模块。此模块实现了[MCP 赋能可视化 OLAP 智能体应用](https://www.aliyun.com/solution/tech-solution/polardb-mysql-mcp)的基础设施要求，提供了包含 VPC 网络隔离、PolarDB 集群设置、账号管理和公网端点配置的完整数据库环境。

## 使用方法

此模块创建适用于 MCP 应用的完整 PolarDB MySQL 环境，包括 VPC、VSwitch、带公网端点的 PolarDB 集群、数据库账号和应用数据库。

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

## 示例

* [完整示例](https://github.com/alibabacloud-automation/terraform-alicloud-polardb-mysql-mcp/tree/main/examples/complete)

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->

## 提交问题

如果您在使用此模块时遇到任何问题，请提交一个 [provider issue](https://github.com/aliyun/terraform-provider-alicloud/issues/new) 并告知我们。

**注意：** 不建议在此仓库中提交问题。

## 作者

由阿里云 Terraform 团队创建和维护(terraform@alibabacloud.com)。

## 许可证

MIT 许可。有关完整详细信息，请参阅 LICENSE。

## 参考

* [Terraform-Provider-Alicloud Github](https://github.com/aliyun/terraform-provider-alicloud)
* [Terraform-Provider-Alicloud Release](https://releases.hashicorp.com/terraform-provider-alicloud/)
* [Terraform-Provider-Alicloud Docs](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs)