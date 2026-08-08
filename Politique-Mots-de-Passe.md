# Politique de mots de passe — Modèle

> À adapter selon votre contexte et vos obligations. Aligné sur les
> recommandations ANSSI et NIST SP 800-63B.

## Principes
- Privilégier des **phrases de passe** longues plutôt que des mots complexes courts.
- **MFA** obligatoire sur les accès distants, administrateurs et applications sensibles.
- **Gestionnaire de mots de passe** recommandé ; interdiction de réutiliser un
  mot de passe professionnel à titre personnel.

## Règles (comptes standards)
- Longueur **minimale : 12 caractères** (14+ recommandé).
- Complexité : au moins 3 des 4 catégories (majuscule, minuscule, chiffre, spécial).
- Historique : **24** derniers mots de passe conservés.
- Verrouillage : après `<10>` tentatives, pendant `<15>` minutes.
- Expiration : `<pas d'expiration systématique si MFA + détection de compromission>`,
  sinon `<365 j>`. Changement immédiat en cas de suspicion de compromission.

## Règles (comptes à privilèges)
- Longueur **minimale : 16 caractères**, uniques par compte.
- Rotation régulière ; **LAPS** pour les comptes admin locaux ; **PAM** pour les
  comptes à hauts privilèges.
- Interdiction de comptes de service avec mot de passe qui n'expire jamais non maîtrisés.

## Interdits
- Mots de passe par défaut, triviaux ou figurant dans les listes de fuites.
- Stockage en clair (fichiers, scripts, code source, GPP `cpassword`).
- Partage de comptes.

## Contrôle
Vérification via la politique de domaine (GPO / Fine-Grained), audit régulier des
comptes à mot de passe éternel et des comptes à privilèges.
