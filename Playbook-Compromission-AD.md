# Playbook — Compromission Active Directory

> Réponse à une compromission de l'annuaire (Domain/Enterprise Admin, DCSync,
> Golden Ticket, DCShadow…). Une compromission AD = **reconstruction de la
> confiance**, pas un simple nettoyage.

## 1. Détection
- Indices : nouveaux membres de groupes privilégiés, DCSync depuis un compte
  non-DC, tickets Kerberos anormaux (Golden/Silver), création de comptes admin,
  GPO suspectes (cpassword, scripts), modifications d'ACL (WriteDacl, DCSync).
- Corréler avec le SIEM (4728/4732 ajout admin, 4662 DRSUAPI, 4769/4768).

## 2. Confinement
- Identifier les **comptes et machines compromis** ; isoler les postes concernés.
- Réinitialiser les mots de passe des comptes à privilèges compromis.
- **Réinitialiser le compte `krbtgt` DEUX FOIS** (avec un délai) pour invalider
  les Golden Tickets — impact réplication à anticiper.
- Révoquer les délégations et ACL anormales (DCSync, GenericAll).
- Suspendre les GPO malveillantes.

## 3. Éradication
- Chercher la **persistance** : comptes cachés, SIDHistory, tâches, services,
  WMI, GPO, AdminSDHolder, ACL modifiées, skeleton key.
- Reconstruire les **DC compromis** à partir de médias sains (ne pas tenter de
  désinfecter un DC).
- Corriger le vecteur initial (poste admin compromis, vuln, phishing).

## 4. Restauration & reconstruction de la confiance
- Vérifier l'intégrité de l'annuaire (objets, appartenances, ACL, GPO).
- Reprendre la gestion des comptes à privilèges : **tiering** (Tier 0/1/2),
  postes d'administration dédiés (PAW), MFA, LAPS, PAM.
- Rotation des secrets (comptes de service, DSRM, approbations).

## 5. Notification
- Direction, DFIR, assurance. CNIL (72 h) si données personnelles impactées.
- ANSSI / autorité si applicable (secteur, NIS2).

## 6. Post-incident
- RETEX ; plan de durcissement AD (modèle de tiering, réduction des admins,
  supervision renforcée, PingCastle/PurpleKnight récurrents).

## Checklist express
- [ ] Comptes/machines compromis identifiés
- [ ] MDP comptes à privilèges réinitialisés
- [ ] krbtgt réinitialisé x2
- [ ] Délégations/ACL/GPO malveillantes supprimées
- [ ] Persistance recherchée (SIDHistory, AdminSDHolder…)
- [ ] DC compromis reconstruits
- [ ] Tiering / PAW / MFA / LAPS en place
- [ ] Notifications effectuées
- [ ] RETEX
