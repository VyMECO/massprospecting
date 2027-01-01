# LLM Nodes

**LLM Nodes** are dedicated servers that run Large Language Models locally, reducing the dependency on external AI providers such as OpenAI.

Each LLM node runs:

- [Ollama](https://ollama.com) listening on `127.0.0.1:11434` (installed as the `ollama.service` systemd unit).
- The `phi3:mini` model pulled during installation.
- Nginx as an API gateway exposing `/ollama/` on port `80`, protected with a Bearer API key (`ai_api_key`).
- [Open WebUI](https://github.com/open-webui/open-webui) in a Docker container on port `3000`.

## 1. Add the LLM node to your `BlackOpsFile`

Create a production copy of the repository `BlackOpsFile` (see `docs/003-on-premise-deployment.md`) and add an AI node definition. Example for `ai01`:

```ruby
BlackOps.add_node({
    :name => 'ai01',
    :ip => '203.0.113.14',
    :domain => 'ai01.example.com',
    :ssh_password => SSH_PASSWORD,
    :ssh_root_password => SSH_ROOT_PASSWORD,

    # API key required by the nginx gateway (Authorization: Bearer <ai_api_key>)
    :ai_api_key => AI_API_KEY,

    # monitoring
    :monitoring_micro_service_name => 'ai',
    :monitoring_micro_service_slots => 30,
    :cpu_threshold => 90,
    :ram_threshold => 90,
    :disk_threshold => 50,
    :monitoring_websites => [],
    :monitoring_ssl_rules => {},
    :monitoring_logfiles => [],
    :monitoring_services => [],

    # operations
    :install_ops => [
        'mysaas.install.ubuntu_22_04.base.op',
        'ai.install.op',
        'monitoring-client.install.op',
    ],
    :deploy_ops => [
        'monitoring-client.deploy.op',
    ],
    :start_ops => [
        'monitoring-client.start.op',
    ],
    :stop_ops => [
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

- Merge `@t[:git]` as shown: `monitoring-client.install.op` and `monitoring-client.deploy.op` need `git_username` and `git_password`.
- The `mysaas.install.ubuntu_22_04.base.op` operation installs Ruby/RVM and the packages required by `monitoring-client` during deploy (the original `ai.install.op` only prepares Docker, Ollama and nginx).
- `:monitoring_saas_url` and `:monitoring_saas_port` must be overridden after merging `@t[:monitoring]` (the template defaults to `http://127.0.0.1:3000`, only valid for the local all-in-one setup).
- `ai.install.op` opens ports `22`, `80` and `3000` with `ufw`, installs Docker, Ollama, nginx and runs the `open-webui` container.
- The installation downloads the Ollama runtime and the `phi3:mini` model (several GB). Make sure the server has enough disk space and network bandwidth; the download happens during `saas install`.

## 2. Install the LLM node

```bash
export MYSAAS_ROOT_PASSWORD=<root password of the AI server>
export GIT_USERNAME=<your git username>
export GIT_PASSWORD=<your git password or personal access token>

saas install --config=~/BlackOpsFile.production --node=ai01 --root && \
saas deploy --config=~/BlackOpsFile.production --node=ai01 && \
saas start --config=~/BlackOpsFile.production --node=ai01 --root
```

Run `saas deploy` without `--root`: the `monitoring-client` deploy operation runs Bundler as the deployment user (`mass`) and expects the repository to be owned by that user.

`ai.install.op` already starts Ollama, nginx and the Open WebUI container; `saas deploy` and `saas start` only manage the `monitoring-client` service on this node.

## 3. Accessing the LLM node

Open WebUI:

```
http://ai01.example.com:3000
```

Ollama API through the nginx gateway (all requests require the `Authorization: Bearer <ai_api_key>` header):

```bash
# list models
curl -H "Authorization: Bearer $AI_API_KEY" \
  http://ai01.example.com/ollama/api/tags

# generate text
curl -H "Authorization: Bearer $AI_API_KEY" \
  -d '{"model":"phi3:mini","prompt":"Write a cold email","stream":false}' \
  http://ai01.example.com/ollama/api/generate
```

Requests without the correct Bearer token return `401 Unauthorized`.
