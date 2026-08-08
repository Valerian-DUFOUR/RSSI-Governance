# Politique de Sécurité du Système d'Information (PSSI) — Modèle

> Document de référence à adapter, faire valider par la direction, puis diffuser.
> Version : 0.1 — Propriétaire : RSSI — Revue : annuelle.

## 1. Objet et périmètre
La présente politique définit les règles de sécurité applicables au SI de
`<Organisation>` : systèmes, réseaux, applications, données et utilisateurs
(salariés, prestataires, tiers). Elle s'applique à `<périmètre : sites,
filiales, cloud>`.

## 2. Engagement de la direction
La direction s'engage à fournir les ressources nécessaires, à soutenir le RSSI
et à faire respecter cette politique. La sécurité est l'affaire de tous.

## 3. Organisation et rôles
- **RSSI** : pilote la sécurité, la gestion des risques et la conformité.
- **Propriétaires d'actifs** : responsables de la classification et des accès.
- **DSI / exploitation** : mise en œuvre technique.
- **DPO** : conformité RGPD.
- **Utilisateurs** : respect de la charte et signalement des incidents.

## 4. Gestion des risques
Une analyse de risques (méthode `<EBIOS RM / ISO 27005>`) est menée et revue au
moins annuellement. Les risques sont consignés dans le **registre des risques**
et traités selon leur niveau (réduire / accepter / transférer / éviter).

## 5. Principes de sécurité
- **Classification** des données (Public / Interne / Confidentiel / Secret).
- **Moindre privilège** et séparation des tâches.
- **Défense en profondeur** et cloisonnement réseau.
- **Chiffrement** des données sensibles au repos et en transit.
- **Journalisation** et supervision (SIEM) des événements de sécurité.
- **Sauvegardes** régulières, testées et hors-ligne (règle 3-2-1).

## 6. Contrôle d'accès et identités
Comptes nominatifs, MFA sur les accès sensibles et distants, revue périodique
des droits, gestion des comptes à privilèges (LAPS, PAM), désactivation à la
sortie des collaborateurs.

## 7. Sécurité des postes et serveurs
Durcissement (référentiel CIS/ANSSI), correctifs sous SLA, antivirus/EDR,
chiffrement des disques, interdiction des logiciels non autorisés.

## 8. Gestion des incidents
Tout incident est signalé sans délai au `<SOC / RSSI>`. La réponse suit les
**playbooks** dédiés. Les incidents majeurs font l'objet d'un retour d'expérience.

## 9. Continuité d'activité
Plans de continuité (PCA) et de reprise (PRA) documentés et testés ; objectifs
RTO/RPO définis par service.

## 10. Conformité
Respect des obligations légales et réglementaires (RGPD, NIS2, sectorielles) et
des référentiels (ISO 27001, ANSSI). Audits internes et externes périodiques.

## 11. Sensibilisation
Programme de sensibilisation annuel et campagnes de phishing simulé.

## 12. Sanctions
Le non-respect de la politique peut entraîner des sanctions disciplinaires et,
le cas échéant, des poursuites.

## 13. Révision
Revue au moins annuelle et après tout changement majeur ou incident significatif.
