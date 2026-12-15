# Neural Aim 🎯

> Détection automatique du score aux fléchettes, en temps réel, sur Raspberry Pi.

> 🔒 **Le code source est privé** (GitLab de l'IUT du Limousin). Ce dépôt présente le projet ;

## Le projet

Compter les points aux fléchettes à la main est lent et source d'erreurs. Neural Aim filme la cible, repère où chaque fléchette s'est plantée et calcule le score automatiquement.

Projet de SAE de BUT 3 Informatique, réalisé en équipe avec **La Poste** (2026 – 2027, en cours).

## Résultats

| Métrique | Valeur |
|---|---|
| Précision de détection | > 96% |

## Choix techniques

- **Un CNN léger plutôt qu'un gros modèle** : le système doit tourner sur un Raspberry Pi, sans GPU ni connexion à un serveur.
- **OpenCV** pour le prétraitement des images de la cible.
- **PyTorch** pour l'entraînement et l'inférence du modèle.
- **Docker** pour avoir le même environnement sur la machine d'entraînement et sur le Pi.
- **GitLab CI** pour automatiser les tests et la construction à chaque push.

## Fonctionnement

```
Caméra ──> Prétraitement (OpenCV) ──> Détection (CNN PyTorch) ──> Calcul du score ──> Affichage
```

## Organisation

- Équipe de 6 étudiants, méthode **Scrum** (sprints de 2 semaines).
- **Mon rôle** : Pipeline OpenCV, mise en place de la CI

## Stack

Python · PyTorch · OpenCV · Docker · GitLab CI · Raspberry Pi · Scrum
