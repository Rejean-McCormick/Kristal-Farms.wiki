# Résumé français

**Statut :** résumé public du baseline de travail  
**Base de preuves :** 31 août 2026; **orientations :** 12 octobre et 10 novembre 2026  
**Base canonique :** état du projet, gouvernance internationale, plan de mobilisation, architecture Observatory et méthode de réutilisation minière  
**Limites publiques :** aucun site, aucune mine et aucun locataire ne sont sélectionnés ou engagés; le classement reste désactivé

## Idée centrale

Kristal Farms est une architecture nordique d'accès à de nouvelles ressources renouvelables.

L'idée est de **déplacer une charge informatique flexible vers l'énergie** et d'exporter la valeur produite sous forme de Kristals transportables ou de services connectés, plutôt que de construire automatiquement de longues routes et de longues lignes électriques à haute tension pour transporter l'énergie vers des centres de charge éloignés.

> **nouvelle production → interface communautaire protégée → calcul flexible → Kristals transportables ou services connectés**

Les besoins communautaires et critiques ont priorité sur le calcul interruptible. Les serveurs peuvent être près de la production, près du village/port, ou répartis entre les deux.

## Trois profils complémentaires

- [[Kristal Wink]] : cellule éolienne unique proposée, calcul interruptible, réserve de sûreté à dimensionner.
- [[Autonomous Batch Farm]] : profil proposé le 10 novembre pour entraînement/ajustement local, simulations et gros lots de plusieurs jours ou semaines; réseau GPU interne rapide, supervision satellite facultative et livraison différée.
- Ferme connectée / serviced pads : charges interactives ou synchronisées, télécom qualifiée selon SLA.

Les ADR-0024 et 0025 sont proposés; ni rentabilité avant fibre, ni autonomie critique du village, ni protocole Kristal v10 opérationnel ne sont établis. La gouvernance collective et l’Assemblée des fondateurs demeurent à formaliser, sans remplacer les droits et consentements locaux. Voir [[Kristals Operatoires et Export Hors Ligne]] et [[Gouvernance Collective et Assemblee des Fondateurs]].

## Doctrine physique internationale (ensembles connectés)

Le nouveau workstream international cherche des ensembles où cinq conditions peuvent être démontrées :

1. nouvelle production renouvelable développée pour le site;
2. consommation locale de la puissance par le calcul;
3. accès maritime/portuaire pratique;
4. télécommunications standards à haute capacité avec route, redondance, SLA et réparation à valider;
5. sensibilité écologique relativement faible **à prouver** avec les études et la gouvernance applicables.

Un barrage existant n'est pas la base commerciale du modèle. Une alimentation existante peut éventuellement soutenir le chantier si elle est disponible et autorisée.

## Location internationale responsable

Kristal Farms ne traite pas la confidentialité comme une admission automatique.

La séquence de gouvernance est :

> **admissibilité de la juridiction → diligence de la contrepartie → admissibilité contractuelle → environnement chiffré contrôlé par le locataire**

La diligence porte notamment sur l'identité juridique, la propriété bénéficiaire, le contrôle effectif, les sanctions/contrôles commerciaux, les relations de revente/sous-location et les changements de contrôle.

Les états sont catégoriels : `ELIGIBLE`, `ENHANCED_DUE_DILIGENCE`, `SUSPENDED`, `INELIGIBLE`.

La politique de gouvernance est active, mais la grille juridictionnelle r2 dans les contrats machine-readable reste marquée `PROPOSED_C0_ADOPTION`. Le wiki ne la présente donc pas comme définitivement adoptée.

## Frontière « black box »

Kristal Farms exploite l'infrastructure; le locataire contrôle son calcul privé.

Les opérations normales peuvent voir les éléments nécessaires au service : puissance, refroidissement, sécurité physique, état réseau agrégé, maintenance, facturation et SLA.

Elles ne doivent pas exiger par défaut :

- les clés de déchiffrement du locataire;
- l'accès routinier au trafic applicatif en clair;
- l'inspection des modèles, données, prompts ou sorties;
- une surveillance secrète;
- une porte dérobée permanente.

Les obligations canadiennes, les demandes légales valides et l'accès physique de sécurité restent applicables.

## Portefeuille International 12

Le portefeuille international contient **12 places de planification**, mais `commitments_claimed=false`.

Les organisations nommées dans l'artefact de recherche ne sont pas des locataires annoncés. Elles servent à tester des profils de demande, de puissance, de refroidissement, de fibre, de souveraineté des données et de structure contractuelle.

Le prochain vrai jalon commercial est d'obtenir des échanges de besoins attribuables et, idéalement, plusieurs manifestations d'intérêt non contraignantes de contreparties admissibles.

## Résilience distribuée

Le projet cherche à réduire la concentration sur un seul locataire, pays, transporteur, port ou site.

Cette diversification peut améliorer la continuité commerciale et opérationnelle et attirer davantage d'attention internationale lors d'une perturbation majeure. Elle ne crée toutefois :

- ni alliance militaire;
- ni garantie de défense;
- ni extraterritorialité;
- ni obligation d'intervention d'un gouvernement étranger.

Le terme correct aujourd'hui est **résilience internationale distribuée** ou **portefeuille international recherché**.

## Réutilisation d'infrastructures minières

Kristal Farms étudie trois usages indépendants :

1. infrastructures souterraines/industrielles;
2. friches et actifs de surface;
3. fosses minières comme réservoirs possibles de STEP.

Une mine récente en entretien peut avoir conservé des rampes, postes électriques, pompes, ventilation, communications, camps ou routes. Cela ne signifie pas qu'elle est disponible, sûre ou adaptée au calcul.

Une mine souterraine n'est pas automatiquement un « bunker ». La sécurité, l'occupation, la géotechnique, l'incendie, la ventilation, l'évacuation, le refroidissement et les droits doivent être démontrés.

## STEP / pompage-turbinage

Les anciennes fosses restent admissibles à la recherche de stockage.

Règles essentielles :

- profondeur de mine ≠ hauteur hydraulique;
- volume total de fosse ≠ volume utile cyclable;
- fosse inondée ≠ réservoir exploitable;
- puissance historique ≠ capacité électrique disponible aujourd'hui;
- la STEP déplace l'énergie dans le temps et **ne crée pas de production nette**.

Aucun site de STEP n'est sélectionné.

## Observatory

L'application actuelle expose cinq espaces gouvernés :

1. Northern Atlas — implémenté;
2. Corridors — scaffold;
3. International 12 — implémenté;
4. Economics — scaffold;
5. Evidence — scaffold.

Il ne faut donc pas annoncer cinq produits achevés.

## État des preuves

Le classement reste désactivé (`ranking_allowed=false`). Un point n'est pas un site de barrage; une station hydrométrique n'est pas un ouvrage; un port géré n'est pas une certification de charge lourde; une mine n'est pas une opportunité de projet; un prospect n'est pas un locataire.

Le développement doit se faire par dossiers réels de corridor/site : hydrologie et géométrie officielles, environnement, droits et gouvernance, logistique, fibre, architecture électrique, contreparties, devis et économie de projet.

Voir [[Project State]], [[Responsible International Tenancy]], [[International Mobilization and Distributed Resilience]], [[Mine Infrastructure Reuse]] et [[Mine Pit Pumped Storage]].
