# ELK Stack on Kali Linux: From-Scratch Tutorial

[← Back to README](README.md)

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. How the Components Work Together](#2-how-the-components-work-together)
- [3. Requirements](#3-requirements)
- [4. Prepare Kali Linux](#4-prepare-kali-linux)
- [5. Add the Official Elastic Repository](#5-add-the-official-elastic-repository)
- [6. Install All Four Components](#6-install-all-four-components)
- [7. Configure Elasticsearch with Security and HTTPS](#7-configure-elasticsearch-with-security-and-https)
- [8. Configure Kibana](#8-configure-kibana)
- [9. Prepare the Index and Logstash Account](#9-prepare-the-index-and-logstash-account)
- [10. Configure Logstash](#10-configure-logstash)
- [11. Configure Filebeat](#11-configure-filebeat)
- [12. Test Log Ingestion](#12-test-log-ingestion)
- [13. Create the Data View](#13-create-the-data-view)
- [14. Build the Dashboard](#14-build-the-dashboard)
- [15. Start and Stop the Stack](#15-start-and-stop-the-stack)
- [16. Common Errors](#16-common-errors)
- [17. Security Notes](#17-security-notes)
- [18. Final Checklist](#18-final-checklist)

## 1. Introduction

This tutorial builds a log monitoring system on a **fresh Kali Linux** installation. You install every package from Elastic's official repository and create every configuration yourself. You only need to **read** this page: nothing from this GitHub repository has to be downloaded.

All components use version **9.5.6**, installed natively. Run the steps in order. Sample outputs are **illustrative**, so yours will differ. Menu names can vary slightly. Elastic tests specific operating systems; check its [support matrix](https://www.elastic.co/support/matrix) because Kali may not be listed.

## 2. How the Components Work Together

```text
systemd journal ─────────┐
                         ├─> Filebeat ──5044──> Logstash ──HTTPS──> Elasticsearch :9200
/var/log/elk-lab/*.log ──┘                                                ^
                                              Browser ──> Kibana :5601 ───┘
```

| Component | Job |
|---|---|
| Filebeat | Collects logs and sends them |
| Logstash | Receives and processes logs |
| Elasticsearch | Stores and searches logs |
| Kibana | Web interface and dashboard |

## 3. Requirements

- 64-bit Kali Linux with systemd (a virtual machine is fine)
- Suggested: 8 GB RAM, 4 CPU cores, 30 GB free disk
- A user with `sudo`, internet access and a browser

Some steps create files with `sudo tee FILE <<'EOF'`. Copy the **whole block**, including the last `EOF` line. It writes everything in between into the file and replaces what was there.

## 4. Prepare Kali Linux

### Step 4.1: Update Kali

**Objective:** Bring the system up to date.

**Command:**

```bash
sudo apt update && sudo apt full-upgrade -y
```

**Explanation:** Refreshes package lists and installs updates. It can take a long time. Restart with `sudo reboot` if the kernel was updated.

**Expected output (illustrative):**

```text
Reading package lists... Done
... upgraded, ... newly installed
```

**Verify:**

```bash
apt list --upgradable
```

**Troubleshooting:** If APT is locked, wait for the other update to finish. If interrupted, run `sudo dpkg --configure -a`.

### Step 4.2: Install prerequisites

**Objective:** Install the tools used in this guide.

**Command:**

```bash
sudo apt install -y wget curl gpg apt-transport-https nano && free -h && df -h / && timedatectl
```

**Explanation:** Installs download and key tools, then shows memory, disk and clock. **You do not need to install Java**: Elasticsearch and Logstash packages include their own.

**Expected output (illustrative):**

```text
Mem:  7.7Gi ...
System clock synchronized: yes
```

**Verify:**

```bash
ps -p 1 -o comm=
```

**Troubleshooting:** The result should be `systemd`. For a wrong clock run `sudo timedatectl set-ntp true`.

## 5. Add the Official Elastic Repository

### Step 5.1: Add the signing key and repository

**Objective:** Allow APT to install genuine Elastic packages.

**Command:**

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-9.x.list
sudo apt update
```

**Explanation:** Saves Elastic's public key, adds the 9.x repository and reloads the package list.

**Expected output (illustrative):**

```text
Get: https://artifacts.elastic.co/packages/9.x/apt stable InRelease
```

**Verify:**

```bash
apt-cache madison elasticsearch | grep 9.5.6
```

**Troubleshooting:** `NO_PUBKEY` means the key was not saved. If `gpg` asks to overwrite an existing file, answer `y`.

## 6. Install All Four Components

### Step 6.1: Install version 9.5.6

**Objective:** Install and pin matching versions.

**Command:**

```bash
apt-cache madison logstash | grep 9.5.6
sudo apt install -y elasticsearch=9.5.6 kibana=9.5.6 logstash=1:9.5.6-1 filebeat=9.5.6
sudo apt-mark hold elasticsearch kibana logstash filebeat
```

**Explanation:** The first line shows Logstash's exact version string; use it if it differs from `1:9.5.6-1`. `hold` prevents accidental upgrades. Do not start any service yet. The installer may print a password: keep it private.

**Expected output (illustrative):**

```text
Setting up elasticsearch (9.5.6) ...
Setting up kibana (9.5.6) ...
elasticsearch set on hold.
```

**Verify:**

```bash
dpkg -l elasticsearch kibana logstash filebeat | grep -E '^.i'
```

**Troubleshooting:** `Version not found` means the string is different or `apt update` failed.

## 7. Configure Elasticsearch with Security and HTTPS

Installation generates certificates and stores their passwords securely. You will write the main configuration yourself and use those certificates.

### Step 7.1: Check the certificates

**Objective:** Confirm that security setup ran.

**Command:**

```bash
sudo ls /etc/elasticsearch/certs
```

**Explanation:** Lists the certificate files.

**Expected output (illustrative):**

```text
http.p12  http_ca.crt  transport.p12
```

**Verify:**

```bash
sudo /usr/share/elasticsearch/bin/elasticsearch-keystore list
```

**Troubleshooting:** If the files are missing, automatic security setup did not run. Do not disable security. Read the installation messages and Elastic's security setup documentation before continuing.

### Step 7.2: Write elasticsearch.yml

**Objective:** Create the complete configuration and limit memory.

**Command:**

```bash
sudo cp /etc/elasticsearch/elasticsearch.yml /etc/elasticsearch/elasticsearch.yml.original
sudo tee /etc/elasticsearch/elasticsearch.yml > /dev/null <<'EOF'
cluster.name: elk-lab
node.name: node-1
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

# Local machine only
http.host: 127.0.0.1
transport.host: 127.0.0.1
cluster.initial_master_nodes: ["node-1"]

xpack.security.enabled: true
xpack.security.enrollment.enabled: true
xpack.security.http.ssl:
  enabled: true
  keystore.path: certs/http.p12
xpack.security.transport.ssl:
  enabled: true
  verification_mode: certificate
  keystore.path: certs/transport.p12
  truststore.path: certs/transport.p12
EOF
printf '%s\n' '-Xms1g' '-Xmx1g' | sudo tee /etc/elasticsearch/jvm.options.d/heap.options
```

**Explanation:** Backs up the default, writes a single-node HTTPS configuration and sets 1 GB of Java memory. Do this before the first start.

**Expected output (illustrative):**

```text
-Xms1g
-Xmx1g
```

**Verify:**

```bash
sudo cat /etc/elasticsearch/elasticsearch.yml
```

**Troubleshooting:** YAML indentation uses spaces. Each setting must appear only once.

### Step 7.3: Start and set the password

**Objective:** Start Elasticsearch and create the administrator password.

**Command:**

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now elasticsearch
sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic
```

**Explanation:** Starts the service now and at boot, then prints a new password for `elastic`. Save it privately.

**Expected output (illustrative):**

```text
Password for the [elastic] user successfully reset.
New value: <your-password>
```

**Verify:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic "https://127.0.0.1:9200/_cluster/health?pretty"
```

**Troubleshooting:** Health should be `green` or `yellow`. If the service fails, run `sudo journalctl -u elasticsearch -n 50 --no-pager` and `sudo tail -n 50 /var/log/elasticsearch/elk-lab.log`. `401` means a wrong password.

## 8. Configure Kibana

### Step 8.1: Write kibana.yml

**Objective:** Point Kibana to Elasticsearch over HTTPS.

**Command:**

```bash
sudo install -d -o root -g kibana -m 750 /etc/kibana/certs
sudo install -o root -g kibana -m 640 /etc/elasticsearch/certs/http_ca.crt /etc/kibana/certs/http_ca.crt
sudo cp /etc/kibana/kibana.yml /etc/kibana/kibana.yml.original
sudo tee /etc/kibana/kibana.yml > /dev/null <<'EOF'
server.port: 5601
server.host: "localhost"

elasticsearch.hosts: ["https://127.0.0.1:9200"]
elasticsearch.username: "kibana_system"
elasticsearch.ssl.certificateAuthorities: ["/etc/kibana/certs/http_ca.crt"]

logging:
  appenders:
    file:
      type: file
      fileName: /var/log/kibana/kibana.log
      layout:
        type: json
  root:
    appenders: [default, file]

pid.file: /run/kibana/kibana.pid
EOF
```

**Explanation:** Gives Kibana the public CA certificate, backs up the default file and writes the new one. `kibana_system` is Kibana's built-in service account. No enrollment token is needed with this manual method.

**Expected output (illustrative):**

```text
(no output means success)
```

**Verify:**

```bash
sudo -u kibana test -r /etc/kibana/certs/http_ca.crt && echo readable
```

**Troubleshooting:** `invalid group` means Kibana is not installed.

### Step 8.2: Store the Kibana password and start

**Objective:** Connect Kibana securely.

**Command:**

```bash
sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u kibana_system
sudo /usr/share/kibana/bin/kibana-keystore create
sudo /usr/share/kibana/bin/kibana-keystore add elasticsearch.password
sudo chown root:kibana /etc/kibana/kibana.keystore && sudo chmod 660 /etc/kibana/kibana.keystore
sudo systemctl enable --now kibana
```

**Explanation:** Run these **one line at a time** because they ask questions. Copy the `kibana_system` password and paste it at the `add` prompt. If `create` says a keystore exists, answer `N`.

**Expected output (illustrative):**

```text
New value: <kibana-system-password>
Enter value for elasticsearch.password: ****
```

**Verify:**

```bash
systemctl is-active kibana && curl -I http://localhost:5601
```

**Troubleshooting:** Wait a few minutes. Then check `sudo tail -n 50 /var/log/kibana/kibana.log`. An authentication error means the stored password is wrong: run `add` again and restart Kibana.

Open `http://localhost:5601` and log in as **`elastic`** (not `kibana_system`).

> 📸 **Screenshot to capture:** The login page with no password visible. Name it `login-screen.png`.

> 📸 **Screenshot to capture:** The Kibana home page. Name it `kibana-home.png`.

## 9. Prepare the Index and Logstash Account

### Step 9.1: Create the index template

**Objective:** Define field types before any log arrives.

**Command:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic -H 'Content-Type: application/json' -X PUT https://127.0.0.1:9200/_index_template/system-logs -d '{"index_patterns":["system-logs-*"],"priority":200,"template":{"settings":{"number_of_shards":1,"number_of_replicas":0},"mappings":{"properties":{"@timestamp":{"type":"date"},"message":{"type":"text"},"app_message":{"type":"text"},"host":{"properties":{"name":{"type":"keyword"}}},"process":{"properties":{"name":{"type":"keyword"}}},"log":{"properties":{"level":{"type":"keyword"}}},"fields":{"properties":{"log_source":{"type":"keyword"}}}}}}}'
```

**Explanation:** Indexes named `system-logs-*` will use these types. `keyword` fields can be grouped in charts. Zero replicas suits a single node. Enter the `elastic` password.

**Expected output (illustrative):**

```text
{"acknowledged":true}
```

**Verify:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://127.0.0.1:9200/_index_template/system-logs?pretty
```

**Troubleshooting:** A parsing error means the command was copied incompletely.

### Step 9.2: Create a limited role

**Objective:** Allow writing to the project indexes only.

**Command:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic -H 'Content-Type: application/json' -X PUT https://127.0.0.1:9200/_security/role/logstash_writer -d '{"cluster":["monitor"],"indices":[{"names":["system-logs-*"],"privileges":["auto_configure","create_index","create_doc","view_index_metadata"]}]}'
```

**Explanation:** Logstash gets minimal permissions instead of administrator access.

**Expected output (illustrative):**

```text
{"role":{"created":true}}
```

**Verify:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://127.0.0.1:9200/_security/role/logstash_writer?pretty
```

**Troubleshooting:** `401` means a wrong `elastic` password.

### Step 9.3: Create the Logstash user

**Objective:** Create the account Logstash will use.

**Command:**

```bash
sudo -v
read -rsp 'New Logstash user password: ' LSPW && echo
```

**Explanation:** `sudo -v` confirms sudo first. `read` hides your typing and keeps the password in a temporary variable. Use at least 12 letters and numbers. Run the next block in the same terminal after typing it.

**Expected output (illustrative):**

```text
New Logstash user password:
```

**Verify:**

```bash
test ${#LSPW} -ge 12 && echo length-ok
```

**Troubleshooting:** If nothing prints, repeat with a longer password.

### Step 9.4: Send the user to Elasticsearch

**Objective:** Save the account with its role.

**Command:**

```bash
printf '{"password":"%s","roles":["logstash_writer"]}' "$LSPW" | sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic -H 'Content-Type: application/json' -X PUT https://127.0.0.1:9200/_security/user/logstash_writer_user -d @-
unset LSPW
```

**Explanation:** Sends the account details, then removes the variable. Enter the `elastic` password when asked.

**Expected output (illustrative):**

```text
{"created":true}
```

**Verify:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://127.0.0.1:9200/_security/user/logstash_writer_user?pretty
```

**Troubleshooting:** A password validation error means the variable was empty or too short; repeat the previous step.

## 10. Configure Logstash

### Step 10.1: Write the Logstash files

**Objective:** Create the settings, pipeline list and pipeline.

**Command:**

```bash
sudo install -d -o root -g logstash -m 750 /etc/logstash/certs
sudo install -o root -g logstash -m 640 /etc/elasticsearch/certs/http_ca.crt /etc/logstash/certs/http_ca.crt
sudo tee /etc/logstash/logstash.yml > /dev/null <<'EOF'
path.data: /var/lib/logstash
path.logs: /var/log/logstash
api.http.host: 127.0.0.1
EOF
sudo tee /etc/logstash/pipelines.yml > /dev/null <<'EOF'
- pipeline.id: main
  path.config: "/etc/logstash/conf.d/*.conf"
EOF
sudo tee /etc/logstash/conf.d/elk-lab.conf > /dev/null <<'EOF'
input {
  beats {
    host => "127.0.0.1"
    port => 5044
  }
}

filter {
  if [fields][log_source] == "application" {
    grok {
      match => { "message" => "^%{TIMESTAMP_ISO8601:app_time} %{LOGLEVEL:[log][level]} %{GREEDYDATA:app_message}$" }
    }
    if "_grokparsefailure" not in [tags] {
      date {
        match => ["app_time", "ISO8601"]
        remove_field => ["app_time"]
      }
    }
    mutate {
      add_field => { "[process][name]" => "demo-app" }
    }
  }
}

output {
  elasticsearch {
    hosts => ["https://127.0.0.1:9200"]
    user => "logstash_writer_user"
    password => "${LS_ES_PWD}"
    ssl_enabled => true
    ssl_certificate_authorities => ["/etc/logstash/certs/http_ca.crt"]
    index => "system-logs-%{+YYYY.MM.dd}"
    data_stream => "false"
    action => "create"
    ilm_enabled => false
    manage_template => false
  }
}
EOF
```

**Explanation:** The pipeline receives Beats data on 5044, parses demo application lines, and writes to a daily `system-logs-` index over HTTPS. `${LS_ES_PWD}` reads a stored secret.

**Expected output (illustrative):**

```text
(no output means success)
```

**Verify:**

```bash
sudo ls -l /etc/logstash/conf.d/ /etc/logstash/certs
```

**Troubleshooting:** Keep only this `.conf` file in `conf.d`, or the files are merged.

### Step 10.2: Store the password

**Objective:** Keep the secret outside the configuration.

**Command:**

```bash
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash create
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash add LS_ES_PWD
sudo chown root:logstash /etc/logstash/logstash.keystore && sudo chmod 640 /etc/logstash/logstash.keystore
```

**Explanation:** Run one line at a time. Enter the **Logstash user's** password at the `add` prompt. For this lab you may continue without a keystore password; file permissions protect it.

**Expected output (illustrative):**

```text
Created Logstash keystore ...
Added 'ls_es_pwd' to the Logstash keystore.
```

**Verify:**

```bash
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash list
```

**Troubleshooting:** If a keystore exists, do not overwrite it; run only `add` and `chown`.

### Step 10.3: Test and start Logstash

**Objective:** Validate the pipeline, then start it.

**Command:**

```bash
sudo -u logstash /usr/share/logstash/bin/logstash --path.settings /etc/logstash --path.data /tmp/logstash-test -t && sudo systemctl enable --now logstash
```

**Explanation:** `-t` checks the configuration and exits. The service starts only if it passes.

**Expected output (illustrative):**

```text
Configuration OK
```

**Verify:**

```bash
systemctl is-active logstash && sudo ss -ltnp | grep 5044
```

**Troubleshooting:** Port 5044 can take a minute or more. Read `sudo journalctl -u logstash -n 80 --no-pager`.

## 11. Configure Filebeat

`journald` collects the system journal. `filestream` collects a small demo application log. Other applications need their own path, parsing pattern and permissions.

### Step 11.1: Create the demo log and filebeat.yml

**Objective:** Configure both inputs.

**Command:**

```bash
sudo install -d -m 755 /var/log/elk-lab
echo "$(date -Iseconds) INFO Demo application started" | sudo tee -a /var/log/elk-lab/app.log
sudo cp /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.original
sudo tee /etc/filebeat/filebeat.yml > /dev/null <<'EOF'
filebeat.inputs:
  - type: journald
    id: elk-lab-journal
    fields:
      log_source: system

  - type: filestream
    id: elk-lab-app
    paths:
      - /var/log/elk-lab/*.log
    prospector.scanner.fingerprint.enabled: false
    file_identity.native: ~
    fields:
      log_source: application

output.logstash:
  hosts: ["127.0.0.1:5044"]
EOF
```

**Explanation:** Creates a demo log, backs up the default and writes the new configuration. The fingerprint settings allow very small files to be read. The only output is Logstash.

**Expected output (illustrative):**

```text
2026-01-01T10:00:00+05:00 INFO Demo application started
```

**Verify:**

```bash
sudo filebeat test config
```

**Troubleshooting:** Expected `Config OK`. For ownership errors run `sudo chown root:root /etc/filebeat/filebeat.yml && sudo chmod 600 /etc/filebeat/filebeat.yml`.

### Step 11.2: Test the connection and start

**Objective:** Start sending logs.

**Command:**

```bash
sudo filebeat test output && sudo systemctl enable --now filebeat
```

**Explanation:** Tests port 5044 before starting. A TLS warning is expected because this link stays on the local machine.

**Expected output (illustrative):**

```text
dial up... OK
TLS... WARN secure connection disabled
talk to server... OK
```

**Verify:**

```bash
systemctl is-active filebeat
```

**Troubleshooting:** `connection refused` means Logstash is not ready. Check `sudo journalctl -u filebeat -n 50 --no-pager`.

## 12. Test Log Ingestion

### Step 12.1: Generate and find test logs

**Objective:** Prove that logs travel end to end.

**Command:**

```bash
logger "ELKLAB system test"
echo "$(date -Iseconds) ERROR ELKLAB application test" | sudo tee -a /var/log/elk-lab/app.log
sleep 30
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic "https://127.0.0.1:9200/system-logs-*/_search?q=message:ELKLAB&size=2&pretty"
```

**Explanation:** Creates one system and one application event, waits, then searches.

**Expected output (illustrative):**

```text
"hits" : {
  "total" : { "value" : 2, "relation" : "eq" },
```

**Verify:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic "https://127.0.0.1:9200/_cat/indices/system-logs-*?v"
```

**Troubleshooting:** No index or zero hits: wait a minute, then check Filebeat and Logstash logs. `403` means a role problem; `401` means a wrong stored password.

## 13. Create the Data View

1. In Kibana open **Stack Management → Data Views → Create data view**.
2. Name and index pattern: `system-logs-*`. Timestamp field: `@timestamp`. Save.
3. Open **Discover**, select `system-logs-*`, choose **Last 15 minutes** and search `message : *ELKLAB*`.

**Expected (illustrative):** your test events. **If empty:** widen the time range and generate the events again.

> 📸 **Screenshot to capture:** The test events in Discover. Name it `discover.png`.

## 14. Build the Dashboard

Open **Dashboards → Create dashboard**, add a visualization (Lens), select `system-logs-*` and set **Last 24 hours**.

| Title | Chart | Horizontal axis | Vertical axis |
|---|---|---|---|
| System Logs Over Time | Bar | `@timestamp` | Count of records |
| Logs by Host | Bar | Top values of `host.name` | Count of records |
| Logs by Process | Horizontal bar | Top 10 values of `process.name` | Count of records |

1. Add the filter `fields.log_source : "system"` to **System Logs Over Time**.
2. Create and save each chart, returning to the dashboard each time.
3. Save the dashboard as **`Kali System Monitoring Dashboard`**.

**Verify:** run `logger "ELKLAB dashboard test"`, wait and click **Refresh**. All three charts should show data. One computer gives one host bar.

> 📸 **Screenshot to capture:** The full dashboard with its time range. Name it `kibana-dashboard.png`.

## 15. Start and Stop the Stack

### Step 15.1: Create the scripts

**Objective:** Write two helper scripts yourself.

**Command:**

```bash
mkdir -p ~/elk-project && cd ~/elk-project
cat > START_ELK.sh <<'EOF'
#!/usr/bin/env bash
set -e
sudo systemctl start elasticsearch kibana logstash filebeat
systemctl is-active elasticsearch kibana logstash filebeat
EOF
cat > STOP_ELK.sh <<'EOF'
#!/usr/bin/env bash
set -e
sudo systemctl stop filebeat logstash kibana elasticsearch
echo "ELK services stopped."
EOF
chmod +x START_ELK.sh STOP_ELK.sh
```

**Explanation:** Creates a folder and two executable scripts.

**Expected output (illustrative):**

```text
(no output means success)
```

**Verify:**

```bash
ls -l ~/elk-project
```

**Troubleshooting:** Make sure both `EOF` lines were copied.

### Step 15.2: Use the scripts

**Objective:** Stop and restart all services.

**Command:**

```bash
~/elk-project/STOP_ELK.sh
~/elk-project/START_ELK.sh
```

**Explanation:** Stops everything, then starts it again. Kibana and Logstash need a few minutes to become ready.

**Expected output (illustrative):**

```text
ELK services stopped.
active
active
active
active
```

**Verify:**

```bash
systemctl is-active elasticsearch kibana logstash filebeat
```

**Troubleshooting:** For a failed service run `sudo journalctl -u <service> -n 50 --no-pager`.

## 16. Common Errors

| Problem | Solution |
|---|---|
| A service is killed | Check `free -h`; give the virtual machine more RAM |
| Disk watermark warnings | Check `df -h` and free disk space |
| Certificate errors | Repeat the CA copy command; do not disable verification |
| `_grokparsefailure` | Demo lines must be `time LEVEL message` |
| Empty process chart | Widen the time range and check `process.name` in Discover |
| Versions differ | Check `apt-mark showhold` and `dpkg -l` |

## 17. Security Notes

- This is a local learning setup, not a production design.
- Never publish passwords, keystores, certificates, private keys or raw logs.
- Check screenshots for usernames, hostnames, IP addresses and private log text.
- Change any secret that was accidentally shared.

## 18. Final Checklist

- [ ] All components are version 9.5.6 and `active`
- [ ] Elasticsearch answers over HTTPS
- [ ] Kibana login works
- [ ] Filebeat and Logstash tests pass
- [ ] `system-logs-*` indexes contain documents
- [ ] Data View uses `@timestamp`
- [ ] All three charts on **Kali System Monitoring Dashboard** show data

[Back to README](README.md)
