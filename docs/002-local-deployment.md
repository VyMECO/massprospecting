# Local Deployment

This guide installs the full local stack (master, slave, worker) on the same machine using your `BlackOpsFile`.

Follow the steps below on a **fresh** installation of **Ubuntu 22.04**.

- [1. Install the `saas` command](#1-install-the-saas-command)
- [2. Download the `BlackOpsFile`](#2-download-the-blackopsfile)
- [3. Download Required Operations](#3-download-required-operations)
- [4. Setup the Environment Variable `MYSAAS_ROOT_PASSWORD`](#4-setup-the-environment-variable-mysaas_root_password)
- [5. Install the Environment](#5-install-the-environment)
- [6. Start My.SaaS Service](#6-start-massprospecting-service)
- [7. Login to My.SaaS](#7-login-to-massprospecting)
- [8. Stop My.SaaS Service](#8-stop-massprospecting-service)


### 1. Install the `saas` command

You need to [install the BlackOps's `saas` command](https://github.com/VyMECO/blackops?tab=readme-ov-file#install-the-saas-command) in your local environment.

```
wget https://github.com/VyMECO/blackops/raw/refs/heads/main/bin/saas--ubuntu-22.04
sudo mv ./saas--ubuntu-22.04 /usr/bin/saas
sudo chmod 755 /usr/bin/saas
```

### 2. Download the `BlackOpsFile`

This is a basic configuration for installing a local environment.

If you want to know more about `BlackOpsFile`, refer to [this tutorial](https://github.com/VyMECO/blackops?tab=readme-ov-file#3-configuration-files).

```
cd ~ && \
wget https://raw.githubusercontent.com/VyMECO/massprospecting/refs/heads/main/BlackOpsFile
```

### 3. Download Required Operations

Some `.op` files are required to install **My.SaaS** using [BlackOps](https://github.com/VyMECO/blackops).

```
cd ~ && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/hostname.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mysaas.install.ubuntu_22_04.base.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mysaas.install.ubuntu_22_04.adspower.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mysaas.install.ubuntu_22_04.postgresql.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mysaas.install.ubuntu_22_04.service.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mysaas.deploy.base.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mysaas.start.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mysaas.stop.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/monitoring.install.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/monitoring-client.install.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mass.master.install.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mass.slave.install.op && \
wget https://raw.githubusercontent.com/VyMECO/blackops/refs/heads/main/ops/mass.worker.install.op
```

### 4. Setup the Environment Variable `MYSAAS_ROOT_PASSWORD`

```
export MYSAAS_ROOT_PASSWORD=<root password of your local computer>
```

### 5. Install the Environment

The line below will install 3 nodes, **master**, **slave** and **worker**.

In a production environment, `master`, `slave` and `worker` are hosted in different servers (nodes).

```
saas install --config=./BlackOpsFile --node=* --root && \
saas deploy --config=./BlackOpsFile --node=* && \
saas migrations --config=./BlackOpsFile --node=master && \
saas migrations --config=./BlackOpsFile --node=slave
```

### 6. Start MassProspecting Service

```
saas start --config=./BlackOpsFile --node=master --root && \
saas start --config=./BlackOpsFile --node=slave --root && \
saas start --config=./BlackOpsFile --node=worker --root
```

### 7. Login to MassProspecting

If you are running over local HTTP (`http://127.0.0.1:3000`) and login does not persist after redirect, enable sandbox mode in the project root:

```
cd ~/code1/mass.master
touch .sandbox
```

1. Visit [http://127.0.0.1:3000](http://127.0.0.1:3000).
2. Access with default credentials:

    - username: `su`
    - password: `Testing123`

### 8. Stop MassProspecting Service

```
saas stop --config=./BlackOpsFile --node=master --root && \
saas stop --config=./BlackOpsFile --node=slave --root && \
saas stop --config=./BlackOpsFile --node=worker --root 
```

