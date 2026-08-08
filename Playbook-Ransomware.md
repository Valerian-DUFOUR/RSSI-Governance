# Playbook — Réponse à un incident Ransomware

> Runbook opérationnel. À adapter à votre organisation. Rôles à préciser :
> RSSI, SOC, DSI/exploitation, communication, direction, DPO, juridique.

## 0. Pré-requis (avant incident)
- Sauvegardes 3-2-1, **hors-ligne/immuables**, restauration testée.
- Contacts d'urgence, astreinte, prestataire de réponse (DFIR), cyber-assurance.
- Capacité d'**isolement réseau** rapide (VLAN quarantaine, coupure).

## 1. Détection & qualification
- Signaux : fichiers chiffrés/renommés, note de rançon, alertes EDR/AV,
  extinction de services, suppression de clichés VSS, pics de CPU/disque.
- Qualifier : périmètre, souche, vecteur initial, propagation.
- **Ouvrir une main courante** horodatée dès la première minute.

## 2. Confinement (priorité absolue)
- **Isoler** les machines touchées (déconnexion réseau, PAS d'extinction brutale
  si possible — préserver la RAM pour l'analyse).
- Couper les liens de propagation : partages, comptes compromis, VPN, RDP.
- Désactiver/renouveler les **comptes à privilèges** suspectés ; réinitialiser
  `krbtgt` (deux fois) si compromission AD.
- Bloquer les IOC (IP/domaines C2, hachages) sur pare-feu, proxy, EDR.

## 3. Éradication
- Identifier et supprimer la persistance (tâches, services, comptes, GPO).
- Reconstruire les systèmes compromis à partir de sources saines (ne pas
  « nettoyer » un DC compromis — reconstruire).
- Corriger le vecteur initial (vuln, phishing, RDP exposé…).

## 4. Restauration
- Restaurer depuis des sauvegardes **vérifiées saines**, par vagues, après
  contrôle d'intégrité et de l'absence de porte dérobée.
- Rétablir les services par ordre de priorité métier (RTO/RPO).
- Surveillance renforcée pendant la reprise.

## 5. Notification & communication
- Direction, cyber-assurance, prestataire DFIR.
- **Ne pas payer** sans décision de la direction, du juridique et des autorités.
- Dépôt de **plainte**. Si données personnelles : notifier la **CNIL sous 72 h**
  (via le DPO) et informer les personnes si risque élevé.
- Selon secteur/NIS2 : notifier l'**ANSSI / autorité compétente**.
- Communication interne/externe maîtrisée (porte-parole unique).

## 6. Post-incident
- Rapport d'incident et **RETEX** ; mesures correctives (durcissement, MFA,
  segmentation, sauvegardes).
- Mise à jour des règles de détection et de ce playbook.

## Checklist express
- [ ] Main courante ouverte
- [ ] Machines isolées (RAM préservée)
- [ ] Comptes à privilèges sécurisés / krbtgt
- [ ] IOC bloqués
- [ ] DFIR + assurance + direction prévenus
- [ ] Sauvegardes saines identifiées
- [ ] CNIL (72 h) / ANSSI si requis
- [ ] Plainte déposée
- [ ] RETEX planifié
