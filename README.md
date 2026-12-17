<div align="center">

<img src="images/logo.png" width="110" alt="">

# BavuMeter

**Le compteur de dégâts de *The Seven Deadly Sins: Origin*, en direct par-dessus le jeu.**

[Télécharger pour Windows](https://github.com/ADR3N4LYN3/BavuMeter-releases/releases/latest) · [Français](#français) · [English](#english)

</div>

![Compteur, détail, malus et graphe](images/combat-fr.png)

---

## Français

### Ce qu'il fait

- **Dégâts en direct** : le tien en grand, ton rang, et le classement du groupe avec DPS, critiques et plus gros coup.
- **Boss** : points de vie, temps restant avant sa mort, et alerte avec compte à rebours avant ses attaques chargées.
- **Malus sur le boss** : ceux qui sont posés avec leur temps restant, et joueur par joueur ceux qu'il reste à poser, avec le héros et la touche.
- **Bonus sur toi** : pareil, pour les tiens et ceux que tes équipiers peuvent te donner.
- **Ultimes** : le temps de recharge de chacun de tes héros, et « Prêt » quand tu peux relancer.
- **Critique en direct** : tes dégâts et tes chances crit., bonus compris, et ce que les malus posés retirent à la défense crit. du boss.
- **Tout est affiché, tu masques** : un clic sur un malus ou un bonus le cache, et il se réaffiche quand tu veux.
- **Analyse** : dégâts par héros et par compétence, courbe de DPS, rotation, présence des effets.
- **Historique** : chaque combat est gardé, se rouvre, et se partage avec ou sans les pseudos.

### Les fenêtres

Chaque fenêtre s'ouvre, se place et s'étire comme tu veux. Tu ne gardes que celles qui te servent.

| Fenêtre | À quoi elle sert |
|---|---|
| **Principale** | Boss, tes dégâts, classement. Un clic sur le total passe aux dégâts subis. |
| **Détail** | Les dégâts d'un joueur, héros par héros, puis compétence par compétence. |
| **Graphe** | Le DPS de chacun au fil du combat, avec la vie du boss. |
| **Rotation** | Tes compétences dans l'ordre, la cadence et les temps morts. |
| **Effets** | Les bonus et malus actifs : toi, le groupe, les ennemis. |
| **Malus** | Ce qu'il reste à poser sur le boss, et ce qui y est avec le temps restant. |
| **Bonus** | Tes bonus actifs avec le temps restant, et ceux à relancer. |
| **Ultimes** | La recharge de l'ultime de tes 4 héros. Pas celle des autres joueurs : le jeu ne la donne pas. |
| **Boss de guilde** | Palier et score pendant la partie. |
| **Historique** | Tes anciens combats. |

![Effets, rotation, bonus et historique](images/analyse-fr.png)

**Avec deux écrans** : la principale, les malus et les bonus sur le jeu, le reste sur l'autre écran.

### Le mode compact, pour un seul écran

Une seule petite fenêtre réunit l'essentiel : boss, ton total, classement, malus à poser et bonus actifs. Tu choisis ce qu'elle montre, et un clic la colle à un coin ou à un bord de l'écran. En sortant du mode compact, tes fenêtres reviennent à leur place.

![Mode compact, seul puis par-dessus le jeu](images/compact-fr.png)

### En jeu

**Ctrl + Maj + M** verrouille l'affichage : les clics passent au travers, vers le jeu. Le cadenas le déverrouille.

### À ton goût

Taille du texte (pour tout, ou fenêtre par fenêtre), opacité, pseudos cachés, nombres exacts, français ou anglais. Un bouton remet tout comme au début.

### Installer

1. Télécharge et lance [le dernier installeur](https://github.com/ADR3N4LYN3/BavuMeter-releases/releases/latest). Windows prévient que l'éditeur est inconnu : « Informations complémentaires », puis « Exécuter quand même ».
2. S'il manque [Npcap](https://npcap.com), le pilote gratuit qui permet de lire le trafic, l'installeur t'ouvre sa page.
3. Mets le jeu en **fenêtré** ou **sans bordure**.

Ensuite, BavuMeter se met à jour tout seul : à chaque ouverture, il demande à GitHub s'il y a une nouvelle version, l'installe et se relance. Jamais en plein combat : il attend une minute après le dernier coup.

### Aider à fiabiliser les chiffres

Dans **Réglages**, section « Aider à fiabiliser », allume **Enregistrer mes runs**. « REC » s'affiche tant que ça enregistre.

1. Allume-le, puis **relance le jeu** : tes héros et leur potentiel ne sont envoyés qu'à la connexion.
2. Joue normalement.
3. Après tes runs, éteins-le, clique sur **Ouvrir le dossier** et donne le fichier `.bavurun`.

Le fichier contient les coups, les effets et les équipes, avec l'heure. Il ne contient **ni pseudo, ni compte, ni connexion**, et BavuMeter ne l'envoie nulle part. Compte environ 2 Mo par heure. Ne donne jamais à personne une capture réseau (`.pcap`) : elle contient ta connexion au jeu.

### À savoir

BavuMeter écoute le trafic du jeu sur ton PC. Il n'envoie rien au jeu et ne touche ni à ses fichiers, ni à sa mémoire. Tes combats restent chez toi.
C'est un outil de joueurs, **non affilié à Netmarble et non approuvé par lui** : tu l'utilises à tes risques.

---

## English

![Meter, breakdown, debuffs and graph](images/combat-en.png)

### What it does

- **Live damage**: yours in large, your rank, and the group ranking with DPS, crits and biggest hit.
- **Boss**: health, time left before it dies, and a countdown alert before its charged attacks.
- **Debuffs on the boss**: the ones applied with their time left, and player by player the ones still to apply, with the hero and the key.
- **Buffs on you**: the same, for your own and those your teammates can give you.
- **Ultimates**: the cooldown of each of your heroes, and "Ready" when you can use it again.
- **Live crit**: your crit damage and crit rate, buffs included, and what the applied debuffs take from the boss's crit defense.
- **Everything is shown, you hide**: click a debuff or a buff to hide it, and bring it back whenever you want.
- **Analysis**: damage per hero and per skill, DPS curve, rotation, effect uptime.
- **History**: every fight is kept, can be reopened, and shared with or without player names.

### The windows

Open, place and resize each window as you like. Keep only the ones you need.

| Window | What it is for |
|---|---|
| **Main** | Boss, your damage, ranking. Click the total to switch to damage taken. |
| **Breakdown** | One player's damage, hero by hero, then skill by skill. |
| **Graph** | Everyone's DPS over the fight, with the boss health. |
| **Rotation** | Your skills in order, your pace and your idle time. |
| **Effects** | Active buffs and debuffs: you, the group, the enemies. |
| **Debuffs** | What is left to apply on the boss, and what is on it with the time left. |
| **Buffs** | Your active buffs with the time left, and the ones to renew. |
| **Ultimates** | The ultimate cooldown of your 4 heroes. Not other players': the game does not give it. |
| **Guild boss** | Stage and score during the run. |
| **History** | Your past fights. |

![Effects, rotation, buffs and history](images/analyse-en.png)

**With two screens**: main window, debuffs and buffs over the game, everything else on the other screen.

### Compact mode, for a single screen

One small window holds the essentials: boss, your total, ranking, debuffs to apply and active buffs. You choose what it shows, and one click sticks it to a corner or an edge of the screen. When you leave compact mode, your windows go back to their places.

![Compact mode, alone and over the game](images/compact-en.png)

### In game

**Ctrl + Shift + M** locks the display: clicks go through it, to the game. The padlock unlocks it.

### Your way

Text size (for everything or per window), opacity, hidden player names, exact numbers, French or English. One button restores the defaults.

### Install

1. Download and run [the latest installer](https://github.com/ADR3N4LYN3/BavuMeter-releases/releases/latest). Windows warns about an unknown publisher: "More info", then "Run anyway".
2. If [Npcap](https://npcap.com) is missing, the free driver that reads network traffic, the installer opens its page.
3. Run the game **windowed** or **borderless**.

After that, BavuMeter keeps itself up to date: each time it opens, it asks GitHub for a new version, installs it and restarts. Never in the middle of a fight: it waits until one minute after the last hit.

### Help make the numbers reliable

In **Settings**, under "Help improve it", turn on **Record my runs**. "REC" stays visible while it records.

1. Turn it on, then **restart the game**: your heroes and their potential are only sent when you log in.
2. Play as usual.
3. After your runs, turn it off, click **Open the folder** and hand over the `.bavurun` file.

The file holds hits, effects and teams, with the time. It holds **no player name, no account, no login**, and BavuMeter sends it nowhere. Expect about 2 MB per hour. Never give anyone a network capture (`.pcap`): it contains your game login.

### Good to know

BavuMeter listens to the game's traffic on your PC. It sends nothing to the game and touches neither its files nor its memory. Your fights stay with you.
It is made by players, **not affiliated with or approved by Netmarble**: use it at your own risk.
