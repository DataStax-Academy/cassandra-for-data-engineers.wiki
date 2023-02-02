**LAB3 - Pulsar Initialization**
- [01. Create a tenant with unique id](#)
- [02. Create an Astra Token](#02--create-an-astra-token)
- [03. Open your Environment](#03--open-your-environment)
- [04. Setup Astra CLI](#04--setup-astra-cli)
- [05. Create Database](#05--create-database)
- [06. Create Schema](#06--create-schema)
- [07. Import Dataset](#07--import-dataset)

**LAB2 - User Interface**
- [01. Configuration](#01--configuration)
- [02. Start Application](#02--start-application)
- [03. Netlify Functions](#03--netlify-functions)
- [04. Netlify Deployment](#04--netlify-Deployment)

### Lab1 - Database Initialization

#### `✅.01`- Create a tenant

- **Create a unique identifier**

> **Note**: Your tenant name must start with a lowercase alphabetic character. It can only contain lowercase alphanumeric characters, and hyphens (kebab-case), and the maximum length is 25.

A tenant name should BE UNIQUE IN ALL clusters. So to get a unique name let's generate one randomly.

```bash
export TENANT="booking-$(tr -dc a-z0-9 </dev/urandom | head -c 9 ; echo '')"
echo $TENANT
```

> 🖥️ `output`
>
> ```
> booking-abcdefghi
>```

- **Create a Tenant with CLI**

You can create a tenant from the user interface using [this tutorial](https://docs.datastax.com/en/astra-streaming/docs/astream-quick-start.html#create-a-tenant) but we will not use this today.

We will use the CLI for everyone to share the same values for regions and cloud provider. We will default all values for simplicity and because they are harcoded in the configuration file.

```bash
astra streaming create ${TENANT}
```

> 🖥️ `lab1-02 output`
>
> ```
> [ INFO ] - Tenant 'trollsquad-abcdefghi' has being created.
>```


#### `✅.lab1-03`- List your tenants

```bash
astra streaming list
```

> 🖥️ `lab1-03 output`
>
>```
> +---------------------+-----------+----------------+----------------+
> | name                | cloud     | region         | Status         |
> +---------------------+-----------+----------------+----------------+
> | trollsquad-abcdefghi| aws       | useast2        | active         |
> +---------------------+-----------+----------------+----------------+


#### `✅.lab1-04`- Start `Pulsar-shell`

> **Note** Pulsar shell is a fast and flexible shell for Pulsar cluster management, messaging, and more. It's great for quickly switching between different clusters, and can modify cluster or tenant configurations in an instant.

Astra CLI will download and install the software if needed. Then it will generate a `client.conf` based on the tenant name you provide.

```bash
astra streaming pulsar-shell ${TENANT}
```

> 🖥️ `lab1-04 output`
> ```
> [ INFO ] - pulsar-shell first launch, downloading (~ 60MB), please wait...
> [ INFO ] - pulsar-shell has been installed
> /home/gitpod/.astra/lunastreaming-shell-2.10.1.1/conf/client-aws-useast2-trollsquad-pk6oztya8.conf
> Pulsar-shell is starting please wait for connection establishment...
> Using directory: /home/gitpod/.pulsar-shell
> Welcome to Pulsar shell!
>   Service URL: pulsar+ssl://pulsar-aws-useast2.streaming.datastax.com:6651
>   Admin URL: https://pulsar-aws-useast2.api.streaming.datastax.com
> 
> Type help to get started or try the autocompletion (TAB button).
> Type exit or quit to end the shell session.
> 
> default(pulsar-aws-useast2.streaming.datastax.com)> 
> ```

#### `✅.lab1-05`- Show namespaces in `pulsar-shell`

```bash
admin namespaces list ${TENANT}
```

> 🖥️ `lab1-05 output`
>
> ```
> trollsquad-abcdefghi/default
>```

#### `✅.lab1-06`- Show topics in `pulsar-shell` (empty)

```bash
admin topics list ${TENANT}/default
```

> 🖥️ `lab1-06 output`
>
> ```
> <empty>
>```

#### `✅.lab1-07`- Create our 4 working topics, one command after the other.

- `rr-raw-in`

```bash
admin topics create persistent://${TENANT}/default/rr-raw-in
```

- `rr-hotel-reviews`

```
admin topics create persistent://${TENANT}/default/rr-hotel-reviews
```

- `rr-restaurant-reviews`

```
admin topics create persistent://${TENANT}/default/rr-restaurant-reviews
```

- `rr-restaurant-anomalies`

```
admin topics create persistent://${TENANT}/default/rr-restaurant-anomalies
```

- List the topics

```
admin topics list ${TENANT}/default
```

> 🖥️ `lab1-07 output`
> ```
> persistent://trollsquad-abcdefghi/default/rr-raw-in
> persistent://trollsquad-abcdefghi/default/rr-restaurant-anomalies
> persistent://trollsquad-abcdefghi/default/rr-hotel-reviews
> persistent://trollsquad-abcdefghi/default/rr-restaurant-reviews
> ```

Let's dig into what those topics are used for. The will be populated one after this other moving across the labs.

| Title | description |
|----|-----|
| `rr-raw-in`| Will get inputs from injector|
| `rr-hotel-reviews`| Pulsar function router will put hotels reviews there|
| `rr-restaurant-reviews`| Pulsar function router will put restaurants reviews there|
| `rr-restaurant-anomalies`| The analyzer will reject reviews there|


#### `✅.lab1-08` -  Exit `pulsar-shell`

```bash
exit
```




Draft
```
update reviews_by_hotel
set flag_processed=true
where hotel_uid=712a2b1e-3932-4be7-85ff-6cd08931bd9b 
and review_uid=91d5fe00-2b60-11b2-8080-808080808080;
```

```
update reviews_by_hotel
set flag_validated=true
where hotel_uid=712a2b1e-3932-4be7-85ff-6cd08931bd9b 
and review_uid=91d5fe00-2b60-11b2-8080-808080808080;
```
