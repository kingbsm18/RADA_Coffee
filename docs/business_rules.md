# Règles métier — vue d'implémentation

> **Source normative : `docs/spec/RADA_COFFEE_Business_Rules_v3.2.pdf`** (draft pour validation). Ce fichier ne recopie pas
> les règles : il dit où en est le code pour chacune, et tient le journal des décisions ouvertes.
> Légende : ✅ implémenté et testé · 🟡 partiel · ❌ absent · 🔌 code écrit mais **non branché** (aucun appelant hors de `engine/`) · ❔ présent mais non vérifié ici.

## 1. Numérotation : ancien code → v3.2

Les commentaires et tests écrits avant la v3.2 citent un ancien « R1–R13 ». À migrer (lot suivant).

| Ancien (code) | Sujet | v3.2 |
|---|---|---|
| R3 | un crédit par unité vendue | R5, R8.1 |
| R5 | fenêtres lookback / grace | R8.2 |
| R6, R7 | rapprochement, décision à l'échéance | R8, R9 |
| R8 | annulation après service | R12.1 |
| R9 | faible confiance | R15 |
| R10 | perte estimée, montant figé | R19 |
| R11 | validation humaine facultative | R1 (+ R32) |
| R12 | niveau de bruit | R20 |
| R13 | vente tardive, recalcul de fin de service | R11, R13 |

## 2. Traçabilité règle par règle

Constat de départ : les modules `backend/app/engine/*` (credits, reconcile, cancellations, finalize, loss, pricing,
noise_baseline, scheduler) sont purs et testés, mais **aucun code hors de `engine/` ne les appelle** : rien ne lit
les détections et les ventes en base, n'enregistre les rapprochements ni ne crée les alertes automatiquement.
`edge/` n'a aucun test dans le dépôt.

| Règle | Sujet | État | Où / écart |
|---|---|---|---|
| R1 | Rapprochement POS/CV automatique | 🔌 | `engine/reconcile.py` ; pas de cycle qui l'exécute ni qui crée les alertes |
| R2 | Catégories canoniques | 🟡 | produit sans mapping ⇒ `category` nulle, aucun crédit, signalé à l'import ✅ ; catégories en texte libre (`coffee`, `soft_drink`), pas les 7 canoniques |
| R3 | Composition → quantités attendues | ❌ | aucune table de formules |
| R4 | Vocabulaire et statuts | 🟡 | vocabulaire respecté dans les docs ; états du code (`pending`, `matched`, `low_confidence`, `anomaly`, …) ≠ statuts v3.2 ; pas d'`AMBIGUOUS`, `DATA_INCOMPLETE`, anomalies typées |
| R5 | Capture des lignes POS | 🟡 | import CSV idempotent ✅ ; le statut `paid` du code doit se lire « ligne **active**, même impayée » ; les statuts `open`/`unpaid` étaient rejetés (corrigé dans ce lot) |
| R6.1 | Registre de connecteurs POS | 🟡 | `pos/registry.py`, adaptateur CSV, modèle `your_pos` ; configuration POS par client (identifiants, synchro, mapping de champs) ❌ |
| R6.2 | Administration/validation des intégrations | ❌ | |
| R6.3 | Santé de l'intégration POS | ❌ | seule la table `pos_import_batch` donne la dernière importation |
| R7 | Synchronisation du catalogue POS | ❌ | |
| R8.1 | Rapprochement par quantité | 🟡 | catégorie + quantité + établissement, une unité = une remise ✅ ; composition ❌ |
| R8.2 | Fenêtres par catégorie et établissement | ✅ | `engine/types.py` (plafond 30 min), réglable par site ; valeurs par défaut compatibles avec la v3.2 |
| R9 | Remise non enregistrée | 🟡 | décision à l'échéance du délai de grâce ✅ ; exceptions panne POS et hors-service ❌ |
| R10 | Ligne POS sans remise | ❌ | |
| R11 | Enregistrement tardif, résolution auto | 🔌 | `engine/finalize.py` ; pas de statut `LATE_POS_REGISTRATION`, délai maximal indéfini (P2) |
| R12 | Annulations et remboursements | 🔌 | `engine/cancellations.py` ; anomalies typées ❌ |
| R13 | Horaires, hors-service, fin de service | 🔌 | `engine/scheduler.py` ; configuration par établissement et options ❌ |
| R14 | Détection par catégorie, comptage individuel | ❔ | `edge/` |
| R15 | Seuil de confiance | ✅ | sous le seuil ⇒ `low_confidence`, jamais d'anomalie (v3.2 : `AMBIGUOUS`) |
| R16 | Configuration CV par client | 🟡 | seuil et fenêtres par site (API) ✅ ; zones, suivi, caméras seulement dans `edge/config.yaml` |
| R17–R18 | Registre, import, déploiement, rollback des modèles | 🟡 | tables `cv_model`, `site_model` seulement ; ni API, ni validation, ni statuts de déploiement |
| R19.1 | Estimation financière | 🔌 | `engine/pricing.py`, `engine/loss.py` ; mode TTC/HT ❌ |
| R19.2 | Montant figé | ✅ | `alert_service.create_alert` (idempotent) |
| R19.3 | Décimaux exacts | ✅ | `NUMERIC`/`Decimal`, montants en chaînes dans l'API |
| R20 | Bruit par établissement | 🔌 | `engine/noise_baseline.py` ; « tolérance » indéfinie (P6) |
| R21 | Rapports et historique | 🟡 | quotidien, horaire, export CSV ✅ ; semaine/mois ❌ ; « lignes POS sans remise » ❌ |
| R22.1 | Isolation multi-tenant | 🟡 | cloisonnement backend par organisation ✅ (404 sur les données d'un autre) ; pas de `tenant_id` ni d'isolation en base (RLS) ; stockage préfixé par site ✅ |
| R22.2 | Indépendance opérationnelle | 🟡 | non testée (pas de files ni de limites par tenant) |
| R23.1 | Compte client, provisioning | 🟡 | création de site par un admin ✅ ; création de tenant, invitation OWNER, suspension ❌ |
| R23.2 | Plusieurs établissements | 🟡 | plusieurs sites par organisation ✅ ; menu par établissement ❌ |
| R24.1 | Authentification | ✅ | mots de passe hachés, limitation des essais |
| R24.2 | Rôles et permissions | 🟡 | `admin` / `manager` seulement ; SUPER_ADMIN, OWNER, STAFF et matrice (P8) ❌ |
| R25 | SuperAdmin | ❌ | |
| R26 | Abonnements | ❌ | |
| R27 | Comportement piloté par la configuration | 🟡 | seuil, fenêtres, rétention, mapping, journalisés ✅ ; devise, horaires, politiques ❌ |
| R28–R31 | Menus, import, permissions, historique | ❌ | seule la table de correspondance produit POS → catégorie existe |
| R32 | Alertes automatiques | 🟡 | une alerte par anomalie ✅, WebSocket ✅ ; e-mail et autres canaux ❌ ; critères configurables ❌ |
| R33.1 | Preuves et traçabilité | 🟡 | photos, historique des statuts ✅ ; événement POS associé et entrées du calcul financier ❌ (`credit_link` non alimentée) |
| R33.2 | Journal d'audit | 🟡 | revues d'alertes, accès photos, réglages, mapping, sites, imports POS ✅ ; connexions, utilisateurs, menus, modèles CV ❌ |
| R34.1 | Idempotence | ✅ | événements, ventes, alertes ; test de concurrence sur PostgreSQL ; événement invalide rejeté (pas d'état d'incertitude) |
| R34.2 | UTC | ✅ | |
| R35 | Sécurité et secrets | 🟡 | clés edge hachées, rotation, secrets par variables d'environnement ✅ ; chiffrement au repos ❌ |
| R36.1–R36.2 | Découpage Cloud/Edge | 🟡 | événements et photos de l'edge vers l'API ✅ ; état de santé et synchronisation ❌ ; P1 ouvert |
| R37 | Coupure Internet | ❔ | file d'attente dans `edge/transport` ; côté serveur, idempotence ✅ |
| R38 | Supervision | ❌ | seulement `/health` et `/health/ready` |
| R39 | Sauvegardes | ❌ | décrites dans `docs/deployment_modes.md`, non automatisées |
| TD1–TD2 | Lightsail, Docker Compose | 🟡 | fichiers compose non testés (pas de Docker dans l'environnement de revue) |
| TD3, TD5 | Redis, worker, reverse proxy | ❌ | |
| TD4 | PostgreSQL | ✅ | migrations vérifiées (montée, dérive, descente) |
| TD6 | Stockage S3 | 🟡 | non testé sur un vrai bucket |
| TD7–TD9 | Sécurité d'infrastructure, supervision, environnements | 🟡 | aucun secret dans Git ✅ ; le reste relève de l'exploitation |
| TD11 | Connecteurs POS | 🟡 | registre ✅ ; aucun connecteur de fournisseur réel |

## 3. Journal des décisions (Partie C)

Aucun point n'est tranché dans le document v3.2 lui-même (P2, P3 et P5 sont partiellement validés : ✅ dans le PDF).
La colonne « Proposition » est une **proposition de travail, non validée**. Quand un point est tranché : mettre le statut à
« Décidé », la date et la personne, et mettre à jour le PDF.

| P | Statut | Proposition de travail |
|---|---|---|
| P1 | Ouvert | Rapprochement dans le Cloud ; l'edge n'envoie que des événements immuables et idempotents ; remises détectées pendant une panne POS ou Internet = `DATA_INCOMPLETE`, ré-évaluées ensuite ; retirer « événements de rapprochement POS » de R36.2 |
| P2 | Partiel | Quatre délais : fenêtre de recherche, grâce, délai de service (R10), limite de résolution tardive (24 h) ; plafond 30 min pour les deux premiers |
| P3 | Partiel | Statut final `UNRESOLVED_AT_CLOSE` ; horaires modifiés par le SuperAdmin seul |
| P4 | Ouvert | `POS_NOT_HANDED_OVER` désactivé par défaut, sans valeur financière ni alerte immédiate ; annulation/remboursement enregistrés au montant de la ligne, dans le rapport, sans alerte immédiate |
| P5 | Partiel | MAD et TTC par défaut |
| P6 | Ouvert | Seules les anomalies ouvertes au-dessus du seuil de confiance alertent ; `AMBIGUOUS`, `DATA_INCOMPLETE`, `PENDING_RECONCILIATION` en rapport seulement |
| P7 | Ouvert | Tableau de bord et e-mail vers l'OWNER ; MANAGER en option ; critères configurés par le SuperAdmin |
| P8 | Ouvert | MFA pour SUPER_ADMIN et OWNER ; STAFF sans accès par défaut ; matrice rôle × ressource × action à écrire |
| P9 | Ouvert | Menu copiable entre établissements (indépendant après copie), non partagé |
| P10 | Ouvert | Suspension : l'edge continue et met en file, alertes en pause, lecture seule puis verrouillage après un délai |
| P11 | Ouvert | Photos 30–90 jours, événements 13 mois ; conformité CNDP à valider avec un juriste |
| P12 | Ouvert | Sauvegarde quotidienne, rétention 14–30 jours, RPO 24 h, RTO 4–8 h, test de restauration mensuel ; file edge ≥ 72 h |
| P13 | Ouvert | R13 existe en v3.2 (horaires, fin de service) ; seule R40 manque |

## 4. Prochains lots (ordre proposé)

1. **Fait dans ce lot** : spec dans le dépôt, traçabilité, acceptation des statuts de ligne POS actifs et impayés (R5).
2. Catégories canoniques et valeurs par défaut v3.2 (R2, R8.2) — demande de décider le sort de `soft_drink` (boisson froide ou boisson emballée ?).
3. Machine à états et anomalies typées (R4, R9–R12) — dépend de P1, P4, P6.
4. Menu et compositions (R3, R28–R31).
5. Cycle de rapprochement branché sur la base (R1, R11–R13, R19–R20, R32).
6. Rôles, SuperAdmin, tenants, abonnements (R23–R26) — dépend de P8, P10.
