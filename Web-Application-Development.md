**LAB1 - Database Initialization**
- [1.1 - Create an Astra Account](#11---create-an-astra-account)
- [1.2 - Create an Astra Token](#12---create-an-astra-token)
- [1.3 - Open your Environment](#13---open-your-environment)
- [1.4 - Setup Astra CLI](#14---setup-astra-cli)
- [1.5 - Create Database](#15---create-database)
- [1.6 - Create Schema](#16---create-schema)
- [1.7 - Import Dataset](#17---import-dataset)

**LAB2 - User Interface**
- [2.1 - Configuration](#21---configuration)
- [2.2 - Start Application](#22---start-application)
- [2.3 - Netlify Functions](#23---netlify-functions)
- [2.4 - Netlify Deployment](#24---netlify-deployment)

### Lab1 - Database Initialization

#### 1.1 - Create an Astra Account

**Datastax Astra:**
Datastax Astra is a cloud-native, fully managed database-as-a-service (DBaaS) based on Apache Cassandra. It provides a scalable, performant and highly available database solution without the operational overhead of managing Cassandra clusters. Astra supports both SQL and NoSQL APIs, and includes features like backup and restore, monitoring and alerting, and access control. It enables developers to focus on application development while the database infrastructure is managed by Datastax.

- `✅ 1.1.a` - Access [https://astra.datastax.com](https://astra.datastax.com) and register with `Google` or `Github` account

![](https://github.com/DataStax-Academy/cassandra-for-data-engineers/blob/main/images/setup-astra-1.png?raw=true)

#### 1.2 - Create an Astra Token

- `✅ 1.2.a` Locate `Settings` (#1) in the menu on the left, then `Token Management` (#2) 

- `✅ 1.2.b`Select the role `Organization Administrator` before clicking `[Generate Token]`

![](https://github.com/DataStax-Academy/cassandra-for-data-engineers/blob/main/images/setup-astra-2.png?raw=true)

- `✅ 1.2.c` - Copy your token in the clipboard. With this token we will now create what is needed for the training.

![](https://github.com/DataStax-Academy/cassandra-for-data-engineers/blob/main/images/setup-astra-3.png?raw=true)

#### 1.3 - Open your Environment

**Gitpod:**
Gitpod is a cloud-based integrated development environment (IDE) that allows developers to build, test and run applications directly in their web browser. It provides preconfigured dev environments for GitHub projects, so developers can start coding immediately without setting up local environment. Gitpod saves time and streamlines the development process.

> `✅ 1.3.a` ↗️ _Right Click and select open as a new Tab..._
>
> [![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/DataStax-Academy/cassandra-for-data-engineers)

#### 1.4 - Setup Astra CLI

**Astra CLI:** The Astra CLI is a command-line interface (CLI) tool for managing Apache Cassandra databases hosted on Datastax Astra. It allows developers to perform tasks like creating and managing databases, executing Cassandra queries, and managing security and access control. The Astra CLI simplifies database management and provides an alternative to the Astra web interface, enabling automation and integration with other tools and workflows.

- `✅ 1.4.a` **Locate the terminal called `setup` and check that the CLI is available**

```
astra --version
```

> 🖥️ `output`
>
> ```
> gitpod /workspace/cassandra-for-data-engineers (main) $ astra --version
> 0.2
> ```

- `✅ 1.4.b` **Trigger the setup command**

```
astra setup
```

> 🖥️ `output`
>
> ```
>     _____            __                  
>    /  _  \   _______/  |_____________    
>   /  /_\  \ /  ___/\   __\_  __ \__  \  
>  /    |    \\___ \  |  |  |  | \// __ \_ 
>  \____|__  /____  > |__|  |__|  (____  /
>          \/     \/                   \/ 
>            Version: 0.2
> 
>  -----------------------
>  ---      SETUP      ---
>  -----------------------
> 
> $ Enter an Astra token:
> ```

- `✅ 1.4.c` **Provide your token as asked (starting witg AstraCS:..)**

> 🖥️ `output`
>
> ```
> [OK]    Configuration has been saved.
> [OK]    Enter 'astra help' to list available commands.
> ```

- `✅ 1.4.d` **List your existing Users.**

```bash
astra user list
```

> 🖥️ `output`
>
> ```
> +--------------------------------------+-----------------------------+---------------------+
> | User Id                              | User Email                  | Status              |
> +--------------------------------------+-----------------------------+---------------------+
> | b665658a-ae6a-4f30-a740-2342a7fb469c | cedrick.lunven@datastax.com | active              |
> +--------------------------------------+-----------------------------+---------------------+
> ```

#### 1.5 - Create database

- `✅ 1.5.a` **Create database `data_engineer` with keyspace `booking`**

```bash
astra db create data_engineer -k booking --if-not-exist --wait
```

> 🖥️ `Output`
>
> ```
> [ INFO ] - Database 'data_engineer' already exist. Connecting to database.
> [ INFO ] - Database 'data_engineer' has status 'MAINTENANCE' waiting to be 'ACTIVE' ...
>[ INFO ] - Database 'data_engineer' has status 'ACTIVE' (took 7983 millis)
> ```

| Chunk         | Description     |
|--------------|-----------|
| `db create` | Operation executed `create` in group `db`  |
| `data_engineer` | Name of the database, our argument |
|`-k booking` | Name of the keyspace, a db can contains multiple keyspaces |
| `--if-not-exist` | Flag for itempotency creating only what if needed |
| `--wait` | Make the command blocking until all expected operations are executed (timeout is 180s) |

> **Note**: If the database already exist but has not been used for while the status will be `HIBERNATED`. The previous command will resume the db an create the new keyspace but it can take about a minute to execute.
>
> ```
> [OK]    Resuming Database 'com.dtsx.astra.sdk.db.domain.Database@406005b3' ...
> [INFO]  Database 'data_engineer' has status 'RESUMING' waiting to be 'ACTIVE' ...
> [INFO]  Database 'data_engineer' has status 'ACTIVE' (took 41466 millis)
> [INFO]  Keyspace  'booking' already exists. Connecting to keyspace.
> [OK]    Database 'data_engineer' is ready.
> ```

- `✅ 1.5.b` **Check the status of database `data_engineer`**

```bash
astra db status data_engineer
```

> 🖥️ `output`
>
> ```
> [ INFO ] - Database 'data_engineer' has status 'ACTIVE'
> ```

- `✅ 1.5.c` **Get the informations for your database including the keyspace list**

```bash
astra db get data_engineer
```

> 🖥️ `output`
>
> ```
> +------------------------+-----------------------------------------+
> | Attribute              | Value                                   |
> +------------------------+-----------------------------------------+
> | Name                   | data_engineer                           |
> | id                     | bb61cfd6-2702-4b19-97b6-3b89a04c9be7    |
> | Status                 | ACTIVE                                  |
> | Default Cloud Provider | AWS                                     |
> | Default Region         | us-east-1                               |
> | Default Keyspace       | trollsquad                              |
> | Creation Time          | 2022-08-29T06:13:06Z                    |
> |                        |                                         |
> | Keyspaces              | [0] booking                             |
> |                        |                                         |
> |                        |                                         |
> | Regions                | [0] us-east-1                           |
> |                        |                                         |
> +------------------------+-----------------------------------------+
> ```

#### 1.6 - Create schema

- `✅ 1.6.a` **Start `cqlsh` on the database**

```bash
astra db cqlsh data_engineer -k booking
```

> 🖥️ `output`
>
> ```
> [INFO]  Downloading Cqlshell, please wait...
> [INFO]  Installing  archive, please wait...
> [INFO]  Secure connect bundles have been downloaded.
> [INFO]  
> Cqlsh is starting, please wait for connection establishment...
> Connected to cndb at 127.0.0.1:9042.
> [cqlsh 6.8.0 | Cassandra 4.0.0.6816 | CQL spec 3.4.5 | Native protocol v4]
> Use HELP for help.
> token@cqlsh:booking> 
>

- `✅ 1.6.b` **The keyspace is empty, list the tables**

```
describe tables;
```

> 🖥️ `output`
>
> ```
> <empty>
> 
> token@cqlsh:booking> 
> ```

- `✅ 1.6.c` **Create table `locations` and populate with referential data**

```sql
CREATE TABLE IF NOT EXISTS locations (
   location_type text,
   country text,
   city text,
   pitch text,
   hotel_count counter,
   PRIMARY KEY((location_type), country, city, pitch)
);

UPDATE locations SET hotel_count=location_count+72 
WHERE location_type='hotels' 
AND country='Italy' 
AND city='Milan'
AND pitch='capital of fashion and Opera';

UPDATE locations SET hotel_count=hotel_count+132 
WHERE location_type='hotels' 
AND country='Spain' 
AND city='Barcelona'
AND pitch='Architecture, delicious cuisine, and lively atmosphere';

UPDATE locations SET hotel_count=hotel_count+81 
WHERE location_type='hotels' 
AND country='Austria' 
AND city='Vienna'
AND pitch='Rich history and cultural heritage';

UPDATE locations SET hotel_count=hotel_count+356 
WHERE location_type='hotels' 
AND country='United Kingdom'
AND city='London'
AND pitch='Vibrant with a bustling cosmopolitan atmosphere';

UPDATE locations SET hotel_count=hotel_count+263 
WHERE location_type='hotels' 
AND country='France' 
AND city='Paris'
AND pitch='The romantic city';

UPDATE locations SET hotel_count=hotel_count+83 
WHERE location_type='hotels' 
AND country='Netherlands' 
AND city='Amsterdam'
AND pitch='Canals, museums, and liberal culture';
```

- `✅ 1.6.d` **Check the content of the table `locations`**

```sql
select * from locations;
```

> 🖥️ `output`
>
> ```
> location_type | country        | city      | pitch                                                  | hotel_count
>---------------+----------------+-----------+--------------------------------------------------------+-------------
>        hotels |        Austria |    Vienna |                     Rich history and cultural heritage |          81
>        hotels |         France |     Paris |                                      The romantic city |         263
>        hotels |    Netherlands | Amsterdam |                   Canals, museums, and liberal culture |          83
>        hotels |          Spain | Barcelona | Architecture, delicious cuisine, and lively atmosphere |         264
>        hotels | United Kingdom |    London |        Vibrant with a bustling cosmopolitan atmosphere |         356

- `✅ 1.6.e` **Create the differnt tables**

```sql
CREATE TABLE IF NOT EXISTS hotel_details (
   uid        uuid,
   name       text,
   country    text,
   city       text,
   price      int,
   address    text,
   thumbnail  text,
   longitude  double,
   latitude   double,
   avg_rate   double,
   PRIMARY KEY ((uid))
);

CREATE TABLE IF NOT EXISTS hotels_by_location (
   country            text,
   city               text,
   uid                uuid,
   name               text,
   price              int,
   address            text,
   thumbnail          text,
   avg_rate           double,
   review_count       int,
   days_since_review  int,
   PRIMARY KEY ((country), city, uid)
);

CREATE TABLE IF NOT EXISTS reviews_by_hotel (
   hotel_uid                   uuid,
   review_uid                  timeuuid,
   negative_review             text,
   negative_review_words       int,
   positive_review             text,
   positive_review_words       int,
   additional_scoring          int,
   reviewer_nationality        text,
   reviewer_score              double,
   reviewer_reviews_count      int,
   flag_processed              boolean,
   flag_validated              boolean,
   PRIMARY KEY ((hotel_uid), review_uid)
) WITH CLUSTERING ORDER BY (review_uid DESC);

CREATE TABLE IF NOT EXISTS users (
   email           text,
   lastname        text,
   firstname       text,
   nationality     text,
   password        text,
   flag_validated  boolean,
   flag_blocked    boolean,
   PRIMARY KEY ((email))
);

CREATE TABLE IF NOT EXISTS events_by_user (
   email       text,
   uid         timeuuid,
   action      text,
   target_type text,
   target_uid  text,
   PRIMARY KEY ((email), uid )
) WITH CLUSTERING ORDER BY (uid DESC);

```

- `✅ 1.6.f` **You have now 6 tables**

```cql
describe tables;
```

> 🖥️ `output`
>
> ```
> events_by_user  hotels_by_location  reviews_by_hotel      
> hotel_details   locations           users     
> ```

- **You can now quit `cqlsh` with `quit` command**

```sql
quit;
```

#### 1.7 - Import Dataset

- Populate table `hotel_details` from the csv

```
astra db load data_engineer -k booking \
     -t hotel_details \
     -url ./labs/lab1-database-initialization/hotel_details.csv
```


> 🖥️ `output`
>
> ```
> [INFO]  Downloading Dsbulk, please wait...
> [INFO]  Installing  archive, please wait...
> [INFO]  Secure connect bundles have been downloaded.
> [INFO]  RUNNING: /home/gitpod/.astra/dsbulk-1.10.0/bin/dsbulk load -u token -p ....
> [INFO]  DSBulk is starting please wait ...
> Username and password provided but auth provider not specified, inferring PlainTextAuthProvider
> A cloud secure connect bundle was provided: ignoring all explicit contact points.
> A cloud secure connect bundle was provided and selected operation performs writes: changing default consistency level to LOCAL_QUORUM.
> Operation directory: /workspace/cassandra-for-data-engineers/logs/LOAD_20230130-122602-093960
> Setting executor.maxPerSecond not set when connecting to DataStax Astra: applying a limit of 9,000 ops/second based on the number of coordinators (3).
> If your Astra database has higher limits, please define executor.maxPerSecond explicitly.
> total | failed | rows/s | p50ms |  p99ms | p999ms | batches
> 1,262 |      0 |  1,012 | 96.11 | 167.77 | 175.11 |    1.00
> Operation LOAD_20230130-122602-093960 completed successfully in less than one second.
> Checkpoints for the current operation were written to checkpoint.csv.
> To resume the current operation, re-run it with the same settings, and add the following command line flag:
> --dsbulk.log.checkpoint.file=/workspace/cassandra-for-data-engineers/logs/LOAD_20230130-122602-093960/checkpoint.csv
> ```

- `✅ 1.7.a` **Display an extract of the table.**

```
astra db cqlsh data_engineer \
 -e "SELECT city,country,address,avg_rate FROM booking.hotel_details LIMIT 10"
```

> 🖥️ `output`
>
> ```
> [INFO]  Secure connect bundles have been downloaded.
> [INFO]  Cqlsh is starting, please wait for connection establishment...
>
> city      | country        | address                                                                        | avg_rate
> -----------+----------------+--------------------------------------------------------------------------------+----------
>  Amsterdam |    Netherlands |                      De Boelelaan 2 Zuideramstel 1083 HJ Amsterdam Netherlands |      7.7
>      Paris |         France |                                    51 Rue de Malte 11th arr 75011 Paris France |      8.9
>  Barcelona |          Spain |                                  Calabria 90 92 Eixample 08015 Barcelona Spain |      8.8
>      Paris |         France |                                    8 rue Laferriere 9th arr 75009 Paris France |      8.7
>  Barcelona |          Spain |                               La Rambla 109 Ciutat Vella 08002 Barcelona Spain |      9.2
>  Amsterdam |    Netherlands | Nieuwezijds Voorburgwal 67 Amsterdam City Center 1012 RE Amsterdam Netherlands |      8.9
>      Milan |          Italy |                               Via Medici 3 Milan City Center 20123 Milan Italy |        8
>     London | United Kingdom |                       10 Monmouth Street Camden London WC2H 9HB United Kingdom |      9.4
>  Barcelona |          Spain |                            Magdalenes 13 15 Ciutat Vella 08002 Barcelona Spain |      9.4
>      Paris |         France |                                10 rue Chateaubriand 8th arr 75008 Paris France |      8.2
> 
> (10 rows)
> ```

- `✅ 1.7.b` **Populate table `hotels_by_location` from the csv**

```
astra db load data_engineer -k booking \
     -t hotels_by_location \
     -url ./labs/lab1-database-initialization/hotels_by_location.csv
```

> 🖥️ `output`
>
> ```
> total | failed | rows/s |  p50ms |  p99ms | p999ms | batches
> 1,261 |      0 |  1,078 | 153.92 | 206.57 | 206.57 |   28.02
> ```

- `✅ 1.7.c` **Populate table `reviews_by_hotel` from the csv**

```
astra db load data_engineer -k booking \
     -t reviews_by_hotel \
     -url ./labs/lab1-database-initialization/reviews_by_hotel.csv
```

> 🖥️ `output`
>
> ```
> total | failed | rows/s |  p50ms |  p99ms | p999ms | batches
> 9,809 |      0 |  5,515 | 117.67 | 183.50 | 201.33 |    7.17
> ```

## Lab2 - User Interface

#### 2.1 - Configuration

- `✅ 2.1.a` **Access the folder of the web ui**

```
cd /workspace/cassandra-for-data-engineers/labs/lab2-user-interface/hotel-reviews-ui
```

- `✅ 2.1.b` **Create the environment file `.env`**

```
astra db create-dotenv data_engineer -k booking
```

- `✅ 2.1.c` **Check the content with:**

```
cat .env | grep ASTRA
```

#### 2.2 - Start Application

- `✅ 2.2.a` **Install dependencies with `npm`**

```
npm install -g netlify-cli
npm install
```

- `✅ 2.2.b` **Start the application with the following**

```
netlify dev
```

> 🖥️ `output`
>
> ```
> ◈ Netlify Dev ◈
> ◈ Ignored general context env var: LANG (defined in process)
> ◈ Injected .env file env var: ASTRA_DB_APPLICATION_TOKEN
> ◈ Injected .env file env var: ASTRA_DB_GRAPHQL_URL
> ◈ Injected .env file env var: ASTRA_DB_GRAPHQL_URL_ADMIN
> ◈ Injected .env file env var: ASTRA_DB_GRAPHQL_URL_PLAYGROUND
> ◈ Injected .env file env var: ASTRA_DB_GRAPHQL_URL_SCHEMA
> ◈ Injected .env file env var: ASTRA_DB_ID
> ◈ Injected .env file env var: ASTRA_DB_KEYSPACE
> ◈ Injected .env file env var: ASTRA_DB_REGION
> ◈ Injected .env file env var: ASTRA_DB_REST_URL
> ◈ Injected .env file env var: ASTRA_DB_REST_URL_SWAGGER
> ◈ Injected .env file env var: ASTRA_DB_SECURE_BUNDLE_PATH
> ◈ Injected .env file env var: ASTRA_DB_SECURE_BUNDLE_URL
> ◈ Injected .env file env var: ASTRA_ORG_ID
> ◈ Injected .env file env var: ASTRA_ORG_NAME
> ◈ Injected .env file env var: ASTRA_ORG_TOKEN
> ◈ Setting up local development server
> ◈ Starting Netlify Dev with Create React App
> 
> hotel-reviews-ui@0.1.0 start
> react-scripts start
> ```

- `✅ 2.2.c` **In a second terminal open the preview with the following**

```
gp preview $(gp url 8888)
```

![](https://github.com/DataStax-Academy/cassandra-for-data-engineers/blob/main/images/gitpod-webui-1.png?raw=true)

- **You can also open this website on a dedicated browser, this is how to get url**

```
gp url 8888
```

#### 2.3 - Netlify Functions

To access data the application is using netlify functions. 

- `✅ 2.3.a` **Open a function**

```
gp open /workspace/cassandra-for-data-engineers/labs/lab2-user-interface/hotel-reviews-ui/functions/getLocations.js
```

- `✅ 2.3.b` **Access the data with the following get** _(the application must run)_

```
gp preview $(gp url 8888)/.netlify/functions/getLocations
```

#### 2.4 - Netlify Deployment

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/DataStax-Academy/cassandra-for-data-engineers)





