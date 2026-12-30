# Install IABSD 0.1 on a Windows PC, in a virtual machine

*[Version française](install-hyper-v.fr.md)*

IABSD is a complete operating system, forked from OpenBSD 8.0 by Thomas de Grivel (kmx.io). This guide installs it in a Hyper-V
virtual machine: your Windows system is not modified, and everything can be deleted in a few seconds if you change your mind.

Allow between 45 minutes and an hour and a half, depending on your disk. Half of that time is spent waiting.

## 1. What you need

- Windows 10 or 11 **Pro**. The Home edition does not include Hyper-V.
- 15 GB of free disk space and 2 GB of available memory. While the machine is on, Windows also reserves disk space equal to the
  memory of the machine.
- An Internet connection.

Open **PowerShell as administrator** (right-click the Start menu) and keep that window until the end: several commands reuse
variables defined earlier. If Hyper-V is not enabled yet:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

Windows asks for a restart. Do it before going on.

## 2. Download the image and check it

If your `C:` drive is full, change the first line and remember the path: the next sections use it again.

```powershell
$folder = 'C:\iabsd'
New-Item -ItemType Directory -Force $folder | Out-Null
Set-Location $folder
curl.exe -O https://ftp.iabsd.fr/pub/IABSD/0.1/amd64/install01.iso
curl.exe -O https://ftp.iabsd.fr/pub/IABSD/0.1/amd64/SHA256
```

The image is 833 MB. The `0.1` address is a link to the latest development image (`snapshots`), so yours may be newer than the one
used for this guide, dated December 26, 2026. Check that it arrived intact:

```powershell
$expected = (Select-String -Path SHA256 -Pattern 'install01\.iso').Line.Split(' ')[-1]
(Get-FileHash install01.iso -Algorithm SHA256).Hash -eq $expected
```

The answer must be `True`. If not, delete the image and download it again.

This check detects a damaged file, not a compromised server. To verify the **signature** as well, you need Linux or WSL, and the
public key taken from somewhere other than the download server, here from GitHub. Under WSL, `C:\iabsd` is `/mnt/c/iabsd`:

```sh
sudo apt install signify-openbsd
cd /mnt/c/iabsd
curl -O https://ftp.iabsd.fr/pub/IABSD/0.1/amd64/SHA256.sig
curl -O https://raw.githubusercontent.com/IABSD-fr/src/master/etc/signify/iabsd-01-base.pub
signify-openbsd -C -p iabsd-01-base.pub -x SHA256.sig install01.iso
```

Expected answer: `Signature Verified`, then `install01.iso: OK`.

## 3. Create the virtual machine

```powershell
$name = 'iabsd'
$switch = (Get-VMSwitch -Id 'c08cb7b8-9b3c-408e-8e30-5e16a3aeb444').Name
New-VM -Name $name -Generation 1 -MemoryStartupBytes 2GB -Path $folder `
  -NewVHDPath "$folder\iabsd.vhdx" -NewVHDSizeBytes 40GB -SwitchName $switch
Set-VMMemory $name -DynamicMemoryEnabled $false
Set-VMProcessor $name -Count 2 -HwThreadCountPerCore 1
Set-VM $name -AutomaticCheckpointsEnabled $false
Set-VMDvdDrive $name -Path "$folder\install01.iso"
Set-VMBios $name -StartupOrder IDE, CD, LegacyNetworkAdapter, Floppy
```

Four of these settings matter:

- **Generation 1.** IABSD has no driver for the keyboard of a generation 2 machine: you could not answer the installer.
- **40 GB disk.** It only takes the space it uses, about 10 GB at the end. With 20 GB, the automatic layout makes `/var` too small
  and the last step of the installation fails (see "Troubleshooting").
- **One thread per core.** Without `-HwThreadCountPerCore 1`, IABSD only uses every other processor.
- **Disk before CD.** The disk is empty on the first boot, so the machine falls back to the CD. Once IABSD is installed, it boots
  from the disk and you do not have to eject the image.

The long identifier is the network switch that comes with Windows. Its name changes with the language of the system.

Start the machine and open its screen:

```powershell
Start-VM $name
vmconnect.exe localhost $name
```

## 4. Answer the installer

After about thirty seconds, the screen shows `Welcome to the IABSD/amd64 0.1 installation program.` Type the answers below, each
followed by Enter. "Enter" alone accepts the answer shown in brackets.

![IABSD boot screen and first question of the installer](images/hyper-v/01-accueil.png)

*The first question. The lines on a blue background are boot messages.*

| Question | Answer |
|---|---|
| `(I)nstall, (U)pgrade, (A)utoinstall or (S)hell?` | `I` |
| `Choose your keyboard layout` | Enter for a US QWERTY keyboard, `fr` for a French AZERTY one |
| `System hostname?` | `iabsd`, or any name you like |
| `Network interface to configure?` | Enter (`hvn0`) |
| `IPv4 address for hvn0?` | Enter (`autoconf`) |
| `IPv6 address for hvn0?` | Enter (`autoconf`) |
| `Network interface to configure?` | Enter (`done`) |
| `Password for root account?` | a password for the administrator, twice; nothing shows while you type |
| `Start sshd(8) by default?` | Enter (`yes`) |
| `Do you expect to run the X Window System?` | Enter (`yes`) |
| `Do you want the X Window System to be started by xenodm(1)?` | Enter (`no`) |
| `Change the default console to com0?` | Enter (`no`) |
| `Setup a user?` | your login name, in lower case and without accents, for example `julien` |
| `Full name for user julien?` | your name |
| `Password for user julien?` | another password, twice |
| `Allow root ssh login?` | Enter (`no`) |
| `Which disk is the root disk?` | Enter (`sd0`) |
| `Encrypt the root disk` | Enter (`no`) |
| `Use (W)hole disk MBR, whole disk (G)PT or (E)dit?` | Enter (`whole`) |

"Whole disk" means the 40 GB virtual disk. Your Windows disk is not visible from the machine.

The installer then suggests a layout with ten partitions. Find the line that ends with `/var`: it shows `3.4G` with a 40 GB disk.
Above `1.5G`, accept it:

| Question | Answer |
|---|---|
| `Use (A)uto layout, (E)dit auto layout, or create (C)ustom layout?` | Enter (`a`) |

![Automatic layout suggested for a 40 GB disk](images/hyper-v/22-layout.png)

*The suggested layout: `/var` is line `e`, with 3.4G.*

Formatting takes one to five minutes. The screen may stay on the same line for a long time. This is normal: Windows allocates the
disk space as it goes.

## 5. Copy the system

| Question | Answer |
|---|---|
| `Location of sets?` | `cd0`: everything is already on the image |
| `Pathname to the sets?` | Enter (`0.1/amd64`) |
| `Set name(s)?` | Enter (`done`): everything is selected |

The installer verifies the files, then copies them. Allow ten to twenty minutes.

| Question | Answer |
|---|---|
| `Location of sets?` | Enter (`done`) |
| `What timezone are you in?` | Enter if the suggested one is right, otherwise type yours, for example `Europe/Paris` |

The last line, `Relinking to create unique kernel...`, takes three to six minutes: IABSD links a kernel that is unique to your
machine. It must end with `done.` If you read `failed`, go to "Troubleshooting", even if the message `CONGRATULATIONS!` appears
afterwards.

| Question | Answer |
|---|---|
| `Exit to (S)hell, (H)alt or (R)eboot?` | Enter (`reboot`) |

![End of the installation, the kernel is linked](images/hyper-v/31-exit.png)

*The installation succeeded: `Relinking to create unique kernel... done.`*

## 6. First login

The machine reboots from its disk. At the `login:` prompt, enter `root` and its password.

Check the version and the network:

```sh
uname -a
ping -c 3 ftp.iabsd.fr
```

The first command answers `IABSD iabsd.mshome.net 0.1 GENERIC.MP#1 amd64`. The second one ends with
`3 packets received, 0.0% packet loss`. The welcome message says `IABSD 0.1-current`: this is the version covered by this guide.

![First root session, with the output of uname and ping](images/hyper-v/36-ping.png)

*The first session: system version, then network test.*

Next, allow your account to run administration commands with `doas`, the equivalent of `sudo`:

```sh
echo "permit persist :wheel" > /etc/doas.conf
```

Write down the address of the machine, on the line that starts with `inet` (not `inet6`), then leave the root session:

```sh
ifconfig hvn0
exit
```

## 7. Connect from Windows

In PowerShell, replace `julien` with your login name and `ADDRESS` with the one you have just written down:

```powershell
ssh julien@ADDRESS
```

Answer `yes` on the first connection, then type the password of your account. You can now copy and paste commands, which the window
of the machine does not allow. Type all the IABSD commands of the next sections here.

The address may change after Windows restarts. In that case, read it again with `ifconfig hvn0`.

## 8. Install software

```sh
doas pkg_add nano curl links+
```

`doas` asks for your password. `pkg_add` finds the repository and checks the signatures without any configuration. Each command has
the name of its package, except `links+`, a text mode web browser, which starts with `links`:

```sh
links https://www.iabsd.fr
```

On the first start, Enter closes the welcome message. To quit: `q`, then Enter.

As of December 30, 2026, the 0.1 repository is incomplete: it holds about 5,800 packages, and more than 5,000 packages offered by
OpenBSD are missing. `git`, Firefox and large desktops such as Xfce or GNOME cannot be installed, even when their name appears in
the list. The cause is known: two small components, `lz4` (compression) and `xxhash` (checksums), no longer build, and almost
everything that is missing depends on them.

## 9. Show a desktop

IABSD includes a graphical server and a light window manager, `cwm`. Create your session:

```sh
echo 'xclock -geometry 120x120-10+10 &' > ~/.xsession
echo 'xterm -geometry 80x24+10+10 &' >> ~/.xsession
echo 'exec cwm' >> ~/.xsession
```

Then start the graphical login screen:

```sh
doas rcctl enable xenodm
doas rcctl start xenodm
```

After a few seconds, the window of the machine shows a login page, still with the OpenBSD logo. Everything is
done from the keyboard: type your name, Enter, your password, Enter. A clock and a terminal appear. Do not click in this window
without a reason: it keeps the Windows mouse, and the list below says how to get it back.

![Graphical login page](images/hyper-v/41-xenodm.png) ![cwm desktop with a terminal and a clock](images/hyper-v/43-cwm.png)

*The login page, then the desktop with its terminal and clock.*

- **New terminal**: `Ctrl+Alt+Enter`, or `xterm &` in the first one. The window may open exactly on top of the previous one.
- **Move a window**: hold `Alt` and drag it with the mouse.
- **Log out**: `Ctrl+Alt+Shift+Q`, or `doas rcctl restart xenodm` over SSH.
- **Get the Windows mouse back**: `Ctrl+Alt+Left arrow`, if it stays captured in the window of the machine. No effect? Some Intel
  graphics drivers use these keys to rotate the screen. Press `Ctrl+Alt+Del`, then Esc.

To go back to the text screen:

```sh
doas rcctl stop xenodm
doas rcctl disable xenodm
```

## 10. Shut down, start again, delete

Shut down, from IABSD:

```sh
doas halt -p
```

Start again, from PowerShell opened as administrator:

```powershell
Start-VM iabsd
vmconnect.exe localhost iabsd
```

Delete the machine and all its files, once it is off. The first line must contain the folder chosen in section 2:

```powershell
$folder = 'C:\iabsd'
Set-Location \
Remove-VM iabsd -Force
Remove-Item -Recurse $folder
```

## Troubleshooting

**`Get-VM` or `New-VM` says that you do not have the required permission.** PowerShell was not opened as administrator.

**`Relinking to create unique kernel... failed`, with `/mnt/var: write failed, file system is full`.** `/var` is too small. The
system still boots, but it will not be able to renew its kernel. Start again with a 40 GB disk. If you only have 20 GB, answer `E` at
the layout question, then type these lines, each followed by Enter. After each `R`, type the size when the editor asks for it:

```
d i
d j
R h
9G
R f
4G
R e
2G
p m
w
q
```

`d` deletes the two partitions reserved for building the system, `R` grows `/usr/local`, `/usr` and `/var`, `p m` shows the result,
`w` and `q` save and quit.

**`WARNING: CHECK AND RESET THE DATE!` when the installer starts.** Harmless: the clock sets itself from the network once the system
is installed.

**Nothing shows when I type a password.** This is on purpose, your keystrokes are taken into account.

---

Written by [Julien Guézennec](https://julienweb.fr/). Tested on December 30, 2026 on Windows 10 Pro, with a new virtual machine.
