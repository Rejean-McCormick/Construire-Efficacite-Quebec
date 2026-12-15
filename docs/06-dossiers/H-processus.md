# Dossier H — Cartographies des processus

Schémas conceptuels, non descriptions exhaustives de la pratique actuelle et non spécifications de production.

## Administration et fiscalité

```mermaid
flowchart LR
 E[Employeur ou prestataire] --> C[Citoyen messager]
 C --> I[Intermédiaire éventuel]
 I --> A[Administration]
 E -. Flux déjà existants ou à étendre .-> D[Dossier fiscal continu]
 D --> V[Citoyen consulte, complète et corrige]
 V --> F[Calcul et déclaration]
```

Séparer les données fiscales et médicales; transmission directe autorisée, non centralisation illimitée.

## Téléphonie

Actuel observé : appel → annonce ~45 s → menus → lignes pleines → recommencer. Cible : appel → disponibilité immédiate et rappel/alternative → compréhension du besoin → authentification proportionnée → processus déterminé ou agent compétent → suivi. Ne pas supposer disponibilité ou identité sûre via téléphone seul.

## Santé

Patient → observation et triage → protocole validé → examen autorisé / professionnel si incertitude → résultat → prochaine étape → suivi. En parallèle inventaire dynamique des ressources, disponibilité, réserve et personnel. Comparer parcours et délais cliniquement pertinents.

## Gouvernance de projet

Signal → qualification → dossier persistant → responsable + contexte → décision/action → suivi → résolution vérifiée → mémoire. Escalade des alertes non traitées. Le courriel reste un canal, pas le registre d’état. Les traces ne démontrent pas la compréhension intérieure.

## Consultation / scrutin

```mermaid
flowchart TD
 U[Usager] --> ID[Authentification]
 ID --> E[Registre droit de vote]
 E --> P[Registre participation, sans choix]
 E --> T[Autorisation anonyme à qualifier]
 T --> B[Urne indépendante, choix sans identité]
```

Ce schéma exprime une séparation fonctionnelle, pas un protocole cryptographique validé. Empêcher corrélation via journaux, heures, vidéos ou banque; prévoir recomptage, vérification, alternative et autorité électorale.

## Innovation pédagogique

Création → publication attribuée → évaluation des pairs compétents → structuration/validation → diffusion multilingue → expérimentation → améliorations → capitalisation. Les approches peuvent être complémentaires plutôt que classées par un unique score.

## Cristallisation de l’IA

Générer → vérifier → corriger → validation humaine et sources → Kristal versionné → réutiliser et surveiller obsolescence. L’IA est une aide, non une autorité de preuve.
