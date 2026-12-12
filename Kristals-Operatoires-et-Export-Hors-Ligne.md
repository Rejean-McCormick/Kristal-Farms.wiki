# Kristals opératoires et export hors ligne

**Orientation proposée — 12 octobre 2026.** Cette page distingue les capacités visées des formats, protocoles et performances qu'il reste à développer et vérifier.

## Produire des Kristals plutôt que seulement louer du calcul

Kristal Farms peut explorer deux modèles commerciaux **complémentaires** :

1. **Cristallisation différable et transportable** : une IA localement hébergée réfléchit, organise et conserve un résultat en Kristal. Le produit peut être expédié sous forme de transfert numérique opportuniste, de parties cristallisées ou de support physique chiffré acheminé par avion ou bateau.
2. **Calcul connecté / serviced pads** : certains clients ont besoin de haut débit, de faibles latences ou de services continus. Le corridor fibre reste alors central et doit être justifié par la charge de travail.

Ainsi, **la fibre haut débit permanente n'est plus une dépendance universelle du lancement**, notamment pour les charges de cristallisation différables. Une connectivité limitée demeure utile pour commande, mises à jour, contrats, sécurité, télémaintenance et synchronisation; elle doit être spécifiée par scénario. Une interruption réseau ne devrait pas effacer les Kristals ni arrêter les calculs autonomes déjà autorisés.

## Évolution des Kristals

Les Kristals présents seront peut-être qualifiés de « primitifs » : leurs patterns d'architecture peuvent se raffiner avec l'expérience. Une IA orchestratrice peut transformer une exploration longue en concepts, axes de lecture, relations, provenance, hypothèses et procédures inspectables. Des processus **stabilisés et validés** peuvent ensuite devenir des **Kristals opératoires**, exécutables rapidement sur du matériel local, tandis que les cas nouveaux reviennent à un orchestrateur général.

L'objectif n'est pas de déclarer chaque production de l'IA vraie ou sûre : il faut distinguer **source, hypothèse, inférence, preuve, statut de validation, limites et autorité d'exécution**. Une procédure opératoire doit préciser ses entrées, sorties, préconditions, versions, vérifications, garde-fous, budget de ressources et conditions d'escalade.

## Les entrées naturelles

Voix (reconnaissance qui respecte langue et accent), texte, photographie et son peuvent mener à une interprétation locale avant la sélection d'un Kristal ou d'un protocole. L'IA doit expliciter l'incertitude de cette interprétation, notamment lorsqu'une image ou un audio admet plusieurs lectures.

L'inférence d'un **état d'âme actuel** à partir du ton vocal n'est qu'une hypothèse contextuelle incertaine, jamais une connaissance directe de la personne. Elle devrait être **facultative, consentie, locale, temporaire, corrigeable, sans profil émotionnel persistant par défaut**, ni usage pour manipuler ou refuser un service. Elle ne doit pas être confondue avec un diagnostic.

## Portabilité et transport

Un transfert de Kristals requiert des identifiants logiques stables, des versions, un manifeste, une vérification d'intégrité/authenticité, une provenance, des contrôles d'accès et une reprise en cas de livraison partielle. Le chiffrement et la gestion des clés doivent protéger les données sensibles. Les sous-parties transportées ne doivent pas être présentées comme un Kristal complet sans preuve de complétude.

Le transport physique ne garantit ni la fraîcheur, ni la livraison immédiate, ni la validité des résultats. La valeur commercialisable et la rentabilité avant fibre exigent des mesures de qualité, de coût de production, de délai de livraison et de demande réelle.

Voir [[Kristal Wink]], [[Fibre as the Export Corridor]], [[Future AI Compute]] et [[Glossary]].

## Extension du 10 novembre 2026

Le profil [[Autonomous Batch Farm]] propose des calculs locaux plus longs, avec données préchargées, réseau interne rapide, checkpoints et livraison différée. L'ADR-0025 est proposé; aucun protocole Kristal v10 opérationnel ni service commercial n'est déclaré.
