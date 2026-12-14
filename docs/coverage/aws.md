# AWS pricing-feed coverage

_Generated 2026-12-14_

Raw SKU counts per bucket, and which `sku` shard (if any) ingests them.
Generated weekly by `make profile` against live feeds.

| Bucket | SKUs | Covered by | Coverage | Attrs fingerprint | Sample SKU ids |
| --- | ---: | --- | ---: | --- | --- |
| Compute Instance | 108,464 | aws_ec2 | 100% | availabilityzone, capacitystatus, classicnetworkingsupport, clockSpeed, currentGeneration, dedicatedEbsThroughput, +33 more | `QUMEF4UK3NPT4MN3`, `DBCQPZ6Z853WRE98`, `PSKQUF3DN4PQUY5X` |
| Compute Instance (bare metal) | 13,459 | **UNCOVERED** | — | availabilityzone, capacitystatus, classicnetworkingsupport, clockSpeed, currentGeneration, dedicatedEbsThroughput, +32 more | `TNWBCS5ACPZ2KN5K`, `PKKXPZKDGX8TTETG`, `9ZNF8HF7HCD62DUE` |
| Database Instance | 8,367 | aws_rds | 100% | clockSpeed, currentGeneration, databaseEdition, databaseEngine, dedicatedEbsThroughput, deploymentModel, +25 more | `93HNUUQKMEPVDW8G`, `AS89MVW9EQ98NPCS`, `9TUPTR977JMXWRWK` |
| Serverless | 610 | aws_lambda | 100% | group, groupDescription, lambdaManagedInstanceType, lambdaManagedInstances-RequestType, location, locationType, +5 more | `PMC9N5C923BP22G8`, `Q6YHHV6NT43QBMQY`, `8MV6QCXGTMB3SQSA` |
| (no productFamily) | 285 | **UNCOVERED** | — | feeCode, feeDescription, fromLocation, fromLocationType, fromRegionCode, group, +14 more | `Z8X7XRC6YMB3B8CX`, `SG7CKZDA3VUU22WX`, `TH43ZXH75AC5F7PY` |
| Database Storage | 272 | **UNCOVERED** | — | databaseEdition, databaseEngine, deploymentModel, deploymentOption, engineCode, group, +14 more | `TYAUEGUCCZJVV7J5`, `QBY7T7A4DFW89EFJ`, `9N8GA2WTNXBZXF6T` |
| Dedicated Host | 270 | **UNCOVERED** | — | availabilityzone, capacitystatus, classicnetworkingsupport, clockSpeed, currentGeneration, ecu, +42 more | `SWYFQY6RNJ6NCDEE`, `US76PBRY3DCZYN6N`, `GUSF94EQ4ATETPFP` |
| Provisioned IOPS | 181 | **UNCOVERED** | — | databaseEdition, databaseEngine, deploymentModel, deploymentOption, engineCode, group, +11 more | `HZNNAFUGB668T2AB`, `R9DARCTNKSGFJ38T`, `CSJDFDAZPE4BE5BD` |
| Request | 67 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +5 more | `F24VFUTRVY389U5R`, `NPFD6SEH9MXS8M4J`, `8TR9SADHNBYGFMTW` |
| Provisioned Throughput | 62 | **UNCOVERED** | — | databaseEdition, databaseEngine, deploymentModel, deploymentOption, engineCode, group, +10 more | `S9UF7GMSRKG5ZGXY`, `7TQTD99Y2SEGAXHP`, `W89M6AG9NJ5S4YEF` |
| Data Transfer | 47 | aws_cloudfront | 100% | fromLocation, fromLocationType, fromRegionCode, operation, servicecode, servicename, +5 more | `S89KGB9FHD5TVGSR`, `GV2WFGX37Q9PDSHF`, `U8P37H38743VG7RS` |
| Storage Snapshot | 40 | **UNCOVERED** | — | databaseEdition, databaseEngine, deploymentModel, deploymentOption, engineCode, engineMediaType, +9 more | `FJBXDXSNQ7XGXNKR`, `B2XDPTNXCRU552G7`, `EWNJUQ4BXM8XM9BT` |
| (no productFamily) | 35 | **UNCOVERED** | — | databaseEngine, engineCode, engineMajorVersion, extendedSupportPricingYear, group, groupDescription, +7 more | `RMEDM9YAEZ5RRW4J`, `28U5G3XN9865JMQT`, `A4RUU442DRUZYSHW` |
| Data Transfer | 34 | **UNCOVERED** | — | fromLocation, fromLocationType, fromRegionCode, operation, servicecode, servicename, +5 more | `83K59X2AV5V696PA`, `WW3ZJQMWZXAVGFZV`, `6PZEWA636YBNU2AQ` |
| API Request | 33 | aws_s3 | 100% | group, groupDescription, location, locationType, operation, regionCode, +3 more | `26TUJV6FNGAN44UY`, `GWU4HUHFNSRYMYNK`, `2C7JEQ54QWYYWGZ6` |
| Serverless | 30 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `RN2BPS8XT2GYJ4UF`, `78833EM5YM3WXMT5`, `SW89832HP7DYZ3CG` |
| NAT Gateway | 26 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `54H4BB8WWAQYAKGD`, `DDS5UD2KCEWARJXX`, `DDZS3XJ6RYU538MR` |
| CPU Credits | 25 | **UNCOVERED** | — | databaseEdition, databaseEngine, engineCode, instanceFamily, location, locationType, +5 more | `UVZ2F6FPTBMGJ35R`, `PE7V3XVMH945XXTB`, `ECACTGY58DJ2HQB8` |
| Fee | 21 | **UNCOVERED** | — | feeCode, feeDescription, location, locationType, operation, regionCode, +3 more | `VBHP3NBUHWJHYBZA`, `KJTHJV8KK6PVBZKM`, `PWNMYRK4GT93REV7` |
| System Operation | 19 | **UNCOVERED** | — | ebsAzConfiguration, group, groupDescription, location, locationType, operation, +8 more | `VHV982WPA9H8KRRN`, `U76K6MD4GPND4GAE`, `EBJ5G6KM7HXQUUE9` |
| System Operation | 18 | **UNCOVERED** | — | databaseEngine, engineCode, group, groupDescription, limitlesspreview, location, +7 more | `5Z2UYT8WXMZGM6EY`, `SHATDUXG5H8C5N35`, `A2DPEC4HNY3TS286` |
| Storage | 17 | aws_s3 | 100% | availability, durability, location, locationType, operation, overhead, +6 more | `G76SDFUV63NSS6N2`, `2N3NKSP5AF8HYTS2`, `EXB3YJ6YV5CRH4JN` |
| Storage | 13 | aws_ebs | 100% | ebsAzConfiguration, group, location, locationType, maxIopsBurstPerformance, maxIopsvolume, +10 more | `HY3BZPP2B6K8MSJF`, `JG3KUJMBRGHV3N8G`, `Y9SPZCTH3G5ANJX5` |
| Amazon DynamoDB PayPerRequest Throughput | 10 | aws_dynamodb | 100% | group, groupDescription, location, locationType, operation, regionCode, +4 more | `FGXVD96DKJMUASY3`, `DPHTF5X3CQ3U4JJA`, `2725NFNZDUK4Z7ZV` |
| CPU Credits | 9 | **UNCOVERED** | — | instance, instanceFamilyCategory, location, locationType, marketoption, operatingSystem, +5 more | `39WRJUYHSB2N2ZAK`, `3XWHFAKQQFKM4JSY`, `ZA9GXD8U7NKKZHC8` |
| RDSProxy | 8 | **UNCOVERED** | — | acu, databaseEngine, engineCode, location, locationType, operation, +5 more | `AHVT2C6WP2BB5BXQ`, `FRAHVUJVSQ9JH49R`, `746KK4645QA9UP4N` |
| Amazon DynamoDB Import Data Size | 7 | **UNCOVERED** | — | indexType, location, locationType, operation, performanceTier, regionCode, +5 more | `V54YY5S4S3DECX7A`, `CK2F25VGCTFHKWTE`, `8XVVHYE9FPKFJQE8` |
| (no productFamily) | 6 | **UNCOVERED** | — | ebsAzConfiguration, group, groupDescription, location, locationType, operation, +7 more | `47S977VFHVMKFDRB`, `ZU2XHPVYJ5ZD9JGP`, `EF5DFVP2WSZGN5YY` |
| Storage Snapshot | 6 | **UNCOVERED** | — | location, locationType, operation, regionCode, servicecode, servicename, +3 more | `GHTDRQFFXQZVJNXF`, `TQQM6CHBJQ7MKT24`, `PXAF4HC3TVCEH5XQ` |
| Data Transfer | 4 | **UNCOVERED** | — | fromLocation, fromLocationType, fromRegionCode, operation, servicecode, servicename, +5 more | `RYYTS5ZVVDHWE4WC`, `QP7TRQVACWFWF76K`, `RX66S3KERGV4YBS4` |
| Elastic Graphics | 4 | **UNCOVERED** | — | elasticGraphicsType, gpuMemory, location, locationType, operation, regionCode, +3 more | `J74QHQCMTJZ4DBQG`, `B8S8THNDW6NR86EM`, `42DW5QPNKSF6HTVW` |
| Fee | 4 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `U3HVZF9WJEM7TE55`, `56WG9S5MJEKU8SJ5`, `QUEZ7XDZJJXURBU7` |
| Provisioned IOPS | 4 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `4V475Q49DCKGXQZ2`, `R6PXMNYCEDGZ2EYN`, `P7CSCRKZN8P5MR8C` |
| ServerlessV2 | 4 | **UNCOVERED** | — | databaseEngine, engineCode, location, locationType, operation, regionCode, +4 more | `KG668U3YXJQ6YH9Y`, `TP8SQX8FAU6UNY5B`, `AVKW7ZJP8D72HNQC` |
| Database Storage | 3 | **UNCOVERED** | — | location, locationType, operation, regionCode, servicecode, servicename, +2 more | `TFXQN9PEG62G7A67`, `F3E2EDSYC6ZNW7XP`, `DUA7FNC8NKEMZ7AA` |
| EBS direct API Requests | 3 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +4 more | `9PNNGFWQP7349GGM`, `QRY3U66NSBVRCCHZ`, `TUB3X35AQ4QARUZC` |
| Provisioned Throughput | 3 | **UNCOVERED** | — | ebsAzConfiguration, group, groupDescription, location, locationType, operation, +6 more | `SQUFRQX4K92S4SBB`, `WAXCCMGP7ZPB5CCT`, `BQQPRKXTWVXAMNPF` |
| (no productFamily) | 2 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `9HGBWJU6RANR5U7Y`, `AKFBEQDKQJE2TU7K` |
| Amazon DynamoDB Export Data Size | 2 | **UNCOVERED** | — | location, locationType, operation, regionCode, servicecode, servicename, +2 more | `3ADXMU9RYGKRUA9W`, `3W5BGZNA3M3V96PD` |
| Aurora Global Database | 2 | **UNCOVERED** | — | databaseEngine, engineCode, group, groupDescription, location, locationType, +5 more | `UB3UB2DBZ2EPWCSU`, `WGQEPZSRBYVMTDM9` |
| DDB-Operation-ReplicatedWrite | 2 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `MNQBR5JKF47TW9TE`, `QM7WV2JADZJDV45W` |
| Limitless | 2 | **UNCOVERED** | — | databaseEngine, engineCode, limitlesspreview, location, locationType, operation, +5 more | `DCHS7P8497H7BUPK`, `AHNRC7XWNY95GTJR` |
| Load Balancer | 2 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `T3YPSF6NJ69JWWNM`, `4YYNPC2WZJJXCMPG` |
| Load Balancer-Application | 2 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `BJMX7R52F3VNFNEH`, `U4ACUCANS9BM4R7H` |
| Load Balancer-Network | 2 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `PQ44QRGZYQ87XPN2`, `6CNJHBFSUT74HD2K` |
| ProvisionedRateVolumeInitialization | 2 | **UNCOVERED** | — | ebsAzConfiguration, location, locationType, operation, productType, regionCode, +3 more | `8V6NA8YTE8MAQNES`, `CFVCBBJG3GTKMWBE` |
| Serverless | 2 | **UNCOVERED** | — | databaseEngine, engineCode, location, locationType, operation, regionCode, +3 more | `HK9832HSTD4XQSKN`, `4ZZ835TJ7A3HA6BU` |
| (no productFamily) | 1 | **UNCOVERED** | — | group, location, locationType, operation, regionCode, servicecode, +2 more | `K8332CMWJ3TWD222` |
| API Request | 1 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `C7EPEWE3GFXXDMHR` |
| Amazon DynamoDB On-Demand Backup Storage | 1 | **UNCOVERED** | — | location, locationType, operation, regionCode, servicecode, servicename, +2 more | `EDC5UVDZNFN2S777` |
| Amazon DynamoDB Restore Data Size | 1 | **UNCOVERED** | — | location, locationType, operation, regionCode, servicecode, servicename, +2 more | `Z79SYD7KXFPZZ9SF` |
| Application Status Check | 1 | **UNCOVERED** | — | location, locationType, operation, regionCode, servicecode, servicename, +1 more | `US82U6F2YQD376DZ` |
| Fast Snapshot Restore | 1 | **UNCOVERED** | — | ebsAzConfiguration, location, locationType, operation, productType, regionCode, +3 more | `JMGBAZ4CB88RKXT5` |
| Fee | 1 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `MCUV5B88GT577CFE` |
| RealTime | 1 | **UNCOVERED** | — | group, groupDescription, location, locationType, operation, regionCode, +3 more | `JFNCBB6Y5CDJ9SKY` |

