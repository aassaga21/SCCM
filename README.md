# Projet SCCM — Lab Infrastructure

> **Auteur :** Alexandra — Bachelor Systèmes & Réseaux, GIT Genève
> **Version :** 1.1
> **Date :** 02 Juin 2026
> **Environnement :** VMware Workstation + Sophos Firewall (LAN)
> **Statut :** En cours de réalisation

---

## Sommaire

[TOC]

---

## 1. Contexte et objectifs

Ce projet de lab s'inscrit dans le cursus Bachelor Systèmes et Administration Réseaux (GIT Genève), spécialisation Cloud, Réseau et Automation. Il vise à reproduire un environnement d'entreprise réaliste basé sur **Microsoft SCCM (System Center Configuration Manager)**, l'un des outils de gestion d'endpoints les plus répandus en entreprise.

### Objectifs pédagogiques

- Comprendre l'architecture et les composants de SCCM (Site Server, MP, DP, SUP)
- Déployer et gérer des postes Windows via l'agent CCM
- Automatiser le déploiement de logiciels et de mises à jour (patching)
- Intégrer SCCM dans un domaine Active Directory existant
- Pratiquer la résolution de problèmes réseau et d'annuaire

### Contraintes

- Lab entièrement hébergé sur **VMware Workstation** (poste unique)
- Connectivité réseau assurée par un **pare-feu Sophos**
- Active Directory déjà déployé — **migré de NAT vers le LAN Sophos** avant démarrage

---

## 2. Architecture réseau et VMs

### 2.0 DAT (Documentation d'Architecture Technique)
![sccm_lab_architecture](https://hackmd.io/_uploads/H1v-uF2eGl.png)

### 2.1 Topologie

```
Internet
 │
 ▼
┌─────────────────────────────────────┐
│         Sophos Firewall             │
│      LAN : 172.16.0.0/24            │
└────────────┬────────────────────────┘
             │ VMnet (LAN Sophos)
      ┌──────┼──────────────┐
      │      │              │
      ▼      ▼              ▼
┌─────────┐ ┌────────────┐ ┌──────────┐
│  VM 1   │ │   VM 2     │ │  VM 3    │
│  AD DS  │ │ SCCM + SQL │ │  Client  │
│  DNS    │ │            │ │  Win 11  │
└─────────┘ └────────────┘ └──────────┘
```

### 2.2 Plan d'adressage

| Composant | Rôle | IP |
|---|---|---|
| Sophos Firewall | Passerelle, DNS forward, Internet | `172.16.0.254` |
| VM 1 — AD DS / DNS | Contrôleur de domaine, DNS interne | `172.16.0.2` |
| VM 2 — SCCM + SQL | Site Server, MP, DP | `172.16.0.20` |
| VM 3 — Client Windows | Poste managé (agent CCM) | `172.16.0.50` |

**a. Sophos Firewall**
![image](https://hackmd.io/_uploads/Hkr6z9nxMg.png)
![image](https://hackmd.io/_uploads/H1cemcnefl.png)
![image](https://hackmd.io/_uploads/SJ--Qchezg.png)
![image](https://hackmd.io/_uploads/H1xGQqneMl.png)
![image](https://hackmd.io/_uploads/r1j4Xc3eMx.png)

### 2.3 Dimensionnement des VMs

| VM | OS | RAM | vCPU | Disque |
|---|---|---|---|---|
| Sophos Firewall | Sophos SFOS 22.0.0 | 4 Go | 1 | 32 Go + 80 Go |
| AD DS + DNS | Windows Server 2022 | 2 Go | 2 | 60 Go |
| SCCM + SQL Server | Windows Server 2022 | **6–12 Go** | 4 | 100+ Go |
| Client Windows | Windows 10/11 Pro | 2–4 Go | 2 | 60 Go |

> [!note]
> **RAM hôte recommandée :** 16 Go minimum, 32 Go idéal. SCCM + SQL Server est le composant le plus gourmand (~8 Go dédiés pour la stabilité).

---

## 3. Plan de réalisation

### Étape 0 — Migration de l'AD vers le LAN Sophos

> Prérequis à toutes les autres étapes.

- [x] Dans VMware Workstation : changer le réseau de la VM AD de **NAT → VMnet LAN Sophos**

![image](https://hackmd.io/_uploads/BkiJXqnxfe.png)
![image](https://hackmd.io/_uploads/rkYYQqhlfg.png)

- [x] Mettre à jour l'IP fixe de la VM AD (`172.16.0.2/24`, GW `172.16.0.254`)

![image](https://hackmd.io/_uploads/r1HwDo2gGg.png)
![image](https://hackmd.io/_uploads/HyImwinlfe.png)
![image](https://hackmd.io/_uploads/rkX4dnngzl.png)

```powershell
Restart-Service Netlogon
ipconfig /flushdns
ipconfig /registerdns
dnsmgmt.msc
Get-DnsClientServerAddress -InterfaceAlias "Ethernet0"
Remove-DnsServerResourceRecord -ZoneName "git.local" -RRType "NS" -Name "@" -RecordData "dc2-aa.git.local."
```

![image](https://hackmd.io/_uploads/HJeCOhhxMe.png)
![image](https://hackmd.io/_uploads/S16Lan2gzl.png)
![image](https://hackmd.io/_uploads/HJ3Ul6hgMe.png)
![image](https://hackmd.io/_uploads/Hkh5l6hlGx.png)

- [x] Vérifier la résolution DNS interne

```powershell
nslookup git.local
nslookup dc1-aa.git.local
nslookup git.local 172.16.0.2
```

![image](https://hackmd.io/_uploads/BJEfz6hxze.png)
![image](https://hackmd.io/_uploads/S1uXfp3gMx.png)
![image](https://hackmd.io/_uploads/HJBNGanxGl.png)
![image](https://hackmd.io/_uploads/Hk_rM6neGl.png)
![image](https://hackmd.io/_uploads/B1B8fp2eMx.png)
![image](https://hackmd.io/_uploads/Hkgdz63eMx.png)
![image](https://hackmd.io/_uploads/HkusfTnlzg.png)
![image](https://hackmd.io/_uploads/ry9hzphxze.png)
![image](https://hackmd.io/_uploads/H126Ma2eMe.png)
![image](https://hackmd.io/_uploads/rJdt7p3gGl.png)

- [x] Vérifier que Sophos laisse passer DNS (UDP/TCP 53) et LDAP (TCP 389)

> Le trafic entre VMs sur le même LAN Sophos (172.16.0.x) passe directement via le vSwitch VMware sans traverser le firewall. Pas de règle explicite nécessaire.

---

### Étape 1 — Préparation du serveur SCCM

- [x] Créer la VM avec les ressources définies (§ 2.3)

![image](https://hackmd.io/_uploads/rJOfETnlGx.png)
![image](https://hackmd.io/_uploads/SkjNN6hlzl.png)
![image](https://hackmd.io/_uploads/rJ5UEphxzl.png)
![image](https://hackmd.io/_uploads/HysUz0ngMl.png)
![image](https://hackmd.io/_uploads/SyTU70nefl.png)
![image](https://hackmd.io/_uploads/rkHIEC2lMe.png)
![image](https://hackmd.io/_uploads/HJ8TI02efl.png)
![image](https://hackmd.io/_uploads/SkDJwCngfx.png)
![image](https://hackmd.io/_uploads/B1xwgvAhlfe.png)
![image](https://hackmd.io/_uploads/Bk7iir6lfl.png)
![image](https://hackmd.io/_uploads/rk26jSTxMe.png)
![image](https://hackmd.io/_uploads/S1fy2r6gMe.png)
![image](https://hackmd.io/_uploads/HJP-nBagzg.png)
![image](https://hackmd.io/_uploads/HJ8QhHaxGl.png)
![image](https://hackmd.io/_uploads/HkTPhHTgzx.png)
![image](https://hackmd.io/_uploads/HJOR3BTlzl.png)
![image](https://hackmd.io/_uploads/SJxVaH6xfx.png)
![image](https://hackmd.io/_uploads/Byh8TH6efl.png)
![image](https://hackmd.io/_uploads/Hk-KpS6gfe.png)
![image](https://hackmd.io/_uploads/ByB20r6xGl.png)
![image](https://hackmd.io/_uploads/ByzRCrTeGx.png)
![image](https://hackmd.io/_uploads/Hk4wy8aeMe.png)

- [x] Installer Windows Server 2022 et appliquer toutes les mises à jour

![image](https://hackmd.io/_uploads/B1Gi1U6gGg.png)
![image](https://hackmd.io/_uploads/BJiggIagMg.png)
![image](https://hackmd.io/_uploads/BkhlNIplMl.png)
![image](https://hackmd.io/_uploads/HkdtqLalMg.png)
![image](https://hackmd.io/_uploads/BJhsc8peMe.png)
![image](https://hackmd.io/_uploads/BJKDlvTxMx.png)
![image](https://hackmd.io/_uploads/HJptevTxfx.png)

- [x] Configurer une IP fixe et un nom d'hôte : `SCCM-SRV`

![image](https://hackmd.io/_uploads/BJ-WbvaxGx.png)
![image](https://hackmd.io/_uploads/H1m8-v6eze.png)
![image](https://hackmd.io/_uploads/S1uq-vplGg.png)
![image](https://hackmd.io/_uploads/r1GMGwaezg.png)
![image](https://hackmd.io/_uploads/r1UM7vTeGx.png)
![image](https://hackmd.io/_uploads/ryGB7PTgzl.png)
![image](https://hackmd.io/_uploads/rJ0YmD6xfl.png)
![image](https://hackmd.io/_uploads/rkyjQPTlGl.png)
![image](https://hackmd.io/_uploads/H1B0XPpgfx.png)
![image](https://hackmd.io/_uploads/rJKSEP6xze.png)
![image](https://hackmd.io/_uploads/BJ558RaeMx.png)
![image](https://hackmd.io/_uploads/Syt_LRalfe.png)
![image](https://hackmd.io/_uploads/By8JoC6ezl.png)

- [x] Joindre le domaine Active Directory `git.local`

![image](https://hackmd.io/_uploads/HyzbHvTeMg.png)
![image](https://hackmd.io/_uploads/r17HOC6eMg.png)
![image](https://hackmd.io/_uploads/r1uddCalMx.png)
![image](https://hackmd.io/_uploads/B1-q_Ralfl.png)
![image](https://hackmd.io/_uploads/S17j_A6ezg.png)
![image](https://hackmd.io/_uploads/HJ1h_0aeGe.png)
![image](https://hackmd.io/_uploads/H1nnO06xze.png)
![image](https://hackmd.io/_uploads/H1tDq0pxfl.png)
![image](https://hackmd.io/_uploads/HkResRplMg.png)
![image](https://hackmd.io/_uploads/SkTmiRplGe.png)

- [x] Vérifier la résolution DNS bidirectionnelle entre SCCM et l'AD

![image](https://hackmd.io/_uploads/Skz45Aplzl.png)
![image](https://hackmd.io/_uploads/rkL2nRTgMe.png)
![image](https://hackmd.io/_uploads/r1kR206xfe.png)

---

### Étape 2 — Installation de SQL Server

SQL Server est un prérequis obligatoire. La base de données SCCM y sera hébergée.

- [x] Télécharger et installer [SQL Server 2022](https://go.microsoft.com/fwlink/p/?linkid=2215158) (Evaluation)

![image](https://hackmd.io/_uploads/SyHuyyClfe.png)
![image](https://hackmd.io/_uploads/rkgg_gAezx.png)
![image](https://hackmd.io/_uploads/rywDdgClzl.png)
![image](https://hackmd.io/_uploads/rJlCdgAgGg.png)
![image](https://hackmd.io/_uploads/SJ-BKx0gfx.png)
![image](https://hackmd.io/_uploads/B1ydFxRxMx.png)
![image](https://hackmd.io/_uploads/r1cF1bCgGl.png)
![image](https://hackmd.io/_uploads/ryKXlbClMx.png)
![image](https://hackmd.io/_uploads/rkqHC-AeGl.png)
![image](https://hackmd.io/_uploads/H17PCb0lGx.png)
![image](https://hackmd.io/_uploads/SyTOAbRgfg.png)
![image](https://hackmd.io/_uploads/rkRaAWAlGx.png)
![image](https://hackmd.io/_uploads/rJoyJMClfl.png)
![image](https://hackmd.io/_uploads/HJg_yfCgGg.png)
![image](https://hackmd.io/_uploads/BJG31f0lfl.png)
![image](https://hackmd.io/_uploads/BJ-PlGCgzl.png)

- [x] Installer les rôles : *Database Engine*, *Management Tools*
- [x] Configurer la collation : **`SQL_Latin1_General_CP1_CI_AS`** (requis par SCCM)

![image](https://hackmd.io/_uploads/Sk9svG0eGe.png)
![image](https://hackmd.io/_uploads/Skll_wzAezg.png)
![image](https://hackmd.io/_uploads/H10YPfRgGg.png)
![image](https://hackmd.io/_uploads/rkRPdGAefx.png)
![image](https://hackmd.io/_uploads/B1lPKGAgGx.png)
![image](https://hackmd.io/_uploads/HyaOtG0efl.png)
![image](https://hackmd.io/_uploads/SkeqYGClGl.png)
![image](https://hackmd.io/_uploads/BycZ5fRlzg.png)
![image](https://hackmd.io/_uploads/ryzkTMCgMx.png)

- [x] Activer le protocole TCP/IP dans SQL Server Configuration Manager

![image](https://hackmd.io/_uploads/Sk1_TM0gfx.png)
![image](https://hackmd.io/_uploads/HygjafRefg.png)
![image](https://hackmd.io/_uploads/HyR2pGRefg.png)
![image](https://hackmd.io/_uploads/SJTA6MAgfx.png)
![image](https://hackmd.io/_uploads/HyeYRGAgfl.png)

- [x] Installer [SSMS](https://aka.ms/ssmsfullsetup)

![image](https://hackmd.io/_uploads/H1PUG7Rgzx.png)
![image](https://hackmd.io/_uploads/HJgk4mCxGg.png)
![image](https://hackmd.io/_uploads/ryygV7Refl.png)
![image](https://hackmd.io/_uploads/SkuwEXRxMx.png)
![image](https://hackmd.io/_uploads/H1sErQAlfl.png)
![image](https://hackmd.io/_uploads/ryuuPQRlMg.png)
![image](https://hackmd.io/_uploads/H1OiUg1bzg.png)
![image](https://hackmd.io/_uploads/SJ-L4-1bMl.png)
![image](https://hackmd.io/_uploads/ryiU4byWzl.png)
![image](https://hackmd.io/_uploads/SJ7P4Wkbfl.png)
![image](https://hackmd.io/_uploads/Bk7u4Z1bMl.png)
![image](https://hackmd.io/_uploads/HJ76VZkbfx.png)

- [x] Configurer les logins SQL pour les comptes de service

```sql
-- Ajouter git\Administrateur comme sysadmin SQL
CREATE LOGIN [git\Administrateur] FROM WINDOWS;
ALTER SERVER ROLE sysadmin ADD MEMBER [git\Administrateur];

-- Ajouter svc_sccm comme sysadmin SQL
CREATE LOGIN [git\svc_sccm] FROM WINDOWS;
ALTER SERVER ROLE sysadmin ADD MEMBER [git\svc_sccm];

-- Ajouter svc_sql comme sysadmin SQL
CREATE LOGIN [git\svc_sql] FROM WINDOWS;
ALTER SERVER ROLE sysadmin ADD MEMBER [git\svc_sql];
```

![image](https://hackmd.io/_uploads/Bkk3oe1Wze.png)
![image](https://hackmd.io/_uploads/BJ2Z4Z1-Mg.png)
![image](https://hackmd.io/_uploads/SJllVZ1Zze.png)

- [x] Créer le compte de service `svc_sql` dans l'AD

```powershell
New-ADUser `
  -Name "svc_sql" `
  -SamAccountName "svc_sql" `
  -UserPrincipalName "svc_sql@git.local" `
  -Path "CN=Users,DC=git,DC=local" `
  -AccountPassword (ConvertTo-SecureString "TonMotDePasse123!" -AsPlainText -Force) `
  -PasswordNeverExpires $true `
  -CannotChangePassword $true `
  -Enabled $true

Get-ADUser -Filter {SamAccountName -eq "svc_sql"} | Select Name, Enabled
```

![image](https://hackmd.io/_uploads/B1iqQXRlze.png)
![image](https://hackmd.io/_uploads/H1SCVQClfl.png)

---

### Étape 3 — Prérequis AD et extension du schéma

- [x] Créer le compte de service `svc_sccm` dans l'AD

```powershell
New-ADUser `
  -Name "svc_sccm" `
  -SamAccountName "svc_sccm" `
  -UserPrincipalName "svc_sccm@git.local" `
  -Path "CN=Users,DC=git,DC=local" `
  -AccountPassword (ConvertTo-SecureString "TonMotDePasse123!" -AsPlainText -Force) `
  -PasswordNeverExpires $true `
  -CannotChangePassword $true `
  -Enabled $true

Get-ADUser -Filter {SamAccountName -eq "svc_sccm"} | Select Name, Enabled
```

![image](https://hackmd.io/_uploads/rJwcEmAxMl.png)
![image](https://hackmd.io/_uploads/HJOkSQAlGe.png)

- [x] Ajouter `svc_sccm` comme admin local sur SCCM-SRV

```powershell
Invoke-Command -ComputerName SCCM-SRV -ScriptBlock {
  Add-LocalGroupMember -Group "Administrateurs" -Member "git\svc_sccm"
}
```

![image](https://hackmd.io/_uploads/HkgtBXRefg.png)

- [x] Installer les prérequis Windows sur SCCM-SRV

```powershell
Install-WindowsFeature -Name NET-Framework-Core, NET-Framework-45-Features, RDC, BITS, WAS, Web-Server, Web-Asp-Net, Web-Asp-Net45, Web-Net-Ext, Web-Net-Ext45, Web-Metabase, Web-WMI, Web-Static-Content, Web-Default-Doc, Web-Dir-Browsing, Web-Http-Errors, Web-Http-Logging, Web-Http-Redirect, Web-Filtering, Web-Stat-Compression -IncludeManagementTools
```

![image](https://hackmd.io/_uploads/ByEebmJ-zx.png)

- [x] Créer le container **System Management** dans l'AD et déléguer les droits

```powershell
$root = (Get-ADRootDSE).defaultNamingContext
$container = "CN=System Management,CN=System,$root"
New-ADObject -Name "System Management" -Type Container -Path "CN=System,$root"

$acl = Get-Acl "AD:$container"
$computer = Get-ADComputer "SCCM-SRV"
$sid = [System.Security.Principal.SecurityIdentifier]$computer.SID
$rule = New-Object System.DirectoryServices.ActiveDirectoryAccessRule($sid, "GenericAll", "Allow", [DirectoryServices.ActiveDirectorySecurityInheritance]::All)
$acl.AddAccessRule($rule)
Set-Acl "AD:$container" $acl

Write-Host "Container System Management créé et droits accordés"
```

![image](https://hackmd.io/_uploads/SJIOHQk-Mg.png)
![image](https://hackmd.io/_uploads/BJDcH7yWzg.png)
![image](https://hackmd.io/_uploads/BJiRBXybGl.png)
![image](https://hackmd.io/_uploads/SywxLXJZMx.png)
![image](https://hackmd.io/_uploads/B1-yvQ1WGe.png)

> [!warning]
> L'extension du schéma AD est **irréversible**. Faire un snapshot de la VM AD avant cette étape.

- [x] Étendre le schéma AD via **`extadsch.exe`** (droits *Schema Admin* requis)

```powershell
# Copier extadsch.exe depuis SCCM-SRV vers DC1-AA
New-Item -Path "\\DC1-AA\C$\Temp" -ItemType Directory
Copy-Item "C:\Users\Administrateur.GIT\Downloads\SCCM\SMSSETUP\BIN\X64\extadsch.exe" -Destination "\\DC1-AA\C$\Temp\"

# Exécuter depuis DC1-AA
C:\Temp\extadsch.exe
```

![image](https://hackmd.io/_uploads/S13-Fr1-zg.png)
![image](https://hackmd.io/_uploads/HJ7-tHybGl.png)
![image](https://hackmd.io/_uploads/H1miFHkbMx.png)
![image](https://hackmd.io/_uploads/BkmKPLJbMl.png)
![image](https://hackmd.io/_uploads/rJ40PUJbMg.png)

---

### Étape 4 — Installation de SCCM

- [x] Télécharger **SCCM Current Branch** (Evaluation via Visual Studio Dev Essentials)

![image](https://hackmd.io/_uploads/HJHtGQyWzx.png)
![image](https://hackmd.io/_uploads/BJSamX1-Mx.png)
![image](https://hackmd.io/_uploads/r1eJruQ1bfx.png)
![image](https://hackmd.io/_uploads/BkYXsQJZGg.png)
![image](https://hackmd.io/_uploads/rJQaum1ZMl.png)
![image](https://hackmd.io/_uploads/H18Bh41Zzg.png)
![image](https://hackmd.io/_uploads/H1YZVBJZMe.png)
![image](https://hackmd.io/_uploads/BJwvrB1Zfg.png)

- [x] Lancer le **Prerequisite Checker** et corriger les erreurs

![image](https://hackmd.io/_uploads/S1shJP1-fe.png)
![image](https://hackmd.io/_uploads/rkzfev1WMl.png)
![image](https://hackmd.io/_uploads/HJIt-P1ZMx.png)
![image](https://hackmd.io/_uploads/SkZoZwJZMg.png)
![image](https://hackmd.io/_uploads/H1JouDJWMe.png)
![image](https://hackmd.io/_uploads/SkYo_wJZMx.png)
![image](https://hackmd.io/_uploads/rJBiwvyZGg.png)
![image](https://hackmd.io/_uploads/Sk82wPkZze.png)
![image](https://hackmd.io/_uploads/S1U6PPkZMe.png)
![image](https://hackmd.io/_uploads/BJLRDDyWfl.png)
![image](https://hackmd.io/_uploads/Sk5JdD1bzl.png)
![image](https://hackmd.io/_uploads/H1GguPkbfx.png)
![image](https://hackmd.io/_uploads/rkbTuwJ-zl.png)
![image](https://hackmd.io/_uploads/rJoaOv1Zzg.png)
![image](https://hackmd.io/_uploads/S1MROvyZzx.png)
![image](https://hackmd.io/_uploads/BJZlFP1ZGe.png)

- [x] Résoudre les prérequis bloquants :
  - Compte SQL Server changé de `NT Service\MSSQLSERVER` → `GIT\Administrateur` via SQL Server Configuration Manager
  - SQL Server Agent configuré avec `GIT\Administrateur` et démarré
  - Windows ADK installé (Outils de déploiement + USMT)
  - Windows PE Add-on installé (`adkwinpesetup.exe`)
  - Protocole de communication : **EHTTP** (Enhanced HTTP, sans PKI)

- [x] Choisir le type d'installation : **Primary Site standalone**

![image](https://hackmd.io/_uploads/Skj-LDJWGl.png)
![image](https://hackmd.io/_uploads/H1JBUwy-fg.png)
![image](https://hackmd.io/_uploads/HyVP8D1bfg.png)
![image](https://hackmd.io/_uploads/H1x0LvkbMx.png)
![image](https://hackmd.io/_uploads/ryw8PDyZGx.png)
![image](https://hackmd.io/_uploads/Hk7hiwk-Mx.png)
![image](https://hackmd.io/_uploads/H1o6ivk-Mx.png)
![image](https://hackmd.io/_uploads/B1oehPJZfl.png)
![image](https://hackmd.io/_uploads/H1TZhvJbMl.png)

- [x] Configurer le code et nom du site, le chemin de la base SQL

| Paramètre | Valeur |
|---|---|
| Code de site | `GIT` |
| Nom du site | `Site GIT Lab` |
| FQDN | `SCCM-SRV.git.local` |
| Base de données SQL | `CM_GIT` |
| Dossier fichiers externes | `C:\SCCM-Lab` |
| Protocole | EHTTP |
| Langues | FRA |

![image](https://hackmd.io/_uploads/B1qBaDJWMl.png)
![image](https://hackmd.io/_uploads/By9qpDybfg.png)
![image](https://hackmd.io/_uploads/rJf3TDkWGl.png)
![image](https://hackmd.io/_uploads/BkVJCDybzx.png)
![image](https://hackmd.io/_uploads/HJDWAw1Wze.png)

- [x] Installer les rôles : Site Server, Management Point, Distribution Point

![image](https://hackmd.io/_uploads/ry1BCwk-fg.png)
![image](https://hackmd.io/_uploads/BkmF0wkZze.png)
![image](https://hackmd.io/_uploads/SJqz1uy-ze.png)
![image](https://hackmd.io/_uploads/Sy2mJdk-Ml.png)
![image](https://hackmd.io/_uploads/rywryu1ZGe.png)
![image](https://hackmd.io/_uploads/rJvI1dJWfl.png)
![image](https://hackmd.io/_uploads/Sk2ifuy-Ml.png)
![image](https://hackmd.io/_uploads/HyZTMOJZfg.png)
![image](https://hackmd.io/_uploads/S1zGQ_kWzx.png)
![image](https://hackmd.io/_uploads/rk_XXOkZze.png)
![image](https://hackmd.io/_uploads/H1V_QdyWze.png)
![image](https://hackmd.io/_uploads/SymAmu1ZGg.png)
![image](https://hackmd.io/_uploads/SkEyVOJ-Me.png)
![image](https://hackmd.io/_uploads/HkhQNuyZzg.png)
![image](https://hackmd.io/_uploads/SyFrNuJWGx.png)
![image](https://hackmd.io/_uploads/HJ8LVu1Wfl.png)
![image](https://hackmd.io/_uploads/H1hC4_J-Gx.png)
![image](https://hackmd.io/_uploads/r1MGH_yWMg.png)
![image](https://hackmd.io/_uploads/H1DIB_1WGg.png)
![image](https://hackmd.io/_uploads/B17Drd1Zze.png)
![image](https://hackmd.io/_uploads/ryY0HdJ-Gl.png)
![image](https://hackmd.io/_uploads/SymL8Okbfx.png)
![image](https://hackmd.io/_uploads/rJW68OJWMx.png)
![image](https://hackmd.io/_uploads/S1KWw_ybzg.png)
![image](https://hackmd.io/_uploads/SyZQPOkZMx.png)
![image](https://hackmd.io/_uploads/rJO4POk-Gg.png)
![image](https://hackmd.io/_uploads/BkFBD_kWMg.png)
![image](https://hackmd.io/_uploads/SyEydu1WMg.png)
![image](https://hackmd.io/_uploads/HJv1Xexbzl.png)
![image](https://hackmd.io/_uploads/B1CSsglbGx.png)
![image](https://hackmd.io/_uploads/SkUjsexbGx.png)
![image](https://hackmd.io/_uploads/SyGx2gxZzx.png)
![image](https://hackmd.io/_uploads/By2DB-e-zg.png)
![image](https://hackmd.io/_uploads/SJWlY-eWfx.png)

- [x] Installation terminée avec succès — durée ~38 minutes

![image](https://hackmd.io/_uploads/BJg6slgWze.png)

- [x] Console Configuration Manager opérationnelle
  - Connecté à : **GIT — Site GIT Lab — SCCM-SRV.git.local**
  - Licence : Évaluation (360 jours)

---

### Étape 5 — Configuration post-installation

- [ ] Configurer les **Boundaries** (limites réseau) : ajouter la plage `172.16.0.0/24`
- [ ] Créer un **Boundary Group** et y associer le MP et le DP
- [ ] Activer la découverte AD : *AD System Discovery*, *AD User Discovery*
- [ ] Configurer le **Software Update Point (SUP)** et synchroniser avec Microsoft Update
- [ ] Vérifier que les clients sont visibles dans la console SCCM après découverte

---

### Étape 6 — Enrôlement du client Windows

- [ ] Créer la VM client Windows 10/11 et la joindre au domaine
- [ ] Depuis la console SCCM : *Actions > Client Push Installation* vers la VM cliente
- [ ] Vérifier l'installation de l'agent via `C:\Windows\ccmsetup\ccmsetup.log`
- [ ] Contrôler l'apparition du client : console *Assets and Compliance > Devices > All Systems*
- [ ] Tester un déploiement basique : push d'un logiciel (ex. 7-Zip) vers le client

---

## 4. Sécurité

| Point de contrôle | Action recommandée |
|---|---|
| Comptes de service | Un compte dédié par rôle (SQL, SCCM) — jamais les comptes admin du domaine |
| Firewall Sophos | Règles explicites pour les ports SCCM (voir § 5) |
| Droits minimaux | Principe du moindre privilège sur tous les comptes de service AD |
| Snapshots VMware | Snapshot avant chaque étape majeure (avant extadsch, avant install SCCM) |
| Mots de passe | Forts et distincts pour chaque compte de service |

---

## 5. Ports réseau requis

| Port | Protocole | Usage | Flux |
|---|---|---|---|
| TCP 80 / 443 | HTTP/HTTPS | Communication client ↔ MP/DP | Client → SCCM |
| TCP 8530 / 8531 | HTTP/HTTPS | Windows Update (WSUS/SUP) | Client → SCCM |
| TCP 1433 | SQL | Base de données SCCM | SCCM → SQL (local) |
| TCP/UDP 53 | DNS | Résolution de noms | Toutes VMs → AD |
| TCP 389 / 636 | LDAP / LDAPS | Authentification AD | SCCM → AD |
| TCP 135 / 445 | RPC / SMB | Push client, administration | SCCM → Client |
| TCP 49152–65535 | RPC dynamique | Communication WMI | SCCM ↔ Client |

---

## 6. Logs et dépannage

Utiliser **CMTrace** (inclus dans le répertoire `Tools` de l'ISO SCCM) pour lire les logs facilement.

| Fichier | Emplacement | Contenu |
|---|---|---|
| `ConfigMgrSetup.log` | `C:\` | Installation du site SCCM |
| `ccmsetup.log` | Client : `C:\Windows\ccmsetup\` | Installation de l'agent CCM |
| `ClientIDManagerStartup.log` | Client : `C:\Windows\CCM\Logs\` | Enrôlement et GUID client |
| `WUAHandler.log` | Client : `C:\Windows\CCM\Logs\` | Gestion des mises à jour Windows |
| `PolicyAgent.log` | Client : `C:\Windows\CCM\Logs\` | Réception des politiques SCCM |
| `distmgr.log` | Serveur : `..\Logs\` | Distribution des paquets |

### Problèmes courants

**Client non visible dans la console SCCM**
→ Vérifier `ccmsetup.log` sur le client, la résolution DNS, et les règles de firewall (TCP 445).

**Erreur d'extension du schéma AD**
→ Vérifier que le compte utilisé est bien membre du groupe *Schema Admins* dans l'AD.

**SQL non accessible depuis SCCM**
→ Vérifier que TCP/IP est activé dans SQL Config Manager et que le service SQL Browser tourne.

**Prerequisite Checker bloquant**
→ La majorité des erreurs sont des rôles Windows manquants — les installer via *Server Manager* puis relancer le checker.

---

## 7. Ressources

## 7. Ressources

### 📥 Liens de téléchargement des outils

| Outil | Version utilisée | Lien officiel |
|---|---|---|
| VMware Workstation Pro | 17.x | [Télécharger](https://www.vmware.com/products/workstation-pro.html) |
| Windows Server 2022 | Évaluation 180 jours | [Télécharger](https://www.microsoft.com/fr-fr/evalcenter/evaluate-windows-server-2022) |
| Windows 10/11 Pro | — | [Télécharger via Media Creation Tool](https://www.microsoft.com/fr-fr/software-download/windows11) |
| SQL Server 2022 | Évaluation | [Télécharger](https://go.microsoft.com/fwlink/p/?linkid=2215158) |
| SQL Server Management Studio (SSMS) | Dernière version | [Télécharger](https://aka.ms/ssmsfullsetup) |
| SCCM Current Branch (ConfigMgr) | Évaluation via VS Dev Essentials | [Accès Visual Studio Subscriptions](https://my.visualstudio.com/Downloads) |
| Windows ADK (Assessment & Deployment Kit) | Pour Windows 11 24H2 | [Télécharger](https://go.microsoft.com/fwlink/?linkid=2289980) |
| Windows PE Add-on (WinPE) | Pour Windows 11 24H2 | [Télécharger](https://go.microsoft.com/fwlink/?linkid=2289981) |
| Sophos Firewall (SFOS) | 22.x (Home Use / Lab) | [Télécharger](https://www.sophos.com/fr-fr/products/free-tools/sophos-xg-firewall-home-edition) |
| CMTrace | Inclus dans l'ISO SCCM | `SCCM ISO\SMSSETUP\Tools\CMTrace.exe` |

---

## 8. Suivi d'avancement

| # | Étape | Statut | Date | Remarques |
|---|---|---|---|---|
| 0 | Migration AD → LAN Sophos | Terminé | 2 Juin 2026 | AD migré vers LAN Sophos 172.16.0.x |
| 1 | Préparation VM SCCM | Terminé | 3 Juin 2026 | VM créée, WS2022, IP fixe, joint au domaine |
| 2 | Installation SQL Server | Terminé | 3 Juin 2026 | SQL Server 2022, compte GIT\Administrateur, TCP/IP activé |
| 3 | Prérequis AD et schéma | Terminé | 4 Juin 2026 | Schéma étendu, container System Management créé |
| 4 | Installation SCCM | Terminé | 5 Juin 2026 | Site GIT, EHTTP, MP + DP, ADK + WinPE, console OK |
| 5 | Configuration post-install | À faire | | Boundaries, découverte AD, SUP |
| 6 | Enrôlement client | À faire | | |

> **Légende :** Terminé · À faire · Bloqué

---

*Documentation réalisée dans le cadre du projet lab SCCM — GIT Genève, 2026*