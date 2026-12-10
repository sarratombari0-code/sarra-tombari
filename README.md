# sarra-tombari
# GreenEnergy Blockchain

Traçabilité et certification des Garanties d'Origine d'énergie verte.

Projet réalisé par **Maha Sahraoui** et **Sarra Tombari** (Master IASER).

## Description

Un contrat intelligent Solidity émet des certificats d'énergie renouvelable et empêche le double comptage. Les mesures de production sont contrôlées par des règles physiques et par un modèle d'intelligence artificielle (Isolation Forest). Un tableau de bord Streamlit permet de consulter les certificats, de les vérifier par QR code et de suivre l'historique des événements.

## Technologies

Solidity (Remix), Ganache, MetaMask, Python, Web3.py, Streamlit, Pandas, NumPy, scikit-learn.

## Lancer l'application

1. Démarrer Ganache (http://127.0.0.1:7545).
2. Déployer le contrat `GarantieOrigine.sol` avec Remix.
3. Lancer le tableau de bord :

    python -m streamlit run app.py

## Remarque

Le fichier `config.json` (avec les clés de test) n'est pas publié pour des raisons de sécurité.
