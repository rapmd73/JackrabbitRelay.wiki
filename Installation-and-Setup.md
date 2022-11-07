# Installation/Setup

## Stopping Version 1

**IMPORTANT**: Do **NOT** delete any files! 

This step only allpies if you are running Version 1. If you are not running Version 1. just skip this step.

```bash
ps xaf | egrep "JackrabbitRelay|Equilibrium|Procurator"
```

You should sewe something like the below image.

![Jackrabbit Relay Version 1 process list](https://github.com/rapmd73/JackrabbitRelay/blob/alpha-1/WikiImages/V1procList.png)

Now we modify the above command to stop all the listed processes.

```bash
kill -s 9 \`ps xaf | egrep "JackrabbitRelay|Equilibrium|Procurator" | cut -b-8\`
```

If you repeat the above `ps` command, all of the previous processes should now be gone and version 1 of Jackrabbit Relay completely shut down.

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

