# Secure Git demo

Dépôt de démonstration : commits signés (SSH), détection de secrets (Gitleaks + pre-commit) et nettoyage d'historique (git-filter-repo). Tous les secrets sont fictifs.

## 1. Signature SSH des commits

    ssh-keygen -t ed25519 -C "signing-demo" -f ~/.ssh/id_signing
    git config gpg.format ssh
    git config user.signingkey ~/.ssh/id_signing.pub
    git config commit.gpgsign true
    git config gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
    git commit -m "message"
    git log --show-signature -1

La clé publique est ajoutée sur GitHub (Settings > SSH and GPG keys) avec le type Signing Key.

## 2. Gitleaks et pre-commit

Fichiers : .gitleaks.toml (règle demo-secret) et .pre-commit-config.yaml.

    pip install pre-commit
    pre-commit install

## 3. Blocage d'un faux secret

Écrire dans config.py une ligne API_KEY="DEMO_SECRET_" suivie de 20 caractères alphanumériques, puis :

    git add config.py
    git commit -m "feat: ajout config"

Résultat attendu : gitleaks Failed, commit refusé.

## 4. Fuite dans l'historique

    git commit --no-verify -m "oops: secret commité par erreur"
    git push origin main
    gitleaks git -v --config .gitleaks.toml

## 5. Nettoyage avec git-filter-repo (sur un clone neuf)

    git clone <url> depot-clean && cd depot-clean
    echo '<secret>==>***SECRET-SUPPRIME***' > ../replace.txt
    git filter-repo --replace-text ../replace.txt
    git remote add origin <url>
    git push --force origin main
    gitleaks git -v --config .gitleaks.toml

Effets : hash réécrits, signatures retirées des commits réécrits, collaborateurs à resynchroniser.

## 6. Supprimer n'est pas révoquer

Le secret a été public avant le nettoyage : clones, forks, caches et scans automatiques ont pu le copier. Seule la révocation et la rotation le rendent inutilisable.
