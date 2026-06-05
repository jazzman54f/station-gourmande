# Guide d'Intégration du Panel Admin

## 📋 Aperçu

Ce document explique comment intégrer le panel admin avec votre site Index.html.

## 🔗 Étapes d'Intégration

### 1. Ajouter le Lien d'Accès

Dans votre navigation (header), ajoutez un lien vers l'admin:

```html
<!-- Dans le footer ou la navigation -->
<a href="/admin.html" style="position: fixed; bottom: 20px; right: 20px; background: #e8400a; color: white; padding: 10px 20px; border-radius: 8px; text-decoration: none; z-index: 999; font-weight: 700;">Admin 🔒</a>
```

Ou masquez-le avec CSS et accédez-le directement:
```
https://yourdomain.com/admin.html
```

### 2. Synchronisation des Données

Ajoutez ce code **à la fin** de votre `Index.html` (avant `</body>`):

```javascript
<script>
  // Synchronise les données du panel admin avec le site principal
  function syncAdminData() {
    try {
      const db = JSON.parse(localStorage.getItem("station_gourmande_db"));
      if (!db) return;

      // Sync Burgers
      if (db.burgers && db.burgers.length > 0) {
        const burgerGrid = document.querySelector("#burgerGrid");
        if (burgerGrid) {
          burgerGrid.innerHTML = db.burgers.map(burger => `
            <article class="menu-card reveal-card" data-normal="${burger.normal}" data-mega="${burger.mega}">
              <div class="menu-photo">
                <img src="${burger.img}" alt="${burger.name}" loading="lazy">
                <span class="price-pill">${burger.normal}</span>
              </div>
              <div class="menu-card-body">
                <h4>${burger.name}</h4>
                <p>${burger.desc}</p>
                <div class="badges">${(burger.badges || []).map(b => `<span class="badge">${b}</span>`).join("")}</div>
                <button class="size-toggle" type="button" role="switch" aria-checked="false" aria-label="Choisir la taille pour ${burger.name}">
                  <span>NORMAL</span>
                  <span>MEGA CHEDDAR</span>
                </button>
              </div>
            </article>
          `).join("");
        }
      }

      // Sync Tacos
      if (db.tacos && db.tacos.length > 0) {
        const tacosGrid = document.querySelector("#tacosGrid");
        if (tacosGrid) {
          tacosGrid.innerHTML = db.tacos.map(taco => `
            <article class="menu-card reveal-card">
              <div class="menu-photo">
                <img src="${taco.img}" alt="${taco.name}" loading="lazy">
                <span class="price-pill">${taco.price}</span>
              </div>
              <div class="menu-card-body">
                <h4>${taco.name}</h4>
                <p>${taco.desc}</p>
                <div class="badges">${(taco.badges || []).map(b => `<span class="badge">${b}</span>`).join("")}</div>
              </div>
            </article>
          `).join("");
        }
      }

      // Sync Drinks
      if (db.drinks && db.drinks.length > 0) {
        const drinksGrid = document.querySelector("#drinksGrid");
        if (drinksGrid) {
          drinksGrid.innerHTML = db.drinks.map(drink => `
            <article class="menu-card reveal-card">
              <div class="menu-photo">
                <img src="${drink.img}" alt="${drink.name}" loading="lazy">
                <span class="price-pill">${drink.price}</span>
              </div>
              <div class="menu-card-body">
                <h4>${drink.name}</h4>
                <p>${drink.desc}</p>
                <div class="badges">${(drink.badges || []).map(b => `<span class="badge">${b}</span>`).join("")}</div>
              </div>
            </article>
          `).join("");
        }
      }

      // Sync Extras/Supplements
      if (db.extras && db.extras.length > 0) {
        const extrasGrid = document.querySelector("#extrasGrid");
        if (extrasGrid) {
          extrasGrid.innerHTML = db.extras.map(([name, price]) => `
            <div class="extra-item reveal-card">
              <strong>${name}</strong>
              <span>${price}</span>
            </div>
          `).join("");
        }
      }

      // Sync Gallery
      if (db.gallery && db.gallery.length > 0) {
        const galleryGrid = document.querySelector(".masonry");
        if (galleryGrid) {
          galleryGrid.innerHTML = db.gallery.map(item => `
            <a class="gallery-card reveal-card" href="https://www.instagram.com/stationgourmandesfax/" target="_blank" rel="noopener">
              <img src="${item.img}" alt="${item.name}" loading="lazy">
              <span class="gallery-overlay"><strong>${item.name}</strong></span>
            </a>
          `).join("");
        }
      }

      // Incrémenter les visites
      const stats = JSON.parse(localStorage.getItem("station_gourmande_stats")) || {totalVisits: 0, todayVisits: 0, dailyVisits: {}, reservations: []};
      stats.totalVisits = (stats.totalVisits || 0) + 1;
      const today = new Date().toISOString().split('T')[0];
      stats.dailyVisits = stats.dailyVisits || {};
      stats.dailyVisits[today] = (stats.dailyVisits[today] || 0) + 1;
      localStorage.setItem("station_gourmande_stats", JSON.stringify(stats));
    } catch (e) {
      console.log("Admin sync not available");
    }
  }

  // Appeler au chargement
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', syncAdminData);
  } else {
    syncAdminData();
  }
</script>
```

### 3. Ajouter les Réservations

Modifiez le code du formulaire de réservation dans Index.html:

```javascript
const form = document.querySelector("#reserveForm");
form.addEventListener("submit", (event) => {
  event.preventDefault();
  const formData = new FormData(form);
  const reservation = {
    name: formData.get("name"),
    phone: formData.get("phone"),
    date: formData.get("date"),
    time: formData.get("time"),
    people: formData.get("people")
  };
  
  // Sauvegarder la réservation
  const stats = JSON.parse(localStorage.getItem("station_gourmande_stats")) || {reservations: []};
  stats.reservations = stats.reservations || [];
  stats.reservations.push({
    ...reservation,
    id: Date.now().toString(),
    createdAt: new Date().toISOString()
  });
  localStorage.setItem("station_gourmande_stats", JSON.stringify(stats));
  
  const name = formData.get("name") || "gourmand";
  const formNote = document.querySelector("#formNote");
  formNote.textContent = `Merci ${name}, votre demande est prête. Appelez le +216 55 055 008 pour confirmation rapide.`;
  form.reset();
});
```

## 🔐 Sécurité

### Protéger le Panel

1. **Changez le mot de passe** (obligatoire)
2. **Utilisez HTTPS** pour le site
3. **Protégez avec htaccess** (optionnel):

```apache
# .htaccess dans le dossier du site
<Files "admin.html">
  Require all denied
  # Ou autoriser votre IP:
  # Allow from 192.168.1.1
</Files>
```

### Authentification avec Serveur (Avancé)

Pour une sécurité renforcée, implémentez une authentification serveur:

```javascript
// Avant d'accéder au panel
fetch('/api/verify-admin', {method: 'POST', credentials: 'include'})
  .then(r => r.json())
  .then(data => {
    if (!data.authenticated) {
      window.location.href = '/login';
    }
  });
```

## 📊 Voir les Statistiques

Visitez `/admin.html` et allez sur l'onglet "Dashboard" pour voir:
- Total des visites
- Visites d'aujourd'hui
- Nombre de produits
- Nombre de réservations
- Graphique d'activité

## 🔄 Export/Import des Données

### Exporter
1. Allez à Paramètres → Données
2. Cliquez "Exporter JSON"
3. Un fichier `.json` sera téléchargé

### Importer
Dans un nouveau navigateur ou après suppression de données:
```javascript
// Copier le contenu JSON dans la console du navigateur
const data = {...}; // Votre JSON
const db = JSON.parse(localStorage.getItem("station_gourmande_db"));
Object.assign(db, data);
localStorage.setItem("station_gourmande_db", JSON.stringify(db));
```

## ✅ Checklist d'Intégration

- [ ] Fichier `admin.html` copié
- [ ] Mot de passe changé
- [ ] Code de sync ajouté à Index.html
- [ ] Lien d'accès au panel ajouté (optionnel)
- [ ] Formule de réservation configurée
- [ ] Test avec un nouveau produit
- [ ] Vérification de l'affichage sur le site
- [ ] Export de test effectué
- [ ] HTTPS activé

## 🐛 Dépannage

### Les données ne se synchronisent pas
- Vérifiez que `localStorage` est activé
- Vérifiez les IDs des grilles (`#burgerGrid`, `#tacosGrid`, etc.)
- Vérifiez la console du navigateur pour les erreurs

### Le panel ne charge pas
- Vérifiez le chemin du fichier
- Vérifiez que le JavaScript est activé
- Vérifiez dans DevTools → Console

### Mot de passe oublié
- Modifiez la ligne `const ADMIN_PASSWORD` dans admin.html
- Changez par un nouveau mot de passe
- Rechargez la page

## 📞 Support

Pour plus d'aide, consultez le README.md ou contactez l'équipe.

---

**Bonne administration!** 🍔✨