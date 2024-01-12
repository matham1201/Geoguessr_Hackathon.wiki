# Api
Lancer l'Api 
- `docker build -t geoguessr_api .`
- ` docker run -d -p 7000:7000 geoguessr_api `
Votre api est lancé sur le lien 'http://localhost:7000/'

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

