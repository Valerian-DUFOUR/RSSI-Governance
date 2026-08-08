# Playbook — Phishing (hameçonnage)

> Réponse à un e-mail de phishing signalé ou détecté (avec ou sans clic /
> saisie d'identifiants).

## 1. Réception & qualification
- Source : signalement utilisateur (bouton dédié) ou alerte passerelle/EDR.
- Récupérer l'e-mail original (en-têtes complets), l'URL, la pièce jointe.
- Qualifier : phishing générique, spear-phishing, usurpation interne (BEC),
  pièce jointe malveillante, page de collecte d'identifiants.

## 2. Confinement
- **Rechercher et supprimer** le message dans toutes les boîtes (recherche
  centralisée / purge).
- **Bloquer** l'expéditeur, le domaine, l'URL (passerelle mail, proxy, DNS) et
  les hachages de pièces jointes.
- Si des utilisateurs ont **cliqué / saisi leurs identifiants** : forcer le
  **changement de mot de passe** et **révoquer les sessions/jetons**, vérifier
  les règles de transfert et les inscriptions MFA ajoutées.

## 3. Investigation
- Déterminer le nombre de destinataires, de clics, de saisies.
- Sur les postes ayant ouvert une pièce jointe : analyse EDR (processus,
  persistance, connexions C2). Isoler si compromission.
- Vérifier les connexions suspectes des comptes touchés (voyages impossibles,
  IP inhabituelles).

## 4. Éradication & remédiation
- Nettoyer/reconstruire les postes compromis.
- Retirer les règles de messagerie malveillantes, les applications OAuth
  suspectes, les inscriptions MFA frauduleuses.

## 5. Communication & sensibilisation
- Informer les utilisateurs ciblés ; rappel de vigilance.
- En cas de BEC avec impact financier : direction, juridique, banque, plainte.
- CNIL (72 h) si données personnelles compromises.

## 6. Post-incident
- RETEX, mise à jour des règles de détection, campagne de sensibilisation ciblée.

## Checklist express
- [ ] E-mail original & IOC collectés
- [ ] Message purgé de toutes les boîtes
- [ ] Expéditeur/URL/pièces jointes bloqués
- [ ] MDP réinitialisés / sessions révoquées (si clic/saisie)
- [ ] Règles de transfert & OAuth vérifiés
- [ ] Postes analysés/isolés si besoin
- [ ] Notifications (BEC / CNIL) si requis
- [ ] Sensibilisation & RETEX
