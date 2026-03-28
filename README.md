# SGBD
SGBD en Java avec architecture en couches (gestion du disque, mémoire tampon et requêtes). Projet développé dans le cadre de l'unité d'enseignement Bases de données avancées en licence d'informatique à l'Université Paris Cité

Ce SGBD implémente les couches fondamentales d'un moteur de base de données, allant de la gestion physique des fichiers sur le disque jusqu'à un interpréteur de commandes interactif de type SQL, en passant par la gestion de la mémoire cache et le traitement des requêtes via des opérateurs d'algèbre relationnelle.

Fonctionnalités principales--------------------------------------------------------------------------------------------------------------------------------

- Allocation, lecture et écriture de pages de données sur le disque via un DiskManager.

- Mise en cache des pages en RAM avec politiques de remplacement configurables (LRU ou MRU) via le Buffer Manager.

- Sauvegarde et restauration automatiques des schémas de tables à l'aide du fichier database.save.

- Stockage optimisé des tuples dans des pages avec gestion des espaces libres et occupés.

- Traitement séquentiel des données avec filtrage et sélection de colonnes.

- Interpréteur de commandes permettant d'exécuter des requêtes de type SQL.


Architecture du projet-------------------------------------------------------------------------------------------------------------------------------------

Couche stockage (DiskManager, PageId) : Gère les fichiers binaires et l'allocation des pages brutes.

Couche mémoire (BufferManager, DBConfig) : Gère l'aller-retour des pages entre le disque et la RAM pour limiter les I/O.

Couche métadonnées (DBManager, Relation, ColumnInfo) : Gère le dictionnaire de données, les schémas des tables et la structure des pages de données.

Couche données (Record, RecordId) : Représente les tuples et leurs adresses physiques.

Couche exécution (IRecordIterator, SelectOperator, ProjectOperator) : Évalue les requêtes relationnelles.

Couche interface (SGBD) : Point d'entrée du programme traitant les commandes utilisateur.


Fichier de configuration-----------------------------------------------------------------------------------------------------------------------------------

Le SGBD nécessite un fichier de configuration config.txt pour s'initialiser. Ce fichier doit contenir les paramètres suivants :

dbpath : Chemin vers le dossier où les fichiers de données seront stockés (ex: ./DB).

pagesize : Taille d'une page en octets (ex: 4096).

dm_maxfilecount : Nombre maximum de fichiers de données gérés.

bm_buffercount : Nombre de pages maintenues simultanément en mémoire vive (RAM).

bm_policy : Algorithme de remplacement des pages en mémoire (LRU ou MRU).

Commandes supportées---------------------------------------------------------------------------------------------------------------------------------------

CREATE TABLECrée une nouvelle table avec son schéma (types supportés : INT, FLOAT, CHAR(x), VARCHAR(x)).CREATE TABLE table1 (id:INT, nom:VARCHAR(20))DROP TABLESupprime une table et ses données.

DROP TABLE table1DESCRIBE TABLESAffiche le schéma de toutes les tables existantes.

DESCRIBE TABLEAffiche le schéma d'une table spécifique.

INSERT INTO Insère un nouvel enregistrement dans une table.INSERT INTO table1 VALUES (1, "Alice")

APPEND INTOInsère massivement des enregistrements depuis un fichier externe ligne par ligne.APPEND INTO table1 ALLRECORDS (data.csv)

SELECTRécupère des données avec projection et conditions optionnelles.SELECT id, nom FROM table1 WHERE id > 0

UPDATEMet à jour des colonnes selon une condition.UPDATE table1 SET nom="Bob" WHERE id=1

DELETESupprime des enregistrements selon une condition.DELETE FROM table1 WHERE id=1

EXITSauvegarde l'état du catalogue, vide la mémoire tampon et arrête le SGBD.EXIT
