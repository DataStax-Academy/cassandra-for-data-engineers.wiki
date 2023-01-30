
## Setup - Initialize your environment

#### `✅.setup-01`- Open your Environment

<details>
<summary><i>Click here to learn more about gitpod</i></summary>
<hr>
<b>Gitpod</b>
<p>
 Gitpod is an IDE based on VSCode deployed in the cloud.
</p>
<hr>
</details>


> ↗️ _Right Click and select open as a new Tab..._

<a href="https://github.com/DataStax-Academy/cassandra-for-data-engineers">
  <img src="https://dabuttonfactory.com/button.png?t=Start+Your+Gitpod+IDE&f=Open+Sans-Bold&ts=16&tc=fff&hp=20&vp=10&c=11&bgt=unicolored&bgc=0b5394" />
</a>

#### `✅.setup-02`- Create your Astra Account

<details>
<summary>Learn more about Astra</summary>
<p>

```
ASTRA is the simplest way to run both Cassandra and Pulsar with zero operations at all - just push the button and get your clusters. No credit card required.
```
</p>
</details>

Leveraging [Database creation guide](https://awesome-astra.github.io/docs/pages/astra/create-instance/#c-procedure) create a database. *Right-Click the button* with *Open in a new TAB.*

The Astra registration page should have opened with Gitpod, if not use [this link](https://astra.dev/yt-9-14).

#### `✅.setup-03`- Create Astra Credentials (token): Create an application token by following <a href="https://awesome-astra.github.io/docs/pages/astra/create-token/" target="_blank">these instructions</a>. 

> Your token should look like: `AstraCS:....`

> **⚠️ Important**
> ```
> The instructor will show you on screen how to create a token 
> but will have to destroy to token immediately for security reasons.
> ```

#### `✅.setup-04`- Setup Astra CLI

> Information: More information on the Astra Cli in the [reference documentation](https://awesome-astra.github.io/docs/pages/astra/astra-cli/)

- Open a new terminal and enter the following command paste your token when asked.

```
astra setup
```

> 🖥️ `setup-04 output`
>
> ```
>     _____            __                
>    /  _  \   _______/  |_____________   
>   /  /_\  \ /  ___/\   __\_  __ \__  \ 
>  /    |    \\___ \  |  |  |  | \// __ \_
> \____|__  /____  > |__|  |__|  (____  /
>          \/     \/                   \/
> 
>         ------------------------
>         ---       SETUP      ---
>         ------------------------
> 
> 🔑 Enter token (starting with AstraCS...):
>
> [cedrick.lunven@gmail.com]
> ASTRA_DB_APPLICATION_TOKEN=AstraCS:AAAAAAAA
```

```
> [What's NEXT ?]
> You are all set.(configuration is stored in ~/.astrarc) You can now:
>    • Use any command, 'astra help' will get you the list
>    • Try with 'astra db list'
>    • Enter interactive mode using 'astra'
> 
> Happy Coding !
> ```

#### `✅.setup-05`- List your existing Users.

```bash
astra user list
```

> 🖥️ `setup-05 output`
>
> ```
> +--------------------------------------+-----------------------------+---------------------+
> | User Id                              | User Email                  | Status              |
> +--------------------------------------+-----------------------------+---------------------+
> | b665658a-ae6a-4f30-a740-2342a7fb469c | cedrick.lunven@datastax.com | active              |
> +--------------------------------------+-----------------------------+---------------------+
> ```

#### `✅.setup-06`- Create database `data_engineer` and keyspace `booking` if they do not exist:

```bash
astra db create data_engineer -k booking --if-not-exist --wait
```

Let's analyze the command:
| Chunk         | Description     |
|--------------|-----------|
| `db create` | Operation executed `create` in group `db`  |
| `data_engineer` | Name of the database, our argument |
|`-k booking` | Name of the keyspace, a db can contains multiple keyspaces |
| `--if-not-exist` | Flag for itempotency creating only what if needed |
| `--wait` | Make the command blocking until all expected operations are executed (timeout is 180s) |

> **Note**: If the database already exist but has not been used for while the status will be `HIBERNATED`. The previous command will resume the db an create the new keyspace but it can take about a minute to execute.

> 🖥️ `setup-06 output`
>
> ```
> [ INFO ] - Database 'data_engineer' already exist. Connecting to database.
> [ INFO ] - Database 'data_engineer' has status 'MAINTENANCE' waiting to be 'ACTIVE' ...
>[ INFO ] - Database 'data_engineer' has status 'ACTIVE' (took 7983 millis)
> ```

#### `✅.setup-07`- Check the status of database `data_engineer`

```bash
astra db status data_engineer
```

> 🖥️ `setup-07 output`
>
> ```
> [ INFO ] - Database 'data_engineer' has status 'ACTIVE'
> ```

#### `✅.setup-08`- Get the informations for your database including the keyspace list

```bash
astra db get data_engineer
```

> 🖥️ `setup-08 output`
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

*Congratulations your environment is all set, let's start the labs !*



## LAB 1 - System of record

- Create the data model for system of record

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

