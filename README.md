# SDD Skills — Du produit aux spécifications fonctionnelles

Une bibliothèque de trois Agent Skills complémentaires pour structurer un projet logiciel selon une démarche **Specification-Driven Development (SDD)**, en s'appuyant sur [GitHub Spec Kit](https://github.com/github/spec-kit).

L'objectif est de transformer une idée métier en spécifications fonctionnelles indépendantes, traçables et prêtes pour la conception technique, avec des validations humaines entre les niveaux. Les Skills sont génériques ; l'exemple ci-dessous utilise une plateforme IA d'entreprise.

## 1. Les trois Skills

| Skill | Niveau | Entrée | Sortie principale |
|---|---|---|---|
| [product-foundation-generator](product-foundation-generator/SKILL.md) | Product | Vision initiale, contraintes, objectifs | Vision, Constitution candidate, roadmap, architecture globale |
| [lot-foundation-generator](lot-foundation-generator/SKILL.md) | Lot | Description d'un lot de la roadmap | Exigences du lot, architecture logique, ADR, inputs des features |
| [feature-sdd-specify](feature-sdd-specify/SKILL.md) (v2.0) | Feature | Inputs d'un lot ou d'une feature | `spec.md`, checklists, clarifications et rapports |

Chaque Skill est déclaratif : `SKILL.md` contient les instructions et `references/` les ressources détaillées. Aucun script supplémentaire n'est embarqué.

```mermaid
flowchart TD
    A[Idée produit] --> P[Product Foundation Generator]
    P --> V[Vision · Constitution candidate · Roadmap]
    V --> G{Validation humaine}
    G -->|Corrections| P
    G -->|Approbation et ratification| L[Lot Foundation Generator]
    L --> I[Exigences · ADR · Inputs des features]
    I --> H{Validation du lot}
    H -->|Corrections| L
    H -->|Périmètre validé| S[Feature SDD Specify]
    S --> F[Specs · Checklists · Rapports]
    F --> Q{Exigences suffisamment complètes ?}
    Q -->|Clarifications| S
    Q -->|READY_FOR_PLAN et revue humaine| T[Conception technique]
    T -.-> U[Tâches · Implémentation · Validation]
    classDef future stroke-dasharray: 5 5;
    class T,U future;
```

La conception technique et les étapes suivantes sont **hors périmètre** de cette bibliothèque. Les niveaux Product et Lot et l'orchestration batch sont des extensions méthodologiques, pas des commandes natives de Spec Kit.

## 2. Installation

Prérequis : un repository de projet, un agent de développement capable de lire et écrire des fichiers et de charger des Agent Skills, et une installation de Spec Kit compatible avec cet agent. Suivre la documentation officielle de Spec Kit pour l'initialisation et vérifier les commandes réellement disponibles. Les Skills ne remplacent pas cette installation.

Copier les trois répertoires complets dans le dossier de Skills reconnu par l'agent. Par exemple, depuis le dossier contenant ce README et les trois Skills :

```bash
# Remplacer le chemin par celui du projet.
PROJECT=/path/to/project
mkdir -p "$PROJECT/.agents/skills"
cp -R product-foundation-generator lot-foundation-generator feature-sdd-specify "$PROJECT/.agents/skills/"
```

Utiliser `.agents/skills/` seulement si l'agent reconnaît cette convention ; pour Claude Code, le chemin projet est généralement `.claude/skills/`. Vérifier la découverte des trois Skills avant de démarrer. Ne pas écraser une installation personnalisée sans revue.

```text
project/
├── .agents/skills/                 # Exemple de convention
│   ├── product-foundation-generator/
│   ├── lot-foundation-generator/
│   └── feature-sdd-specify/
├── .specify/                       # Installation Spec Kit
├── docs/                           # Référentiel produit et lots
└── specs/                          # Spécifications individuelles
```

## 3. Tutoriel : plateforme IA d'entreprise

Exécuter les prompts suivants dans l'agent, depuis la racine du même repository. Les prompts et les livrables sont en anglais, conformément aux conventions des Skills. Ne passer à l'étape suivante qu'après revue des fichiers et résolution des blocages pertinents.

### Étape 1 — Initialiser le produit

Utiliser `product-foundation-generator` en mode INIT (REVIEW si un référentiel existe déjà).

```text
Use the product-foundation-generator skill.
MODE: INIT
PRODUCT_NAME: Enterprise AI Platform
PRODUCT_DESCRIPTION:
Build an internal enterprise platform for governed access to LLMs and AI agents.
Deliver incrementally:
01 - Foundation: identity, groups, roles, model and agent catalogs, permissions, text chat, history and administration.
02 - MCP, Tools & Skills Management.
03 - Knowledge Management & Enterprise Connectors.
04 - Agent Builder & Deployment.
05 - Workflow Builder & Orchestration.
BUSINESS_CONSTRAINTS:
- Single enterprise; admission through a dedicated Entra ID group.
- Application-managed groups, customizable roles and group-only AI resource grants.
- Private owner-only conversations, configurable retention, fixed model per conversation.
- Target population: 100–1,000 users.
TECHNICAL_CONSTRAINTS:
- Azure, Entra ID, Angular, Spring Boot and PostgreSQL.
- LiteLLM is the exclusive LLM gateway; technical model configuration stays in LiteLLM.
- Application owns business catalog and desired access policy; synchronize with LiteLLM.
- Evaluate Spring AI and OpenTelemetry where justified; do not treat them as approved choices.
Generate the product foundation and candidate constitution. Keep unapproved decisions explicit. Stop before lot decomposition.
```

Résultats attendus : `docs/product-vision.md`, `docs/product-roadmap.md`, `docs/domain-glossary.md`, architecture et sécurité globales, registre ADR, `docs/speckit-inputs/constitution-input.md`, Constitution candidate et rapport dans `docs/product-foundation/`.

**Validation humaine :** examiner vision, roadmap, contraintes et questions ouvertes. Approuver explicitement le contenu de la Constitution avant sa ratification. Exemple de reprise, uniquement après revue effective :

```text
Use the product-foundation-generator skill.
MODE: REVIEW
PRODUCT_NAME: Enterprise AI Platform
PRODUCT_DESCRIPTION: Continue the existing approved product foundation.
APPROVED_ANSWERS: [Insert actual approved decisions and exact candidate revision.]
Ratify only the explicitly approved constitution using the installed Spec Kit constitution workflow. Verify the resulting .specify/memory/constitution.md and report remaining blockers.
```

Ne pas envoyer ce prompt avec le placeholder non renseigné. Une Constitution candidate n'est pas une Constitution ratifiée.

### Étape 2 — Cadrer le lot 01

```text
Use the lot-foundation-generator skill.
LOT_NUMBER: 01
LOT_NAME: Foundation
LOT_DESCRIPTION:
Provide enterprise SSO, user administration, application groups, customizable roles, model and agent catalogs, group-based AI permissions, reliable LiteLLM policy synchronization, streaming text chat, private conversation history, audit and integration status.
BUSINESS_CONSTRAINTS:
- Admission through the dedicated Entra ID group; default deny for AI resources.
- Administrators have no implicit access to AI resources or other users' conversations.
- One fixed model per conversation; configurable retention.
TECHNICAL_CONSTRAINTS:
- Reuse the approved product foundation and constitution.
- LiteLLM is the only inference gateway; validate gateway synchronization assumptions.
EXPLICIT_EXCLUSIONS:
Agent execution, MCP, tools, skills, RAG, attachments, multimodal chat, agent builder and workflow builder.
Generate the complete lot documentation and independent feature inputs. Do not execute speckit.specify.
```

Résultats : exigences et architecture du lot, ADR, inputs `docs/speckit-inputs/lot-01/*.md`, rapport `docs/specification-reports/lot-01/foundation-generation-report.md`.

**Validation humaine :** vérifier couverture, découpage vertical, dépendances, identifiants, décisions proposées et clarifications. Le découpage historique du projet est illustré ci-dessous ; une nouvelle génération peut produire un autre découpage. Ne pas renuméroter les features existantes.

| ID | Feature |
|---|---|
| F001 | Authentication |
| F002 | User management |
| F003 | Groups and roles |
| F004 | Model catalog |
| F005 | Resource permissions |
| F006 | Gateway synchronization |
| F007 | Chat |
| F008 | History |
| F009 | Agent catalog |
| F010 | Audit and integration status |

### Étape 3 — Générer les spécifications du lot

Après validation de l'inventaire, utiliser `feature-sdd-specify` en mode LOT :

```text
Use the feature-sdd-specify skill.
MODE: LOT
LOT_NUMBER: 01
EXPECTED_SCOPE: F001–F010
EXPECTED_COUNT: 10
Generate all independent functional specifications using the installed GitHub Spec Kit workflow. Process in dependency order, generate requirements checklists and consolidated reports, and record unresolved clarifications. Stop before technical planning.
```

Les assertions EXPECTED_SCOPE et EXPECTED_COUNT correspondent à l'inventaire historique ci-dessus ; les adapter à l'inventaire réellement approuvé ou les omettre. Elles ne constituent pas un quota à atteindre.

Alternative : ne spécifier qu'une seule feature, sans générer ses dépendances :

```text
Use the feature-sdd-specify skill.
MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
Generate only the selected functional specification and requirements checklist. Review related features for consistency and update lot reports. Stop before technical planning.
```

Pour reprendre après clarification :

```text
Use the feature-sdd-specify skill.
MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
CLARIFICATION_ANSWERS: [Insert approved answers with clarification IDs.]
I authorize updating the existing F001 specification only to incorporate these approved answers. Update its checklist and the relevant lot reports. Reassess readiness; do not start planning.
```

En mode LOT, les mêmes réponses peuvent être appliquées aux features concernées si l'autorisation de modification les couvre explicitement. Les spécifications approuvées sont préservées par défaut.

## 4. Chaîne documentaire et traçabilité

```mermaid
flowchart LR
    O[Objectifs métier] --> C[Capacités]
    C --> L[Lots]
    L --> R[Exigences du lot]
    R --> I[Inputs Fxxx]
    I --> S[Spec individuelle]
    S --> A[Scénarios et critères de succès]
    K[Constitution ratifiée] -. contraint .-> R
    K -. contraint .-> S
    D[ADR approuvés] -. contraignent .-> S
    S --> M[Rapports de traçabilité]
```

```text
project/
├── README.md
├── .specify/memory/constitution.md       # Après ratification
├── docs/
│   ├── product-vision.md
│   ├── product-roadmap.md
│   ├── domain-glossary.md
│   ├── architecture/
│   │   ├── architecture-overview.md
│   │   ├── security-model.md
│   │   └── lot-01-mvp.md
│   ├── adr/
│   │   ├── decisions.md
│   │   └── lot-01-decisions.md
│   ├── product-foundation/
│   │   ├── constitution-candidate.md
│   │   ├── clarification-register.md
│   │   └── foundation-generation-report.md
│   ├── requirements/lot-01-mvp.md
│   ├── speckit-inputs/
│   │   ├── constitution-input.md
│   │   └── lot-01/001-authentication.md  # Et autres inputs
│   └── specification-reports/lot-01/
│       ├── foundation-generation-report.md
│       ├── index.md
│       ├── dependency-matrix.md
│       ├── requirements-traceability.md
│       ├── clarification-register.md
│       ├── consistency-report.md
│       └── generation-report.md
└── specs/001-authentication/            # Exemple de nom
    ├── spec.md
    └── checklists/requirements.md
```

Arborescence illustrative, non exhaustive. Les slugs et chemins réels suivent les conventions du projet et de Spec Kit installé ; les identifiants sources restent stables. Les documents d'intégration LiteLLM et d'observabilité, s'ils existent, complètent le contexte.

## 5. Contrôles de passage

| Niveau | Statut attendu | Contrôle humain |
|---|---|---|
| Produit | READY_FOR_REVIEW puis APPROVED | Vision, roadmap, décisions et ratification explicite de la Constitution |
| Lot | READY_FOR_SPECIFY | Périmètre, couverture, dépendances et questions métier |
| Feature | READY_FOR_PLAN | Exigences testables, sécurité, traçabilité, checklist et clarifications critiques résolues |

```mermaid
stateDiagram-v2
    [*] --> GENERATED
    GENERATED --> NEEDS_CLARIFICATION: Question critique
    GENERATED --> BLOCKED: Prérequis absent
    GENERATED --> READY_FOR_PLAN: Contrôles réussis
    NEEDS_CLARIFICATION --> GENERATED: Réponses approuvées
    BLOCKED --> GENERATED: Blocage levé
    READY_FOR_PLAN --> [*]: Revue humaine
```

Ce diagramme représente les statuts de préparation, pas un moteur d'état implémenté. ALREADY_EXISTS signale une spécification préservée ; cela ne prouve pas sa qualité ni sa préparation. Un statut READY_FOR_PLAN n'est ni une approbation humaine ni une autorisation de lancer la conception.

## 6. Règles communes et limites

- La Constitution ratifiée et les décisions approuvées gouvernent les travaux ; les conflits sont signalés.
- Les hypothèses et propositions restent explicites. Aucun arbitrage critique de sécurité, confidentialité ou périmètre n'est inventé.
- Les documents existants et changements locaux sont protégés. Pas de commit, push, merge ni opération Git destructive sans autorisation explicite.
- En batch, vérifier les branches et chemins réels ; ne pas supposer que toutes les specs sont présentes dans le même arbre de travail.
- Si une commande Spec Kit ne peut pas être invoquée, utiliser son équivalent documenté lorsque possible et signaler la limitation.
- Les Skills n'exécutent pas la conception, les tâches ou l'implémentation. Ces étapes doivent être déclenchées séparément après validation.

Les trois Skills sont des instructions déclaratives, pas un orchestrateur exécutable autonome. Leur comportement dépend de l'agent, de ses permissions et de la version de Spec Kit. Ce tutoriel décrit les résultats attendus ; il n'a pas été exécuté sur un repository réel.

## 7. Documentation de chaque Skill

- [Product Foundation Generator — installation et usage](product-foundation-generator/README.md)
- [Lot Foundation Generator — installation et usage](lot-foundation-generator/README.md)
- [Feature SDD Specify v2 — installation et usage](feature-sdd-specify/README.md)

**Prochaine étape :** après validation des spécifications, lancer séparément le workflow de conception technique de Spec Kit (`/speckit.plan` si disponible dans l'installation), puis les étapes de delivery appropriées.
