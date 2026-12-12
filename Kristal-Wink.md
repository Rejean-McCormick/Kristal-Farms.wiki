# Kristal Wink — cellule autonome de Kristal Farms

**Orientation du projet — 12 octobre 2026.** Concept architectural proposé, non prototype validé ni engagement de construction. Voir aussi [[Kristals Operatoires et Export Hors Ligne]] et [[Gouvernance Collective et Assemblee des Fondateurs]].

## Une cellule qui fonctionne seule

Un **Kristal Wink** est l'unité élémentaire envisagée pour Kristal Farms : une éolienne, du calcul IA interruptible, du stockage durable de Kristals, une petite réserve électrique dimensionnée pour les fonctions indispensables et une interface d'accès local. **Une seule éolienne doit pouvoir former une cellule fonctionnelle**, sans fibre haut débit permanente ni connexion obligatoire à d'autres unités, sous réserve de disposer localement des modèles, données et autorisations nécessaires.

Plusieurs Winks peuvent ensuite échanger des Kristals, partager certains services ou être reliés par des liens électriques et de communication. L'interconnexion est **optionnelle pour la production locale**, pas une condition constitutive du nœud. Cela ne signifie pas qu'une éolienne unique peut assurer à elle seule l'approvisionnement critique d'un village.

## Une intelligence qui suit le vent

Le calcul est une **charge flexible et interruptible**. Il s'adapte à la puissance réellement disponible, aux prévisions et aux limites de sécurité, au lieu de demander au réseau d'alimenter une charge continue.

| Situation | Politique envisagée |
|---|---|
| Vent fort, énergie disponible au-delà des charges prioritaires | Traitement intense et cristallisation de travaux différables |
| Vent intermédiaire | Charge IA limitée selon le budget de puissance mesuré |
| Vent faible | Services minimaux, travaux mis en pause et états conservés |
| Grand froid, incident ou besoin prioritaire du village | Calcul non essentiel réduit ou hiberné; les protections et besoins critiques passent d'abord |

La formule d'orientation est `P_calcul_autorisée <= max(0, P_sûrement_disponible - P_charges_prioritaires - P_réserves_et_marges)`. Ce n'est pas une loi de contrôle prête à déployer : les calculs de réserve, les rampes, l'électronique de puissance et les protections électriques exigent une ingénierie spécifique.

L'**orchestrateur IA ne remplace pas** les relais de protection, les contrôleurs de sûreté et les décisions de délestage indépendant. Un travail doit pouvoir être interrompu, journalisé, sauvegardé et repris sans corrompre le Kristal produit.

## Batteries légères, sans dépendance lourde

La vision minimise la dépendance aux grands parcs de batteries : l'énergie excédentaire est principalement consommée lorsqu'elle existe, et le calcul se met en pause lorsqu'elle disparaît. Une réserve limitée peut soutenir la commande, la protection, les services indispensables et l'arrêt sûr. La taille réelle du stockage, l'autonomie au calme plat et le coût de cycle de vie restent à évaluer. Le faible stockage ne garantit pas une alimentation continue de charges essentielles.

## Équipements dans ou près de la tour

Le calcul, le stockage et éventuellement les batteries pourraient être placés dans un compartiment de la tour **si** la conception du fabricant, les codes et l'analyse de risques le permettent. Une enceinte indépendante au pied ou à proximité de la tour est une alternative crédible pour faciliter maintenance, sécurité incendie, dissipation thermique et accès. Aucune configuration n'est déclarée certifiée.

## Autonomie, distribution et communauté

Un Wink peut rendre disponibles localement des Kristals, des procédures cristallisées et des interfaces vocales, textuelles ou multimodales, en fonctionnement hors ligne quand l'infrastructure locale le permet. Les liaisons entre Winks améliorent la coopération, sans supprimer leur capacité de repli.

Le principe social est : **les besoins vitaux de la communauté passent avant la production informatique**. Les conditions de raccordement et la priorité effective sont définies avec les autorités et détenteurs de droits concernés. La gouvernance locale, l'anti-capture et l'Assemblée des fondateurs font l'objet de règles à formaliser, non d'un pouvoir unilatéral déjà acquis.

## Questions à démontrer avant d'annoncer un modèle viable

- Ressource éolienne saisonnière, givre, pertes, arrêts, facteur de charge, capacité électrique réellement mobilisable.
- Charge informatique utile selon la disponibilité intermittente; coûts des arrêts/reprises; consommation du refroidissement, de l'électronique et de la connectivité.
- Continuité des services essentiels hors calcul; interface avec le village; protection, exploitation et maintenance isolées.
- Logistique, sécurité incendie, compatibilité de l'installation informatique dans la tour, coût complet, propriété et gouvernance.
- Acheteurs, qualité des Kristals, transferts sécurisés, coût par Kristal utilisable et seuil de rentabilité **avant** fibre haut débit.

L'expression « cellule autonome » désigne sa capacité de travailler localement de façon intermittente, **pas** une preuve d'autonomie énergétique intégrale du village ni de rentabilité établie.

## Profil complémentaire du 10 novembre 2026

[[Autonomous Batch Farm]] vise des travaux locaux de plus grande ampleur. Il ne remplace pas le Wink et ne prouve ni l'entraînement distribué entre fermes isolées ni la rentabilité hors fibre.
