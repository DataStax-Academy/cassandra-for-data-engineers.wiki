
## Setup - Initialize your environment

#### In this page

- [01. Create an Astra Account](#01--create-an-astra-account)
- [02. Create an Astra Token](#02--create-an-astra-token)
- [03. Open your Environment](#03--open-your-environment)
- [04. Setup Astra CLI](#04--setup-astra-cli)
- [05. Create Database](#05--create-database)
- [06. Create Schema](#06--create-database)
- [07. Import Dataset](#07--create-database)

#### `✅.01`- Create an Astra Account

**Datastax Astra:**
Datastax Astra is a cloud-native, fully managed database-as-a-service (DBaaS) based on Apache Cassandra. It provides a scalable, performant and highly available database solution without the operational overhead of managing Cassandra clusters. Astra supports both SQL and NoSQL APIs, and includes features like backup and restore, monitoring and alerting, and access control. It enables developers to focus on application development while the database infrastructure is managed by Datastax.

- Access [https://astra.datastax.com](https://astra.datastax.com) and register with `Google` or `Github` account

![](https://github.com/DataStax-Academy/cassandra-for-data-engineers/blob/main/images/setup-astra-1.png?raw=true)

#### `✅.02`- Create an Astra Token

- Locate `Settings` (#1) in the menu on the left, then `Token Management` (#2) 

- Select the role `Organization Administrator` before clicking `[Generate Token]`

![](https://github.com/DataStax-Academy/cassandra-for-data-engineers/blob/main/images/setup-astra-2.png?raw=true)

- Copy your token in the clip board. With this token we will now create what is needed for the training.

![](https://github.com/DataStax-Academy/cassandra-for-data-engineers/blob/main/images/setup-astra-3.png?raw=true)

#### `✅.03`- Open your Environment

**Gitpod:**
Gitpod is a cloud-based integrated development environment (IDE) that allows developers to build, test and run applications directly in their web browser. It provides preconfigured dev environments for GitHub projects, so developers can start coding immediately without setting up local environment. Gitpod saves time and streamlines the development process.

> ↗️ _Right Click and select open as a new Tab..._
>
> [![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/DataStax-Academy/cassandra-for-data-engineers)

#### `✅.04`- Setup Astra CLI

**Astra CLI:** The Astra CLI is a command-line interface (CLI) tool for managing Apache Cassandra databases hosted on Datastax Astra. It allows developers to perform tasks like creating and managing databases, executing Cassandra queries, and managing security and access control. The Astra CLI simplifies database management and provides an alternative to the Astra web interface, enabling automation and integration with other tools and workflows.

- **Locate the terminal called `setup` and check that the CLI is available**

```
astra --version
```

> 🖥️ `output`
>
> ```
> gitpod /workspace/cassandra-for-data-engineers (main) $ astra --version
> 0.2
> ```

- **Trigger the setup command**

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

- **Provide your token as asked (starting witg AstraCS:..)**

> 🖥️ `output`
>
> ```
> [OK]    Configuration has been saved.
> [OK]    Enter 'astra help' to list available commands.
> ```

- **List your existing Users.**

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

#### `✅.05`- Create database

- **Create database `data_engineer` with keyspace `booking`**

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

- **Check the status of database `data_engineer`**

```bash
astra db status data_engineer
```

> 🖥️ `output`
>
> ```
> [ INFO ] - Database 'data_engineer' has status 'ACTIVE'
> ```

- Get the informations for your database including the keyspace list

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

#### `✅.06`- Create schema

- **Start `cqlsh` on the database**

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

- **The keyspace is empty, list the tables**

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



```sql
CREATE TABLE IF NOT EXISTS locations (
   location_type text,
   country text,
   city text,
   pitch text,
   hotel_count counter,
   PRIMARY KEY((location_type), country, city, pitch)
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
) WITH CLUSTERING ORDER BY (city ASC, rate DESC, uid ASC);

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
   PRIMARY KEY ((uuid));
)

CREATE TABLE IF NOT EXISTS reviews_by_hotel (
   hotel_uid                   uuid,
   review_uid                  timeuuid,
   review_date                 date,
   additional_scoring          double,
   negative_review             text,
   negative_review_words       int,
   positive_review             text,
   positive_review_words       int,
   reviewer_nationality        text,
   reviewer_score              double,
   reviewer_reviews_count      double,                      
   PRIMARY KEY ((hotel_uid), review_uid)
) WITH CLUSTERING ORDER BY (review_uid DESC);
```

Learn about the data model 
| Table         | Description     |
|--------------|-----------|
| `locations` | Slider  |
| `hotels_by_location` | botton of page |

