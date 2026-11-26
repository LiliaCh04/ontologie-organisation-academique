# Ontologie de l'organisation académique de l'UMMTO

## Présentation

Ce projet consiste à concevoir une ontologie décrivant l'organisation académique et pédagogique d'un département universitaire dans le contexte de l'Université Mouloud Mammeri de Tizi Ouzou (UMMTO) . Elle a été developpé dans le but l'aider les étudiants à choisir leur orientations selon les trois spécialités : Intelligence Articielle , CybeSécurité et Ingéniuerie des Systèmes Informatique en prenant compte leur centre d'interet et leur prérequis tout en précisant les métiers formés par chacune .

L'ontologie permet de représenter les principales entités du domaine, leurs propriétés et les relations qui les relient. Elle a été développée avec **Protégé**, enregistrée au format **OWL/RDF**, puis interrogée à l'aide de **SPARQL** dans **Apache Jena Fuseki**.

## Objectifs

- Modéliser les connaissances relatives à l'organisation académique .
- Définir les classes, les propriétés, les relations inverses et les contraintes de cardinalité .
- Représenter des individus et leurs relations .
- Vérifier la cohérence de l'ontologie avec le raisonneur de Protégé .
- Interroger les données avec des requêtes SPARQL .
- Relier certaines ressources locales à des ressources ouvertes de Wikidata .
- Illustrer l'interopérabilité au moyen d'une requête SPARQL fédérée .

## Domaine couvert

L'ontologie représente notamment les concepts suivants :

- Département
- Spécialité
- Semestre
- Unité d'enseignement (UE)
- Module
- Enseignant
- Responsable de formation
- Étudiant
- Projet
- Soutenance
- Métier
- Compétence
- Centre d'interet 
- Prérequis 
- Diplome

Les relations permettent, entre autres, de décrire les spécialités proposées par un département, la composition des spécialités en semestres, les UE d'un semestre, les modules d'une UE, les enseignants associés aux modules et les responsables des spécialités .

## Technologies utilisées

- **Protégé** : création et édition de l'ontologie
- **OWL** : représentation formelle de l'ontologie
- **RDF / RDF/XML** : représentation et échange des données
- **SPARQL** : interrogation des données
- **Apache Jena Fuseki** : chargement des données RDF et exécution des requêtes SPARQL
- **Wikidata** : source externe de données ouvertes

## Interconnexion avec Wikidata

Des liens `rdfs:seeAlso` ont été ajoutés aux individus représentant les spécialités afin de les associer à des ressources Wikidata :

| Spécialité locale | Individu | Ressource Wikidata |
|---|---|---|
| Intelligence Artificielle | `Sp1` | [Q11660](https://www.wikidata.org/entity/Q11660) |
| Ingénierie des Systèmes d'Information | `Sp2` | [Q121182](https://www.wikidata.org/entity/Q121182) |
| CyberSécurité | `Sp3` | [Q17233037](https://www.wikidata.org/entity/Q17233037) |

Ces liens établissent des associations informatives entre les ressources locales et les ressources externes. Ils ne signifient pas que les deux ressources sont strictement identiques .

## Interrogation avec SPARQL

Le fichier RDF peut être chargé dans un dataset Apache Jena Fuseki afin d'exécuter des requêtes SPARQL sur les données de l'ontologie .

Dans l'environnement local utilisé pour le projet, l'endpoint de requête est :

```text
http://localhost:3030/ontology/query
```

> **Remarque :** cette adresse est une adresse locale. Elle fonctionne sur la machine où Fuseki est lancé et où le dataset `ontology` est chargé . Elle n'est pas un endpoint public accessible directement depuis Internet .

Des requêtes ont notamment été utilisées pour retrouver :

- les spécialités proposées par le département ;
- les spécialités correspondant à des centres d'intérêt ;
- les métiers et compétences associés aux spécialités ;
- les responsables des différentes spécialités .

### Requête fédérée avec Wikidata

L'interopérabilité avec Wikidata a été testée depuis Fuseki au moyen de la clause SPARQL `SERVICE` qui interroge l'endpoint distant de Wikidata :

```sparql
SERVICE <https://query.wikidata.org/sparql> {
    ...
}
```

La requête fédérée utilisée dans le projet associe explicitement les individus locaux `Sp1`, `Sp2` et `Sp3` aux ressources Wikidata correspondantes et récupère leurs libellés en français. Elle combine ainsi les données locales de l'ontologie et les données ouvertes de Wikidata .

## Publication

Le fichier de l'ontologie est hébergé dans ce dépôt GitHub afin de faciliter son accès et son téléchargement :

**Dépôt du projet :**  
https://github.com/LiliaCh04/ontologie-organisation-academique

GitHub assure l'hébergement du fichier OWL/RDF . L'interrogation SPARQL est réalisée séparément avec Apache Jena Fuseki .

## Utilisation

1. Télécharger le fichier OWL/RDF depuis ce dépôt .
2. Ouvrir Protégé et charger le fichier pour consulter ou modifier l'ontologie . 
3. Pour exécuter des requêtes, lancer Apache Jena Fuseki .
4. Créer ou sélectionner le dataset `ontology` .
5. Charger le fichier RDF dans ce dataset .
6. Ouvrir l'interface de requête SPARQL de Fuseki et exécuter les requêtes du projet .

## État du projet

Le projet comprend la modélisation de l'ontologie, sa vérification dans Protégé, son interrogation avec SPARQL dans Fuseki, sa publication sur GitHub et un test d'interconnexion fédérée avec Wikidata .
L'endpoint Fuseki utilisé pendant les tests est local ; son déploiement sur un serveur public n'est pas inclus dans cette configuration .  
