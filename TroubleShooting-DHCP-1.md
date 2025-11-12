
# 📘 Rapport Troubleshooting – DHCP 1
**Nom :** Daniel Guimaraes  
**Date :** 12 novembre 2025  
**Cours :** Administration système – Troubleshooting DHCP  
**Exercice choisi :** DHCP 1 – Problème d’accès Internet chez WoodyToys  

---

## 🔎 1. Symptômes observés
Depuis quelques jours, les employés de WoodyToys ne peuvent plus accéder à Internet.  
Sur les postes clients :
- Une adresse IP est bien attribuée par le DHCP (`192.168.0.12`).
- La passerelle par défaut est correcte (`192.168.0.254`).
- Le fichier `/etc/resolv.conf` indique :
  ```
  nameserver 192.168.0.1
  ```
- Le ping vers une adresse IP (ex. `8.8.8.8`) fonctionne.
- Le ping vers un nom de domaine échoue :
  ```
  ping www.google.com → temporary failure in name resolution
  ```

➡️ **Première conclusion :** le problème vient du **DNS**, pas du routage ni du DHCP de base.

---

## 💡 2. Hypothèses envisagées
1. Le serveur DHCP envoie un **mauvais DNS** dans sa configuration.  
2. Le serveur DNS (resolver) n’est **pas opérationnel** ou mal configuré.  
3. Les deux problèmes peuvent se combiner (ce qui est fréquent après une mauvaise intervention).

---

## 🧪 3. Tests et vérifications

### 3.1. Vérification côté client
```bash
cat /etc/resolv.conf
```
➡️ Résultat :
```
domain woodytoys.lab
search woodytoys.lab
nameserver 192.168.0.1
```
Le DNS reçu (192.168.0.1) ne correspond à **aucun serveur DNS actif** sur le réseau.

### 3.2. Vérification côté DHCP
Sur le serveur DHCP :
```bash
cd /etc/dhcp/
dhcpd -d
```
➡️ Les clients reçoivent bien leurs baux, mais la configuration envoyée contient :
```bash
option domain-name-servers 192.168.0.1;
```
❌ Mauvais DNS — il aurait dû être `192.168.0.2`.

---

## 🧭 4. Diagnostic final
Deux erreurs sont présentes :
1. **Erreur dans le DHCP :**
   - Le serveur DHCP envoie le DNS `192.168.0.1` (ip du serveur dhcp).
2. **Erreur sur le serveur DNS (resolver) :**
   - Le répertoire `/etc/named/` ne contient **aucun fichier `named` ni fichier de zone valide**.
   - Le service `bind` ne peut donc pas démarrer correctement :
     ```bash
     named -g
     ```
     → renvoie une erreur, aucun service DNS actif.

---

## 🔧 5. Correctifs apportés

### 5.1. Correction de la configuration DHCP
Fichier : `/etc/dhcp/dhcpd.conf`
```diff
- option domain-name-servers 192.168.0.1;
+ option domain-name-servers 192.168.0.2;
```

### 5.2. Réparation du serveur DNS
Sur la machine “resolver” :
- Création du répertoire et du fichier de configuration :
  ```bash
  mkdir -p /etc/named/
  cp /etc/bind/named.conf /etc/named/named.conf
  ```

- Démarrage du service :
  ```bash
  named -g
  ```

- Vérification :
  ```bash
  netstat -tulpn | grep :53
  ```
  → le DNS écoute bien sur le port 53.

---

## 🧰 6. Tests après correction

### Sur le client :
```bash
dhclient -v
cat /etc/resolv.conf
```
➡️ maintenant :
```
nameserver 192.168.0.2
```

### Test de connectivité :
```bash
ping 8.8.8.8 → OK
ping www.google.com → OK
```

✅ Internet et la résolution DNS fonctionnent à nouveau.

---

## ✅ 7. Résultat final
- Le **DHCP** a été corrigé pour envoyer le bon DNS (`192.168.0.2`).  
- Le **serveur DNS** a été remis en état (fichier `named` créé et service relancé).  
- Tous les postes clients peuvent de nouveau **naviguer sur Internet**.

---

## 🧾 8. Résumé des actions réalisées
| Étape | Action | Commandes principales | Fichier concerné |
|:------|:--------|:----------------------|:-----------------|
| 1 | Observation du problème DHCP/DNS | `ip a`, `cat /etc/resolv.conf`, `ping 8.8.8.8`, `ping www.google.com` | `/etc/resolv.conf` |
| 2 | Diagnostic DHCP | `dhcpd -d`, `nano /etc/dhcp/dhcpd.conf` | `/etc/dhcp/dhcpd.conf` |
| 3 | Correction du DNS envoyé | `option domain-name-servers 192.168.0.2;` | `/etc/dhcp/dhcpd.conf` |
| 4 | Vérification du DNS serveur | `named -g`, `netstat -tulpn | grep :53` | `/etc/named/named.conf` |
| 5 | Relance des services | `systemctl restart bind9` | — |
| 6 | Tests finaux | `ping 8.8.8.8`, `ping www.google.com` | — |

---

