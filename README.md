# AWS Network Troubleshooting Lab (EC2, Amazon Linux 2023)

A short hands-on lab where I launched an EC2 instance, verified network connectivity layer by layer from the Linux command line, then broke SSH access on purpose, diagnosed it, and fixed it. The instance was set to shut down automatically and was terminated afterward, so no resources were left running.

## Goals

- Practice the troubleshooting order used in cloud support: local config, routing, DNS, then the application layer
- Recognize what a connection **timeout** looks like versus a connection **refused**
- Reproduce and fix a security group misconfiguration
- Control cost with an automatic shutdown and full teardown

## Environment

| Item | Value |
| --- | --- |
| Service | Amazon EC2 |
| AMI | Amazon Linux 2023 |
| Network | Default VPC, public subnet, public IPv4 address |
| Access | SSH with a key pair, port 22 restricted to a single IP (`/32`) |
| Cost control | `sudo shutdown -h +180` with shutdown behavior set to **Terminate** |

## Part 1: Connect

Connecting with the instance's **private** IP (`172.31.x.x`) fails, because a private address is not reachable from the internet. Using the **public** IPv4 address works.

![SSH timeout using the private IP](screenshots/01-ssh-timeout-private-ip.png)

On first connection SSH asks whether to trust the host key. This is expected for any new server.

![Host key prompt](screenshots/02-host-key-prompt.png)

Once connected, I scheduled the shutdown:

```bash
sudo shutdown -h +180
```

## Part 2: Verify the network, layer by layer

Local configuration, routing, and DNS settings:

```bash
ip addr
ip route
cat /etc/resolv.conf
```

![Network configuration](screenshots/06-network-config.png)

Connectivity at three layers. Each one rules out a different class of problem:

```bash
ping -c 4 8.8.8.8          # raw IP routing to the internet
ping -c 4 google.com       # DNS resolution
curl -I https://example.com  # HTTPS end to end
```

![Connectivity tests](screenshots/07-connectivity-tests.png)

DNS lookup, path tracing, and listening ports:

```bash
sudo dnf install -y bind-utils traceroute
dig google.com
traceroute -n 8.8.8.8
sudo ss -tulpn
```

![DNS, traceroute, and listening ports](screenshots/08-dns-trace-ports.png)

All checks passed, which established a working baseline before I broke anything.

## Part 3: Break it, diagnose it, fix it

**Break.** I deleted the SSH inbound rule from the instance's security group:

![SSH inbound rule before deletion](screenshots/03-security-group-ssh-rule.png)

**Observe.** A new SSH connection now times out:

![SSH timeout after rule removal](screenshots/04-ssh-timeout-rule-removed.png)

My already-open session kept working. Security groups are stateful, so established connections are tracked and allowed to continue. Only new connections are blocked.

**Diagnose.** The symptom was a timeout, not a refusal:

| Symptom | What it means | Where to look |
| --- | --- | --- |
| `Connection timed out` | Packets are being dropped on the way | Security group, network ACL, route table |
| `Connection refused` | Packets arrived, but nothing is listening on that port | The service itself (for example `sshd`) |

A timeout pointed to the network path, and the security group was the first place to check.

**Fix.** I added the rule back (type SSH, port 22, source restricted to my own IP) and reconnected:

![SSH access restored](screenshots/05-ssh-access-restored.png)

## Part 4: Teardown

I terminated the instance from the EC2 console and confirmed its state changed to **Terminated**. The scheduled shutdown was the safety net in case I forgot.

## What I learned

- Troubleshoot in layers: local config, then routing, then DNS, then the application. Each test narrows the problem.
- A timeout and a refusal have different causes, and knowing which one you see tells you where to look first.
- Security groups are stateful, so changes affect new connections but not existing ones.
- Restrict SSH to a single IP rather than `0.0.0.0/0`, and always put a cost safety net on lab resources.

## Skills demonstrated

Amazon EC2, VPC networking, security groups, SSH, Linux command-line networking (`ip`, `ping`, `dig`, `traceroute`, `curl`, `ss`), root cause analysis, cost control.
