# Local Deployment

This guide installs the full local stack (master, slave, worker) on the same machine using your `BlackOpsFile`.

Follow the steps below on a **fresh** installation of **Ubuntu 22.04**.

Before starting, make sure that:

- you can run commands as `root` on your local computer (password-based SSH login enabled for `root`),
- you have Git credentials (`GIT_USERNAME` and `GIT_PASSWORD`) with access to the MassProspecting repositories.

- [1. Install the `saas` command](#1-install-the-saas-command)
- [2. Download the `BlackOpsFile`](#2-download-the-blackopsfile)
- [3. Clone the BlackOps Repository](#3-clone-the-blackops-repository)
- [4. Setup the Environment Variable `MYSAAS_ROOT_PASSWORD`](#4-setup-the-environment-variable-mysaas_root_password)
- [5. Install the Environment](#5-install-the-environment)
- [6. Start MassProspecting Service](#6-start-massprospecting-service)
- [7. Login to MassProspecting](#7-login-to-massprospecting)
- [8. Stop MassProspecting Service](#8-stop-massprospecting-service)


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

Then edit `~/BlackOpsFile` and replace the `<write-here>` values with your secrets. Optional integrations can be left empty, or configured by exporting the equivalent environment variables before running the deployment command, for example:

```
export GIT_USERNAME=<your git username>
export GIT_PASSWORD=<your git password or personal access token>
```

By default, transactional emails point to a local dummy SMTP server (`smtp.localhost`), so the platform can boot without an SMTP provider. Configure `SMTP_*` variables (or edit the `BlackOpsFile`) to send real emails.

To run RPA profiles on the worker node, set `ADSPOWER_API_KEY` to your AdsPower API key. If it is empty, the worker starts without AdsPower and skips RPA profile control.

### 3. Clone the BlackOps Repository

Some `.op` files are required to install **MassProspecting** using [BlackOps](https://github.com/VyMECO/blackops).

Clone the [BlackOps](https://github.com/VyMECO/blackops) repository instead of downloading each `.op` file one by one:

```
cd ~ && \
git clone https://github.com/VyMECO/blackops.git
```

The downloaded `BlackOpsFile` already points its `repositories` setting to the `ops` folder of the cloned repository:

```
BlackOps.set(
    repositories: [
        File.expand_path('~/blackops/ops'),
    ],
)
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
saas migrations --config=./BlackOpsFile --node=localmaster && \
saas migrations --config=./BlackOpsFile --node=localslave
```

### 6. Start MassProspecting Service

```
saas start --config=./BlackOpsFile --node=localmaster --root && \
saas start --config=./BlackOpsFile --node=localslave --root && \
saas start --config=./BlackOpsFile --node=localworker --root
```

### 7. Login to MassProspecting

The deployment creates a `.sandbox` marker file in each code folder, so local HTTP (`http://127.0.0.1:3000`) login persists after redirects. If you need to enable sandbox mode manually in the master node:

```
cd /home/mass/code1/master
touch .sandbox
```

1. Visit [http://127.0.0.1:3000](http://127.0.0.1:3000).
2. Access with default credentials:

    - email: `su@connectionsphere.com` (the super-user `su` created by the migrations)
    - password: `Testing123`

### 8. Stop MassProspecting Service

```
saas stop --config=./BlackOpsFile --node=localmaster --root && \
saas stop --config=./BlackOpsFile --node=localslave --root && \
saas stop --config=./BlackOpsFile --node=localworker --root
```

