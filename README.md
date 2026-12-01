# Administration des systèmes Windows

**Enseignante :** Dr. Nadia FETTAH  
**Établissement :** INSA Centre Val de Loire  
**Formation :** STI 3A (FISE)  
**Année universitaire :** 2025/2026

---

## 🎯 Objectif du cours

Comprendre comment les machines Windows communiquent sur un réseau local
(NetBIOS, WINS, SMB) et apprendre à administrer un système Windows
en automatisant les tâches avec PowerShell.

---

## 📚 Programme

### Cours 1 — NetBIOS, WINS et SMB
- **NetBIOS** : définition, API, services de noms, de sessions et de datagrammes
- Les noms NetBIOS et leur résolution, NetBIOS sur TCP/IP (NetBT)
- Le voisinage réseau : maître explorateur et élections
- **WINS** : rôle et composants du serveur WINS
- **SMB** : établissement d'une connexion, dialectes, format des messages, services Windows, Samba

### Cours 2 — PowerShell
- **Philosophie de PowerShell** : pourquoi il remplace MS-DOS et VBScript
- **Manipulation d'objets** : cmdlets, alias et pipeline
- **Automatisation** : scripts, PowerShell ISE, variables, boucles, conditions et gestion des erreurs
- **Administration réelle** : gestion des fichiers et dossiers, accès aux technologies .NET

---

## 📝 Travaux dirigés et pratiques

| Séance | Thème | Contenu | Durée |
|--------|-------|---------|-------|
| TD1 | Découverte de NetBIOS | Noms NetBIOS, services et partages avec `nbtstat`, observation du trafic avec Wireshark, limites et sécurité | 1h20 |
| TD1 Bis | Installation de Windows 11 | Restaurer et cloner une machine virtuelle Windows 11 sous Proxmox, configurer le réseau et l'affichage | 1h20 |
| TD2 | Analyse de NetBIOS entre deux machines | Deux VM Windows 11 : adresses IP, services NetBIOS à distance, partages et administration à distance | 1h20 |
| TD3 | Bases de PowerShell | Scripts avec saisie, conditions, listes, boucles `foreach` et affichage en couleurs | 1h20 |
| TP | Administration avec PowerShell | Cmdlets (processus, fichiers, services, registre, réseau), objets, scripts signés, WMI/CIM | 4h |

---

## 📁 Organisation du dépôt


Administration-Windows/
├── Cours/
│   ├── Cours1_NetBIOS.pdf
│   └── Cours2_PowerShell.pdf
├── TD/
│   ├── TD1_NetBIOS.pdf
│   ├── TD1Bis_Installation_Windows11_Proxmox.pdf
│   ├── TD2_NetBIOS.pdf
│   └── TD3_PowerShell.pdf
└── TP/
    └── TP_Administration_PowerShell.pdf


---

## 🛠️ Outils nécessaires

- Windows 10 ou 11 (machine physique ou virtuelle)
- Invite de commandes (cmd), PowerShell et PowerShell ISE
- Wireshark
- Accès à Proxmox pour les machines virtuelles (TD1 Bis et TD2)
