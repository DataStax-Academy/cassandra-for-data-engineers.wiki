**LAB3 - Pulsar Initialization**
- [3.1 - Create a tenant](#31-create-tenant)
- [3.2 - Explore Pulsar and create topics](#32--explore-pulsar-and-create-topics)

**LAB4 - Streaming Components**
- [4.1 -  Pulsar Functions](#41--configuration)
- [4.2 - Pulsar I/O](#42--start-application)

<hr>

## LAB3 - Pulsar Initialization

### 3.1 Create tenant

#### `✅ 3.1.a` - Create a unique identifier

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

#### `✅ 3.1.b` - Create a Tenant with CLI

You can create a tenant from the user interface using [this tutorial](https://docs.datastax.com/en/astra-streaming/docs/astream-quick-start.html#create-a-tenant) but we will not use this today.

We will use the CLI for everyone to share the same values for regions and cloud provider. We will default all values for simplicity and because they are harcoded in the configuration file.

```bash
astra streaming create ${TENANT}
```

> 🖥️ `output`
>
> ```
> [ INFO ] - Tenant 'booking-abcdefghi' has being created.
>```

#### `✅ 3.1.c` - List your tenants

```bash
astra streaming list
```

> 🖥️ `lab1-03 output`
>
>```
> +---------------------+-----------+----------------+----------------+
> | name                | cloud     | region         | Status         |
> +---------------------+-----------+----------------+----------------+
> | booking-abcdefghi.  | gcp       | us-east1       | active         |
> +---------------------+-----------+----------------+----------------+

### 3.2 - Explore Pulsar and create topics

#### `✅ 3.2.a` - Start Pulsar Shell

> **Note** Pulsar shell is a fast and flexible shell for Pulsar cluster management, messaging, and more. It's great for quickly switching between different clusters, and can modify cluster or tenant configurations in an instant.

Astra CLI will download and install the software if needed. Then it will generate a `client.conf` based on the tenant name you provide.

```bash
astra streaming pulsar-shell ${TENANT}
```

> 🖥️ `Output`
> ```
> [ INFO ] - pulsar-shell first launch, downloading (~ 60MB), please wait...
> [ INFO ] - pulsar-shell has been installed
> /home/gitpod/.astra/lunastreaming-shell-2.10.1.1/conf/client-aws-useast2-trollsquad-pk6oztya8.conf
> Pulsar-shell is starting please wait for connection establishment...
> Using directory: /home/gitpod/.pulsar-shell
> Welcome to Pulsar shell!
>   Service URL: pulsar+ssl://pulsar-gcp-useast1.streaming.datastax.com:6651
>   Admin URL: https://pulsar-gcp-useast1.api.streaming.datastax.com
> 
> Type help to get started or try the autocompletion (TAB button).
> Type exit or quit to end the shell session.
> 
> default(pulsar-gcp-useast2.streaming.datastax.com)> 
> ```

#### `✅ 3.2.b` - Show namespaces in `pulsar-shell`

```bash
admin namespaces list ${TENANT}
```

> 🖥️ `Output`
>
> ```
> booking-abcdefghi/default
>```

#### `✅ 3.2.c` - Show topics in `pulsar-shell` (empty)

```bash
admin topics list ${TENANT}/default
```

> 🖥️ `Output`
>
> ```
> <empty>
>```

#### `✅ 3.2.d` - Create our 4 working topics, one command after the other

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

#### `✅ 3.2.e` - List the topics

```
admin topics list ${TENANT}/default
```

> 🖥️ `Output`
> ```
> persistent://booking-abcdefghi/default/rr-raw-in
> persistent://booking-abcdefghi/default/rr-restaurant-anomalies
> persistent://booking-abcdefghi/default/rr-hotel-reviews
> persistent://booking-abcdefghi/default/rr-restaurant-reviews
> ```

Let's dig into what those topics are used for. The will be populated one after this other moving across the labs.

| Title | description |
|----|-----|
| `rr-raw-in`| Will get inputs from injector|
| `rr-hotel-reviews`| Pulsar function router will put hotels reviews there|
| `rr-restaurant-reviews`| Pulsar function router will put restaurants reviews there|
| `rr-restaurant-anomalies`| The analyzer will reject reviews there|


**2.5 - Exit `pulsar-shell`**

```bash
exit
```



## LAB4 - Streaming Component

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
