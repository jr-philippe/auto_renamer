# 🧰 Auto-Renamer — Outil d’automatisation de renommage de fichiers

## 🧭 Présentation
**Auto-Renamer** est un outil d’automatisation permettant de renommer rapidement des lots de fichiers selon un modèle défini.  
Il s’adresse aux utilisateurs qui manipulent régulièrement des dossiers volumineux et souhaitent **gagner du temps** tout en **évitant les erreurs manuelles**.

Cet utilitaire peut s’exécuter en ligne de commande ou en arrière-plan, et s’adapte à différents cas d’usage (organisation de médias, projets photo, documentation, etc.).

---

## ⚡ Avantages clés
- 🚀 **Gain de temps** : traitement automatique de centaines de fichiers en quelques secondes.  
- 🧩 **Renommage intelligent** : ajout d’un préfixe, d’un suffixe ou d’un compteur incrémental.  
- 🔁 **Surveillance en tâche de fond** *(optionnel)* : les nouveaux fichiers ajoutés sont renommés automatiquement.  
- 🧼 **Fiabilité** : suppression des erreurs humaines et uniformisation des noms.

---

## 🧠 Aspects techniques
- Programmation en **Python 3**.  
- Utilisation des modules `os`, `pathlib` et `threading`.  
- Gestion d’arguments via `argparse`.  
- Log d’activité pour suivre les fichiers renommés.  
- Structure modulaire facilitant l’ajout de futures fonctionnalités (ex : interface graphique).

---

## ⚙️ Installation
### 1. Prérequis
- Python ≥ 3.10  
- Git installé sur votre machine

### 2. Installation
```bash
git clone https://github.com/<ton-utilisateur>/auto_renamer.git
cd auto_renamer
python main.py --help
