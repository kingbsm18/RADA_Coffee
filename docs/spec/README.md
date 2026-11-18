# Spécification de référence

**Source normative : `RADA_COFFEE_Business_Rules_v3.2.pdf`** (« consolidation compacte de la V2, draft pour validation »,
39 règles R1–R39, décisions techniques TD1–TD11, 13 points à valider P1–P13).

- Le PDF est conservé tel quel : c'est lui qui fait foi. Le texte ne doit pas être recopié ailleurs (il dériverait).
- `docs/business_rules.md` est la **vue d'implémentation** : pour chaque règle, son état dans le code, les tests qui la couvrent,
  et le journal des décisions P1–P13.
- Toute évolution de la spec = nouvelle version du PDF + mise à jour de `docs/business_rules.md` dans le même commit.
- Ancienne numérotation : le code et les tests écrits avant cette mise à jour citent des règles « R1–R13 » issues d'un
  document antérieur (voir `docs/archive/business_rules_v2-context.md`). Ces numéros **ne correspondent pas** à ceux de la v3.2.
  Correspondance dans `docs/business_rules.md`, section 1.
