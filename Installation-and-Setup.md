# Installation/Setup

## Stopping Version 1

This step only allpies if you are running Version 1. If you are not running Version 1. just skip this step.

```bash
ps xaf | egrep "JackrabbitRelay|Equilibrium|Procurator"
```



## Installing and setting up Version 2

Please be aware that you may need to switch to your root account. Please
follow the necessary instructions provided by your VPS provider. This
document assumes you are already at root level or have your virtual
environment established, both are beyond the scope of this
documentation.

Start with these shell commands

```bash
mkdir -p /home/GitHub
cd /home/GitHub
git clone https://github.com/rapmd73/JackrabbitRelay
```

You now have a copy of the Jackrabbit Relay repository. Now its time to install
everything.

```bash
cd /home/GitHub/JackrabbitRelay
./install
```

At this point the files are installed, but more setup is required before
Relay is ready to run. Configuring the exchanges and crontab need to be
completed next.

