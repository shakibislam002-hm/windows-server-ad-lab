# Windows Server Active Directory Lab

I designed and built a small company-style Windows network: two domain controllers, a file server and a
client PC. Users sign in with domain accounts, and the client gets its IP address automatically and opens
shared folders on the file server.

**Skills demonstrated**

| Area | What I did |
|---|---|
| Active Directory | Built a domain with two domain controllers, organizational units, users and security groups |
| Networking | Planned the IP addresses and configured DNS and DHCP |
| File services | Created shared folders for groups, individual users and public use |
| Client support | Joined a Windows 10 PC to the domain and tested access as a regular user |
| Documentation | Planned the network and Active Directory structure in Microsoft Visio |
| Virtualization | Ran all four machines in VMware Workstation |

*Individual final project for a college Windows Server course, December 2023. Machine and user names follow
a Mortal Kombat theme.*

## Network

I planned the network in Microsoft Visio before building it.

![Visio network diagram showing three servers, switches, a router and the client](diagrams/network-diagram.png)

*Planning diagram. The finished lab ran on a VMware virtual network with no router or internet gateway.*

| Machine | Operating system | Role |
|---|---|---|
| FATALITY | Windows Server 2019 | Domain controller and DNS |
| REALM | Windows Server 2019 | Second domain controller and DHCP |
| ARCADE | Windows Server 2019 | File server |
| MKWarrior | Windows 10 Pro | Client |

The domain is `MK.Kombat`. Addresses, users and folders are listed in [docs/configuration.md](docs/configuration.md).

## How I built it

### 1. Set up the domain and DNS

I gave FATALITY a static IP address, then installed Active Directory Domain Services and DNS.

![Server Manager on FATALITY showing the MK.Kombat domain and the AD DS and DNS roles](screenshots/01-fatality-domain-controller.png)

### 2. Added a second domain controller and DHCP

REALM hands out addresses from 172.16.0.9 to 172.16.0.15. The client received 172.16.0.9.

![DHCP console on REALM showing the address leased to MKWarrior](screenshots/02-realm-dhcp-lease.png)

### 3. Created users and groups

I created three organizational units, each with one security group and three users.

![Visio diagram of the three organizational units, their groups and users](diagrams/active-directory-diagram.png)

![Maskedman organizational unit with its group and three users](screenshots/04-ou-maskedman.png)

Screenshots of the other two: [Shadows](screenshots/05-ou-shadows.png) and [Ninjas](screenshots/06-ou-ninjas.png).

### 4. Joined the client to the domain

![Windows system page showing MKWarrior joined to MK.Kombat](screenshots/07-client-joined-to-domain.png)

### 5. Shared folders from the file server

ARCADE shares a folder for each group, home folders for each user, and a public folder.

![Server Manager on ARCADE listing six shared folders](screenshots/03-arcade-shared-folders.png)

### 6. Tested it from the client

I logged in to MKWarrior as a domain user and opened the shares on ARCADE.

![ARCADE's shared folders seen from the client](screenshots/08-client-opens-shares.png)

A [file created on the client](screenshots/09-client-creates-test-file.png) then
[opened on the server](screenshots/10-test-file-on-server.png).

## Lessons learned

**Testing showed that the folder permissions were too open.** Each group was meant to have its own folder,
but my test user could open all of them. In a real company, that could expose HR or payroll files to
everyone. The fix is least privilege: give each group access only to its own folder, then sign in as a user
from another group and confirm that access is denied.

If I built this again, I would also:

| Change | Why |
|---|---|
| Add DNS to REALM | FATALITY was the only DNS server, so logins and name lookups could fail if it went down |
| Install Windows updates | The servers had none, which leaves known security holes open |
| Use Group Policy | It applies password and security settings to every computer from one place |
| Set storage quotas | One user could fill the server's disk |
