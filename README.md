# VoidSec
[English](README.md) | [Русский](README.ru.md)

In the world of information security, there are many distributions for penetration testing, security analysis, and digital forensics. Such distributions typically include hundreds of pre-installed tools.  

However, not every user needs a dedicated distribution; many prefer to use their primary operating system for these tasks—whether it is Debian, Arch Linux, Fedora, Void Linux, or any other Linux-based distro. There are several ways to get and use the required tools:
- Installing a specialized distribution in a virtual machine;
- Installing a specialized distribution on a USB drive;
- Adding third-party repositories (such as BlackArch);
- Using pre-built Docker/Podman images.

Each approach has its own pros and cons. For instance, running a virtual machine requires allocating host resources comparable to a full operating system. USB drives suffer from accelerated wear due to constant read/write cycles. Adding external repositories ties you to specific distributions or their package managers. Meanwhile, pre-built Docker/Podman images come bundled with a large number of tools the user may never need, and their size often starts at 2 GB or more.  


**VoidSec** offers an alternative approach.  
The project consists of a collection of ready-to-use Containerfile templates and package.json metadata files for building tools from source in an isolated environment.  

Project goals:
- Independence from the host OS distribution;
- No dependency conflicts on the host system;
- Isolation of tools from one another;
- Standardized tool builds in isolated environments;  

**VoidSec** does not replace specialized operating systems or pre-built images maintained by other developers and the wider community. Instead, VoidSec offers an alternative way to deploy and use information security tools.  

## Disclaimer
> **VoidSec** is provided "AS IS", without warranty of any kind, express or implied. This tool is created solely for legal ethical hacking and educational purposes on authorized platforms. Any illegal use of utilities installed through this manager is punishable by law. The author assumes no responsibility or liability for the actions of third parties.

## Package Guidelines in VoidSec
Create a directory for the tool inside the *packages* directory.  
Inside the package directory, create two files: *Containerfile* and *package.json*.  

**package.json** must include the following required fields::
- name;
- description;
- source;
- category
- containerfile;
- image.  

Template:
```json
{
    "name":"cyberscan", # name
    "description":"Automated Cyber Security Threat Detection Tool", # short description
    "source":"https://gitea.com/cyberwarn/cyberscan", # source code
    "containerfile":"Containerfile", # Name of the file used to build the image
    "category":"fuzzing | webapp", # categories/tags
    "image":"localhost/cyberscan-container" # image name
}
``` 
You can specify a build file other than *Containerfile*. In that case, set the *containerfile* key in *package.json* to the corresponding filename.

## VoidSec CLI
**VoidSec** is not a wrapper around Podman or anything similar. Instead, it is a script designed to automate building, updating, and removing images installed through VoidSec.  

Usage examples:  
**Build image**
```sh
python3 -m voidsec --build cyberscan
```
This will build the *cyberscan* image. Running the script in this case is equivalent to the following command:
```sh
podman build -t cyberscan-container -f packages/cyberscan/Containerfile
```
**Update image**
```sh
python3 -m voidsec --update cyberscan
```
**Delete image**
```sh
python3 -m voidsec --delete cyberscan
```

**Search tools by keyword**
```sh
python3 -m voidsec --search "scanner"
```

## Quick Start
```sh
git clone https://github.com/rickert155/VoidSec && cd VoidSec
```
```sh
python3 -m voidsec --build nmap
```
```sh
podman run -it --rm --privileged nmap-container
```

## Tools
<details>
    <summary><b>Tools ready to build</b></summary>

* amass
* anubis
* chankro
* cyberwarn
* feroxbuster
* ffuf
* finalrecon
* gau
* gobuster
* httpx
* hydra
* john
* katana
* masscan
* netdiscover
* nmap
* nuclei
* responder
* sherlock
* sqlmap
* sslscan
* subfinder
* wafw00f
* waybackurls
* whatwaf
</details>
