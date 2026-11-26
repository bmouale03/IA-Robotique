# Atelier Text-to-3D — Streamlit

Adaptation des modules 6 et 7 du notebook fourni. Aucun entraînement dans l'application.
Le checkpoint contient seulement la projection de sortie ajustée : les poids officiels
Point-E sont nécessaires et téléchargés au premier chargement.

## Installation locale (Python 3.11 recommandé, Git installé)
Décompresser le ZIP, ouvrir un terminal dans PointE_Streamlit.
```bash
python -m venv .venv
```
Windows PowerShell : `.venv\\Scripts\\Activate.ps1`
Linux : `source .venv/bin/activate`

Pour un GPU NVIDIA, installer au préalable PyTorch et torchvision adaptés au pilote
depuis https://pytorch.org/get-started/locally/ .
```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Récupération du checkpoint depuis Colab
Dans la session où le module 5 a été exécuté :
```python
from google.colab import files
files.download("atelier_pointe/point_e_meilleur_ajustement.pt")
```
Copier le fichier dans `models/point_e_meilleur_ajustement.pt`.
Utiliser exclusivement un checkpoint de confiance créé par votre entraînement.

## Démarrage
```bash
python -m streamlit run app.py --server.address 127.0.0.1
```
Ouvrir http://localhost:8501. Choisir un exemple anglais et cliquer sur Générer.

## Serveur GPU
Installer le projet et le checkpoint sur le serveur. Pour un accès distant privé,
conserver l'adresse 127.0.0.1 et utiliser un tunnel SSH :
`ssh -L 8501:127.0.0.1:8501 utilisateur@serveur`.
Pour une exposition publique, prévoir un reverse proxy HTTPS, authentification,
limites de ressources et gestion des sessions. Non inclus.

## Colab
Streamlit exécute un serveur web (pas une API REST personnalisée). Colab ne fournit
pas une URL publique Streamlit permanente. Pour une application autonome, privilégier
un poste local ou un serveur GPU. Le notebook initial reste adapté à l'usage Colab.

## Limites
La reconstruction est exploratoire. STL en mm, GLB et URDF en mètres ; collision
approximative par boîte. L'export URDF ne garantit pas la simulation physique.
Les indicateurs comptent les phases terminées, pas le temps restant.
Les fichiers de validation et le CSV Cap3D ne sont pas nécessaires à l'inférence.
Syntaxe vérifiée ; exécution GPU et installation complète non testées ici.
