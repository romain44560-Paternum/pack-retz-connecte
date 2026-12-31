# Pack Retz Connecté

Des logiciels simples pour Ubuntu, pensés pour les personnes peu à l'aise avec l'informatique, et leurs mises à jour automatiques.

| Logiciel | À quoi il sert |
|---|---|
| **Scanner facile** | Scanner une feuille ou une photo avec un seul gros bouton |
| **Navigateur facile** | Firefox en plus simple : gros boutons, téléchargements rangés à gauche |
| **Mes mots de passe** | Remettre les bons mots de passe dans les navigateurs, sauvegardes et entretien du PC |
| **pack-retz-connecte** | Branche les mises à jour automatiques des trois autres |

## Installation

Elle est faite par Retz Connecté, chez le client. Ensuite, Ubuntu installe tout seul les nouvelles versions des logiciels déjà présents, avec ses mises à jour de sécurité.

## À quoi servent les fichiers

- `*.deb` : les logiciels
- `Packages`, `Packages.gz` : la liste des versions
- `InRelease` : la même liste, signée. Ubuntu refuse tout fichier qui ne correspond pas à la signature.
- `index.html` : la page affichée sur le site

⚠️ Ces fichiers sont fabriqués ensemble : ne pas les modifier ni les renommer à la main.

## Arrêter les mises à jour automatiques

```bash
sudo apt remove pack-retz-connecte
```

Les logiciels restent installés et continuent de marcher.
