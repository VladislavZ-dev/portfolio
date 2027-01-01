---
title: "ELK Stack Baseline"
date: 2026-10-16
type_badge: "Enterprise Work"
---

## Context

At one point, a client asked our team for help with a log ingestion problem. I wasn't familiar with the topic or the tools involved yet, so I was paired with a senior colleague who already had solid experience in this area.

The client's goal was straightforward: they had a series of applications storing logs only locally, and they wanted to route those logs into a SIEM and long-term storage environment for retention. To solve this, we settled on **Logstash**, a log ingestion pipeline tool that collects, parses, and routes logs from one place to another. Because it works with a simple three-stage model (**inputs**, **filters**, and **outputs**), you can pull in data from files, syslog, HTTP endpoints, or message brokers like Kafka, transform or enrich it on the fly (parsing JSON, extracting fields with Grok, dropping noise, or routing by service name), and ship it out to Elasticsearch, a file, or another system. That versatility made it the right fit for the job.

While we waited for the client to grant us access to their infrastructure, I got hands-on with Logstash so I'd be ready to do the actual implementation (with my senior colleague guiding me as a mentor). I wrote several configuration files covering different routing scenarios:

- A simple pipeline that reads from `syslog` on a Linux machine and writes the entries out to a plain text file.
- A pipeline that watches `auth.log` and writes a custom message to `syslog` whenever someone authenticates.
- A Logstash-to-Logstash pipeline sending `syslog` data over HTTP.
- A filtering pipeline that checks `syslog` messages for four specific services (`systemd`, `chronyd`, `wsl-pro-service`, and `sudo`) and routes each one to its own topic in **Kafka**.
- A variation of that same filtering pipeline that ships those matching logs straight into an **Elasticsearch** index.

Pretty quickly, I got comfortable designing pipelines and thinking through how data flows through them. From there, I moved on to the security aspect of this, specifically encrypting log traffic in transit. Instead of sending logs over plain HTTP, I configured Logstash to communicate over HTTPS/TLS. Since logs often contain sensitive details (usernames, IPs, internal hostnames, or even accidental tokens), encrypting them in transit matters. Working through that gave me hands-on experience with **Public Key Infrastructure (PKI)**: generating a local Certificate Authority (CA), issuing and signing certificates for the Logstash nodes, distributing the CA certificate so clients actually trust the server, and configuring mutual trust rather than disabling certificate verification just to make things work.

In the end, the client decided to hand the project over to an internal team, so the engagement didn't move forward. Still, the hands-on experience I built was way too useful to throw away. We decided to turn it into an internal project in our team's GitLab: an **ELK Stack Baseline** (Elasticsearch, Logstash, and Kibana) that anyone on the team can spin up quickly to test Logstash configurations in a controlled environment before ever touching a client's infrastructure. I became responsible for developing this project in its entirety. 

## Technical Aspect

For a project that needs to be spun up quickly and reliably, **Docker** was the obvious choice. I put together a `docker-compose.yml` file that launches Elasticsearch, Logstash, and Kibana together, along with dedicated configuration files for each service. Those configs are passed in cleanly based on the official image documentation, making it easy for anyone to tweak settings without digging into the containers.

The trickier part was actually wiring the three services together. Out of the box, they start up disconnected, and linking them manually takes a bit of tedious back-and-forth:
- Connecting **Kibana to Elasticsearch** requires generating an enrollment token from Elasticsearch, entering a time-limited verification code, and setting up a password for the default `elastic` user before you can even log in.
- Connecting **Logstash to Elasticsearch** is simpler, but still requires generating an API key and plugging it into Logstash's configuration so it can authenticate securely.

Rather than forcing everyone to follow a checklist of manual commands every time they spin it up, I wrote a `setup.sh` script to automate the entire process. Running that single command brings up the Docker Compose stack, handles all the tokens, passwords, and API keys, and leaves you with a fully connected, ready-to-use ELK stack instance.

As a bonus, I also wrote an optional `log-generator.sh` script that produces sample logs. Logstash's default pipeline is already configured to pick them up and ship them straight into an Elasticsearch index. That way, even someone who has never touched the ELK Stack before can launch the baseline and immediately see real logs flowing into Elasticsearch and Kibana.

Finally, I included a reference folder containing all the sample Logstash configuration files I built while learning the tool, so future teammates have working examples they can copy and adapt.