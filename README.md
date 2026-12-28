# monitoring-prometheus-grafana-loki

**Monitoring with Prometheus, Grafana, Loki and Alloy**

A monitoring and logging set-up on AWS: Prometheus collects metrics, Loki collects logs, Grafana Alloy ships both from the web server, and Grafana shows dashboards and sends alerts to Slack.

```mermaid
flowchart LR
    web[Web server: Titan app + Node Exporter + Alloy] -->|metrics| prom[Prometheus]
    web -->|logs| loki[Loki]
    prom --> graf[Grafana dashboards + alerts]
    loki --> graf
    graf --> slack[Slack]
```

## What I set up

- **Prometheus** server installed as a systemd service, scraping metrics from the web node
- **Web node** running a small Python (Flask) website, Titan, with Node Exporter
- **Loki** for logs, with **Grafana Alloy** (and Promtail) shipping the website's log files and metrics
- **Grafana** connected to Prometheus and Loki, with dashboards and panels built from **PromQL** queries
- **Alerts and thresholds** in Grafana with notifications to **Slack**
- Scripts to generate traffic, logs and CPU load so the dashboards and alerts have something to show

## Files

```text
prometheus-setup.sh        Prometheus install
grafana-setup.sh           Grafana install
lokisetup.sh               Loki install
webnode_setup.sh           Web node with the Titan app and Node Exporter
config-alloy, alloy-defaults  Grafana Alloy configuration
promtail-config.yml        Promtail configuration
titan/                     The sample Flask website
load.sh                    CPU load for testing alerts
generate_multi_logs.sh     Sample log lines
WebsiteTest-*.sh           Repeated requests to the website
```

Change the Prometheus and Loki IP addresses in the Alloy configuration to match your servers.

## Credit

I built this project while following Imran Teli's **Decoding DevOps** course on Udemy. The vProfile application and the starting scripts come from the course's [vprofile-project](https://github.com/hkhcoder/vprofile-project) repository (branch `monitoring`).
