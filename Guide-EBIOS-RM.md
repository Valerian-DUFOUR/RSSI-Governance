# Guide EBIOS Risk Manager (EBIOS RM) — Méthode & modèle

> Méthode d'appréciation et de traitement du risque numérique publiée par
> l'**ANSSI**. Ce guide résume la démarche en 5 ateliers ; le classeur
> `EBIOS-RM.xlsx` fournit les tableaux à remplir pour chaque atelier.

## Vue d'ensemble
EBIOS RM combine une approche par **conformité** (socle de sécurité) et par
**scénarios** (menace intentionnelle). Elle se déroule en **5 ateliers**,
itératifs, à mener avec les métiers, la DSI/RSSI et la direction.

| Atelier | Objet | Sorties clés |
|---|---|---|
| **1 — Cadrage & socle de sécurité** | Périmètre, valeurs métier, biens supports, événements redoutés, socle | Événements redoutés (gravité), écarts au socle |
| **2 — Sources de risque** | Qui pourrait attaquer et pour quel objectif | Couples Source de risque / Objectif visé (SR/OV) retenus |
| **3 — Scénarios stratégiques** | Chemins d'attaque via l'écosystème (parties prenantes) | Scénarios stratégiques, cartographie des parties prenantes |
| **4 — Scénarios opérationnels** | Modes opératoires techniques (kill chain) | Scénarios opérationnels, vraisemblance |
| **5 — Traitement du risque** | Décision et mesures | Plan de traitement, risques résiduels |

## Atelier 1 — Cadrage et socle de sécurité
1. Définir le **périmètre** (métier et technique) et les participants.
2. Identifier les **valeurs métier** (processus, informations essentielles).
3. Recenser les **biens supports** (SI, applications, données, personnes, locaux)
   qui portent ces valeurs métier.
4. Déterminer les **événements redoutés** (atteinte à une valeur métier :
   Disponibilité / Intégrité / Confidentialité / Traçabilité) et leur **gravité**
   (échelle 1 à 4).
5. Évaluer le **socle de sécurité** (référentiels : hygiène ANSSI, ISO 27001,
   CIS) et lister les **écarts**.

## Atelier 2 — Sources de risque
Identifier les couples **Source de risque (SR)** / **Objectif visé (OV)** :
- SR : cybercriminel, État, concurrent, hacktiviste, initié malveillant…
- OV : gain financier, espionnage, sabotage, déstabilisation…
Évaluer **motivation, ressources, activité** et retenir les couples les plus
**pertinents**.

## Atelier 3 — Scénarios stratégiques
1. Cartographier l'**écosystème** : parties prenantes (fournisseurs,
   prestataires, clients, partenaires) et leur **niveau de menace** (dépendance,
   pénétration, maturité cyber, confiance).
2. Construire les **scénarios stratégiques** : de la source de risque jusqu'à un
   événement redouté, en passant par les parties prenantes et le SI.
3. Attribuer une **gravité** (héritée de l'événement redouté).

## Atelier 4 — Scénarios opérationnels
Décliner techniquement les scénarios stratégiques en **modes opératoires**
(reconnaissance → intrusion → latéralisation → exfiltration/impact, façon
kill chain / MITRE ATT&CK) et estimer leur **vraisemblance** (1 à 4).

## Atelier 5 — Traitement du risque
1. Positionner les risques (gravité × vraisemblance) et décider :
   **réduire / accepter / transférer / éviter**.
2. Définir les **mesures de sécurité**, responsables, échéances, coûts.
3. Évaluer le **risque résiduel** et le faire **valider par la direction**.
4. Établir le **plan d'amélioration continue** (le processus est itératif).

## Échelles (à adapter)
- **Gravité** : 1 Négligeable · 2 Limitée · 3 Importante · 4 Critique.
- **Vraisemblance** : 1 Minime · 2 Significative · 3 Forte · 4 Quasi-certaine.
- **Niveau de risque** = Gravité × Vraisemblance (ou matrice dédiée).

## Utilisation
Renseignez le classeur `EBIOS-RM.xlsx` atelier par atelier. Les risques retenus
et leur traitement peuvent ensuite alimenter le `Registre-des-Risques.xlsx`.
