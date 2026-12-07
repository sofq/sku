# Azure pricing-feed coverage

_Generated 2026-12-07_

Raw SKU counts per bucket, and which `sku` shard (if any) ingests them.
Generated weekly by `make profile` against live feeds.

| Bucket | SKUs | Covered by | Coverage | Attrs fingerprint | Sample SKU ids |
| --- | ---: | --- | ---: | --- | --- |
| Virtual Machines / Virtual Machines | 672 | azure_vm | 100% | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Standard_E4-2as_v6`, `Standard_E64-16s_v5`, `Standard_E64-16ds_v4` |
| Storage / Storage | 61 | azure_blob | 100% | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Priority Object Replication`, `Hot_LRS_Data_Stored_10 TB`, `` |
| Foundry Models / Foundry Models | 40 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `54 opt Dz`, `gpt img 1.5 out img DZ`, `Grok 7 Inp DZone` |
| SQL Database / SQL Database | 22 | azure_sql | 100% | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `14 vCore`, `SQLDB_GP_Compute_Gen5_32`, `SQLDB_BC_Compute_Gen5_32` |
| Azure Database for PostgreSQL / Azure Database for PostgreSQL | 15 | azure_postgres | 100% | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `2m vCore`, `Basic`, `AzureDB_PostgreSQL_Flexible_Server_General_Purpose_Ddsv4Series_Compute` |
| Azure Monitor / Azure Monitor | 15 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Foundry Tools / Foundry Tools | 14 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | ``, `Voice Live BYO Custom Speech Audio Input`, `Commitment Tier STT AddOn Azure 50K` |
| Microsoft Fabric / Microsoft Fabric | 13 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Data Warehouse Accelerated`, `Digital Twin Builder OD`, `SSIS in Fabric OD` |
| Redis Cache / Redis Cache | 13 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Azure_Redis_Cache_Enterprise_E100`, `Azure_Managed_Redis_Compute_Optimized_X1`, `Azure_Redis_Cache_Enterprise_E1_Internal` |
| Azure App Service / Azure App Service | 12 | azure_functions | 100% | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | ``, `Azure_App_Service_Premium_v3_Plan_Linux_P3mv3`, `Azure_App_Service_Premium_v4_Plan_Linux_P5mv4` |
| PlayFab / PlayFab | 10 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Consumption Extended`, `Consumption Standard` |
| Cloud Services / Cloud Services | 8 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | ``, `Standard_G1`, `Standard_D2_v2` |
| SQL Managed Instance / SQL Managed Instance | 8 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `64 vCore`, `1 vCore`, `` |
| Azure Database for MySQL / Azure Database for MySQL | 7 | azure_mysql | 100% | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `AzureDB_MySQL_General_Purpose_Compute_Gen5`, `AzureDB_MySQL_Flexible_Server_Confidential_Compute_ECadsv6_Series`, `Storage` |
| Azure Cosmos DB / Azure Cosmos DB | 6 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `2 vCore - burstable`, ``, `Azure Cosmos DB Materialized Views Builder D4s` |
| Azure Synapse Analytics / Azure Synapse Analytics | 6 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | ``, `SQL_DW100c` |
| Network Watcher / Network Watcher | 5 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Quantum Computing / Quantum Computing | 5 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Data Lake Store / Data Lake Store | 4 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure NetApp Files / Azure NetApp Files | 3 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Flexible Service Level`, `NetApp_Ultra_1 PiB` |
| ExpressRoute / ExpressRoute | 3 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| HDInsight / HDInsight | 3 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `E96d v5`, `Standard_E96a v4` |
| Notification Hubs / Notification Hubs | 3 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Phone Numbers / Phone Numbers | 3 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `CN`, `AR`, `DE` |
| Virtual Machines Licenses / Virtual Machines Licenses | 3 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `7 vCPU VM`, `192-vCPU VM` |
| Azure API for FHIR / Azure API for FHIR | 2 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | ``, `Free Triage Session` |
| Azure Analysis Services / Azure Analysis Services | 2 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure Container Apps / Azure Container Apps | 2 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure Firewall / Azure Firewall | 2 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | ``, `Premium Malware Protection` |
| Azure Kubernetes Service / Azure Kubernetes Service | 2 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Automatic` |
| Azure Managed Instance for Apache Cassandra / Azure Managed Instance for Apache Cassandra | 2 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Apache_Cassandra_Standard_E4s_v4`, `Apache_Cassandra_Standard_L8as_v3` |
| Backup / Backup | 2 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `ADLS Gen2 Vaulted` |
| Microsoft Defender for Cloud / Microsoft Defender for Cloud | 2 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Virtual WAN / Virtual WAN | 2 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| App Configuration / App Configuration | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Application Gateway / Application Gateway | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Application Insights / Application Insights | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Automation / Automation | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure Blockchain / Azure Blockchain | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure Cognitive Search / Azure Cognitive Search | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Basic CC` |
| Azure Data Factory v2 / Azure Data Factory v2 | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure Databricks / Azure Databricks | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure Grafana Service / Azure Grafana Service | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure Machine Learning / Azure Machine Learning | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Llama-4-Scout-17B-16E-In` |
| Azure Maps / Azure Maps | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure Purview / Azure Purview | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Azure Spring Cloud / Azure Spring Cloud | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Container Instances / Container Instances | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Dynamics 365 for Customer Insights / Dynamics 365 for Customer Insights | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Event Grid / Event Grid | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Event Hubs / Event Hubs | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Log Analytics / Log Analytics | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Microsoft Copilot Studio / Microsoft Copilot Studio | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Pay As You Go` |
| Microsoft Defender / Microsoft Defender | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Analytics Logs` |
| SMS / SMS | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `CA` |
| SQL Server Stretch Database / SQL Server Stretch Database | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Sentinel / Sentinel | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Pay-as-you-go` |
| Service Bus / Service Bus | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Syntex / Syntex | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `Syntex Backup` |
| Time Series Insights / Time Series Insights | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| VPN Gateway / VPN Gateway | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |
| Voice / Voice | 1 | **UNCOVERED** | — | armRegionName, armSkuName, currencyCode, effectiveEndDate, effectiveStartDate, isPrimaryMeterRegion, +17 more | `` |

