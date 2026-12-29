# Linux Server Hardening

Automatisation du durcissement de serveurs Ubuntu et Rocky Linux dans un homelab VMware.

## Objectifs

- Réduire la surface d'attaque des serveurs.
- Sécuriser les accès distants.
- Appliquer une configuration reproductible.

## Mesures de sécurité

| Domaine | Mesure |
|---|---|
| SSH | Authentification par clés, connexion root désactivée |
| Pare-feu | UFW (Ubuntu) ou Firewalld (Rocky Linux) |
| Intrusions | Blocage des tentatives répétées avec Fail2ban |

## Architecture

```mermaid
flowchart LR
    A[Ubuntu / Rocky Linux] --> B[Script de durcissement]
    B --> C[SSH]
    B --> D[UFW / Firewalld]
    B --> E[Fail2ban]
```

## Technologies

Linux · Bash · SSH · UFW · Firewalld · Fail2ban · VMware

## Auteur

**Jean Marie Vianney**, DevOps / Administration systèmes Linux