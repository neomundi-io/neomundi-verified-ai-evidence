<div align="center">

<img src="assets/badge/verified-ai-evidence-dark.svg" width="320" alt="Verified AI Evidence — by NeoMundi">

# Verified AI Evidence

**Un badge qui renvoie à une preuve, pas à un label.**

[English](README.md) · [Français](README.fr.md)

</div>

---

🟢 **Public depuis le 2026-12-06.** La licence et les critères d'attribution
sont arbitrés — voir [Licence et attribution](#licence-et-attribution)
ci-dessous.

## Ce que c'est

« Verified AI Evidence — by NeoMundi » est un badge cliquable. Partout où
il apparaît, il renvoie vers un enregistrement technique **signé
cryptographiquement au moment où il a été produit**, que chacun — sans
compte, sans clé, sans appel à NeoMundi — peut vérifier par lui-même.

Ce n'est **pas** une certification. Voir [`docs/LIMITS.md`](docs/LIMITS.md)
pour la distinction complète et explicite entre vérification technique et
certification réglementaire.

Il est déjà en ligne : le hero des pages accueil, produit et pilotes-usages
de NeoMundi, une page explicative dédiée
([EN](https://neomundi.io/verified-ai-evidence/) ·
[FR](https://neomundi.io/fr/verified-ai-evidence-preuve/)), et le pied de
page du site. Ce dépôt est la **référence officielle et auditable** de ce
badge — pas une copie du site en ligne, mais la source vers laquelle des
tiers et des systèmes peuvent pointer.

## À lire en premier, selon votre rôle

| Vous êtes... | Commencez par |
|---|---|
| En train de juger si un badge vu quelque part est fiable | [`docs/LIMITS.md`](docs/LIMITS.md) — ce qu'il établit, et ce qu'il n'établit pas |
| En train de vérifier un enregistrement précis | [`docs/VERIFICATION_EXAMPLES.md`](docs/VERIFICATION_EXAMPLES.md) — commandes à copier-coller |
| En train d'intégrer le badge quelque part | [`docs/INTEGRATION.md`](docs/INTEGRATION.md) — README, site, signature e-mail, documents |
| En train de demander si vous pouvez l'afficher | [`docs/ATTRIBUTION_CRITERIA.md`](docs/ATTRIBUTION_CRITERIA.md) |
| En train d'auditer comment la preuve est construite | [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md) |
| En train de contester un enregistrement ou la méthodologie | [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) |
| À la recherche de la liste canonique des dépôts liés | [`docs/REFERENCES.md`](docs/REFERENCES.md) |

## Le mécanisme, en bref

1. Un résultat est mesuré dans des conditions déclarées.
2. Il est signé avec une clé Ed25519 au moment où il est produit (le
   contrat « RGC »), et une empreinte SHA-256 de son contenu est calculée.
3. **Vous vérifiez, pas nous** — votre navigateur ou votre propre script
   recalcule l'empreinte et confronte la signature à la clé publique de
   NeoMundi. Le résultat ne dépend d'aucune déclaration de notre part.

Détail complet : [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md).

## Quatre principes fondateurs — dits honnêtement, pas arrondis

| Principe | État aujourd'hui |
|---|---|
| **Verifiable** | Acquis. Clé publique, route de vérification et vérificateur dans le navigateur sont en production aujourd'hui — voir [`docs/VERIFICATION_EXAMPLES.md`](docs/VERIFICATION_EXAMPLES.md). |
| **Open Source** | Partiel. Le vérificateur, la spécification de signature et les contrats de mesure sont publics (Apache-2.0). Le **moteur** de mesure ne l'est pas — voir [`docs/LIMITS.md`](docs/LIMITS.md). |
| **Auditable** | Partiel. Le format et la méthodologie sont publics et peuvent être relus. Auditer comment un score précis a été calculé exige le code du moteur privé, non disponible. |
| **Challengeable** | En cours. Un tiers peut aujourd'hui contester l'intégrité d'un enregistrement. Reproduire la mesure elle-même, de façon indépendante, est un programme en cours, pas terminé — NeoMundi le dit lui-même : [`neomundi-metrology-validation`](https://github.com/neomundi-io/neomundi-metrology-validation). |

## Arborescence du dépôt

```
.
├── README.md                      version anglaise
├── README.fr.md                   ce fichier
├── LICENSE.md                     ce qui est réutilisable, et ce qui ne l'est pas
├── CHANGELOG.md                   historique des versions du badge et de sa documentation
├── assets/
│   └── badge/
│       ├── verified-ai-evidence-dark.svg    actif vectoriel officiel
│       └── verified-ai-evidence-dark.png    actif matriciel officiel
└── docs/
    ├── METHODOLOGY.md              comment la preuve est construite
    ├── VERIFICATION_EXAMPLES.md    vérification reproductible, pas à pas
    ├── ATTRIBUTION_CRITERIA.md     qui peut afficher le badge, et comment
    ├── INTEGRATION.md              extraits README / site / e-mail / document
    ├── LIMITS.md                   ce que ce badge n'établit pas
    ├── CONTRIBUTING.md             contribution, contestation, signalement d'abus
    └── REFERENCES.md               source unique de vérité pour chaque lien externe
```

## Licence et attribution

Arbitré par NeoMundi, le 2026-12-06 :

- Documentation et méthodologie : **CC BY 4.0**.
- Exemples de code de vérification (`docs/VERIFICATION_EXAMPLES.md`) :
  **Apache License 2.0**, cohérent avec le vérificateur qu'ils démontrent.
- Nom et actifs graphiques du badge : **tous droits réservés** — voir
  [`docs/ATTRIBUTION_CRITERIA.md`](docs/ATTRIBUTION_CRITERIA.md) pour qui
  peut afficher le badge et sous quelles conditions (une acceptation écrite
  simple, le badge ne devant jamais laisser entendre une certification
  réglementaire, et une révocation traitée au cas par cas).
- Signalement d'un abus suspecté : via une issue GitHub étiquetée `misuse`
  — voir [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md#3-reporting-suspected-badge-misuse).

Détail complet et justification : [`LICENSE.md`](LICENSE.md).
