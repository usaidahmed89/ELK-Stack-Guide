# Build an ELK Stack Log Monitoring System on Kali Linux

[← Back to README](README.md)

## Table of Contents

- [1. Introduction and Project Overview](#1-introduction-and-project-overview)
- [2. What Is the ELK Stack?](#2-what-is-the-elk-stack)
- [3. System Requirements and Prerequisites](#3-system-requirements-and-prerequisites)
- [4. Prepare Kali Linux](#4-prepare-kali-linux)
- [5. Install and Configure Elasticsearch](#5-install-and-configure-elasticsearch)
- [6. Install and Configure Kibana](#6-install-and-configure-kibana)
- [7. Install Logstash](#7-install-logstash)
- [8. Install Filebeat](#8-install-filebeat)
- [9. Configure journald and Application Log Collection](#9-configure-journald-and-application-log-collection)
- [10. Create the Logstash Pipeline](#10-create-the-logstash-pipeline)
- [11. Connect Logstash to Elasticsearch Securely](#11-connect-logstash-to-elasticsearch-securely)
- [12. Test the Complete Log Pipeline](#12-test-the-complete-log-pipeline)
- [13. Create the Kibana Data View](#13-create-the-kibana-data-view)
- [14. Build the Monitoring Dashboard](#14-build-the-monitoring-dashboard)
- [15. Start and Stop Services](#15-start-and-stop-services)
- [16. Troubleshooting](#16-troubleshooting)
- [17. Security and GitHub Publishing](#17-security-and-github-publishing)
- [18. Final Verification Checklist](#18-final-verification-checklist)

## 1. Introduction and Project Overview

You will build a log monitoring system on a single Kali Linux machine, without Docker. It collects system logs from the systemd journal and logs from a small demo application, processes them, stores them and shows them on a dashboard.

Follow the steps in order. Read each explanation before running the command. All sample outputs are **illustrative**: your names, times, numbers and wording will differ. The guide targets version **9.5.6**; menu labels and messages can vary between releases.

## 2. What Is the ELK Stack?

```text
journald (system logs) ─┐
                        ├─> Filebeat ──5044──> Logstash ──HTTPS 9200──> Elasticsearch <── Kibana :5601 <── Browser
/var/log/elk-lab/*.log ─┘
```

| Component | Job |
|---|---|
| Filebeat | Reads logs and ships them |
| Logstash | Parses and transforms events |
| Elasticsearch | Stores and searches events |
| Kibana | Web interface, searches and dashboards |

## 3. System Requirements and Prerequisites

- 64-bit Kali Linux with systemd (a virtual machine is fine)
- Suggested for this lab: 8 GB RAM, 4 CPU cores, 30 GB free disk
- A `sudo` user, internet access and a web browser
- Basic terminal knowledge

To edit files this guide uses `nano`: save with **Ctrl+O**, press **Enter**, exit with **Ctrl+X**.

## 4. Prepare Kali Linux

### Step 4.1: Check the machine

**Objective:** Confirm the architecture, memory, disk space and clock.

**Command:**

```bash
uname -m && free -h && df -h / && timedatectl
```

**Explanation:** `uname` shows the CPU type, `free` shows memory, `df` shows disk space and `timedatectl` shows time settings. Correct time matters because logs are searched by time.

**Expected output (illustrative):**

```text
x86_64
Mem:   7.7Gi ...
/dev/sda1   60G   18G   40G  31% /
System clock synchronized: yes
```

**Verify:**

```bash
ps -p 1 -o comm=
```

**Troubleshooting:** Verification should print `systemd`. If the clock is wrong, run `sudo timedatectl set-ntp true`. On ARM machines it prints `aarch64`; use ARM64 packages (APT selects them).

### Step 4.2: Install tools and clone the repository

**Objective:** Install the helper programs and download this project.

**Command:**

```bash
sudo apt-get update && sudo apt-get install -y wget curl gpg apt-transport-https git nano
git clone https://github.com/<your-username>/ELK-Stack-Project.git ~/ELK-Stack-Project && cd ~/ELK-Stack-Project
```

**Explanation:** APT refreshes its package list and installs the tools. Git copies the repository. Replace `<your-username>` with the repository owner's GitHub name.

**Expected output (illustrative):**

```text
Setting up apt-transport-https ...
Cloning into '/home/user/ELK-Stack-Project'...
```

**Verify:**

```bash
ls configs scripts
```

**Troubleshooting:** `Repository not found` means the URL is wrong or the repository is private. APT lock errors mean another update is running; wait and retry.

## 5. Install and Configure Elasticsearch

### Step 5.1: Add the Elastic repository

**Objective:** Tell APT where to get official Elastic packages.

**Command:**

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-9.x.list
sudo apt-get update
```

**Explanation:** The first command saves Elastic's signing key so APT can check that packages are genuine. The second adds the 9.x repository.

**Expected output (illustrative):**

```text
deb [signed-by=...] https://artifacts.elastic.co/packages/9.x/apt stable main
Get: https://artifacts.elastic.co/packages/9.x/apt stable InRelease
```

**Verify:**

```bash
apt-cache madison elasticsearch | grep 9.5.6
```

**Troubleshooting:** `NO_PUBKEY` means the key step failed; repeat it. If 9.5.6 is not listed, check the repository line and your internet connection.

### Step 5.2: Install Elasticsearch

**Objective:** Install version 9.5.6.

**Command:**

```bash
sudo apt-get install -y elasticsearch=9.5.6
```

**Explanation:** Installs Elasticsearch with its own Java. It also turns on security and creates certificates. The output may contain a generated password: **do not screenshot or publish it**.

**Expected output (illustrative):**

```text
Setting up elasticsearch (9.5.6) ...
Security autoconfiguration information ...
```

**Verify:**

```bash
dpkg -l elasticsearch | tail -n 1
```

**Troubleshooting:** If a download fails, run `sudo apt-get update` and retry.

### Step 5.3: Keep it local and limit memory

**Objective:** Accept connections only from this machine and use 1 GB of Java memory.

**Command:**

```bash
sudo sed -i 's/^http.host: 0.0.0.0/http.host: 127.0.0.1/' /etc/elasticsearch/elasticsearch.yml
printf '%s\n' '-Xms1g' '-Xmx1g' | sudo tee /etc/elasticsearch/jvm.options.d/heap.options
```

**Explanation:** Auto-configuration may listen on all network interfaces; `sed` changes this to localhost. The heap file sets the minimum and maximum Java memory. Do this **before the first start**.

**Expected output (illustrative):**

```text
-Xms1g
-Xmx1g
```

**Verify:**

```bash
sudo grep -E '^(http.host|xpack.security)' /etc/elasticsearch/elasticsearch.yml
```

**Troubleshooting:** You should see `http.host: 127.0.0.1` and security enabled. If there is no `http.host` line, add it with `sudo nano`. Never add it twice.

### Step 5.4: Start Elasticsearch

**Objective:** Start the service now and at every boot.

**Command:**

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now elasticsearch
```

**Explanation:** `daemon-reload` reads new service files; `enable --now` enables and starts the service.

**Expected output (illustrative):**

```text
Created symlink ... elasticsearch.service
```

**Verify:**

```bash
systemctl is-active elasticsearch
```

**Troubleshooting:** If not `active`, run `sudo journalctl -u elasticsearch -n 50 --no-pager` and `sudo tail -n 50 /var/log/elasticsearch/elasticsearch.log`. Low RAM is a common cause.

### Step 5.5: Set the password and check health

**Objective:** Create a password for the `elastic` administrator and test the server.

**Command:**

```bash
sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic "https://127.0.0.1:9200/_cluster/health?pretty"
```

**Explanation:** The first command prints a new password; keep it private. The second asks for it and checks health over HTTPS.

**Expected output (illustrative):**

```text
New value: <your-password>
{
  "cluster_name" : "elasticsearch",
  "status" : "green",
  "number_of_nodes" : 1
}
```

**Verify:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://127.0.0.1:9200
```

**Troubleshooting:** `401` means a wrong password. `Connection refused` means the service is not ready. `yellow` is often normal on one node because replica copies have nowhere to go.

## 6. Install and Configure Kibana

### Step 6.1: Install and start Kibana

**Objective:** Install the web interface.

**Command:**

```bash
sudo apt-get install -y kibana=9.5.6 && sudo systemctl enable --now kibana
```

**Explanation:** Installs the matching version and starts it. By default it listens only on localhost.

**Expected output (illustrative):**

```text
Setting up kibana (9.5.6) ...
```

**Verify:**

```bash
systemctl is-active kibana
```

**Troubleshooting:** Check `sudo journalctl -u kibana -n 50 --no-pager`.

### Step 6.2: Connect Kibana to Elasticsearch

**Objective:** Pair the two securely with a one-time token.

**Command:**

```bash
sudo /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana
sudo /usr/share/kibana/bin/kibana-verification-code
```

**Explanation:** Open `http://localhost:5601`, paste the token, enter the code if asked, then log in as `elastic`. The token expires after 30 minutes.

**Expected output (illustrative):**

```text
eyJ2ZXIiOi...
Your verification code is:  123 456
```

**Verify:**

```bash
curl -I http://localhost:5601
```

**Troubleshooting:** Any HTTP response shows Kibana is listening; a redirect is normal. If the token expired, create a new one. `Kibana server is not ready yet` usually means wait a few minutes.

> 📸 **Screenshot to capture:** The Kibana login page, with no password visible. Save it as `screenshots/login-screen.png`.

> 📸 **Screenshot to capture:** The Kibana home page after login. Save it as `screenshots/kibana-home.png`.

## 7. Install Logstash

### Step 7.1: Install Logstash

**Objective:** Install the processing component.

**Command:**

```bash
apt-cache madison logstash | grep 9.5.6
sudo apt-get install -y logstash=1:9.5.6-1
```

**Explanation:** The first command shows the exact package version string; Logstash packages normally carry the `1:` prefix. Use the string shown if it differs. We start it after configuring it.

**Expected output (illustrative):**

```text
logstash | 1:9.5.6-1 | https://artifacts.elastic.co/packages/9.x/apt stable/main
Setting up logstash (1:9.5.6-1) ...
```

**Verify:**

```bash
sudo /usr/share/logstash/bin/logstash --version
```

**Troubleshooting:** `Version not found` means the string does not match the `madison` output.

## 8. Install Filebeat

### Step 8.1: Install Filebeat

**Objective:** Install the log shipper and pause automatic upgrades.

**Command:**

```bash
sudo apt-get install -y filebeat=9.5.6
sudo apt-mark hold elasticsearch kibana logstash filebeat
```

**Explanation:** `apt-mark hold` stops a normal system upgrade from mixing component versions.

**Expected output (illustrative):**

```text
Setting up filebeat (9.5.6) ...
elasticsearch set on hold.
```

**Verify:**

```bash
filebeat version && apt-mark showhold
```

**Troubleshooting:** If `filebeat` is not found, run `sudo /usr/share/filebeat/bin/filebeat version`.

## 9. Configure journald and Application Log Collection

Kali normally keeps system logs in the **systemd journal**, so `/var/log/syslog` may not exist. Filebeat reads the journal with the `journald` input. The `filestream` input reads text files.

Application logs do **not** work automatically: paths, formats and permissions differ. This project uses a demo log so the result is reproducible.

### Step 9.1: Create the demo application log

**Objective:** Make a log file for Filebeat to read.

**Command:**

```bash
sudo install -d -m 755 /var/log/elk-lab
echo "$(date -Iseconds) INFO Demo application started" | sudo tee -a /var/log/elk-lab/app.log
```

**Explanation:** Creates the folder and writes one line in the format `time LEVEL message`.

**Expected output (illustrative):**

```text
2026-01-01T10:00:00+05:00 INFO Demo application started
```

**Verify:**

```bash
sudo ls -l /var/log/elk-lab/app.log && sudo journalctl -n 3 --no-pager
```

**Troubleshooting:** `Permission denied` means `sudo` was left out. For your own application, change the path and the Logstash grok pattern. The Filebeat service normally runs as root; if you change that, grant read access to the files and journal.

### Step 9.2: Install the Filebeat configuration

**Objective:** Set both inputs and send events to Logstash.

**Command:**

```bash
sudo cp /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.original
sudo install -o root -g root -m 600 ~/ELK-Stack-Project/configs/filebeat.yml /etc/filebeat/filebeat.yml
```

**Explanation:** The first command backs up the default. The second copies the project file with safe permissions. To edit it later use `sudo nano /etc/filebeat/filebeat.yml`.

**Expected output (illustrative):**

```text
(no output means success)
```

**Verify:**

```bash
sudo filebeat test config
```

**Troubleshooting:** Expected: `Config OK`. YAML uses spaces, never tabs. Each input needs a unique `id`.

File: `/etc/filebeat/filebeat.yml`

```yaml
filebeat.inputs:
  - type: journald
    id: elk-lab-journal
    fields:
      log_source: system

  - type: filestream
    id: elk-lab-app
    paths:
      - /var/log/elk-lab/*.log
    # Read small files too (the default fingerprint method waits for 1024 bytes)
    prospector.scanner.fingerprint.enabled: false
    file_identity.native: ~
    fields:
      log_source: application

output.logstash:
  hosts: ["127.0.0.1:5044"]
```

- `log_source` labels each event so Logstash can tell the sources apart.
- The two fingerprint settings let Filebeat read very small demo files.
- `output.logstash` is the only output. Filebeat allows one output at a time.

## 10. Create the Logstash Pipeline

File: `/etc/logstash/conf.d/elk-lab.conf`

```ruby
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
    data_stream => "true"
    data_stream_type => "logs"
    data_stream_dataset => "elklab"
    data_stream_namespace => "default"
  }
}
```

- `input` listens for Filebeat on local port 5044.
- `grok` splits demo lines into time, level and message.
- `date` uses the time written in the log.
- `process.name` is set to `demo-app` so it appears on the process chart.
- `output` writes to the `logs-elklab-default` data stream.
- `${LS_ES_PWD}` is a secret read from the Logstash keystore.

### Step 10.1: Copy the pipeline

**Objective:** Place the pipeline where Logstash looks for it.

**Command:**

```bash
sudo install -o root -g logstash -m 640 ~/ELK-Stack-Project/configs/logstash.conf /etc/logstash/conf.d/elk-lab.conf
```

**Explanation:** Copies the file and lets the `logstash` group read it.

**Expected output (illustrative):**

```text
(no output means success)
```

**Verify:**

```bash
sudo ls -l /etc/logstash/conf.d/
```

**Troubleshooting:** `invalid group` means Logstash is not installed. Keep other old `.conf` files out of this folder.

## 11. Connect Logstash to Elasticsearch Securely

### Step 11.1: Trust the certificate

**Objective:** Give Logstash a copy of the public CA certificate.

**Command:**

```bash
sudo install -d -o root -g logstash -m 750 /etc/logstash/certs
sudo install -o root -g logstash -m 640 /etc/elasticsearch/certs/http_ca.crt /etc/logstash/certs/http_ca.crt
```

**Explanation:** Logstash uses this to check that it is talking to your Elasticsearch.

**Expected output (illustrative):**

```text
(no output means success)
```

**Verify:**

```bash
sudo -u logstash test -r /etc/logstash/certs/http_ca.crt && echo readable
```

**Troubleshooting:** If the source file is missing, check that Elasticsearch security auto-configuration ran.

### Step 11.2: Create a limited role

**Objective:** Allow writing only this project's logs.

**Command:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic -H 'Content-Type: application/json' -X PUT "https://127.0.0.1:9200/_security/role/logstash_writer" -d '{"cluster":["monitor"],"indices":[{"names":["logs-elklab-*"],"privileges":["auto_configure","create_doc","view_index_metadata"]}]}'
```

**Explanation:** Creates a role with minimal rights, so Logstash never needs the administrator password. Enter the `elastic` password when asked.

**Expected output (illustrative):**

```text
{"role":{"created":true}}
```

**Verify:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://127.0.0.1:9200/_security/role/logstash_writer?pretty
```

**Troubleshooting:** `created:false` means the role existed and was updated. `401` means a wrong password.

### Step 11.3: Create the Logstash user

**Objective:** Create an account with that role.

**Command:**

```bash
read -rsp "New Logstash user password: " LSPW && echo
printf '{"password":"%s","roles":["logstash_writer"]}' "$LSPW" | sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic -H 'Content-Type: application/json' -X PUT "https://127.0.0.1:9200/_security/user/logstash_writer_user" -d @-
unset LSPW
```

**Explanation:** `read -s` hides your typing so the password stays out of shell history. Choose at least 12 letters and numbers, without quotes or backslashes. The second command then asks for the `elastic` password.

**Expected output (illustrative):**

```text
{"created":true}
```

**Verify:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://127.0.0.1:9200/_security/user/logstash_writer_user?pretty
```

**Troubleshooting:** If `sudo` asks for its own password and the input gets mixed up, run `sudo -v` first and repeat.

### Step 11.4: Store the password in the keystore

**Objective:** Keep the password out of the pipeline file.

**Command:**

```bash
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash create
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash add LS_ES_PWD
sudo chown root:logstash /etc/logstash/logstash.keystore && sudo chmod 640 /etc/logstash/logstash.keystore
```

**Explanation:** Creates a keystore, asks for the **Logstash user's** password, and lets the service read it. If warned that no keystore password is set, you may continue for this lab; file permissions then provide the protection.

**Expected output (illustrative):**

```text
Created Logstash keystore ...
Added 'ls_es_pwd' to the Logstash keystore.
```

**Verify:**

```bash
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash list
```

**Troubleshooting:** If a keystore already exists, answer `n` to overwrite and just run `add`.

### Step 11.5: Validate and start Logstash

**Objective:** Check the syntax before starting.

**Command:**

```bash
sudo -u logstash /usr/share/logstash/bin/logstash --path.settings /etc/logstash --path.data /tmp/logstash-test -f /etc/logstash/conf.d/elk-lab.conf -t && sudo systemctl enable --now logstash
```

**Explanation:** `-t` tests and exits. A temporary data folder avoids clashing with the service. The service starts only if the test succeeds.

**Expected output (illustrative):**

```text
Configuration OK
Created symlink ... logstash.service
```

**Verify:**

```bash
systemctl is-active logstash && sudo ss -ltnp | grep 5044
```

**Troubleshooting:** Port 5044 can take a minute or more to appear. Read `sudo journalctl -u logstash -n 80 --no-pager`.

## 12. Test the Complete Log Pipeline

### Step 12.1: Start Filebeat

**Objective:** Test the connection to Logstash, then start shipping.

**Command:**

```bash
sudo filebeat test output && sudo systemctl enable --now filebeat
```

**Explanation:** Checks that port 5044 accepts a connection.

**Expected output (illustrative):**

```text
logstash: 127.0.0.1:5044...
  connection...
    dial up... OK
  TLS... WARN secure connection disabled
  talk to server... OK
```

**Verify:**

```bash
systemctl is-active filebeat
```

**Troubleshooting:** The TLS warning is expected: this link never leaves the machine. For remote hosts, configure TLS. `connection refused` means Logstash is not ready.

### Step 12.2: Generate test events

**Objective:** Create one system event and two application events.

**Command:**

```bash
logger "ELKLAB system test"
for level in INFO ERROR; do echo "$(date -Iseconds) $level ELKLAB application test" | sudo tee -a /var/log/elk-lab/app.log; done
```

**Explanation:** `logger` writes to the journal; the loop appends two lines to the demo log.

**Expected output (illustrative):**

```text
2026-01-01T10:05:00+05:00 INFO ELKLAB application test
2026-01-01T10:05:00+05:00 ERROR ELKLAB application test
```

**Verify:**

```bash
sudo journalctl --since '5 min ago' | grep ELKLAB
```

**Troubleshooting:** If nothing appears, check `journalctl -n 20` and that `logger` ran.

### Step 12.3: Search Elasticsearch

**Objective:** Prove the events were stored.

**Command:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic "https://127.0.0.1:9200/logs-elklab-default/_search?q=message:ELKLAB&size=3&pretty"
```

**Explanation:** Searches the data stream. Wait about 30 seconds after creating events.

**Expected output (illustrative):**

```text
"hits" : {
  "total" : { "value" : 3, "relation" : "eq" },
  ...
```

**Verify:**

```bash
sudo curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic "https://127.0.0.1:9200/logs-elklab-default/_count?pretty"
```

**Troubleshooting:** `index_not_found_exception` means nothing has arrived. Check Filebeat, then Logstash logs for `401` or `403`. The count may be large because the journal history is read too.

## 13. Create the Kibana Data View

**Objective:** Tell Kibana which data to read.

1. Open the menu, then **Stack Management → Data Views → Create data view**.
2. Name: `ELK Lab Logs`. Index pattern: `logs-elklab-*`. Timestamp field: `@timestamp`.
3. Save, then open **Discover** and choose this view.
4. Set the time to **Last 15 minutes** and search `message : *ELKLAB*`.

**Expected result (illustrative):** your test events. Open one application event and check `log.level`, `app_message` and `process.name`.

**Troubleshooting:** if empty, widen the time range and repeat the test events.

> 📸 **Screenshot to capture:** Discover showing the test events. Save it as `screenshots/discover.png`.

## 14. Build the Monitoring Dashboard

Open **Dashboards → Create dashboard**, then add a visualization (Lens). Choose `ELK Lab Logs` and set the time to **Last 24 hours**. Save each chart and return to the dashboard.

| Title | Chart type | Horizontal axis | Vertical axis |
|---|---|---|---|
| System Logs Over Time | Bar | `@timestamp` (date histogram) | Count of records |
| Logs by Host | Bar | Top values of `host.name` | Count of records |
| Logs by Process | Horizontal bar | Top 10 values of `process.name` | Count of records |

1. For **System Logs Over Time**, add the filter `fields.log_source : "system"`.
2. Add the other two without that filter.
3. Save the dashboard as `ELK Monitoring Dashboard`.

**Verify:** run `logger "ELKLAB dashboard test"`, wait, and click **Refresh**. All three charts should show data. One machine means one host bar, which is correct. Events without a process name are not counted in the process chart (or appear as Other).

> 📸 **Screenshot to capture:** All three charts with the time picker visible. Save it as `screenshots/kibana-dashboard.png`.

## 15. Start and Stop Services

### Step 15.1: Stop the stack

**Objective:** Stop all four services.

**Command:**

```bash
cd ~/ELK-Stack-Project && bash scripts/STOP_ELK.sh
```

**Explanation:** Stops the shipper first and the database last. Read the script before running it.

**Expected output (illustrative):**

```text
Stopping filebeat...
...
All ELK services stopped.
```

**Verify:**

```bash
systemctl is-active elasticsearch kibana logstash filebeat
```

**Troubleshooting:** `inactive` is expected. Because services are enabled, they start again at boot; use `sudo systemctl disable <service>` to prevent that.

### Step 15.2: Start the stack

**Objective:** Start all four services.

**Command:**

```bash
cd ~/ELK-Stack-Project && bash scripts/START_ELK.sh
```

**Explanation:** Starts storage first and the shipper last.

**Expected output (illustrative):**

```text
Starting elasticsearch...
...
active
active
active
active
```

**Verify:**

```bash
systemctl is-active elasticsearch kibana logstash filebeat
```

**Troubleshooting:** For any failed service use `sudo journalctl -u <service> -n 50 --no-pager`.

## 16. Troubleshooting

| Problem | Likely cause and solution |
|---|---|
| Service killed or very slow | Low memory: check `free -h`, give the VM more RAM |
| Indexing blocked | Disk nearly full: check `df -h` |
| `401` in Logstash log | Wrong keystore password: add `LS_ES_PWD` again, restart Logstash |
| `403` in Logstash log | Role or data stream name does not match |
| Certificate error | Copy the CA certificate again |
| App lines missing | Check path, permissions, and that each line ends with a newline |
| `_grokparsefailure` tag | Line does not match `time LEVEL message` |
| Version mismatch | Check `apt-mark showhold` and installed versions |

## 17. Security and GitHub Publishing

- Keep all services on localhost. This is a learning setup, not a production design.
- Never commit passwords, tokens, keystores, certificates, private keys or raw logs.
- Never weaken TLS verification to fix an error.
- Check screenshots for passwords, tokens, usernames, hostnames, IP addresses and private log text. A screenshot is not protected by `.gitignore`.
- A secret that was pushed must be changed; deleting the file does not remove it from history.

```bash
cd ~/ELK-Stack-Project && git status && git diff
```

Review this before every commit.

### Repository structure

```text
ELK-Stack-Project/
├── README.md            # Short introduction
├── GUIDE.md             # This tutorial
├── .gitignore           # Blocks common secret files
├── configs/
│   ├── filebeat.yml     # Inputs and Logstash output
│   └── logstash.conf    # Parsing and Elasticsearch output
├── scripts/
│   ├── START_ELK.sh
│   └── STOP_ELK.sh
└── screenshots/         # Add your own images here
```

## 18. Final Verification Checklist

- [ ] All four components report version 9.5.6
- [ ] All four services are `active`
- [ ] Elasticsearch health is `green` or an explained `yellow`
- [ ] Kibana login works
- [ ] Filebeat config and output tests pass
- [ ] Logstash config test passes
- [ ] System and application test events appear in Discover
- [ ] All three charts show data
- [ ] No secrets in `git diff` or screenshots

[Back to README](README.md)
