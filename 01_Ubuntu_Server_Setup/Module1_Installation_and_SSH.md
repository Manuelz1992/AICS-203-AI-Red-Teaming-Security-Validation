
# Module 1: Ubuntu Server Installation and SSH Configuration

## 1. Introduction

This module covers the preparation of my isolated laboratory environment for the AICS-203 practical assessment. I used Ubuntu Server as the laboratory server and Kali Linux as my testing workstation.

The purpose of this setup was to establish a private network, configure remote administration through SSH and prepare the environment for the subsequent security validation exercises.

## 2. Laboratory Environment

The following configuration was used:

| Component | Configuration |
|---|---|
| Virtualisation software | Oracle VirtualBox |
| Server operating system | Ubuntu Server 24.04.5 LTS |
| Testing workstation | Kali Linux |
| Server hostname | ubuntu-aics203 |
| Server username | cybermanuelz |
| Allocated memory | 4 GB RAM |
| Virtual processors | 2 CPUs |
| Virtual disk | 25 GB |
| Network adapter | Host-only Adapter |
| Network interface | enp0s3 |
| Server IP address | 192.168.56.108 |

The Ubuntu virtual machine was created separately from the Kali workstation to keep the server and testing environment independent.

## 3. Ubuntu Server Installation

I installed Ubuntu Server 24.04.5 LTS using the downloaded installation ISO.

The installation used the guided storage configuration with the entire virtual disk allocated to the Ubuntu installation. LVM was enabled, while disk encryption was left disabled.

A local user account was created during installation. The server was assigned the hostname `ubuntu-aics203`.

After installation, I restarted the virtual machine and logged in successfully.

The installed operating system was verified using:

```bash
lsb_release -a
```

The command confirmed Ubuntu 24.04.5 LTS.

## 4. Network Configuration

I configured the Ubuntu virtual machine to use a VirtualBox Host-only Adapter.

The network interface was configured through DHCP. The assigned address was checked using:

```bash
ip -br address
```

The interface `enp0s3` received the address:

`192.168.56.108/24`

From Kali Linux, I tested connectivity to the Ubuntu server:

```bash
ping -c 4 192.168.56.108
```

All four packets were received, with zero packet loss.

This confirmed that the two virtual machines could communicate over the private network.

## 5. OpenSSH Configuration

OpenSSH Server was selected during the Ubuntu installation.

I checked the SSH service status:

```bash
sudo systemctl status ssh --no-pager
```

The service was initially inactive. I started it and enabled it to launch automatically:

```bash
sudo systemctl enable --now ssh
```

I checked the service again and confirmed that it was active and running.

The SSH service was listening on port 22.

## 6. Remote Connection from Kali Linux

From the Kali terminal, I connected to Ubuntu using:

```bash
ssh cybermanuelz@192.168.56.108
```

I accepted the server's host key fingerprint and authenticated successfully.

I then generated an Ed25519 SSH key pair on Kali:

```bash
ssh-keygen -t ed25519 -C "aics203-lab"
```

The public key was installed on the Ubuntu account. I subsequently tested the connection with password authentication explicitly disabled:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no cybermanuelz@192.168.56.108
```

The connection succeeded.

I verified the remote account and hostname using:

```bash
whoami
hostname
```

The results confirmed the account `cybermanuelz` and hostname `ubuntu-aics203`.

## 7. Observations

The installation and initial configuration were completed successfully.

The main observations were:

- Ubuntu Server installed and booted successfully.
- The server received a private IP address through DHCP.
- Kali Linux successfully reached the Ubuntu server.
- OpenSSH was installed, enabled and running.
- Remote login from Kali was successful.
- SSH public-key authentication worked with password authentication disabled for the verification test.

These checks established the basic server and remote administration environment required for the remaining laboratory activities.

## 8. Conclusion

The first module established the Ubuntu Server environment and its connection to the Kali Linux workstation.

The server is accessible through SSH using public-key authentication over the private VirtualBox network. This provides the foundation for transferring the supplied laboratory files and carrying out the remaining security validation exercises.

## 9. Evidence

Screenshots and additional configuration evidence will be maintained in the repository's `05_Evidence` directory.

The practical observations recorded in this document are based on the commands executed during my laboratory setup.
