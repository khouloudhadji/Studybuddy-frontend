# 🎓 StudyBuddy

StudyBuddy est une plateforme web qui aide les étudiants à trouver un binôme d’étude.  
Chaque utilisateur crée un profil, choisit ses matières maîtrisées et celles qu’il veut apprendre, indique ses disponibilités → et l’algorithme de matching propose les meilleurs "StudyBuddies".  
Les étudiants peuvent ensuite discuter via un chat en temps réel.

---

## 🚀 Features
- Création de compte et profil étudiant (authentification JWT).
- Gestion des matières maîtrisées et à apprendre.
- Algorithme de matching basé sur les matières + disponibilités.
- Chat en temps réel entre étudiants matchés.
- Déploiement cloud (Docker + GCP Cloud Run / AWS ECS).
- Pipeline CI/CD (GitHub Actions).

---

## 🛠️ Tech Stack
**Frontend**
- React + TailwindCSS

**Backend**
- Node.js (Express)
- PostgreSQL
- JWT Auth

**Cloud**
- Docker
- Google Cloud Run (ou AWS ECS)
- GitHub Actions (CI/CD)

---

## 📊 Schéma de la base de données (simplifié)
- **users** : id, nom, email, password_hash, niveau, dispo, ville
- **subjects** : id, name
- **user_subjects** : user_id, subject_id, type ("know"/"learn")
- **matches** : user1_id, user2_id, score
- **messages** : id, sender_id, receiver_id, content, timestamp

---

## 🏗️ Installation & lancement (local)
### Backend
```bash
cd studybuddy-backend
npm install
npm run dev
