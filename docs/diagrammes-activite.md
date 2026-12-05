# Diagrammes d’activité — DOCTORIA (GCD)

Ce document présente les quatre diagrammes d’activité correspondant aux profils applicatifs identifiés dans le routeur `src/App.tsx` et les pages associées :

1. Candidat au doctorat (`CANDIDAT`)
2. Directeur de thèse (`DIRECTEUR_THESE`)
3. Directeur de structure (`DIRECTEUR_STRUCTURE`)
4. Administrateur (`ADMINISTRATEUR`)

Les diagrammes sont écrits en Mermaid et peuvent être visualisés directement dans GitHub.

---

## 1. Profil Candidat au doctorat

Le candidat crée son compte ou se connecte, consulte les sujets publiés, prépare une candidature et la soumet pendant une campagne active. Il peut suivre le traitement, répondre aux demandes de correction, déposer les pièces demandées après admission et effectuer une demande de réinscription lorsqu'il est éligible.

```mermaid
flowchart TD
    A([Début]) --> B[Accéder au portail DOCTORIA]
    B --> C{Compte existant ?}
    C -- Non --> D[Créer un compte candidat]
    D --> E[Valider les informations et créer le compte]
    C -- Oui --> F[Saisir e-mail et mot de passe]
    E --> F
    F --> G{Identifiants corrects et compte actif ?}
    G -- Non --> H[Afficher un message d'erreur]
    H --> F
    G -- Oui --> I[Ouvrir le tableau de bord candidat]
    I --> J[Consulter le catalogue des sujets publiés]
    J --> K[Rechercher et sélectionner un sujet]
    K --> L[Créer un dossier de candidature]
    L --> M[Saisir les informations et joindre les documents]
    M --> N{Dossier complet et campagne ouverte ?}
    N -- Non --> O[Enregistrer le brouillon et compléter le dossier]
    O --> M
    N -- Oui --> P[Soumettre la candidature]
    P --> Q[Consulter le statut et les notifications]
    Q --> R{Décision / retour reçu ?}
    R -- Correction demandée --> S[Lire les observations et ajouter les pièces ou corrections]
    S --> T[Soumettre les éléments corrigés]
    T --> Q
    R -- En attente --> Q
    R -- Refusée --> U[Consulter la décision]
    R -- Admise --> V[Préparer le dossier d'inscription]
    V --> W[Joindre les justificatifs demandés]
    W --> X[Soumettre les documents d'inscription]
    X --> Y[Suivre la validation administrative]
    Y --> Z{Réinscription annuelle nécessaire et éligible ?}
    Z -- Oui --> AA[Saisir le rapport d'activités et les pièces]
    AA --> AB[Soumettre la demande de réinscription]
    AB --> AC[Suivre les avis et la décision]
    Z -- Non --> AD[Consulter le profil et les documents]
    AC --> AD
    U --> AD
    AD --> AE[Se déconnecter]
    AE --> AF([Fin])
```

## 2. Profil Directeur de thèse

Le directeur de thèse propose des sujets, suit les candidatures qui lui sont affectées et rend un avis. Il peut accepter, rejeter ou demander des corrections. Il assure également le suivi des doctorants et donne son avis sur les demandes de réinscription.

```mermaid
flowchart TD
    A([Début]) --> B[Se connecter]
    B --> C{Compte actif et rôle Directeur de thèse ?}
    C -- Non --> D[Refuser l'accès ou afficher une erreur]
    D --> B
    C -- Oui --> E[Afficher le tableau de bord Directeur]
    E --> F{Action choisie}
    F -- Proposer un sujet --> G[Ouvrir la gestion des sujets]
    G --> H[Saisir titre, description et rattachement scientifique]
    H --> I[Enregistrer le sujet]
    I --> J[Transmettre le sujet au circuit de validation]
    J --> E
    F -- Examiner les candidatures --> K[Consulter les dossiers affectés]
    K --> L[Examiner les informations et les documents]
    L --> M{Décision du directeur}
    M -- Accepter --> N[Enregistrer l'avis favorable]
    M -- Refuser --> O[Enregistrer le refus motivé]
    M -- Demander correction --> P[Décrire les corrections ou pièces attendues]
    P --> Q[Notifier le candidat]
    N --> R[Transmettre le dossier à l'étape de validation de structure]
    O --> R
    Q --> E
    R --> E
    F -- Suivre les doctorants --> S[Consulter les doctorants suivis]
    S --> T[Consulter leurs informations et leur progression]
    T --> E
    F -- Réinscriptions --> U[Consulter les demandes de réinscription]
    U --> V[Examiner le rapport d'activités et les justificatifs]
    V --> W[Saisir un avis motivé]
    W --> X[Enregistrer l'avis du directeur]
    X --> Y[Transmettre la demande à la structure]
    Y --> E
    F -- Déconnexion --> Z[Fermer la session]
    Z --> AA([Fin])
```

## 3. Profil Directeur de structure

Le directeur de structure contrôle les sujets proposés, suit les admissions et prend les décisions relevant de sa structure. Il examine aussi les demandes de réinscription après l'avis du directeur de thèse, et intervient dans le suivi des délais et de la liste d'attente.

```mermaid
flowchart TD
    A([Début]) --> B[Se connecter]
    B --> C{Compte actif et rôle Directeur de structure ?}
    C -- Non --> D[Refuser l'accès ou afficher une erreur]
    D --> B
    C -- Oui --> E[Afficher le tableau de bord Structure]
    E --> F{Action choisie}
    F -- Validation des sujets --> G[Consulter les sujets soumis]
    G --> H[Examiner la conformité et les informations]
    H --> I{Sujet validé ?}
    I -- Oui --> J[Valider et publier ou transmettre pour publication]
    I -- Non --> K[Refuser le sujet avec motif]
    J --> E
    K --> E
    F -- Admissions --> L[Consulter les candidatures de la structure]
    L --> M[Examiner le dossier et l'avis du directeur de thèse]
    M --> N{Décision de la structure}
    N -- Favorable --> O[Enregistrer la décision d'admission]
    N -- Défavorable --> P[Enregistrer le refus motivé]
    O --> Q[Transmettre au circuit de validation final du CED]
    P --> Q
    Q --> E
    F -- Réinscriptions --> R[Consulter les demandes et les avis reçus]
    R --> S[Examiner le rapport et les pièces justificatives]
    S --> T{Demande recevable ?}
    T -- Oui --> U[Valider la demande de la structure]
    T -- Non --> V[Refuser ou demander une régularisation selon le dossier]
    U --> W[Transmettre pour validation du CED]
    V --> E
    W --> E
    F -- Délais et liste d'attente --> X[Consulter les échéances et dossiers concernés]
    X --> Y{Délai dépassé ou place disponible ?}
    Y -- Délai dépassé --> Z[Traiter le dossier arrivé à échéance]
    Y -- Place disponible --> AA[Examiner la promotion depuis la liste d'attente]
    AA --> AB{Promotion autorisée ?}
    AB -- Oui --> AC[Promouvoir le candidat et actualiser le dossier]
    AB -- Non --> AD[Conserver le candidat sur la liste d'attente]
    Z --> E
    AC --> E
    AD --> E
    F -- Déconnexion --> AE[Fermer la session]
    AE --> AF([Fin])
```

## 4. Profil Administrateur

L'administrateur assure le pilotage global de la plateforme : gestion des comptes professionnels, configuration des campagnes doctorales, gestion des établissements et laboratoires, consultation des journaux d'audit et traitement des documents nécessitant un contrôle OCR.

```mermaid
flowchart TD
    A([Début]) --> B[Se connecter]
    B --> C{Compte actif et rôle Administrateur ?}
    C -- Non --> D[Refuser l'accès ou afficher une erreur]
    D --> B
    C -- Oui --> E[Afficher le tableau de bord Administration]
    E --> F{Module choisi}
    F -- Comptes --> G[Consulter les comptes utilisateurs]
    G --> H[Créer un compte professionnel]
    H --> I[Saisir identité, e-mail, rôle et rattachement]
    I --> J{Informations valides ?}
    J -- Non --> I
    J -- Oui --> K[Enregistrer le compte]
    K --> E
    F -- Campagnes --> L[Consulter les campagnes doctorales]
    L --> M[Créer ou modifier les paramètres d'une campagne]
    M --> N[Définir année, dates, délais et limites]
    N --> O[Activer ou clôturer la campagne]
    O --> E
    F -- Structures --> P[Consulter les établissements et laboratoires]
    P --> Q{Créer une structure ?}
    Q -- Établissement --> R[Saisir et enregistrer l'établissement]
    Q -- Laboratoire --> S[Saisir le laboratoire et son établissement de rattachement]
    R --> E
    S --> E
    Q -- Non --> E
    F -- Documents OCR --> T[Consulter les documents à contrôler]
    T --> U[Ouvrir le document et examiner le résultat OCR]
    U --> V{Texte extrait exploitable ?}
    V -- Oui --> W[Contrôler les informations extraites]
    V -- Non --> X[Relancer ou effectuer un contrôle manuel]
    W --> Y[Enregistrer le résultat du contrôle]
    X --> Y
    Y --> E
    F -- Audit --> Z[Consulter les journaux d'activité]
    Z --> AA[Filtrer et examiner les événements]
    AA --> E
    F -- Déconnexion --> AB[Fermer la session]
    AB --> AC([Fin])
```

---

## Notes méthodologiques

- Chaque diagramme représente un profil métier distinct ; l'authentification et le contrôle du rôle sont communs.
- Les actions sont synthétisées à partir des pages et méthodes présentes dans le dépôt. Les décisions sont représentées de manière fonctionnelle, sans prétendre détailler les règles internes non visibles dans les interfaces.
- Le circuit peut impliquer plusieurs validations successives : directeur de thèse, directeur de structure et validation du CED selon le type de dossier.
- Les diagrammes documentent le fonctionnement existant et ne constituent pas une spécification de nouvelles fonctionnalités.
