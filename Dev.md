# Langage utilisé

Api : Golang

BDD : MySql

Front/Back : Next.Js

## Lancer le projet : 

1. Cloner le git 
2. Ouvrer deux terminal 
3. Le 1er terminal pour l'api:
4. Aller dans la racine du dossier Api 
5. Puis faite un go run main.go

ou :
- `docker build -t geoguessr_api .`
- ` docker run -d -p 7000:7000 geoguessr_api `

Votre api est lancé sur le lien 'http://localhost:7000/'

6. Le 2eme terminale pour le Front/Back
7. Aller dans la racine du dossier geoguessr 
8. Exécuter npm i dans le terminale
9. Exécuter npm run dev dans le terminale

Votre App est lancé sur le lien 'http://localhost:3000/'

***

# Api
Lancer l'Api 

Effectuer `go run main.go` dans le dossier Api 

ou :
- `docker build -t geoguessr_api .`
- ` docker run -d -p 7000:7000 geoguessr_api `

Votre api est lancé sur le lien 'http://localhost:7000/'

***

## Salle 
### GET
`http://localhost:7000/salle` --> La requête renvoie toutes les donnée des salle de la basse de donné.

`http://localhost:7000/salle/{id}` --> La requête renvoie toutes les donnée de la salle correspondant a l'id.
### POST
`http://localhost:7000/salle` --> La requête crée une salle dans la basse de donnée.

A envoyer dans le body de la requête 
```json 
{
"name": "yo",
"cordinnates_x": 15.2,
"cordinnates_y": 12.6,
"floor": 2,
"disponibility": true,
"photo": "uploads/c.png"
}
```
### PUT
`http://localhost:7000/salle/{id}` --> La requête crée une salle dans la basse de donnée.

A envoyer dans le body de la requête 
```json 
{
"name": "yo",
"cordinnates_x": 15.2,
"cordinnates_y": 12.6,
"floor": 2,
"disponibility": false
"photo": "uploads/c.png"
}
```
### DELETE
`http://localhost:7000/salle/{id]` --> La requête supprime la salle de la base de donnée.

***

## Score 
### GET
`http://localhost:7000/score` --> La requête renvoie toutes les donnée des scores de la basse de donné.

`http://localhost:7000/score/{id}` --> La requête renvoie toutes les donnée de du score correspondant a l'id.
### POST
`http://localhost:7000/score` --> La requête crée le score dans la basse de donnée.

A envoyer dans le body de la requête 
```json 
{
"name": "yo",
"score" : 10
}
```
### PUT
`http://localhost:7000/score/{id}` --> La requête update le score correspondant a l'id dans la basse de donnée.

A envoyer dans le body de la requête 
```json 
{
"name": "yo",
"score" : 20
}
```
### DELETE
`http://localhost:7000/score/{id]` --> La requête supprime le score de la base de donnée.

***
## image
### GET
`http://localhost:7000/image/{id}` --> La requête renvoie l'image associer a l'id de la table room 

***

***
## admin
### POST
`http://localhost:7000/admin` --> La requête envoie le username et le mdp pour que l'utilisateur se connecte.

A envoyer dans le body de la requête 
```json 
{
"username": "user1",
"password" : "test"
}
```