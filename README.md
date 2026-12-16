# OntoPLC – Ontologie des lésions kystiques du pancréas

Projet académique en binôme (Mamadou Racine Diallo & Zineb Ahmidou), encadré par le Pr Slim Hammadi.

## Objectif
Représenter de façon structurée et interrogeable les connaissances médicales sur les lésions kystiques du pancréas (types de lésions, caractéristiques radiologiques, diagnostic, potentiel malin, traitements), afin d'illustrer l'intérêt des ontologies comme support à l'aide à la décision.

## Outils
- **Protégé 5.x**, langage **OWL 2 DL**
- Requêtes **SPARQL**
- Règles **SWRL**
- Visualisation du graphe (OWLViz)

## Démarche
1. Définition des concepts principaux et hiérarchisation en classes
2. Création des sous-classes et des instances représentatives
3. Propriétés de données (attributs numériques, booléens, textuels)
4. Propriétés d'objets (relations entre classes)
5. Création de cas patients (assertions de données et d'objets)
6. Interrogation par requêtes SPARQL
7. Règles SWRL pour modéliser des logiques médicales

## Modélisation
- **Classes principales** : Antecedent, Consequences, Cystic_features, Diagnostic, Diseases, Patient, Symptoms, Treatment
  - Antecedent → habitudes de vie (alcool, tabac), antécédents familiaux, antécédents personnels (médicaux, chirurgicaux)
  - Cystic_features → calcification, contours, localisation, résultats IRM
  - Diagnostic → potentiel malin (bénin, malin, borderline), type de lésion pancréatique
  - Treatment → traitement médical (abstention, drainage, surveillance), chirurgie du pancréas
- **Propriétés de données** (ex.) : `has_age` (Patient → xsd:integer), `has_size` (Size_of_Cystic → xsd:decimal), `has_resulted_CA19_9_test` (CA19_9 → xsd:decimal)
- **Propriétés d'objets** (ex.) : `is_sick_by`, `has_diagnosed`, `has_malignant_potential`, `has_treated_by`
- **Instances patients** fictives décrites par âge, sexe, marqueurs biologiques (CA125, CA19-9, CEA), taille du kyste, antécédents, diagnostic et traitement

## Exemple de requête SPARQL
Patients de plus de 60 ans :
```sparql
PREFIX ontoplc: <http://www.semanticweb.org/mamad/ontologies/2023/10/OntoPLC#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
SELECT ?Patient ?Age
WHERE {
  ?Patient a ontoplc:Patient .
  ?Patient ontoplc:has_age ?Age .
  FILTER(xsd:integer(?Age) > 60)
}
```

## Compétences mobilisées
Représentation des connaissances · web sémantique (OWL, SPARQL, SWRL) · modélisation de données médicales · Protégé
