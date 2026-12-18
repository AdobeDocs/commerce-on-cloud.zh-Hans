---
title: 配置服务
description: 了解如何在云基础架构上配置Adobe Commerce使用的服务，例如MySQL、Redis和Elasticsearch。
feature: Cloud, Configuration, Services
exl-id: ddf44b7c-e4ae-48f0-97a9-a219e6012492
last-update: 2026-09-01
TQID: 'https://experienceleague.adobe.com/qvCjqNc8E9QGme-zM42vMg-kb1WjwTlWUqjbm-NI2bg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0cc9fc7a7e7c02d42104727aa3fb3dd4430f0888
workflow-type: tm+mt
source-wordcount: '1229'
ht-degree: 0%
---
# 配置服务

`services.yaml`文件定义Adobe Commerce在云基础架构上支持和使用的服务，例如MySQL、Redis或Valkey，以及Elasticsearch或OpenSearch。 您无需订阅外部服务提供商。

>[!NOTE]
>
>`.magento/services.yaml`文件是在项目的`.magento`目录中本地管理的。 在部署期间，云基础架构上的Adobe Commerce使用此配置为目标环境配置支持的服务。 部署后已从远程服务器删除`.magento`目录，因此部署的环境中不存在`services.yaml`。

部署脚本使用`.magento`目录中的配置文件为环境配置配置的服务。 如果某个服务包含在`.magento.app.yaml`文件的[`relationships`](../application/properties.md#relationships)属性中，则该服务对您的应用程序可用。 `services.yaml`文件包含&#x200B;_类型_&#x200B;和&#x200B;_磁盘_&#x200B;值。 服务类型定义服务&#x200B;_name_&#x200B;和&#x200B;_version_。

`.magento/services.yaml`中的服务配置不同于`composer.json`中定义的PHP和编辑器包依赖项，并且锁定在`composer.lock`中。

## 服务更改适用的位置

更改服务配置会导致部署为环境提供更新的服务，这会对以下环境造成影响：

- 所有入门环境，包括生产`master`
- 专业集成环境

{{$include /help/_includes/pro-services-support.md}}

## 默认服务和支持的服务

云基础架构上的Adobe Commerce支持以下服务，您可以为您的项目配置这些服务：

- [ActiveMQ](activemq.md)
- [MySQL](mysql.md)
- [Redis](redis.md)或[Valkey](valkey.md)
- [RabbitMQ](rabbitmq.md)
- [Elasticsearch](elasticsearch.md)
- [OpenSearch](opensearch.md)

>[!NOTE]
>[在可用版本](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/configure/service/rabbitmq#upgrading-the-rabbitmq-service)之间按顺序升级RabbitMQ。 例如，不要直接从3.9升级到4.1。
>
>要确保升级到新版本后在RabbitMQ中重新创建自定义消息队列，请触发完全部署。

## 查看配置的服务和版本

您可以在当前模板[`services.yaml`文件](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml)中查看示例服务定义和磁盘值。 实际的默认服务版本和支持的服务版本取决于您的Adobe Commerce版本和当前的云模板。

以下示例显示了`services.yaml`配置文件中的服务定义：

```yaml
mysql:
    type: mysql:11.8
    disk: 5120

cache:
    type: valkey:9.0

opensearch:
    type: opensearch:3  # minor version not required; uses latest
    disk: 1024

rabbitmq:
    type: rabbitmq:4.3
    disk: 1024

activemq-artemis:
    type: activemq-artemis:2.42
    disk: 1024
```

## 服务值

提供服务ID和服务类型配置`type: <name>:<version>`。 如果服务使用永久存储，则必须提供磁盘值。

使用以下格式：

```yaml
<service-id>:
    type: <name>:<version>
    disk: <value-MB>
```

### `service-id`

`service-id`值标识项目中的服务。 您只能使用小写字母数字字符：`a`到`z`和`0`到`9`，如`valkey`。

此&#x200B;_service-id_&#x200B;值在`.magento.app.yaml`配置文件的[`relationships`](../application/properties.md#relationships)属性中使用：

```yaml
relationships:
    valkey: "valkey:valkey"
```

您可以命名每种服务类型的多个实例。 例如，您可以使用多个Valkey实例，一个用于会话，一个用于缓存。

```yaml
valkey:
    type: valkey:<version>

valkey2:
    type: valkey:<version>
```

重命名`services.yaml`文件中的服务：

- 使用您指定的新名称创建服务之前的现有服务。
- 服务的所有现有数据都会被删除。 Adobe建议您在更改现有服务的名称之前[备份您的入门环境](../storage/snapshots.md)。

### `type`

`type`值指定服务名称和版本。 例如：

```yaml
mysql:
    type: mysql:10.4
```

### `disk`

`disk`值指定要分配给服务的永久磁盘存储的大小（以MB为单位）。 使用永久存储的服务（如MySQL）必须提供磁盘值。 使用内存而非永久存储的服务（如Valkey）不需要磁盘值。

```yaml
mysql:
    type: mysql:10.4
    disk: 5120
```

每个项目的当前默认存储量为5 GB，即5120 MB。 您可以在应用程序及其各项服务之间分配此金额。

## 服务关系

在云基础架构项目上的Adobe Commerce中，在`.magento.app.yaml`文件中配置的服务[关系](../application/properties.md#relationships)决定了应用程序可用的服务。

您可以从[`$MAGENTO_CLOUD_RELATIONSHIPS`](../environment/variables-cloud.md)环境变量检索所有服务关系的配置数据。 配置数据包括服务名称、类型和版本，以及任何所需的连接详细信息，如端口号和登录凭据。

### 验证与本地开发环境的关系

1. 从本地开发环境中，显示活动环境的关系。

   ```bash
   magento-cloud relationships
   ```

1. 确认响应中的`service`和`type`。 响应提供连接信息，如IP地址和端口号。

   >缩写示例响应

   ```yaml
   valkey:
       -
   ...
           type: 'valkey:8.0'
           port: 6379
   opensearch:
       -
   ...
           type: 'opensearch:3'
           port: 9200
   database:
       -
   ...
           type: 'mysql:11.8'
           port: 3306
   ```

### 验证远程环境中的关系

1. 使用SSH登录到远程环境。

1. 列出环境中配置的所有服务的关系配置数据。

   ```bash
   echo $MAGENTO_CLOUD_RELATIONSHIPS | base64 -d | json_pp
   ```

   或者，使用以下`ece-tools`命令查看关系：

   ```bash
   php ./vendor/bin/ece-tools env:config:show services
   ```

1. 确认响应中的`service`和`type`。 响应提供连接信息，如IP地址、端口号以及所需的用户名和密码凭据。

## 服务版本

在云基础架构上部署和测试的版本决定了云基础架构上Adobe Commerce的服务版本和兼容性支持，这些版本有时与Adobe Commerce内部部署支持的版本不同。 请参阅&#x200B;_安装_&#x200B;指南中的[系统要求](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/installation-guide/system-requirements)，获取Adobe已使用特定Adobe Commerce和Magento Open Source版本测试的第三方软件依赖项列表。

### 软件EOL检查

在部署过程中，`ece-tools`包会根据每个服务的生命周期结束(EOL)日期检查已安装的服务版本。

- 如果服务版本在EOL日期后的三个月内，则部署日志中会显示通知。
- 如果EOL日期是过去的时间，则会显示警告通知。

为维护存储安全性，请在已安装的软件版本达到EOL之前更新这些版本。 您可以在[ece-tools&#39; `eol.yaml`文件](https://github.com/magento/ece-tools/blob/develop/config/eol.yaml)中查看EOL日期。

### 迁移到OpenSearch

{{elasticsearch-support}}

对于Adobe Commerce版本2.4.4及更高版本，请参阅[设置OpenSearch服务](opensearch.md)。

## 更改服务版本

您可以升级已安装的服务版本，以便与云环境中部署的Adobe Commerce版本兼容。

不能直接降级已安装服务的服务版本。 但是，您可以使用所需的版本创建服务。 请参阅[降级服务版本](#downgrade-version)。

### 升级已安装的服务版本

您可以通过更新`services.yaml`文件中的服务配置来升级已安装的服务版本。

>[!IMPORTANT]
>
>在云基础架构上的Adobe Commerce上，无法直接将MariaDB从版本10.4升级到11.4。 首先从10.4升级到10.11，然后从10.11升级到11.4。 第一次升级使用`type: mysql:10.11`，第二次升级使用`type: mysql:11.4`。 等待每个部署完成，然后[验证服务版本](#service-relationships)，然后再继续下一次升级。

1. 更改`.magento/services.yaml`文件中服务的[`type`](#type)值：

   > 原始服务定义

   ```yaml
   mysql:
       type: mysql:11.8
       disk: 2048
   ```

   > 更新了服务定义

   ```yaml
   mysql:
       type: mysql:12.3
       disk: 5120
   ```

1. 添加、提交和推送代码更改。

   ```bash
   git add .magento/services.yaml
   ```

   ```bash
   git commit -m "Upgrade MySQL from MariaDB 11.8 to 12.3."
   ```

   ```bash
   git push origin <branch-name>
   ```

### 降级版本

不能直接降级已安装的服务。 您有两个选项：

1. 使用新版本重命名现有服务，这将删除现有服务和数据，并添加新服务和数据。

1. 创建服务并从现有服务中保存数据。

更改服务版本时，必须更新`services.yaml`文件中的服务配置，并更新`.magento.app.yaml`文件中的关系。

#### 通过重命名现有服务来降级服务版本

1. 重命名`.magento/services.yaml`文件中的现有服务并更改版本。

   >[!WARNING]
   >
   >重命名现有服务会替换现有服务并删除所有数据。 如果需要保留数据，请创建一个服务，而不是重命名现有服务。

   例如，要将&#x200B;_mysql_&#x200B;服务的MariaDB版本从版本10.4降级到10.3，请更改现有的&#x200B;_service-id_&#x200B;和&#x200B;_type_&#x200B;配置。

   > 原始`services.yaml`定义

   ```yaml
   mysql:
       type: mysql:10.4
       disk: 5120
   ```

   > 新`services.yaml`定义

   ```yaml
   mysql2:
        type: mysql:10.3
        disk: 5120
   ```

1. 更新`.magento.app.yaml`文件中的关系。

   > 原始`.magento.app.yaml`配置

   ```yaml
   relationships:
       database: "mysql:mysql"
   ```

   > 已更新`.magento.app.yaml`配置

   ```yaml
   relationships:
       database: "mysql2:mysql"
   ```

1. 添加、提交和推送代码更改。

#### 通过创建服务来降级服务

1. 将服务定义添加到具有降级版本规范的项目的`services.yaml`文件中。 请参阅以下示例中的&#x200B;_mysql2_：

   > services.yaml

   ```yaml
   mysql:
       type: mysql:10.4
       disk: 5120
   mysql2:
       type: mysql:10.3
       disk: 5120
   ```

1. 若要使用新服务，请更改`.magento.app.yaml`文件中的关系配置。

   > 原始`.magento.app.yaml`配置

   ```yaml
   relationships:
       database: "mysql:mysql"
   ```

   > 新`.magento.app.yaml`配置

   ```yaml
   relationships:
       database: "mysql2:mysql"
   ```

1. 添加、提交和推送代码更改。

<!-- Last updated from includes: 2026-09-01 10:27:54 -->
