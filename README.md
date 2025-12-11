*This project has been created as part of the 42 curriculum by rpetit.*

# Born2BeRoot

## Description
This project involves setting up and configuring a secure server environment. The goal is to implement a robust system with appropriate partitioning, security policies, user management, and essential services while understanding the trade-offs between different technologies and tools used in system administration.

The project compares various approaches to system security and configuration, helping understand practical implementations of:
- Operating system choices (Debian vs Rocky Linux)
- Security modules (AppArmor vs SELinux)
- Firewall management (UFW vs firewalld)
- Virtualization platforms (VirtualBox vs UTM)

## Project Description & Design Choices

### Operating System Choice
**Debian** was chosen for this project due to:
- **Pros**: Extensive package repository, stable release cycle, large community support, excellent documentation
- **Cons**: Older package versions in stable releases, slower adoption of new features

**Rocky Linux** (alternative considered):
- **Pros**: RHEL-compatible, enterprise-focused, strong security defaults, predictable release cycle
- **Cons**: Smaller community than Debian/Ubuntu, less desktop-focused

**Decision**: Debian was selected for its stability, extensive documentation, and the support and guidance available through community forums, aligning well with common web server deployments.

### Main Design Choices

#### Partitioning Scheme
- **/boot**: 500MB (static files of the boot loader)
- **/**: 10GB (root filesystem with ext4)
- **swap**: 2GB (substituting disk space for RAM when physical RAM is full)
- **/home**: 5GB (user data separation)
- **/var**: 3GB (variable data isolation)
- **/srv**: 3GB (data for services provided by this system)
- **/tmp**: 3GB (log and variable data isolation)
- **/var/log**: 4GB (log data isolation)
- **LVM** implementation for flexibility in resizing partitions

#### Security Policies
- Implemented **AppArmor** for critical services
- Implemented **password policies** and **account lockouts**
- Disabled root SSH login and changed default SSH port (22) for 4242

#### Services Installed & Configured
- **OpenSSH** server with hardened configuration
- **Sudo** for privileged access management
- **Cron** for automated tasks and backups
- **UFW** (Uncomplicated Firewall) for network security
- **Lighttpd** as a lightweight web server
- **WordPress** for content management and website hosting
- **Mariadb** as a relational database management system
- **PHP** for server-side scripting and web development
- **LiteSpeed** as a high-performance web server
- **Docker** to run container applications (more secure and used a lot in production).
- **Grafana** is the open source analytics & monitoring solution for every database.

## Comparisons

### Debian vs Rocky Linux
| Aspect | Debian | Rocky Linux |
|--------|--------|-------------|
| **Base** | Independent | RHEL derivative |
| **Package Manager** | APT (deb) | DNF (RPM) |
| **Release Cycle** | ~2 years stable | ~5 years major releases |
| **Philosophy** | Stability over novelty | Enterprise stability |
| **Security** | Timely updates | SELinux by default |
| **Best For** | General purpose, servers | Enterprise environments |

### AppArmor vs SELinux
| Aspect | AppArmor | SELinux |
|--------|----------|---------|
| **Approach** | Path-based MAC | Label-based MAC |
| **Complexity** | Lower learning curve | Steeper learning curve |
| **Configuration** | Simple profiles | Complex policies |
| **Performance** | Lower overhead | Higher overhead |
| **Default in** | Debian, Ubuntu | RHEL, Fedora, Rocky |
| **Best For** | Simpler deployments | High-security environments |

### UFW vs firewalld
| Aspect | UFW | firewalld |
|--------|-----|-----------|
| **Complexity** | Simple | More complex |
| **Interface** | Command-line focused | GUI & CLI available |
| **Backend** | iptables | nftables/iptables |
| **Zones** | No zone concept | Zone-based configuration |
| **Dynamic** | Requires restart | Runtime configuration |
| **Default in** | Ubuntu | RHEL/Fedora/Rocky |

### VirtualBox vs UTM
| Aspect | VirtualBox | UTM |
|--------|------------|-----|
| **Type** | Type 2 hypervisor | Type 2 hypervisor |
| **Host OS** | Windows, Linux, macOS | macOS (primarily) |
| **Performance** | Good | Excellent on Apple Silicon |
| **Features** | Snapshot, cloning | SPICE, QEMU backend |
| **Cost** | Free | Free |
| **ARM Support** | Limited | Native Apple Silicon |


## Instructions

Duplicate vm on app and check signature : 
```sh
# in folder : sgoinfre/rpetit/vms/Born2beroot
shasum Born2beroot.vdi
```
And run vm for VirtualBox App
```sh
# connect by ssh
ssh rpetit@localhost -p 4242
```

## Resources
- Personal testing conducted on my own servers before this project.
- The [Born2BeRoot guide](https://noreply.gitbook.io/born2beroot/virtual-machine-setup/sudo-policies), specifically for sudo configuration
- Various online documentation and forum discussions
- [Docker documentation](https://docs.docker.com/engine/install/debian/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/)

> AI was used to make a draft of this README, then heavily rewritten by me, and finally corrected by AI !
