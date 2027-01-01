# On-Premise Deployment

This guide installs the **master**, **slave** and **worker** nodes of MassProspecting on different servers (a distributed mesh of nodes).

Each role runs on its own fresh **Ubuntu 22.04** server.

## Prerequisites

- One server per node (one master, one or more slaves, one or more workers).
- Root login through SSH with password authentication enabled on every node (**BlackOps** connects as `root` during installation and service startup).
- Git credentials (`GIT_USERNAME` and `GIT_PASSWORD` or a personal access token) with access to the VyMECO repositories used by the deployment (the MassProspecting components live in private repositories).
- For HTTPS on master and slave nodes: create a DNS `A` record pointing each node domain to its public IP **before** installing. The nginx installation operation requests a Let's Encrypt certificate (`certbot --standalone` on port 80), so the domain must already resolve to the node.

## 1. Create a production `BlackOpsFile`

The `BlackOpsFile` published in this repository is prepared for **local deployment**: it defines three nodes on the same machine (`localmaster`, `localslave`, `localworker`) and uses sandbox mode.

Create a copy for production and customize it:

```bash
cp ~/BlackOpsFile ~/BlackOpsFile.production
```

Edit the constants at the top of the file:

- `DOMAIN`: public domain of the **master** node (for example `master.example.com`).
- `GIT_USERNAME` / `GIT_PASSWORD`: your Git credentials. You can also export them as environment variables instead of editing the file.
- `MY_S3_API_KEY`, `ADSPOWER_API_KEY`, `SMTP_*`, etc.: your integration values (see `docs/002-local-deployment.md`).

Then replace the `localmaster`, `localslave` and `localworker` node definitions with your production nodes. The file already provides the parameter templates (`@t[:master]`, `@t[:slave]`, `@t[:worker]`, `@t[:monitoring]`, etc.) and the operations list for each role.

Keep these differences in mind when moving from local to on-premise:

- Remove `'sandbox.op'` from the `:deploy_ops` list of every node. Sandbox mode (`/home/<user>/code1/<folder>/.sandbox`) is only for local deployments.
- Every web node (master and slaves) must listen on port `3000` (`:port => 3000`). The nginx configuration proxies `127.0.0.1:3000`, so do not use port `3001` (that port is only for the all-in-one local setup).
- Uncomment `'mysaas.install.ubuntu_22_04.nginx.op'` in the `:install_ops` of master and slave nodes to get HTTPS with the Let's Encrypt certificate. This requires the DNS `A` record from the prerequisites.
- For each slave, override `:domain` **after** merging `@t[:commons]` (since `@t[:commons]` sets `:domain => DOMAIN`, the master domain). The master domain is still injected into the slave through `:master_domain => DOMAIN`.
- Override `:monitoring_saas_url` and `:monitoring_saas_port` **after** merging `@t[:monitoring]` on every node, because `@t[:monitoring]` defaults to `http://127.0.0.1:3000` for the local setup. Use `https://master.example.com` with port `443` (or `http://<master-ip>` with port `3000` if you deploy without nginx/TLS).
- The `:name` of a worker in the master `WORKERS` list and the worker's Linux hostname must match (MassProspecting filters profiles by worker hostname).

### Master node

```ruby
BlackOps.add_node({
    :name => 'master',
    :ip => '203.0.113.10',
    :port => 3000,
    :domain => 'master.example.com',
    :ai_api_key => AI_API_KEY,
    :ai_api_url => AI_API_URL,
    :monitoring_micro_service_name => 'master',
    :monitoring_micro_service_slots => 1,
    :monitoring_websites => [{
        name:               'master',
        protocol:           'https',
        host:               'master.example.com',
        port:               443,
        path:               '/landing',
        check_ssl_expiry:   true,
        response_threshold: 3000,
    }],
    :monitoring_ssl_rules => { critical: 1, warning: 7, notice: 30 },
}.merge(
    @t[:ssh], @t[:postgres], @t[:git], @t[:adspower], @t[:contabo],
    @t[:commons], @t[:mass], @t[:emails], @t[:master], @t[:monitoring],
    {
        :slaves => [{
            :plan => 'free',
            :su_api_key => SU_API_KEY,
            :url_port => 'slave01.example.com:443',
            :max_accounts => 20,
        }],
        :workers => [{
            :name => 'worker01',
            :max_rpa => 3,
            :max_api_mta => 10,
        }],
    },
    {
        :monitoring_saas_url => 'https://master.example.com',
        :monitoring_saas_port => 443,
    }
))
```

Remember to uncomment `mysaas.install.ubuntu_22_04.nginx.op` in the `@t[:master]` `:install_ops` list (and remove `sandbox.op` from `:deploy_ops`) to serve the master through HTTPS.

### Slave node

```ruby
BlackOps.add_node({
    :name => 'slave01',
    :ip => '203.0.113.11',
    :port => 3000,
    :ai_api_key => AI_API_KEY,
    :ai_api_url => AI_API_URL,
    :monitoring_micro_service_name => 'slave',
    :monitoring_micro_service_slots => 3,
    :monitoring_websites => [{
        name:               'slave01',
        protocol:           'https',
        host:               'slave01.example.com',
        port:               443,
        path:               '/landing',
        check_ssl_expiry:   true,
        response_threshold: 3000,
    }],
    :monitoring_ssl_rules => { critical: 1, warning: 7, notice: 30 },
}.merge(
    @t[:ssh], @t[:postgres], @t[:git], @t[:adspower], @t[:commons],
    @t[:emails], @t[:slave], @t[:monitoring],
    {
        :domain => 'slave01.example.com',
        :monitoring_saas_url => 'https://master.example.com',
        :monitoring_saas_port => 443,
    }
))
```

The final `:domain => 'slave01.example.com'` must be applied after merging `@t[:commons]`, so it overrides the master domain.

### Worker node

```ruby
BlackOps.add_node({
    :name => 'worker01',
    :ip => '203.0.113.12',
    :domain => 'master.example.com',
    :monitoring_micro_service_name => 'worker',
    :monitoring_micro_service_slots => 30,
    :monitoring_websites => [],
    :monitoring_ssl_rules => {},
}.merge(
    @t[:ssh], @t[:git], @t[:adspower], @t[:commons], @t[:worker], @t[:monitoring],
    {
        :monitoring_saas_url => 'https://master.example.com',
        :monitoring_saas_port => 443,
    }
))
```

Do not add `mysaas.install.ubuntu_22_04.nginx.op` to worker nodes: they do not expose a website. They call the master API using `MASS_API_URL = "http://#{DOMAIN}"` and `MASS_API_PORT` from the template, so the master must be reachable on port `3000` from the worker (or adjust `mass_api_url`/`mass_api_port` in your copy of the configuration).

## 2. Install the master node

```bash
export MYSAAS_ROOT_PASSWORD=<root password of the master server>
export GIT_USERNAME=<your git username>
export GIT_PASSWORD=<your git password or personal access token>

saas install --config=~/BlackOpsFile.production --node=master --root && \
saas deploy --config=~/BlackOpsFile.production --node=master && \
saas migrations --config=~/BlackOpsFile.production --node=master && \
saas start --config=~/BlackOpsFile.production --node=master --root
```

## 3. Install a slave node

Repeat these commands for each slave (`slave01`, `slave02`, ...):

```bash
saas install --config=~/BlackOpsFile.production --node=slave01 --root && \
saas deploy --config=~/BlackOpsFile.production --node=slave01 && \
saas migrations --config=~/BlackOpsFile.production --node=slave01 && \
saas start --config=~/BlackOpsFile.production --node=slave01 --root
```

## 4. Install a worker node

Repeat these commands for each worker (`worker01`, `worker02`, ...):

```bash
saas install --config=~/BlackOpsFile.production --node=worker01 --root && \
saas deploy --config=~/BlackOpsFile.production --node=worker01 && \
saas start --config=~/BlackOpsFile.production --node=worker01 --root
```

Worker nodes do not run database migrations.

Set `ADSPOWER_API_KEY` in your `BlackOpsFile` copy if you want the worker to manage RPA profiles. Without it, the worker starts without AdsPower and still processes API/MTA work.

## 5. Refresh the master configuration

The `:slaves` and `:workers` lists in the master node are legacy compatibility settings, but updating them still requires regenerating the master configuration:

```bash
saas deploy --config=~/BlackOpsFile.production --node=master && \
saas stop --config=~/BlackOpsFile.production --node=master --root && \
saas start --config=~/BlackOpsFile.production --node=master --root
```
