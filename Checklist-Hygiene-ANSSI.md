# Checklist d'hygiène informatique (inspirée du guide ANSSI)

> Auto-évaluation synthétique inspirée du *Guide d'hygiène informatique* de
> l'ANSSI. Cochez l'état et suivez les écarts dans `Matrice-Conformite.xlsx`.

## Sensibiliser et former
- [ ] Charte informatique diffusée et acceptée
- [ ] Sensibilisation régulière + phishing simulé
- [ ] Procédures pour les administrateurs

## Connaître le SI
- [ ] Inventaire des actifs (matériels, logiciels, données) tenu à jour
- [ ] Cartographie réseau et des flux
- [ ] Comptes à privilèges recensés

## Authentification & accès
- [ ] Comptes nominatifs, moindre privilège
- [ ] Politique de mots de passe robuste + MFA (accès sensibles/distants)
- [ ] Revue périodique des droits ; désactivation des départs
- [ ] Comptes admin locaux gérés (LAPS)

## Postes & serveurs
- [ ] Durcissement (référentiel CIS/ANSSI)
- [ ] Correctifs appliqués sous SLA
- [ ] Antivirus/EDR déployé et à jour
- [ ] Chiffrement des disques (BitLocker)
- [ ] Désactivation des protocoles obsolètes (SMBv1, LLMNR…)

## Réseau
- [ ] Segmentation / cloisonnement
- [ ] Pare-feu et filtrage des flux
- [ ] Accès distants sécurisés (VPN + MFA)
- [ ] Wi-Fi maîtrisé (invités séparés)

## Administration
- [ ] Postes d'administration dédiés (PAW)
- [ ] Modèle de tiering AD (Tier 0/1/2)
- [ ] Journalisation des actions d'admin

## Supervision & journalisation
- [ ] Journaux centralisés (SIEM)
- [ ] Politique d'audit activée (création de processus, connexions…)
- [ ] Détection et alerting en place (règles testées)

## Sauvegardes & continuité
- [ ] Sauvegardes 3-2-1, hors-ligne/immuables
- [ ] Restauration testée régulièrement
- [ ] PCA/PRA documentés et testés (RTO/RPO)

## Réponse à incident
- [ ] Procédure et contacts d'urgence
- [ ] Playbooks (ransomware, AD, phishing)
- [ ] Exercices de crise

## Conformité
- [ ] Registre des risques tenu à jour
- [ ] Conformité RGPD (registre des traitements)
- [ ] Obligations NIS2 / sectorielles identifiées
