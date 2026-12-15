# Référentiel des pertes d’efficacité

Nomenclature initiale : 61 catégories. Les mécanismes et indicateurs sont des pistes de diagnostic, non des preuves de pertes mesurées. Une même situation peut relever de plusieurs catégories; éviter le double comptage.

| ID | Perte | Entrées INV | Mécanisme correctif envisagé | Indicateur |
|---|---|---|---|---|
| PER-001 | Attente passive et injustifiée | 19,49,64 | Mesurer temps sans activité utile; coordonner capacité et parcours | Heures d’attente et taux de service |
| PER-002 | Répétition de messages | 19 | Supprimer annonces sans valeur proportionnée et annoncer disponibilité immédiatement | Secondes répétées × appels |
| PER-003 | Authentification redondante | 20 | Réutiliser authentification autorisée, renforcer selon risque | Temps par transfert, incidents |
| PER-004 | Collecte répétitive de données | 21-22,25 | Collecte unique et réutilisation autorisée | Saisies/dossier |
| PER-005 | Collecte d’informations inutiles | 18,23 | Justifier finalité et précision, supprimer données inutiles | Champs sans usage établi |
| PER-006 | Transcription manuelle évitable | 22-26 | Saisir/valider à source, échanges structurés | Transcriptions et erreurs |
| PER-007 | Intermédiation administrative inutile | 17,22,27 | Décomposer fonctions, supprimer détour sans protection | Étapes, coût et garanties |
| PER-008 | Absence de standardisation | 23-24 | Schémas, unités et validation communs | Formats, corrections, temps traitement |
| PER-009 | Complexité artificielle | 5,11-14 | Consolider procédures et règles | Étapes et exceptions évitables |
| PER-010 | Accumulation législative incohérente | 12-14 | Harmoniser lois sans supprimer protections | Contradictions et coûts de conformité |
| PER-011 | Accumulation réglementaire incohérente | 12-14 | Réexaminer règlements et obligations | Redondances réglementaires |
| PER-012 | Conservation injustifiée de données | 34 | Politique de conservation par finalité | Volume conservé sans motif |
| PER-013 | Migration inutile de données | 34 | Actif/archives/anonymisation/destruction légale | Volume et coût migration |
| PER-014 | Incertitude administrative prolongée | 28 | Critères, seuils et délais prévisibles | Temps sans échéance ni décision |
| PER-015 | Mauvaise circulation de l’information | 22,30-33 | Flux directs et responsabilité | Retards de transmission |
| PER-016 | Saturation informationnelle | 30,74 | Filtrer contexte pertinent | Temps recherche et volume à traiter |
| PER-017 | Information critique non traitée | 30 | Dossier persistant, gravité, escalade | Alertes ouvertes hors délai |
| PER-018 | Contexte décisionnel incomplet | 32 | Livrer automatiquement contexte | Temps reconstruction contexte |
| PER-019 | Dépendance excessive à la mémoire humaine | 31 | Journal et mémoire institutionnelle | Décisions documentées |
| PER-020 | Perte de mémoire institutionnelle | 31,96 | Capitalisation, accès et versionnement | Pertes lors départs |
| PER-021 | Reconstruction de connaissances existantes | 95-96 | Réutilisation études et manuels | Travaux déjà réalisés refaits |
| PER-022 | Perte des résultats produits par l’IA | 89-91 | Cristalliser et valider | Part outputs utiles conservés |
| PER-023 | Génération informatique répétitive | 89-97 | Exploiter contenu stable sans régénérer | Calculs répétitifs évités |
| PER-024 | Perte des innovations individuelles | 56-58,73 | Publication et attribution | Contributions conservées |
| PER-025 | Faible diffusion des connaissances | 57-59 | Évaluation et diffusion | Usages et adaptations |
| PER-026 | Barrières linguistiques | 59,88 | Projection et traduction validée | Langues couvertes et délai |
| PER-027 | Répétition pédagogique | 53-54 | Explications réutilisables | Temps pour accompagnement |
| PER-028 | Formation redondante | 40-41,55 | Certification directe | Heures formation redondantes |
| PER-029 | Non-reconnaissance des compétences | 38-43 | Reconnaissance preuves contextualisées | Compétences reconnues |
| PER-030 | Sous-utilisation du capital humain | 38,42 | Découvrir et mobiliser | Capacités disponibles non utilisées |
| PER-031 | Biais dans la sélection des personnes | 39 | Évaluer preuves vs aisance | Écarts de sélection à examiner |
| PER-032 | Rigidité des rôles professionnels | 44 | Polyvalence négociée et sécurité | Heures équipe bloquée |
| PER-033 | Destruction cyclique des compétences | 47-48 | Planification et continuité | Coûts de reconstitution |
| PER-034 | Perte du capital organisationnel | 48 | Préserver équipes/méthodes | Turnover et expérience perdue |
| PER-035 | Dépendance excessive aux consultants | 45 | Mobiliser interne, transfert savoir | Coûts mandats et réutilisation |
| PER-036 | Incapacité de constituer des équipes | 42,46 | Répertoires et équipes complémentaires | Délai constitution équipe |
| PER-037 | Sous-utilisation des équipements | 51-52 | Inventaire dynamique, disponibilité adaptée | Capacité utile et délais |
| PER-038 | Immobilisation faute de ressources complémentaires | 52 | Optimiser ressources complémentaires | Heures appareil immobilisé |
| PER-039 | Mauvaise planification temporelle | 47-48,64 | Planification pluriannuelle et horaire | Retards et fluctuations |
| PER-040 | Optimisation locale au détriment de la collectivité | 6,52,64 | Comptabilité sociétale | Coûts transférés |
| PER-041 | Dépendance technologique | 36,98-102 | Interopérabilité et réversibilité | Coût changement fournisseur |
| PER-042 | Duplication des développements informatiques | 101 | Mutualiser fonctions communes | Développements redondants |
| PER-043 | Fragilité des infrastructures | 98-102 | Autonomie, réserve, modes dégradés | Disponibilité et tests reprise |
| PER-044 | Coût des interruptions de service | 98 | Prévenir et mesurer panne | Durée, dossiers en retard |
| PER-045 | Surdimensionnement des infrastructures | 97,121 | Dimensionner selon demande | Capacité excédentaire non justifiée |
| PER-046 | Abandon d’infrastructures réutilisables | 119-120 | Évaluation avant abandon | Coût résiduel et réemploi |
| PER-047 | Ressources énergétiques difficilement valorisées | 104-108 | Calcul près production | Potentiel techniquement qualifié |
| PER-048 | Pertes liées au transport énergétique | 112 | Consommation locale | Coûts et pertes de transport évités |
| PER-049 | Consommation excessive pour le refroidissement | 103,113 | Refroidissement adapté au site | Énergie à service égal |
| PER-050 | Chaleur résiduelle non valorisée | 114 | Valorisation thermique | Chaleur effectivement utilisée |
| PER-051 | Défaut de mutualisation | 76,101,129 | Partager fonctions pertinentes | Coût complet et qualité |
| PER-052 | Multiplication des emballages individuels | 75-77 | Vrac/contenants réutilisables | Emballage par portion |
| PER-053 | Dépenses de gestion des déchets évitables | 77 | Prévention et cycle de vie | Déchets et énergie |
| PER-054 | Coût élevé de la consultation démocratique | 65-69 | Infrastructure permanente qualifiée | Coût marginal consultation |
| PER-055 | Opacité limitant l’intelligence collective | 71-74 | Publier données communicables, structurer arguments | Temps accès aux études |
| PER-056 | Asymétrie informationnelle avec les fournisseurs | 36 | Documentation, contrôle interne | Dépendances et preuves disponibles |
| PER-057 | Investissements insuffisamment qualifiés | 35-37,125-126 | Gates de qualification et financement progressif | Écarts, tests, coûts |
| PER-058 | Captation des ressources sans valeur proportionnée | 37,83,127 | Transparence, valeur mesurée | Rapport bénéfices/coûts |
| PER-059 | Absence de rétroaction institutionnelle | 15-16,92 | Observer, corriger règles et opérations | Anomalies traitées |
| PER-060 | Mauvaise répartition des gains de productivité | 127-128 | Examiner bénéficiaires et réaffectation | Distribution gains |
| PER-061 | Isolement et insuffisance des occasions de collaboration | 79,130 | Faciliter rencontres et projets | Accessibilité et lien social |
