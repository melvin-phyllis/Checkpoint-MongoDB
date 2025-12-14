# Checkpoint MongoDB - Contactlist CRUD

## Objectif
Pratiquer les operations CRUD avec MongoDB en utilisant une collection de contacts.

## Mise en place
- Ouvrir `mongosh`.
- Se placer sur la base `contact` (cree automatiquement lors du premier insert) : `use contact`.
- Inserer les 5 documents initiaux :
```javascript
db.contactlist.insertMany([
  { "Last name": "Ben", "First name": "Moris", Email: "ben@gmail.com", age: 26 },
  { "Last name": "Kefi", "First name": "Seif", Email: "kefi@gmail.com", age: 15 },
  { "Last name": "Emilie", "First name": "brouge", Email: "emilie.b@gmail.com", age: 40 },
  { "Last name": "Alex", "First name": "brown", age: 4 },
  { "Last name": "Denzel", "First name": "Washington", age: 3 }
])
```

## Requetes executees
- Lister tous les contacts : `db.contactlist.find()`
- Recuperer un contact par id (exemple) : `db.contactlist.findOne({ _id: ObjectId("693e30caf302fd5c7cde23b1") })`
- Filtrer par age > 18 : `db.contactlist.find({ age: { $gt: 18 } })`
- Filtrer par age > 18 et prenom contenant "ah" (regex insensible a la casse) :
```javascript
db.contactlist.find({
  age: { $gt: 18 },
  "First name": { $regex: "ah", $options: "i" }
})
```
- Mettre a jour le prenom "Seif" -> "Anis" : `db.contactlist.updateOne({ "First name": "Seif" }, { $set: { "First name": "Anis" } })`
- Supprimer les contacts de moins de 5 ans : `db.contactlist.deleteMany({ age: { $lt: 5 } })`
- Reafficher la liste finale : `db.contactlist.find()`

## Resultats observes
- L update affiche `matchedCount: 1` et `modifiedCount: 1`.
- La suppression retourne `deletedCount: 2` (Alex et Denzel).
- La liste finale contient Moris (x2 si double insert), Anis, et Emilie.

## Captures d ecran
- `1-Display all the information about only one person using his ID.png`
- `2-Display all the contacts with an age 18.png`
- `3-Display all the contacts with an age18 and name containing ah.png`
- `4-Change the contact's first name fromKefi Seif to Kefi Anis.png`
- `5-Delete the contacts that are aged under 5.png`
- `6-Display all of the contacts list.png`

## Notes
- Les noms de champs utilises : "Last name", "First name", Email, age.
- Utiliser des regex insensibles a la casse (`$options: "i"`) pour eviter les soucis de casse.
- Chaque requete peut etre relancee pour verifier les etats apres mise a jour ou suppression.
