# Creating the first node

To automate the creation and configuration of nodes at scale, we need tools such as Ansible or Puppet, but to use such tools we need to know exactly the pieces we need to automate.

You can choose a real hardware, but I prefer [BMD](https://github.com/yuichiro-naito/bmd) to create a clean environment for the new node. I separate the creation of the VM and the commands to install and configure LittleJet and its friends, so you prefer to use a real hardware or other bhyve(8) manager, you will know the parts to replicate.

## Creating the VM

1. Install [sysutils/bmd](https://freshports.org/sysutils/bmd):

    ```sh
    pkg install -y bmd
    ```
 2. Configure `rc.conf(5)`:

    ```sh
    sysrc bmd_enable=YES
    sysrc cloned_interfaces+="bridge10" # Choose any other name if you want.
    sysrc ifconfig_bridge10_name="bmdbridge0"
    sysrc ifconfig_bmdbridge0="addm jext" # My external interface is `jext`, so change this to your external interface.
    ```
3. Configure `bmd.conf(5)`:

    **/usr/local/etc/bmd.conf**:

    ```
    global {
        cmd_socket_mode = 0660;
        $rootdir = /var/db/bmd;
        $imgpath = ${rootdir}/images;
        $isopath = ${rootdir}/iso;
    }
    
    template default_disk {
        disk = nvme:${imgpath}/${NAME}.img;
    }
    
    template serial {
        comport = auto;
    }
    
    template internet {
        network = bmdbridge0;
    }
    
    .include "bmd.conf.d/enabled/*";
    ```
    
    **Create the necessary directories**:
    
    ```sh
    mkdir -p /usr/local/etc/bmd.conf.d
    mkdir -p /usr/local/etc/bmd.conf.d/enabled
    mkdir -p /usr/local/etc/bmd.conf.d/disabled
    ```
    
    **/usr/local/etc/bmd.conf.d/enabled/vm001.conf**:
    
    ```
    vm vm001 {
        boot = yes;
        memory = 1G;
        ncpu = 4;
        iso = ${isopath}/FreeBSD-14.1-RELEASE-amd64-disc1.iso;
        loader = bhyveload;
        .apply default_disk, serial, internet;
    }
    ```
3.  Create the disk file:
    
    ```sh
    mkdir -p /var/db/bmd
    mkdir -p /var/db/bmd/images
    truncate -s 20G /var/db/bmd/images/vm001.img
    ```
    
4. Download the ISO file:
    
    ```sh
    mkdir -p /var/db/bmd/iso
    (cd /var/db/bmd/iso; fetch https://download.freebsd.org/releases/ISO-IMAGES/14.1/FreeBSD-14.1-RELEASE-amd64-disc1.iso)
    ```
5. Create the bridge:
    
    ```sh
    ifconfig bridge create name bmdbridge0 addm jext up
    ```
6. Start `bmd(8)`:

    ```sh
    service bmd start
    ```
7. Install FreeBSD:

    ```sh
    bmdctl install -c vm001
    ```
    
    After `bsdinstall(8)` ends, turn off the VM instead of restarting it. Remember that to exit the console, press the `~^D` combination. Your terminal output seems to hang, but you can type commands, so run `reset(1)` or much easier: close the terminal emulator and start it again.
    
8. Start the VM:

    ```sh
    bmdctl start -c vm001
    ```
    
    **Note**: For simplicity the `freebsd-update(8)` part has been omitted, but run it if the FreeBSD version you are using has patches to apply.
    
## Installing dependencies

You are now logged into the virtual machine, so proceed to install the dependencies, but before we maybe prefer to use the `latest` branch instead of `quarterly`.

**/usr/local/etc/pkg/repos/Latest.conf**:

```
FreeBSD: {
  url: "pkg+http://pkg.FreeBSD.org/${ABI}/latest",
  mirror_type: "srv",
  signature_type: "fingerprints",
  fingerprints: "/usr/share/keys/pkg",
  enabled: yes
}
```

```sh
pkg install -y git cpdup python311 py311-pipx
```

Note that I have omitted the installation of AppJail and Director. I will use the development version of both. At the time of this writing, LittleJet is very new and needs to be in sync with those tools and the development version provides the most up-to-date environment.

```
mkdir -p ~/applications
git -C ~/applications clone https://github.com/DtxdF/AppJail.git
(cd ~/applications/AppJail; env SUEXEC=command ./make.sh)
git -C ~/applications clone https://github.com/DtxdF/director.git
(cd ~/applications/director; pipx install -e .)
```

As we have chosen the development version of Director, we have to create the following script:

**/usr/local/bin/appjail-director**:

```sh
#!/bin/sh

exec ~/.local/bin/appjail-director "$@"
```

Set the execute bit permission:

```sh
chmod +x /usr/local/bin/appjail-director
```

## Configuring SSH

The following `sshd_config(5)` file is not intended for a production environment, but to show you how to set it up with the basics.

**/etc/ssh/sshd_config**:

```
Port 22
ListenAddress 0.0.0.0

PermitRootLogin prohibit-password
PubkeyAuthentication yes
AuthenticationMethods publickey

AuthorizedKeysFile      .ssh/authorized_keys

PasswordAuthentication no

Banner none
```

Restart `sshd(8)`:

```sh
service sshd restart
```

Create the directory `~/.ssh` and put in the file `~/.ssh/authorized_keys` your SSH public key.

I prefer to configure my `ssh_config(5)` to set an alias for the nodes I manage. This, of course, is on the host.

**~/.ssh/config**:

```
Host control-vm001
    HostName 192.168.1.103
    User root
```

**Note**: Your VM's IPv4 address will probably be totally different from mine.

Try to logging into the VM using `ssh(1)` to check is all is OK:

```console
$ ssh control-vm001
The authenticity of host '192.168.1.103 (192.168.1.103)' can't be established.
ED25519 key fingerprint is SHA256:GaHECEeNNtf1PqGc3DqglOTIel071V2tkEcF8Hs5Ws0.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.1.103' (ED25519) to the list of known hosts.
Last login: Sat Jul  6 17:19:34 2024 from 192.168.1.112
FreeBSD 14.1-RELEASE (GENERIC) releng/14.1-n267679-10e31f0946d8

Welcome to FreeBSD!

Release Notes, Errata: https://www.FreeBSD.org/releases/
Security Advisories:   https://www.FreeBSD.org/security/
FreeBSD Handbook:      https://www.FreeBSD.org/handbook/
FreeBSD FAQ:           https://www.FreeBSD.org/faq/
Questions List:        https://www.FreeBSD.org/lists/questions/
FreeBSD Forums:        https://forums.FreeBSD.org/

Documents installed with the system are in the /usr/local/share/doc/freebsd/
directory, or can be installed later with:  pkg install en-freebsd-doc
For other languages, replace "en" with a language code like de or fr.

Show the version of FreeBSD installed:  freebsd-version ; uname -a
Please include that output and any error messages when posting questions.
Introduction to manual pages:  man man
FreeBSD directory layout:      man hier

To change this login announcement, see motd(5).
root@vm001:~ # 
```

## Configuring AppJail

We can configure `appjail.conf(5)` as the official documentation explicitly says, but for simplicity I will omit it, AppJail can be run without touching that file. Although in a real environment configure `appjail.conf(5)` to suit your needs.

What we may want is to enable the `appjail` rc script so that the jails start at boot.

```sh
sysrc appjail_enable="YES"
```

## Configuring port porwarding & pf(4)

The mandatory parts for the project we will test are the `pf.conf(5)` configuration file and port forwarding.

Configure `rc.conf(5)`:

```sh
sysrc pf_enable="YES"
sysrc gateway_enable="YES"
```

**/etc/pf.conf**:

```
nat-anchor "appjail-nat/jail/*"
nat-anchor "appjail-nat/network/*"
rdr-anchor "appjail-rdr/*"
```

Start `pf(4)` and configure port forwarding:

```
service pf start
sysctl net.inet.ip.forwarding=1
```

## Testing LittleJet

In our host (or honoring LittleJet's concepts, the Manager) we will install a small project for testing purposes.

```console
$ git clone https://github.com/DtxdF/hello-http-makejail.git
$ cd ./hello-http-makejail
$ jet create hello
$ jet add-node control-vm001
$ jet run-appjail -p hello -n control-vm001 fetch
[ info  ] :: < main > [project:hello / node:control-vm001]:
[00:00:00] [ debug ] Running (www): fetch -Rpm -o "/usr/local/appjail/cache/components/amd64/14.1-RELEASE/default/MANIFEST" "https://download.freebsd.org/releases/amd64/14.1-RELEASE"/"MANIFEST"
/usr/local/appjail/cache/components/amd64/14.1        1046  B 7249 kBps    00s
[00:00:00] [ debug ] Running (www): fetch -Rpm -o "/usr/local/appjail/cache/components/amd64/14.1-RELEASE/default/base.txz" "https://download.freebsd.org/releases/amd64/14.1-RELEASE"/"base.txz"
/usr/local/appjail/cache/components/amd64/14.1         198 MB  638 kBps 05m19s
[00:05:19] [ debug ] Checking checksum for base.txz ...
[00:05:19] [ debug ] MANIFEST: bb451694e8435e646b5ff7ddc5e94d5c6c9649f125837a34b2a2dd419732f347
[00:05:20] [ debug ] FILE: bb451694e8435e646b5ff7ddc5e94d5c6c9649f125837a34b2a2dd419732f347
[00:05:20] [ debug ] Extracting base.txz: tar  -xf "/usr/local/appjail/cache/components/amd64/14.1-RELEASE/default/base.txz" -C "/usr/local/appjail/releases/amd64/14.1-RELEASE/default/release"
[00:05:37] [ debug ] Done: base.txz
$ jet run-script -p hello deploy.all
[ info  ] :: < deploy.all > Deploying 'hello' in all nodes ...
[ info  ] :: < deploy.all > [project:hello / node:control-vm001]:
Starting Director (project:hello) ...
Creating hello-http (hello-http) ... Done.
Finished: hello
$ jet show hello
project:
  name: hello
  dirty: false
  nodes:
    node:
      name: control-vm001
      status: OK
      code: 0
      remote:
        appjail:
          version: 3.3.0+cfb868d90bf0bb2071b2a17562e43be3f6c0a4c0
        director:
          version: appjail-director, version 0.8.0
        status: DONE
        services:
          service:
            name: hello-http
            status: RUNNING
            code: 0
            jail: hello-http
$ jet run-appjail -p hello -n control-vm001 cmd jexec hello-http fetch -qo - http://localhost
[ info  ] :: < main > [project:hello / node:control-vm001]:
Hello, world!
UUID: 07ea8030-a36f-4d59-9012-e61bddcc7754
ID: hello-http
$ jet destroy hello
[ warn  ] :: < main > Destroying all nodes of 'hello'
[ info  ] :: < main > [project:hello / node:control-vm001]:
[ warn  ] :: < main > Destroying project 'hello' on 'control-vm001'
Starting Director (project:hello) ...
Stopping hello-http (hello-http) ... Done.
Destroying hello-http (hello-http) ... Done.
Destroying hello ... Done.
[ warn  ] :: < main > Destroying project 'hello' locally
[ warn  ] :: < main > Destroying nodes of 'hello' locally
```

**Note**: For simplicity the `freebsd-update(8)` part has been omitted, but run it if the FreeBSD version you are using has patches to apply. See also `appjail-update(1)`
