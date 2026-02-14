# Wazuh Installation Guide

## Step 1 — Install Wazuh Manager

Run command:

curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh

sudo ./wazuh-install.sh -a --ignore-check

## Step 2 — Access Dashboard

https://<your_ip_server>

## Step 3 — Install Agent on Windows

Download agent:
https://packages.wazuh.com

Install and configure manager IP:
<your_server_ip>

## Step 4 — Start agent

Net start wazuhsvc

Result:
Agent successfully connected.