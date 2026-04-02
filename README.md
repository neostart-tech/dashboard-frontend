# Neo Start Technology - Base Standard Frontend

Ce projet est la base frontend de **Neo Start Technology**. Il propose un tableau de bord (dashboard) admin complet et standardisé pour gérer les aspects fondamentaux des projets clients.

Il est conçu pour être facilement adaptable, esthétique et performant, utilisant les dernières technologies Vue.js/Nuxt.

---

## 🛠 Structure Technique

Le projet repose sur le framework **Nuxt.js** avec une architecture modulaire.

### 📚 Stack Technologique

- **[Pinia](https://pinia.vuejs.org/)** : Gestion d'état fluide et réactive.
- **[Nuxt-toast](https://nuxt.com/modules/izi-toast)** : Système de notifications élégant pour les feedbacks utilisateurs.
- **[QuillJS](https://quilljs.com/)** : Éditeur de texte riche (WYSIWYG) pour la gestion du contenu (blog, services).
- **[Vue3-Datatable](https://vue3-datatable-document.vercel.app/?ref=madewithvuejs.com)** : Tableaux de données puissants avec tri, recherche et pagination.
- **[SweetAlert2](https://sweetalert2.github.io/#download)** : Boîtes de dialogue et alertes premium.
- **[TailwindCSS](https://tailwindcss.com/)** : Framework CSS utilitaire pour un design moderne et responsive.

---

## 🚀 Fonctionnalités du Dashboard Admin

Le dossier `app/pages/admin/` contient toutes les vues pré-configurées. Vous pouvez les modifier ou en ajouter de nouvelles selon les besoins du projet.

1. **👥 Gestion des Admins** : Liste, création et modification des comptes administrateurs et superadministrateurs.
2. **📝 Blog & Images** : Gestion complète des articles de blog avec intégration de QuillJS et gestion des images de couverture.
3. **💼 Services** : Présentation et gestion des services proposés par l'agence/client.
4. **📞 Contacts & Réseaux** : Mise à jour dynamique des coordonnées de contact et des liens vers les réseaux sociaux.
5. **✉️ Messagerie** : Consultation et gestion des messages reçus via le formulaire de contact, avec suivi du statut (lu/non-lu).
6. **⚙️ Paramètres Profil** : Modification du mot de passe et des informations de l'administrateur connecté.
34: 7. **🔐 Authentification Avancée** : Système complet de mot de passe oublié et réinitialisation sécurisée par e-mail.

---

## 🎨 Personnalisation

### 🌈 Couleurs et Thème
Toutes les couleurs principales et le design global doivent être définis dans :
`file:///app/assets/css/main.css`
Modifiez les variables CSS ou les classes globales pour correspondre à la charte graphique de votre client.

### 🔗 Configuration Backend
Par défaut, le frontend communique avec l'API locale. Pour changer l'URL du backend (en production ou développement), modifiez le fichier :
`file:///nuxt.config.ts`
Dans la section `runtimeConfig.public` :
```typescript
runtimeConfig: {
  public: {
    apiBase: "https://votre-api-url.com/api",
    storageBase: "https://votre-api-url.com/storage",
  },
},
```

---

## 🏗️ Structure des Dossiers

- `/app/pages/admin` : Toutes les pages du tableau de bord.
- `/app/components` : Composants réutilisables (Sidebar, Navbar, Modals, etc.).
- `/stores` : Stores Pinia pour la gestion centralisée des données (Auth, Messages, Blogs, etc.).
- `/app/assets/css` : Fichiers de styles globaux.
- `/app/middleware` : Middlewares de navigation (ex: protection des routes admin).

---

## ⚙️ Installation & Lancement

1. Cloner le repository.
2. Installer les dépendances :
   ```bash
   npm install
   ```
3. Lancer le serveur de développement :
   ```bash
   npm run dev
   ```
4. Build pour la production :
   ```bash
   npm run build
   ```

---

## 🔗 Liens Utiles

- **Backend Repository** : [https://github.com/neostart-tech/dashboard-backend](https://github.com/neostart-tech/dashboard-backend)

---

## 📝 À propos de Neo Start Technology
Ce socle est maintenu pour garantir une cohérence technique sur tous nos projets et accélérer les phases de développement initiales.
