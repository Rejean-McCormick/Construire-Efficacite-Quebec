# Structure sémantique et capitalisation rédactionnelle

Le livre est une projection textuelle d’un corpus. Les documents Markdown sont une première organisation exploitable; aucune conversion en véritables Kristals ni compatibilité de schéma n’est prétendue.

```mermaid
flowchart TD
 O[Observations] --> P[Pertes]
 S[Sources] --> O
 S --> R[Réformes]
 D[Principes] --> R
 P --> R
 R --> C[Recommandations]
 I[Indicateurs] --> R
 T[Capacités et technologies] --> R
 C --> L[Livre et synthèses]
 O --> L
 R --> L
```

Identifiants stables : INV (inventaire), PER (pertes), PRI (principes), CH (chapitres), BIB (bibliographie), REC (recommandations), codes de réforme. Une observation peut soutenir plusieurs pertes et réformes, une source plusieurs affirmations. Une correction doit signaler les objets dépendants et les projections affectées. Les liens Markdown permettent navigation initiale, le modèle sémantique précis reste à définir selon les spécifications de Kristal/Kristall.

## Champs à conserver

Observation : auteur, contexte/date, texte ou synthèse, statut, source, limites. Perte : définition, cause, manifestation, indicateur, correctifs, liens. Principe : définition, justification, conditions, exceptions. Réforme : besoin, diagnostic, capacités, alternatives, juridiction, coût, risques, maturité, horizon, réversibilité, mesures. Recommandation : autorité, action, objectif, preuve, conditions, statut. Source : notice, lien, version, passages, affirmations soutenues, limites. Chapitre : plan, état, dépendances et couverture. Journal : décision, justification, auteur, date, impact.

Préserver les originaux lorsqu’ils sont disponibles, en particulier témoignages et documents de référence; ne jamais substituer une reformulation IA à une source originale. Le registre doit croître sans écraser les acquis.
