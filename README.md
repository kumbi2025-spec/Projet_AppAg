# Baptism Candidate Archiving API

API backend Node/Express pour archiver des candidats au baptême avec MongoDB.

## Installation

1. Copier `.env.example` en `.env`
2. Installer les dépendances :

   npm install

3. Démarrer MongoDB localement ou utiliser une URI MongoDB Atlas.
4. Lancer l'application :

   npm run dev

5. Ouvrir le navigateur avec :

   http://localhost:4000

## Front-end

L'interface front-end est servie depuis le dossier `public/` et utilise l'API pour:
- charger la liste des candidats
- ajouter un nouveau candidat

## Routes

- `GET /api/candidates` : liste tous les candidats
- `GET /api/candidates/:id` : récupère un candidat
- `POST /api/candidates` : crée un candidat
- `PUT /api/candidates/:id` : met à jour un candidat
- `DELETE /api/candidates/:id` : supprime un candidat
- `GET /api/candidates/stats/summary` : statistiques de candidats

## Exemple de modèle de candidat

```json
{
  "nom": "Kabila",
  "postnom": "Jean",
  "prenom": "Pierre",
  "dateDeNaissance": "2000-05-15",
  "lieuDeNaissance": "Kinshasa",
  "dateDeBapteme": "2026-04-20",
  "lieuDeBapteme": "Paroisse St. Paul",
  "parrain": "Michel Mwamba",
  "marraine": "Sophie Kimbi",
  "observations": "Prévu pour le baptême de Pâques."
}
```

## Notes

- Le modèle conserve les champs en français comme dans l'interface.
- Utiliser `MONGODB_URI` dans `.env` pour connecter la base de données MongoDB.
