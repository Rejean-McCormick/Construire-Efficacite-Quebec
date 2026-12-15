# Chapitre 6 — Les lois comme architecture opérationnelle

Lorsque l'on examine un processus administratif, on découvre fréquemment qu'une partie importante des décisions à prendre est déjà déterminée par des règles. L'organisme doit établir si une condition est satisfaite, vérifier un renseignement, calculer un montant ou diriger une demande vers le service approprié. Dans d'autres situations, la règle confie à une personne une véritable appréciation. Ces deux types de situations ne devraient pas être traités de manière indistincte. La capacité de les reconnaître est une condition de l'efficacité institutionnelle.

## 6.1. La fonction des lois dans l'organisation collective

Une loi exprime une décision collective dans un cadre juridique. Elle définit notamment des droits, des obligations, des pouvoirs et des limites. Dans l'analogie mécanique développée au chapitre 3, certaines de ses dispositions correspondent aux conduits et aux valves qui orientent les activités de l'État. Une condition d'admissibilité, par exemple, distingue les demandes susceptibles de poursuivre un parcours de celles qui doivent être examinées autrement.

Mais l'analogie ne signifie pas que la loi est une simple instruction informatique. Elle résulte d'une histoire, de choix politiques, d'interprétations et de compromis. Elle peut protéger une personne précisément contre la rigidité d'une organisation. Il faut partir de sa finalité et de sa portée juridique, non de la commodité de sa traduction en code.

La société détermine les règles qu'elle souhaite appliquer. Les technologies devraient faciliter leur application cohérente et rendre leurs conséquences observables. Elles ne doivent pas se substituer aux institutions qui possèdent la légitimité de les établir.

## 6.2. La distinction entre lois, règlements, politiques et procédures

Lorsque l'on demande à un employé pourquoi une étape existe, la réponse est parfois qu'il s'agit d'une exigence de la loi. Or, il faut distinguer l'obligation légale de la manière choisie par l'organisation pour s'y conformer. Une loi peut exiger une preuve sans imposer sa présentation sur papier, son transport par le citoyen ou sa saisie à plusieurs endroits. Une procédure peut imposer un détour que ni la loi ni le règlement ne prévoient.

Pour examiner un processus, je propose de rattacher chacune de ses exigences à sa source : disposition législative, règlement, décision de l'autorité compétente, politique interne, contrainte technique ou simple pratique héritée. Le pouvoir de modifier l'exigence dépend de cette origine. Certaines améliorations relèvent du gestionnaire; d'autres nécessitent un changement réglementaire ou législatif.

## 6.3. Les conditions, obligations, autorisations et interdictions

Une règle peut définir un état à vérifier, une opération obligatoire, une action permise ou un comportement interdit. Dans un système administratif, ces différences doivent être explicites. Une autorisation ne doit pas être interprétée comme une obligation et une absence de preuve ne doit pas être automatiquement assimilée à la preuve du contraire.

Prenons un programme fictif dont l'admissibilité exige un domicile dans un territoire déterminé et un revenu inférieur à un seuil. Il faut préciser les notions de domicile et de revenu, la période de référence, les preuves acceptées et l'autorité habilitée à trancher. Le système doit pouvoir distinguer un critère satisfait, un critère non satisfait et un critère dont la satisfaction n'est pas encore établie. Cette troisième situation est souvent à l'origine de démarches inutiles lorsque le système ne sait pas identifier exactement le renseignement manquant.

## 6.4. Les exceptions et les parcours décisionnels

Une exception n'est pas nécessairement une anomalie. Elle peut faire partie du fonctionnement normal prévu par le législateur. Le système doit donc représenter aussi bien le parcours ordinaire que les parcours particuliers. Si une condition n'est pas satisfaite, il doit être possible de déterminer si la règle prévoit un refus, une demande de précision, une autre catégorie d'admissibilité ou une appréciation humaine.

La représentation des parcours permet de découvrir des contradictions et des étapes sans issue. Elle permet également de distinguer les dossiers réellement complexes des dossiers qui paraissent complexes simplement parce que l'organisation ne dispose pas d'un mécanisme explicite pour les traiter.

## 6.5. La représentation structurée des règles

Le texte juridique demeure indispensable à la compréhension et à l'interprétation du droit. Il constitue toutefois une représentation séquentielle, dans laquelle les relations entre conditions, exceptions, définitions et renvois doivent être reconstruites. Une représentation complémentaire pourrait rendre ces relations explicites et permettre leur exploration.

L'OCDE a étudié une démarche apparentée, appelée *Rules as Code*, qui consiste à prévoir une expression exploitable par ordinateur de certaines règles publiques en complément de leur forme linguistique.[^ch06-rules] Cette approche ne signifie pas qu'une conversion automatique de toutes les lois en programmes serait possible ou souhaitable. Elle indique plutôt que la conception et l'expression opérationnelle des règles peuvent être rapprochées.

La représentation que je propose doit conserver les références aux dispositions originales, aux définitions qu'elles utilisent et aux versions applicables. Elle doit aussi pouvoir exprimer qu'une notion nécessite une interprétation. La distinction entre structure sémantique et logique exécutable sera approfondie dans la troisième partie.

## 6.6. L'opérationnalisation des protocoles

Lorsque les conditions, les opérations et les responsabilités sont suffisamment définies, un protocole peut être transformé en mécanisme opérationnel. Il devient alors possible de fournir à la personne responsable la prochaine étape et les informations dont elle a besoin, ou d'exécuter automatiquement une opération autorisée.

Dans un établissement de santé, un résultat de laboratoire pourrait déclencher une notification ou une étape prévue par un protocole clinique validé. Dans un service administratif, la réception d'une preuve pourrait entraîner le calcul d'un droit ou la transmission du dossier à l'autorité compétente. Dans les deux cas, le protocole doit préciser les limites de cette exécution : contre-indications, permissions, informations manquantes et situations nécessitant l'intervention d'un professionnel.

Il serait contre-productif de demander à une intelligence artificielle générative de reconstruire à chaque occasion une procédure déjà établie. Son apport peut se situer dans la compréhension du langage ou l'extraction d'une information, alors que l'exécution de la règle vérifiée relève d'un mécanisme déterministe.

## 6.7. Les opérations déterministes

Considérons à nouveau un programme fictif. Le tableau suivant ne décrit aucune prestation existante; il illustre la manière dont un système peut distinguer les opérations déterminées des cas nécessitant un examen.

| Situation observée | Opération envisagée |
| --- | --- |
| Toutes les conditions sont établies; aucune exception ne s'applique | Calculer le résultat prévu par la règle. |
| Une preuve nécessaire manque | Identifier précisément la preuve et les moyens autorisés de l'obtenir. |
| Deux sources donnent des renseignements contradictoires | Suspendre la détermination concernée et organiser la vérification. |
| Une disposition confie une appréciation à un professionnel | Transmettre le dossier et son contexte à ce professionnel. |
| Les conditions d'une exception sont réunies | Appliquer le parcours prévu pour cette exception. |

Un système déterministe produit le résultat correspondant à ses entrées et aux règles programmées. Cette constance est utile, mais elle ne prouve ni la qualité des données ni la validité de la traduction des règles. Un calcul parfaitement reproductible peut être erroné si son seuil est incorrect ou si sa version de la règle n'est plus applicable.

## 6.8. Les situations nécessitant un jugement humain

La valeur d'une personne ne réside pas dans sa capacité de répéter mécaniquement une opération déjà définie. Elle réside notamment dans sa capacité d'observer, de comprendre un contexte, d'interpréter une situation nouvelle, de faire preuve de discernement et de considérer les conséquences d'une décision. C'est particulièrement important lorsque la santé, les droits ou les conditions de vie d'une autre personne sont en jeu.

Il faut donc organiser les processus pour que les humains puissent consacrer leur attention aux situations dans lesquelles elle est nécessaire. L'objectif n'est pas de supprimer l'intervention humaine, mais d'éviter qu'elle soit consommée inutilement par des opérations répétitives. Un décideur doit disposer d'une réelle possibilité de vérifier et de réviser le résultat produit, et non seulement d'une interface lui demandant de confirmer mécaniquement une recommandation.

## 6.9. La cohérence entre les règles et leur application

La représentation opérationnelle doit être vérifiée par les personnes compétentes pour interpréter les textes. Des scénarios d'essai doivent couvrir les seuils, les dates, les exceptions et les cas où les renseignements sont incomplets. Si un seuil s'applique à partir d'une date précise, les tests doivent comprendre les situations qui se trouvent de part et d'autre de cette limite.

Une même règle ne devrait pas être réécrite séparément par chaque équipe si elle peut être maintenue à partir d'une définition commune, sous la responsabilité de l'autorité compétente. Il demeure toutefois nécessaire de respecter les différences de juridiction et de contexte. Deux organismes peuvent utiliser des termes identiques auxquels leurs lois attribuent des significations différentes.

## 6.10. La traçabilité des décisions

Une décision devrait pouvoir être expliquée à partir de la version de la règle utilisée, des renseignements pertinents et des opérations effectivement réalisées. Il faut distinguer ce qui était connu au moment de la décision de ce qui a été découvert ultérieurement. Une rectification ne doit pas effacer l'histoire du traitement lorsque cette histoire est légalement nécessaire pour comprendre ou contester la décision.

Cette traçabilité ne nécessite pas la conservation indéfinie de toutes les données. Elle nécessite la conservation proportionnée des éléments de preuve pendant la période justifiée, avec des droits d'accès adaptés. Le chapitre 8 traitera du cycle de vie des renseignements.

## 6.11. La supervision humaine des mécanismes automatisés

Dans une usine, lorsqu'un employé remarque une fuite, on ne lui demande pas nécessairement de redessiner la machine. Il intervient dans la limite de ses responsabilités, empêche si possible que la situation s'aggrave et déclenche la prise en charge du problème. Une institution automatisée devrait disposer de mécanismes équivalents.

Il faut permettre à une personne qui observe un résultat anormal de le signaler et, lorsque son autorité le permet, de suspendre ou corriger l'opération. L'enquête qui suit doit établir la nature du problème.

| Nature de l'anomalie | Intervention appropriée |
| --- | --- |
| Donnée erronée | Vérifier et rectifier à la source. |
| Défaut du logiciel | Corriger et tester le mécanisme. |
| Application incorrecte d'une règle | Réexaminer sa formalisation et les décisions touchées. |
| Règles contradictoires ou situation non prévue | Soumettre le problème à l'autorité compétente. |
| Règle correctement appliquée, mais résultat jugé inacceptable | Examiner publiquement ou institutionnellement la pertinence de la règle, puis la modifier selon les procédures démocratiques si nécessaire. |

Cette dernière catégorie est fondamentale. On ne doit pas demander au programmeur de dissimuler une contradiction entre les décisions collectives et les conséquences que la société accepte. Ce sont les humains qui déterminent les règles et qui doivent en assumer l'évolution.

## 6.12. Le respect de l'autorité des textes juridiques

Une version informatique d'une règle ne doit pas acquérir, par le simple fait de son utilisation, une autorité que le législateur ne lui a pas reconnue. Il faut déterminer quelle expression fait juridiquement foi et prévoir les mécanismes de résolution des divergences. Les textes originaux, leurs modifications et leurs interprétations pertinentes doivent demeurer accessibles.

Une réforme pourrait envisager une adoption conjointe de certaines expressions linguistiques et opérationnelles. Elle devrait alors définir leurs statuts respectifs, la procédure de validation, les responsabilités et le traitement des divergences. Rien ne justifie de présumer qu'une architecture technologique possède déjà cette autorité.

## 6.13. Les mécanismes de contestation et de correction

La personne concernée doit pouvoir comprendre la décision, faire rectifier les données inexactes et exercer les recours applicables. Au Québec, l'article 65.2 de la Loi sur l'accès prévoit des obligations particulières lorsqu'un organisme public rend une décision exclusivement au moyen d'un traitement automatisé de renseignements personnels. Parmi elles figurent l'information de la personne et, selon les conditions prévues, la possibilité de présenter ses observations à un membre du personnel habilité à réviser la décision.[^ch06-automatisation]

Ces protections ne constituent pas une permission générale d'automatiser toute décision. La base légale, les conséquences et les risques doivent être examinés séparément. Je recommande que l'État développe, pour les opérations déterminées, des mécanismes explicables et vérifiables, tout en préservant des voies effectives d'examen humain. La cohérence opérationnelle doit servir les droits, et non les remplacer.

[^ch06-rules]: James Mohun et Alex Roberts, *Déchiffrer le code : L'élaboration de règles exécutables par les humains et par les machines*, OCDE, 2020, [DOI 10.1787/027bac0e-fr](https://doi.org/10.1787/027bac0e-fr) (BIB-021; édition française).
[^ch06-automatisation]: Gouvernement du Québec, [Décision fondée exclusivement sur un traitement automatisé](https://www.quebec.ca/gouvernement/travailler-gouvernement/normes-gouvernance-pratiques-internes/protection-des-renseignements-personnels/technologie-et-droit-a-la-protection-des-renseignements-personnels/decision-traitement-automatise); Commission d'accès à l'information, [Utilisation et communication de renseignements personnels](https://www.cai.gouv.qc.ca/protection-renseignements-personnels/information-ministeres-et-organismes-publics/utilisation-communication-de-renseignements-personnels), consultés le 15 décembre 2026.
