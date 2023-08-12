## Batch data flow chart

<img width="1250" alt="image" src="https://github.com/FlaschenbookProject/Flashenbook/assets/103317018/5d1b27eb-0e13-4042-985f-c63dd725426a">

외부 데이터(API, 웹스크래핑) → EMR(Spark) → S3 (Data Lake) → EMR(Spark) → Redshift (Data Warehouse) → EMR(Spark) → postgreSQL (production DB) 

## Real-time Data flow chart

<img width="714" alt="image" src="https://github.com/FlaschenbookProject/Flashenbook/assets/103317018/a6cb3d64-97aa-4924-8fb3-2248af1672b3">

앱 생성 데이터(UserInfo, Log) → Kafka → Kinesis Firehose → S3 (Data Lake) → Redshift (Data Warehouse) → postgreSQL (production DB) → Web (Spring Boot) → User