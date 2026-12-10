# PFsense-infra
Projet académique de déploiement d'un infrastructure complète 
# Infrastructure réseau sécurisée sur Proxmox

Projet académique (Bachelor Infrastructure & Cybersécurité, IPSSI) : deux sites d'entreprise, Paris et Marseille, reliés par un VPN et protégés par des pare-feu pfSense. Tout tourne sur des machines virtuelles dans **Proxmox**.

> Le code et les fichiers de configuration sont dans un dépôt privé. Cette page présente l'architecture, l'adressage et la politique de filtrage.

## Objectif

Construire un réseau d'entreprise réaliste et le sécuriser à chaque niveau :

- **Disponibilité** : deux pare-feu en haute disponibilité à Paris.
- **Connectivité** : un VPN entre les deux sites et un accès VPN pour les utilisateurs distants.
- **Sécurité** : détection et blocage d'intrusions, filtrage web, blocage d'adresses IP par pays.
- **Exposition maîtrisée** : un serveur web publié depuis une DMZ à Marseille.

## Architecture

![Schéma réseau Paris et Marseille](images/schema-reseau.png)

**Site de Paris**
- Deux pare-feu, **pfSense 1** et **pfSense 2**, en haute disponibilité. Ils se synchronisent par un lien dédié (réseau HA) grâce à **pfsync** : si l'un tombe, l'autre prend le relais sans perdre les connexions en cours.
- Un switch LAN pour les postes, un switch WAN vers l'extérieur.

**Site de Marseille**
- Un pare-feu, **pfSense 3**, avec trois interfaces : LAN (postes), WAN et **DMZ** (serveur web).

**Entre les deux** : un tunnel VPN inter-site passe par le WAN.

## Plan d'adressage

| Élément | Interface | Adresse |
|---|---|---|
| Client Paris | LAN | 10.0.1.5 |
| pfSense 1 | LAN | 10.0.1.253 |
| pfSense 1 | WAN | 192.168.254.10 |
| pfSense 1 | HA | 172.16.10.253 |
| pfSense 2 | LAN | 10.0.1.254 |
| pfSense 2 | WAN | 192.168.254.11 |
| pfSense 2 | HA | 172.16.10.254 |
| pfSense 3 (Marseille) | LAN | 10.0.3.254 |
| pfSense 3 (Marseille) | WAN | 192.168.254.12 |
| Client Marseille | LAN | 10.0.3.9 |
| Serveur web | DMZ | réseau 10.0.4.0 |
| Tunnel VPN | | réseau 192.168.100.0 |

Le réseau WAN commun est 192.168.254.0/24.

## Règles de flux

> ⚠️ **À VÉRIFIER avant de publier** : ces règles sont déduites du schéma et de la description du projet. Compare-les avec tes règles pfSense réelles, corrige les ports, puis supprime ce bloc.

Principe : tout ce qui n'est pas explicitement autorisé est bloqué.

| Source | Destination | Autorisé | Détail |
|---|---|---|---|
| LAN Paris | Internet | Oui | Passe par le filtre web (SquidGuard) et l'IDS/IPS (Suricata) |
| LAN Marseille | Internet | Oui | Mêmes protections |
| LAN Paris | LAN Marseille | Oui | Via le tunnel VPN inter-site |
| LAN Marseille | LAN Paris | Oui | Via le tunnel VPN inter-site |
| LAN Marseille | DMZ | Oui | HTTP et HTTPS vers le serveur web |
| Internet | DMZ | Oui | HTTP et HTTPS vers le serveur web uniquement |
| DMZ | LAN Paris et LAN Marseille | **Non** | Un serveur exposé ne doit pas pouvoir atteindre le réseau interne |
| Internet | LAN Paris et LAN Marseille | **Non** | Aucune connexion entrante vers les postes |
| Pays bloqués | Tous | **Non** | Bloqués par pfBlockerNG |

## Sécurité

| Fonction | Outil | Rôle |
|---|---|---|
| Pare-feu | pfSense | Filtrage des flux entre LAN, WAN, DMZ et tunnel VPN |
| Haute disponibilité | pfsync (réseau HA) | Synchronise les deux pfSense de Paris pour un basculement automatique |
| VPN site-à-site | pfSense | Relie les LAN de Paris et Marseille de façon chiffrée |
| VPN client-à-site | pfSense | Permet à un utilisateur distant d'accéder au réseau |
| IDS/IPS | Suricata | Détecte et bloque les trafics malveillants |
| Filtrage web | SquidGuard | Bloque l'accès à des catégories de sites |
| Blocage géographique | pfBlockerNG | Bloque les adresses IP de certains pays |
| Virtualisation | Proxmox | Héberge toutes les machines virtuelles |

## Limites

Marseille n'a qu'un seul pare-feu : si pfSense 3 tombe, le site est coupé. Une redondance comme celle de Paris serait l'amélioration naturelle.
