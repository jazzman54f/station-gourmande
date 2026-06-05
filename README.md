# Station Gourmande - Admin Panel

## 🍔 Système Complet de Gestion

Un panel d'administration puissant pour gérer le menu et les statistiques de Station Gourmande.

## ✨ Fonctionnalités

### 📊 Dashboard
- Statistiques de visites (totales et aujourd'hui)
- Nombre de produits actifs
- Suivi des réservations
- Graphique d'activité hebdomadaire

### 🍔 Gestion du Menu
- **Burgers**: Ajouter/Modifier/Supprimer avec prix Normal et Méga
- **Tacos**: Gestion complète des French Tacos
- **Boissons**: Gestion des boissons
- **Suppléments**: Gestion des extras (œufs, bacon, fromage, etc.)
- **Galerie**: Gestion des images

### 🔐 Sécurité
- Authentification par mot de passe
- Gestion de session
- Changement de mot de passe

### 💾 Données
- Stockage en localStorage (aucun serveur requis)
- Export en JSON
- Réinitialisation de données

## 🚀 Installation & Utilisation

### 1. Accès au Panel
```
http://yoursite.com/admin.html
```

### 2. Identifiants par défaut
- **Mot de passe**: `admin123`
- ⚠️ **À CHANGER ABSOLUMENT** dans le code (ligne ~1019)

### 3. Première connexion
1. Ouvrez `admin.html`
2. Entrez le mot de passe
3. Accédez au dashboard
4. Commencez à ajouter des produits

## 📝 Configuration

### Changer le mot de passe
Dans `admin.html`, trouvez cette ligne:
```javascript
const ADMIN_PASSWORD = "admin123";
```

Remplacez par votre mot de passe sécurisé:
```javascript
const ADMIN_PASSWORD = "VotreMotDePasse123!";
```

## 🔄 Synchronisation avec le Site Principal

Pour que les changements du panel s'affichent sur le site, ajoutez ce code à la fin de `Index.html`:

```javascript
<script>
  // Sync admin data with main website
  function syncAdminData() {
    try {
      const db = JSON.parse(localStorage.getItem("station_gourmande_db"));
      if (!db) return;

      // Sync burgers
      if (db.burgers && db.burgers.length > 0) {
        const burgerGrid = document.querySelector("#burgerGrid");
        if (burgerGrid) {
          burgerGrid.innerHTML = db.burgers.map(burger => `
            <article class="menu-card reveal-card">
              <div class="menu-photo">
                <img src="${burger.img}" alt="${burger.name}" loading="lazy">
                <span class="price-pill">${burger.normal}</span>
              </div>
              <div class="menu-card-body">
                <h4>${burger.name}</h4>
                <p>${burger.desc}</p>
                <div class="badges">${(burger.badges || []).map(b => `<span class="badge">${b}</span>`).join("")}</div>
              </div>
            </article>
          `).join("");
        }
      }
    } catch (e) {
      console.log("Admin sync not available");
    }
  }

  window.addEventListener("DOMContentLoaded", syncAdminData);
</script>
```

## 📦 Structure des Données

### Format Burger
```javascript
{
  id: "timestamp",
  name: "CLASSIC DELIGHT",
  desc: "Description du burger",
  normal: "11.3DT",
  mega: "13DT",
  img: "https://example.com/image.jpg",
  badges: ["⭐ Coup de cœur", "🧀 Fromage"]
}
```

### Format Taco/Boisson
```javascript
{
  id: "timestamp",
  name: "TACOS CLASSIQUE",
  desc: "Description",
  price: "10.9DT",
  img: "https://example.com/image.jpg",
  badges: ["🧀 Fromage"]
}
```

### Format Supplément
```javascript
["Œufs", "1DT"]
```

### Format Galerie
```javascript
{
  id: "timestamp",
  name: "Burger Barbe-Cute",
  img: "https://example.com/image.jpg"
}
```

## 🎨 Thème

Le panel utilise le même thème que le site principal:
- **Orange primaire**: #e8400a
- **Jaune accentu**: #ffc107
- **Vert succès**: #7ed957
- **Rouge erreur**: #ff4444
- **Dark mode**: Activé par défaut

## 📱 Responsive

Le panel est fully responsive:
- Desktop: Barre latérale complète
- Mobile: Navigation inférieure
- Tablette: Interface adaptée

## 💡 Conseils

1. **Images**: Utilisez des URLs d'images valides (ex: Pexels, Pixabay)
2. **Backups**: Exportez régulièrement vos données
3. **Sécurité**: Changez le mot de passe par défaut
4. **Badges**: Utilisez des emojis pour les badges (⭐, 🌶, 🧀, etc.)

## 🔗 Intégration

L'admin panel fonctionne en standalone grâce à localStorage. Aucune base de données ou serveur requis.

## 📞 Support

Pour toute question ou problème, contactez l'équipe Station Gourmande.

---

**Station Gourmande** - Parce que chaque burger mérite d'être une expérience. 🍔✨