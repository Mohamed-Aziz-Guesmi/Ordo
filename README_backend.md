# Backend de gestion des données

Contribution backend au projet de recherche opérationnelle sur la maintenance
et l’optimisation d’un data center existant.

## Rôle

Le backend prépare et contrôle les données, crée des scénarios indépendants et
exporte les résultats fournis par le pipeline. Il ne lance pas les modèles
d’optimisation et ne dépend ni de Gurobi ni de Streamlit.

## Fichiers

- `data_handler.py` : fonctions publiques de validation, d’import, de scénario
  et d’export.
- `tests/test_data_handler.py` : tests automatisés du backend.
- `exemples/exemple_commun.json` : données JSON de référence.
- `data/` : les quatre tables CSV et `settings.json`.

## Fonctions fournies

- `validate_data(data)` vérifie la structure, les champs obligatoires, les
  identifiants, les références, les matrices complètes et les domaines
  numériques. Elle renvoie une liste d’erreurs, vide si les données sont
  valides, et ne modifie pas l’entrée.
- `load_json(source)` importe des données JSON depuis du texte ou des octets
  UTF-8 et renvoie les données validées.
- `load_csv(files, period_duration_hours)` importe les quatre CSV, conserve
  les identifiants textuels et l’ordre des périodes, puis valide les données.
- `apply_scenario(data, changes)` applique les multiplicateurs de demande et
  de tarif ou les changements de paramètres de maintenance à une copie
  indépendante des données.
- `export_results(data, results)` renvoie un ZIP contenant les données
  d’entrée, les résultats et les CSV disponibles. L’archive indique également
  si l’export est partiel.

Les fonctions d’import et de scénario signalent les données ou changements
invalides par `ValueError`.

## Exécuter les tests backend

Utiliser Python 3.13. Les tests du gestionnaire n’exigent aucune dépendance
externe. Depuis la racine du dépôt :

```powershell
py -3.13 -m unittest discover -s tests -p test_data_handler.py -v
```

Résultat vérifié : **11 tests réussis** avec Python 3.13.17.
