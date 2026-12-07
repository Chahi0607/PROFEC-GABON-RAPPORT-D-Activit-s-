# Tableau de bord d'audience — Profec Gabon

Tableau de bord **Looker Studio** qui mesure l'activité du site vitrine de Profec Gabon, une PME de froid et de climatisation basée à Libreville : visites, provenance du trafic, pages consultées et, surtout, **prises de contact** (appels, e-mails, messages et demandes de devis).

Le tableau de bord est la dernière brique d'une chaîne de données complète, construite de la collecte jusqu'à la visualisation, dans le respect du consentement des visiteurs.

Lien vers le tableau de bord : https://datastudio.google.com/reporting/6f9ae131-fb82-4eea-b74c-cdb3bdf8c5f7/page/T5iBG/edit

---

## Sommaire

- [Contexte](#contexte)
- [Architecture de la chaîne de données](#architecture-de-la-chaîne-de-données)
- [Sources de données](#sources-de-données)
- [Le rapport en 3 pages](#le-rapport-en-3-pages)
- [Indicateurs et champs calculés](#indicateurs-et-champs-calculés)
- [Qualité des données](#qualité-des-données)
- [Conformité et protection des données](#conformité-et-protection-des-données)
- [Stack technique](#stack-technique)
- [Limites et pistes d'évolution](#limites-et-pistes-dévolution)

---

## Contexte

Le premier site de Profec Gabon, mis en ligne en 2021, n'avait aucune mesure d'audience : impossible de savoir s'il apportait des clients. Lors de la refonte du site en 2026, la direction a voulu répondre à trois questions :

1. Combien de prises de contact le site génère-t-il ?
2. D'où viennent les visiteurs ?
3. Quels services les intéressent le plus ?

Le projet s'est déroulé du **1er octobre au 9 novembre 2026**.

## Architecture de la chaîne de données

```mermaid
flowchart LR
    A[Navigateur du visiteur] --> B[Bannière de consentement<br/>Axeptio]
    B -- si accord --> C[Google Tag Manager<br/>9 balises]
    C -- événements JSON --> D[Script de collecte<br/>PHP]
    D --> E[(MySQL<br/>9 tables + 4 vues)]
    E --> F[API de restitution<br/>lecture par clé]
    F --> G[Connecteur<br/>Apps Script]
    G --> H[Looker Studio<br/>rapport de 3 pages]
```

| Étape | Rôle |
| --- | --- |
| Consentement | Aucune donnée n'est envoyée tant que le visiteur n'a pas accepté la mesure d'audience. |
| Tag Manager | Repère les pages vues, les clics sur le téléphone et l'e-mail, les boutons de devis et les envois de formulaire. |
| Script de collecte | Valide chaque événement, écarte les robots, limite le débit et pseudonymise l'adresse IP avant l'écriture en base. |
| Base MySQL | Modèle relationnel de 9 tables (visiteurs, consentements, visites, pages vues, événements, formulaires, détail des devis, référentiels pages et services). |
| Vues SQL | 4 vues qui préparent la lecture : jointures, libellés en français, heure de Libreville (UTC+1), indicateurs précalculés. |
| API et connecteur | Exposent les vues en lecture seule à Looker Studio, sans ouvrir la base à Internet. |

## Sources de données

Le rapport s'appuie sur **4 sources**, une par vue SQL.

| Source | Granularité | Principaux champs |
| --- | --- | --- |
| `visites-profec` | Une ligne par visite | Début de la visite, Jour, Heure, Visiteur, Nouveau visiteur, Provenance, Page d'arrivée, Appareil, Navigateur, Système, Pages vues, Durée (s), Appels, E-mails, Messages envoyés, Devis envoyés, Clics devis, Visite avec contact, Visite éclair |
| `pages-vues-profec` | Une ligne par page vue | Page vue, Visite, Jour, Page, Ancre, Défilement (%), Temps sur la page (s) |
| `clics-profec` | Une ligne par clic suivi | Clic, Visite, Jour, Page, Type de clic, Service, Détail |
| `forms-profec` | Une ligne par envoi de formulaire | Envoi, Visite, Jour, Date d'envoi, Formulaire, Statut, Accepté, Service, Type de client, Lieu |

Aucune de ces sources ne contient de donnée nominative : ni nom, ni e-mail, ni contenu des messages.

## Le rapport en 3 pages

### 1. Vue d'ensemble

La page que la direction consulte en premier.

- **Indicateurs clés** : visites, visiteurs, prises de contact, devis envoyés, taux de contact.
- **Visites par jour** : courbe d'évolution sur la période choisie.
- **D'où viennent les visiteurs** : répartition par provenance (accès direct, moteurs de recherche, réseaux sociaux, campagnes).
- **Appareils** : part du mobile, de l'ordinateur et de la tablette.

### 2. Contacts et devis

La page commerciale : ce que le site rapporte.

- Détail des prises de contact : appels, e-mails, messages et devis.
- Demandes de devis **par service** (climatisation, chambres froides, maintenance…) et **par type de client** (particulier ou professionnel).
- Tableau des **dernières demandes de devis** : date, service, type de client, lieu.

### 3. Contenu et audience

La page éditoriale : ce que les visiteurs lisent.

- **Pages les plus consultées**, avec le temps moyen passé et la profondeur de défilement.
- Pages d'arrivée les plus fréquentes.
- Navigateurs et systèmes utilisés.

### Commun à toutes les pages

- Sélecteur de période.
- Filtre « sans visites éclair », activé par défaut.
- Thème aux couleurs de Profec : police Montserrat, bleu `#2290D0`, rouge `#D11F3B`, texte `#1F2937`, fond `#F4F5F7`, bandeau en dégradé avec le logo.
- Envoi automatique du rapport par e-mail à la direction.

## Indicateurs et champs calculés

| Indicateur | Définition |
| --- | --- |
| Prises de contact | `SUM(Appels) + SUM(E-mails) + SUM(Devis envoyés) + SUM(Messages envoyés)` |
| Taux de contact | Part des visites qui comptent au moins une prise de contact |
| Pages par visite | Nombre moyen de pages vues par visite |
| Visite éclair | Visite d'une seule page, de moins de 3 secondes, sans aucune action : souvent un robot ou un clic accidentel |

## Qualité des données

- **Robots** : écartés à la collecte par leur signature, puis en aval par le filtre « visites éclair ».
- **Abus** : 60 événements par minute et par visite au maximum, messages limités à 5 Ko, origine des appels contrôlée.
- **Fuseau horaire** : la base stocke en UTC ; les vues convertissent en heure de Libreville (UTC+1).
- **Tests** : refus et acceptation du consentement vérifiés directement en base, balises vérifiées avec le mode Aperçu de Tag Manager.

## Conformité et protection des données

Le dispositif respecte la loi gabonaise n° 001/2011, modifiée par la loi n° 025/2023, relative à la protection des données personnelles :

- collecte uniquement après consentement explicite ;
- adresse IP jamais stockée en clair : hachage SHA-256 avec un sel secret (pseudonymisation) ;
- aucune donnée nominative dans la base de mesure ;
- conservation limitée à 13 mois ;
- suppression en cascade : effacer un visiteur efface toutes ses données.

## Stack technique

| Domaine | Outils |
| --- | --- |
| Consentement | Axeptio |
| Tracking | Google Tag Manager, `navigator.sendBeacon` |
| Collecte | PHP 8, PDO |
| Stockage | MySQL (hébergement Hostinger) |
| Exposition | API REST en PHP, connecteur Looker Studio en Apps Script |
| Visualisation | Looker Studio |

## Limites et pistes d'évolution

**Limites connues**

- Les visiteurs qui refusent le consentement, ou qui utilisent un bloqueur de publicité, ne sont pas comptés : les chiffres se lisent en tendances.
- Le volume de données est encore faible ; il faudra plusieurs mois de collecte pour tirer des conclusions solides.

**Pistes d'évolution**

- Automatiser la purge des données au-delà de 13 mois.
- Avec suffisamment d'historique, ajouter une couche prédictive :
  - **scoring** des visites susceptibles de mener à un contact (classification) ;
  - **prévision** saisonnière des demandes par service (séries temporelles) ;
  - **détection d'anomalies** pour repérer automatiquement le trafic de robots.

---

## Auteure

**Chahidath BOUKARI** — conception et réalisation de la chaîne de collecte, du modèle de données et du tableau de bord.

API de restitution et connecteur Looker Studio : Vianney NDONG.
