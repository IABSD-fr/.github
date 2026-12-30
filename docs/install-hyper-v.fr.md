# Installer IABSD 0.1 sur un PC Windows, dans une machine virtuelle

*[English version](install-hyper-v.md)*

IABSD est un système d'exploitation complet, dérivé d'OpenBSD 8.0 par Thomas de Grivel (kmx.io). Ce guide l'installe dans une
machine virtuelle Hyper-V : votre Windows n'est pas modifié, et tout s'efface en quelques secondes si vous changez d'avis.

Comptez entre trois quarts d'heure et une heure et demie, selon la vitesse de votre disque ; la moitié du temps, il n'y a qu'à
attendre.

## 1. Ce qu'il faut

- Windows 10 ou 11 **Professionnel**. La version Famille n'a pas Hyper-V.
- 15 Go libres sur le disque et 2 Go de mémoire disponibles. Windows réserve sur le disque l'équivalent de la mémoire de la
  machine tant qu'elle est allumée.
- Une connexion à Internet.

Ouvrez **PowerShell en administrateur** (clic droit sur le menu Démarrer) et gardez cette fenêtre jusqu'à la fin : plusieurs
commandes réutilisent les variables définies plus haut. Si Hyper-V n'est pas encore activé :

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

Windows demande un redémarrage. Faites-le avant de continuer.

## 2. Télécharger l'image et la contrôler

Si votre disque `C:` est plein, changez la première ligne, et retenez ce chemin : il ressert aux sections suivantes.

```powershell
$dossier = 'C:\iabsd'
New-Item -ItemType Directory -Force $dossier | Out-Null
Set-Location $dossier
curl.exe -O https://ftp.iabsd.fr/pub/IABSD/0.1/amd64/install01.iso
curl.exe -O https://ftp.iabsd.fr/pub/IABSD/0.1/amd64/SHA256
```

L'image pèse 833 Mo. L'adresse `0.1` est un lien vers la dernière image de développement (`snapshots`) : la vôtre peut être plus
récente que celle de ce guide, du 26 décembre 2026. Vérifiez qu'elle est arrivée intacte :

```powershell
$attendu = (Select-String -Path SHA256 -Pattern 'install01\.iso').Line.Split(' ')[-1]
(Get-FileHash install01.iso -Algorithm SHA256).Hash -eq $attendu
```

La réponse doit être `True`. Sinon, effacez l'image et recommencez le téléchargement.

Ce contrôle détecte un fichier abîmé, pas un serveur piraté. Pour vérifier aussi la **signature**, il faut un Linux ou WSL, et
la clé publique prise ailleurs que sur le serveur de téléchargement, ici sur GitHub. Sous WSL, `C:\iabsd` s'écrit
`/mnt/c/iabsd` :

```sh
sudo apt install signify-openbsd
cd /mnt/c/iabsd
curl -O https://ftp.iabsd.fr/pub/IABSD/0.1/amd64/SHA256.sig
curl -O https://raw.githubusercontent.com/IABSD-fr/src/master/etc/signify/iabsd-01-base.pub
signify-openbsd -C -p iabsd-01-base.pub -x SHA256.sig install01.iso
```

Réponse attendue : `Signature Verified`, puis `install01.iso: OK`.

## 3. Créer la machine virtuelle

```powershell
$nom = 'iabsd'
$reseau = (Get-VMSwitch -Id 'c08cb7b8-9b3c-408e-8e30-5e16a3aeb444').Name
New-VM -Name $nom -Generation 1 -MemoryStartupBytes 2GB -Path $dossier `
  -NewVHDPath "$dossier\iabsd.vhdx" -NewVHDSizeBytes 40GB -SwitchName $reseau
Set-VMMemory $nom -DynamicMemoryEnabled $false
Set-VMProcessor $nom -Count 2 -HwThreadCountPerCore 1
Set-VM $nom -AutomaticCheckpointsEnabled $false
Set-VMDvdDrive $nom -Path "$dossier\install01.iso"
Set-VMBios $nom -StartupOrder IDE, CD, LegacyNetworkAdapter, Floppy
```

Quatre de ces réglages comptent :

- **Génération 1.** IABSD n'a pas de pilote pour le clavier d'une machine de génération 2 : vous ne pourriez pas répondre à
  l'installateur.
- **Disque de 40 Go.** Il ne prend que la place utilisée, environ 10 Go à la fin. Avec 20 Go, le découpage automatique donne un
  `/var` trop petit et la dernière étape de l'installation échoue (voir « Dépannage »).
- **Un fil par cœur.** Sans `-HwThreadCountPerCore 1`, IABSD n'utilise qu'un processeur sur deux.
- **Disque avant CD.** Le disque est vide au premier démarrage, la machine passe donc au CD. Une fois IABSD installé, elle
  démarre dessus sans que vous ayez à retirer l'image.

L'identifiant long désigne le commutateur réseau fourni par Windows, dont le nom change selon la langue.

Démarrez la machine et ouvrez son écran :

```powershell
Start-VM $nom
vmconnect.exe localhost $nom
```

## 4. Répondre à l'installateur

Au bout de trente secondes environ, l'écran affiche `Welcome to the IABSD/amd64 0.1 installation program.` Tapez les réponses
ci-dessous, chacune suivie d'Entrée. « Entrée » seule accepte la réponse proposée entre crochets.

![Écran de démarrage d'IABSD et première question de l'installateur](images/hyper-v/01-accueil.png)

*La première question. Les lignes sur fond bleu sont celles du démarrage.*

| Question | Réponse |
|---|---|
| `(I)nstall, (U)pgrade, (A)utoinstall or (S)hell?` | `I` |
| `Choose your keyboard layout` | `fr` pour un clavier AZERTY, Entrée pour un QWERTY américain |
| `System hostname?` | `iabsd`, ou le nom que vous voulez |
| `Network interface to configure?` | Entrée (`hvn0`) |
| `IPv4 address for hvn0?` | Entrée (`autoconf`) |
| `IPv6 address for hvn0?` | Entrée (`autoconf`) |
| `Network interface to configure?` | Entrée (`done`) |
| `Password for root account?` | un mot de passe pour l'administrateur, deux fois ; rien ne s'affiche pendant la frappe |
| `Start sshd(8) by default?` | Entrée (`yes`) |
| `Do you expect to run the X Window System?` | Entrée (`yes`) |
| `Do you want the X Window System to be started by xenodm(1)?` | Entrée (`no`) |
| `Change the default console to com0?` | Entrée (`no`) |
| `Setup a user?` | votre nom de connexion, en minuscules et sans accent, par exemple `julien` |
| `Full name for user julien?` | votre nom |
| `Password for user julien?` | un autre mot de passe, deux fois |
| `Allow root ssh login?` | Entrée (`no`) |
| `Which disk is the root disk?` | Entrée (`sd0`) |
| `Encrypt the root disk` | Entrée (`no`) |
| `Use (W)hole disk MBR, whole disk (G)PT or (E)dit?` | Entrée (`whole`) |

« Whole disk » désigne le disque virtuel de 40 Go. Votre disque Windows n'est pas visible depuis la machine.

L'installateur propose alors un découpage en dix partitions. Repérez la ligne qui se termine par
`/var` : elle indique `3.4G` avec un disque de 40 Go. Au-dessus de `1.5G`, acceptez :

| Question | Réponse |
|---|---|
| `Use (A)uto layout, (E)dit auto layout, or create (C)ustom layout?` | Entrée (`a`) |

![Découpage automatique proposé pour un disque de 40 Go](images/hyper-v/22-layout.png)

*Le découpage proposé : `/var` est la ligne `e`, à 3.4G.*

Le formatage dure de une à cinq minutes. L'écran peut rester immobile longtemps sur une même ligne : c'est normal, Windows réserve
la place du disque au fur et à mesure.

## 5. Copier le système

| Question | Réponse |
|---|---|
| `Location of sets?` | `cd0` : tout est déjà sur l'image |
| `Pathname to the sets?` | Entrée (`0.1/amd64`) |
| `Set name(s)?` | Entrée (`done`) : tout est coché |

L'installateur vérifie les fichiers, puis les copie. Comptez de dix à vingt minutes.

| Question | Réponse |
|---|---|
| `Location of sets?` | Entrée (`done`) |
| `What timezone are you in?` | Entrée si `Europe/Paris` est proposé, sinon tapez-le |

La dernière ligne, `Relinking to create unique kernel...`, prend de trois à six minutes : IABSD assemble un noyau propre à votre
machine. Elle doit se terminer par `done.` Si vous lisez `failed`, allez à « Dépannage », même si le message
`CONGRATULATIONS!` s'affiche ensuite.

| Question | Réponse |
|---|---|
| `Exit to (S)hell, (H)alt or (R)eboot?` | Entrée (`reboot`) |

![Fin de l'installation, le noyau est assemblé](images/hyper-v/31-exit.png)

*L'installation est réussie : `Relinking to create unique kernel... done.`*

## 6. Première connexion

La machine redémarre sur son disque. À l'invite `login:`, entrez `root` et son mot de passe.

Contrôlez la version et le réseau :

```sh
uname -a
ping -c 3 ftp.iabsd.fr
```

La première commande répond `IABSD iabsd.mshome.net 0.1 GENERIC.MP#1 amd64`, la seconde se termine par
`3 packets received, 0.0% packet loss`. Le message d'accueil dit `IABSD 0.1-current` : c'est bien la version de ce guide.

![Première session root, avec les réponses de uname et de ping](images/hyper-v/36-ping.png)

*La première session : version du système, puis essai du réseau.*

Donnez ensuite à votre compte le droit de lancer une commande d'administration avec `doas`, l'équivalent de `sudo` :

```sh
echo "permit persist :wheel" > /etc/doas.conf
```

Notez l'adresse de la machine, sur la ligne qui commence par `inet` (pas `inet6`), puis quittez la session root :

```sh
ifconfig hvn0
exit
```

## 7. Se connecter depuis Windows

Dans PowerShell, remplacez `julien` par votre nom de connexion et `ADRESSE` par celle que vous venez de noter :

```powershell
ssh julien@ADRESSE
```

Répondez `yes` à la première connexion, puis donnez le mot de passe de votre compte. Vous pouvez maintenant copier et coller des
commandes, ce que la fenêtre de la machine ne permet pas. Tapez ici toutes les commandes IABSD des sections suivantes.

L'adresse peut changer après un redémarrage de Windows. Dans ce cas, relisez-la avec `ifconfig hvn0`.

## 8. Installer des logiciels

```sh
doas pkg_add nano curl links+
```

`doas` demande votre mot de passe, `pkg_add` trouve le dépôt et vérifie les signatures sans réglage. Les commandes portent le nom
du logiciel, sauf `links+`, un navigateur en mode texte, qui se lance avec `links` :

```sh
links https://www.iabsd.fr
```

Au premier lancement, Entrée ferme le message d'accueil. Pour quitter : `q`, puis Entrée.

Au 30 décembre 2026, le dépôt de la 0.1 est incomplet : il publie environ 5 800 paquets, et plus de 5 000 logiciels proposés
par OpenBSD y manquent. Ni `git`, ni Firefox, ni les grands bureaux comme Xfce ou GNOME ne s'installent, même quand leur nom
apparaît dans la liste. La cause est identifiée : deux petites briques, `lz4` (compression) et `xxhash` (empreintes), dont dépend
presque tout ce qui manque, ne se fabriquent plus.

## 9. Afficher un bureau

IABSD fournit de base un serveur graphique et un gestionnaire de fenêtres léger, `cwm`. Créez votre session :

```sh
echo 'xclock -geometry 120x120-10+10 &' > ~/.xsession
echo 'xterm -geometry 80x24+10+10 &' >> ~/.xsession
echo 'exec cwm' >> ~/.xsession
```

Puis lancez l'écran de connexion graphique :

```sh
doas rcctl enable xenodm
doas rcctl start xenodm
```

Au bout de quelques secondes, la fenêtre de la machine affiche une page de connexion, encore au logo d'OpenBSD. Tout se
fait au clavier : tapez votre nom, Entrée, votre mot de passe, Entrée. Une horloge et un terminal apparaissent. Ne cliquez pas dans
cette fenêtre sans raison : elle garde la souris de Windows, et la liste ci-dessous dit comment la reprendre.

![Page de connexion graphique](images/hyper-v/41-xenodm.png) ![Bureau cwm avec un terminal et une horloge](images/hyper-v/43-cwm.png)

*La page de connexion, puis le bureau avec son terminal et son horloge.*

- **Nouveau terminal** : `Ctrl+Alt+Entrée`, ou `xterm &` dans le premier. La fenêtre peut s'ouvrir exactement par-dessus la
  précédente.
- **Déplacer une fenêtre** : touche `Alt` enfoncée, faites-la glisser à la souris.
- **Fermer la session** : `Ctrl+Alt+Maj+Q`, ou `doas rcctl restart xenodm` depuis SSH.
- **Récupérer la souris de Windows** : `Ctrl+Alt+Flèche gauche`, si elle reste prise dans la fenêtre de la machine. Sans effet ?
  Certains pilotes graphiques Intel utilisent ces touches pour faire pivoter l'écran. Faites alors `Ctrl+Alt+Suppr`, puis Échap.

Pour revenir à l'écran en mode texte :

```sh
doas rcctl stop xenodm
doas rcctl disable xenodm
```

## 10. Éteindre, rallumer, supprimer

Éteindre, depuis IABSD :

```sh
doas halt -p
```

Rallumer, depuis un PowerShell ouvert en administrateur :

```powershell
Start-VM iabsd
vmconnect.exe localhost iabsd
```

Supprimer la machine et tous ses fichiers, une fois éteinte. La première ligne doit reprendre le dossier choisi à la section 2 :

```powershell
$dossier = 'C:\iabsd'
Set-Location \
Remove-VM iabsd -Force
Remove-Item -Recurse $dossier
```

## Dépannage

**`Get-VM` ou `New-VM` répond « Vous ne disposez pas de l'autorisation requise ».** PowerShell n'est pas ouvert en
administrateur.

**`Relinking to create unique kernel... failed`, avec `/mnt/var: write failed, file system is full`.** `/var` est trop petit. Le
système démarre quand même, mais il ne pourra plus renouveler son noyau. Recommencez avec un disque de 40 Go. Si vous n'avez que
20 Go, répondez `E` au moment du découpage, puis tapez ces lignes, chacune suivie d'Entrée. Après chaque `R`, la taille se tape
quand l'éditeur la demande :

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

`d` supprime les deux partitions réservées à la compilation du système, `R` agrandit `/usr/local`, `/usr` et `/var`, `p m`
affiche le résultat, `w` et `q` enregistrent et quittent.

**`WARNING: CHECK AND RESET THE DATE!` au démarrage de l'installateur.** Sans conséquence : l'heure se règle seule par le
réseau une fois le système installé.

**Rien ne s'affiche quand je tape un mot de passe.** C'est voulu, la frappe est bien prise en compte.

---

Écrit par [Julien Guézennec](https://julienweb.fr/). Essayé le 30 décembre 2026 sur Windows 10 Pro, avec une machine virtuelle neuve.
