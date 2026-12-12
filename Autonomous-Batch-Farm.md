# Autonomous Batch Farm — calcul local et livraison différée

**Date :** 2026-11-10

**Classe : C1, architecture proposée seulement.** Aucune infrastructure installée, offre commerciale, rentabilité ou liaison satellite n'est certifiée par ce dossier.

**Références :** orientation C4O du 10 novembre 2026, ADR-0024 et ADR-0025 (proposé).

## Thèse

Une ferme nordique peut convertir de l'énergie locale en **travail de calcul utile** sans transmettre immédiatement tous les octets produits. Un corpus et un environnement de calcul sont préparés et importés, un cluster exécute une tâche de plusieurs jours ou semaines, puis résultats et preuves sont livrés lorsque le contrat le permet.

> **L'énergie doit être disponible là où le calcul est exécuté; l'information doit être livrée selon le délai exigé par son usage.**

Le gain économique n'est pas présumé : l'énergie, les GPU, les checkpoints, les disques, la sécurité, les livraisons physiques et l'entretien doivent tous être comptés.

## Trois offres à ne pas confondre

| Profil | Charge | Connectivité externe | Qualification nécessaire |
|---|---|---|---|
| **Kristal Wink** | Petite cellule de calcul interruptible, production de Kristals | Opportuniste ou médias protégés | Courbe d'énergie, pause/reprise, coût par Kristal |
| **Autonomous Batch Farm** | Entraînement/ajustement local, simulations, gros lots de Kristals | Satellite facultatif pour contrôle; transfert différé des masses de données | Dépendances hors ligne, fabric GPU interne, checkpoints et logistique |
| **Connected Farm / serviced pads** | Calcul interactif et tâches exigeant synchronisation/flux continus | Fibre ou autre service qualifié selon SLA | Capacité, redondance, latence et contrats télécom |

Le réseau **interne** entre GPU et stockage peut nécessiter un très haut débit même lorsque l'accès Internet est absent. Un entraînement réparti entre **plusieurs** fermes isolées avec synchronisations fréquentes n'est pas couvert par ce profil. Le « résultat final » d'un entraînement peut inclure poids, états d'optimiseur, checkpoints, journaux d'évaluation et preuves de reproductibilité : son volume doit être mesuré.

## Cycle candidat d'un travail autonome

1. **Admettre** la tâche : partenaire admissible, autorisation des données/modèles, résidence et contrôle d'exportation, temps de livraison maximal, précision attendue, énergie et interruptions acceptables. Les sources non autorisées ne doivent pas être copiées.
2. **Préparer** un paquet signé, versionné et chiffré : identifiant, inventaire d'entrées, volumes, empreintes cryptographiques, logiciels/modèles, contraintes de licence, budget de calcul, points de reprise, critères de sortie et destinataires autorisés. C'est une **spécification candidate**, pas un nouveau protocole Kristal v10 en production.
3. **Recevoir** les données par réseau ou supports physiquement protégés. Contrôler identité, intégrité, complétude et risques d'introduction avant connexion aux systèmes privés.
4. **Exécuter localement** avec cluster GPU, stockage durable, réseau de calcul interne rapide et checkpoints atomiques, sans dépendre d'un serveur de licence/API extérieur non prévu. Les journaux applicatifs privés demeurent sous contrôle du locataire.
5. **Adapter la charge à l'énergie réelle** : charges communautaires critiques d'abord; protections électriques et thermiques indépendantes de l'IA; réduction, checkpoint puis arrêt sûr si l'énergie ou le refroidissement devient insuffisant. L'arrêt d'Internet ne doit pas désactiver les dispositifs de sécurité.
6. **Superviser facultativement** par satellite ou liaison opportuniste (alertes, ordres authentifiés, petits résultats). Vérifier couverture, latence, bande passante, coût, réglementation et cybersécurité pour chaque site; n'inférer ni passage journalier ni disponibilité continue.
7. **Exporter les résultats** avec manifeste, hashes, signatures, chiffrement, contrôle des destinataires et inventaire des fragments. Transport par avion, bateau, route ou liaison numérique selon saison et preuves logistiques. Documenter chaîne de possession, assurance, perte, détérioration, duplication, révocation/rotation des clefs, destruction/retour et livraison partielle.
8. **Réconcilier et accepter** : le destinataire vérifie l'intégrité et la qualité; la facturation suit des travaux acceptés. Les données privées d'entraînement ne deviennent pas automatiquement des Kristals publiables ou des biens communs.

## Plans de communication distincts

- **Données internes** : GPU↔GPU, stockage et contrôle local à haute vitesse; protections et redondance propres à la tâche.
- **Contrôle externe léger** : télémétrie physique et messages de supervision minimaux, authentifiés/chiffrés et non nécessaires à la sûreté immédiate.
- **Export différé** : supports chiffrés et liaisons opportunistes; comparer des octets **reçus et vérifiés** sur le **délai logistique complet**, et non le débit instantané d'un disque.
- **Urgence** : commande locale autonome; la sûreté et la priorité communautaire ne dépendent ni d'un satellite ni d'un agent génératif.

La réduction de fibre ne supprime pas le transport des transformateurs, serveurs, pièces, personnes ni les interventions d'urgence. Un site « sans port » doit quand même démontrer une logistique terrestre/aérienne/maritime suffisante. Les droits territoriaux et consentements restent indispensables.

## Frontière black-box, conformité et gouvernance

L'opérateur fournit alimentation, refroidissement, sécurité physique, interfaces et télémétrie minimale; le locataire conserve ses modèles, données, systèmes et clefs. Les contrats doivent attribuer la responsabilité des supports, de la chaîne de possession, des incidents, des pertes et de la propriété des sorties. Respecter les règles de contreparties existantes, la confidentialité, les licences des corpus, la résidence des données et les lois de transfert/exportation. Aucune inspection routinière des données privées n'est introduite.

## Évaluation économique à périmètre égal

Comparer trois variantes pour **la même tâche, avec la même qualité acceptée** : (A) fibre continue, (B) satellite/hybride, (C) livraison physique. Inclure énergie *réellement disponible*, production et alimentation/refroidissement, GPU-heures utilisées, coûts d'immobilisation, stockage et copies, ralentissements/recalculs, télécom, transports saisonniers, main-d'œuvre, entretien, assurances, sécurité, conformité, capital et valeur du délai de livraison.

Mesurer **coût et kWh par travail accepté**, taux de succès et de récupération des checkpoints, GPU-heures effectives, octets livrés/vérifiés, délai p50/p95, incidents et coût par livraison. Un support de 100 To livré une semaine plus tard ne fournit pas une réponse interactive.

## Portes de validation proposées

- **P0 — Admissibilité :** acheteur et données admissibles, droits et dépendances documentés, demande réelle et délai contractuel.
- **P1 — Exécution :** tâche de plusieurs jours totalement autonome, avec interruption d'énergie/lien simulée et reprise contrôlée sans corruption.
- **P2 — Transport :** échange physique chiffré aller-retour, livraison partielle ou support perdu simulé, signatures et vérification complète.
- **P3 — Économie :** comparatif chiffré fibre/satellite/médias avec devis ou mesures réelles, sensibilité aux saisons et coûts complets.
- **P4 — Autorisations :** dossier spécifique de puissance, refroidissement, sécurité, logistique, environnement, droits communautaires et contrat avant exploitation.

**État de preuve :** architecture en étude, pas un service déployé. Pour opérationnaliser les interfaces Kristal, examiner les contrats v10 et exécuter des tests de compatibilité avant toute déclaration de conformité.

Sources canoniques dans `kristal-farms` : `docs/10-core/AUTONOMOUS_BATCH_COMPUTE_FR.md`, `docs/10-core/AUTONOMOUS_BATCH_COMPUTE_EN.md`, `docs/adr/0025-autonomous-batch-compute-and-delayed-transport.md` (proposé).

Voir [[Kristal Wink]], [[Kristals Operatoires et Export Hors Ligne]], [[Fibre as the Export Corridor]], [[Secure Compute and Black Box Tenancy]] et [[Risks and Go No Go Gates]].
