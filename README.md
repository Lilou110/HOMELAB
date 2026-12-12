# Documentation Architecture de mon HomeLAB 

**Propriétaire :** Serigne Falilou Gueye (Étudiant 2ème année Télécommunications & Réseaux - ESP Dakar)  
**Objectif :** Apprentissage pratique de l'administration système, réseau, de la conteneurisation et de la virtualisation.

---

## 1. Infrastructure Matérielle & Stockage

### Matériel Hôte
* **Modèle :** HP EliteDesk 705 G4
* **Processeur :** AMD Ryzen 5 Pro 2600
* **Mémoire RAM :** 32 Go
* **Stockage SSD :** 256 Go (Système d'exploitation principal)
* **Stockage HDD :** 750 Go (Subdivisé en 5 partitions configurées en Physical Volumes LVM)

### Découpage des Volumes Logiques (LVM)
* **LV Nextcloud :** 98 Go
* **LV Immich :** 80 Go
* **Volumes restants :** Disponibles pour la restructuration et les futurs services

---

## 2. Couche Système & Gestionnaires d'Exécution

### Système d'Exploitation Hôte
* **OS :** Ubuntu Server 24.04.5 LTS

### Comptes Utilisateurs
* **`asta` :** Utilisateur principal
* **`podman_manager` :** Compte dédié à la gestion des conteneurs applicatifs Podman

### Moteurs de Conteneurisation & Virtualisation
* **Podman :** Conteneurs applicatifs (ex. Immich, Prometheus, Grafana)
* **Incus :** Conteneurs système (ex. Nextcloud, CoreDNS, Nginx, Kea DHCP)
* **Libvirtd (KVM / QEMU) :** Virtualisation (2 machines virtuelles autonomes)

---

## 3. Architecture Réseau & Accès Distant

```
[ Internet / Extérieur ]
       │
   Cloudflare Tunnel (cloudflared) + DNS Digitalplat
       │
   [ Bridge Réseau : Mainbridge ]
       ├── Carte Ethernet Physique (LAN)
       ├── Conteneurs Système (Incus)
       └── 2 Machines Virtuelles (KVM)
       │
   [ Réseau Mesh Privé ]
       └── Tailscale (Accès sécurisé à distance & Split DNS)
```

### Réseau Physique & Bridge
* **`Mainbridge` :** Bridge réseau relié à la carte Ethernet locale. Il interconnecte les conteneurs Incus et les 2 machines virtuelles avec le réseau local.

### Sécurité & Exposition
* **Accès Public :** Nextcloud publié via Cloudflare Tunnel (`cloudflared`) et nom de domaine Digitalplat.
* **Projet d'évolution :** Retrait d'Immich de l'exposition publique (migration vers un accès privé via Tailscale).
* **Accès Privé Distant :** Tailscale pour l'interconnexion sécurisée de tous les nœuds.

---

## 4. État des Services (Cartographie)

| Service | Mode de Déploiement | Conteneur / VM | Composants / Stockage | Statut Actuel |
| :--- | :--- | :--- | :--- | :--- |
| **Nextcloud** | Conteneur Système (Incus) | `ubuntu-24.04` | Apache2 + MariaDB (LV LVM 98 Go) | **Actif (Public)** |
| **Immich** | Conteneur Applicatif (Podman) | Gestion `podman_manager` | Stockage photos (LV LVM 80 Go) | **Actif (Public, migration privée prévue)** |
| **CoreDNS** | Conteneur Système (Incus) | `serv-rx` | Split DNS (Tailscale / LAN) | **En attente de config (Attente onduleur)** |
| **Kea DHCP** | Conteneur Système (Incus) | `serv-rx` | Serveur DHCP du réseau local | **En attente de config** |
| **Nginx** | Conteneur Système (Incus) | `reverse-proxy` | Reverse Proxy Tailscale / Cloudflare | **En attente de config (Apprentissage pas à pas)** |
| **Prometheus & Grafana** | Conteneurs Applicatifs (Podman) | Multi-conteneurs | Supervision & métriques | **En attente de config** |

---

## 5. Prochaines Étapes de Restructuration

1. **Sécurisation Immich :** Désactiver le tunnel public Cloudflare pour Immich et restreindre l'accès à Tailscale.
2. **Reverse Proxy Nginx :** Configurer les blocs virtuels Nginx étape par étape sur le conteneur `reverse-proxy`.
3. **Réseau & DNS (`serv-rx`) :** Finaliser la configuration de CoreDNS et Kea DHCP pour le reseau local dès la mise en place d'un onduleur pour assurer un fonctionnement 24/7.
4. **Supervision :** Configurer les exporters Prometheus pour remonter les métriques vers Grafana.
