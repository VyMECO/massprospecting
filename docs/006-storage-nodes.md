# Storage Nodes

**Storage Nodes** are dedicated servers that run [My.S3](https://github.com/VyMECO/my.s3), a private object storage service used to store and serve files without external providers such as AWS/S3.

Each storage node runs its own Puma web server and stores the uploaded objects in a local folder (`storage_root`). No database is required.

## 1. Add the storage node to your `BlackOpsFile`

Create a production copy of the repository `BlackOpsFile` (see `docs/003-on-premise-deployment.md`) and add a storage node definition. Example for `storage01`:

```ruby
BlackOps.add_node({
    :name => 'storage01',
    :ip => '203.0.113.13',
    :domain => 'strg01.example.com',
    :ssh_password => SSH_PASSWORD,
    :ssh_root_password => SSH_ROOT_PASSWORD,

    # My.S3 repository
    :git_repository => 'vymeco/my.s3',
    :git_branch => 'main',
    :code_folder => 'mys3',

    # My.S3 configuration
    :mys3_api_key => MY_S3_API_KEY,
    :mys3_public_base_url => 'http://strg01.example.com:3002',
    :mys3_storage_root => 'storage',
    :mys3_max_upload_size_mb => 100,
    :mys3_follow_symlinks => 'false',
    :mys3_bind_host => '0.0.0.0',
    :mys3_port => MY_S3_PORT,
    :mys3_puma_threads_min => 4,
    :mys3_puma_threads_max => 16,
    :mys3_log_level => 'info',
    :mys3_log_file => 'log/app.log',
    :mys3_timezone => 'UTC',

    # monitoring
    :monitoring_micro_service_name => 'storage',
    :monitoring_micro_service_slots => 30,
    :cpu_threshold => 50,
    :ram_threshold => 50,
    :disk_threshold => 50,
    :procs => ['puma'],
    :monitoring_websites => [],
    :monitoring_ssl_rules => {},
    :monitoring_logfiles => [],
    :monitoring_services => [{
        name:         'mys3_app',
        systemd_unit: 'mys3_app.service',
    }],

    # operations
    :install_ops => [
        'adduser.op',
        'hostname.op',
        'mysaas.install.ubuntu_22_04.base.op',
        'mys3.install.op',
        'monitoring-client.install.op',
    ],
    :deploy_ops => [
        'mys3.deploy.op',
        'monitoring-client.deploy.op',
    ],
    :start_ops => [
        'mys3.start.op',
        'monitoring-client.start.op',
    ],
    :stop_ops => [
        'mys3.stop.op',
        'monitoring-client.stop.op',
    ],
}.merge(
    @t[:ssh], @t[:git], @t[:monitoring],
    {
        :monitoring_saas_url => 'https://master.example.com',
        :monitoring_saas_port => 443,
    }
))
```

Notes:

- `MY_S3_PORT` defaults to `3002` in the repository `BlackOpsFile`.
- `:mys3_public_base_url` is the base URL used by My.S3 to build public download links. Set it to `http://<domain>:<mys3_port>` when accessing the service directly, or to your HTTPS URL if you put a TLS reverse proxy in front of the node.
- Do **not** add `mysaas.install.ubuntu_22_04.nginx.op` to the storage node unless you customize its `nginx.conf`: that operation installs a proxy pointing to port `3000` (the My.SaaS web application), while My.S3 listens on `:mys3_port`.
- `:monitoring_saas_url` and `:monitoring_saas_port` must be overridden after merging `@t[:monitoring]`; the template defaults to `http://127.0.0.1:3000`, which only works in the all-in-one local deployment.

## 2. Install the storage node

```bash
export MYSAAS_ROOT_PASSWORD=<root password of the storage server>
export GIT_USERNAME=<your git username>
export GIT_PASSWORD=<your git password or personal access token>

saas install --config=~/BlackOpsFile.production --node=storage01 --root && \
saas deploy --config=~/BlackOpsFile.production --node=storage01 && \
saas start --config=~/BlackOpsFile.production --node=storage01 --root
```

The installation creates the `mass` Linux user (with `adduser.op`), copies the My.S3 code to `/home/mass/code1/mys3`, installs its systemd unit (`mys3_app.service`) and renders `/home/mass/code1/mys3/config.yml` from the node parameters.

## 3. Accessing the storage node

Browser explorer:

```
http://strg01.example.com:3002
```

Log in with the `mys3_api_key` value. The JSON API requires the `X-API-Key` header:

```bash
# list the root folder
curl -H "X-API-Key: $MY_S3_API_KEY" \
  "http://strg01.example.com:3002/list.json?path="

# create a folder
curl -X POST -H "Content-Type: application/json" -H "X-API-Key: $MY_S3_API_KEY" \
  -d '{"path":"","folder_name":"images"}' \
  http://strg01.example.com:3002/create_folder.json

# upload a file
curl -X POST -H "X-API-Key: $MY_S3_API_KEY" \
  -F path=images \
  -F file=@./logo.png \
  http://strg01.example.com:3002/upload.json
```

Public file downloads are anonymous under `GET /<path>/<filename>`. See the [My.S3 README](https://github.com/VyMECO/my.s3) for the complete API reference.
