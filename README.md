# Vol Nantes / Rennes – Tunis · Veille des prix 2027

Application autonome de veille des prix pour un voyage à Tunis, pour **2 personnes**, en **euros**, prix cible **600 €**.

Trois semaines candidates en 2027, gardées en parallèle :

- **Février** : départ samedi 20 ou dimanche 21 février, retour vendredi 26, samedi 27 ou dimanche 28 février.
- **Avril** : départ samedi 17 ou dimanche 18 avril, retour vendredi 23, samedi 24 ou dimanche 25 avril.
- **Juin** : départ samedi 19 ou dimanche 20 juin, retour vendredi 25, samedi 26 ou dimanche 27 juin — plus la variante départ 26/27 juin, retour 2, 3 ou 4 juillet.

Règles :

- **Nantes : vols directs uniquement.** Rennes : escales acceptées.
- Préférence : **Transavia direct au départ de Nantes, départ après 9 h** (pas de départ vers 6 h du matin). Retour tardif accepté.
- Les départs avant 9 h sont signalés en rouge dans la page.
- Horaires exacts aller et retour, prix total pour 2 personnes, source et date de chaque relevé.

## Fichiers

- `index.html` — l'application complète, un seul fichier autonome, sans ressource externe. Elle s'ouvre dans n'importe quel navigateur, y compris hors ligne après téléchargement.
- `README.md` — ce fichier.

## Mettre à jour les prix

Les données vivent dans l'objet JavaScript `DATA`, en haut du `<script>` de `index.html`.

1. Ouvrir `index.html` et repérer `const DATA = { ... }`.
2. Mettre à jour `updatedAt` avec la date du relevé.
3. Pour chaque semaine (`fevrier`, `avril`, `juin`, `juin-variante`), ajouter les options relevées dans le tableau `options`, par exemple :

```js
{
  airport: "Nantes",          // ou "Rennes"
  airline: "Transavia",
  stops: 0,                   // 0 = direct, sinon nombre d'escales
  outDate: "dimanche 20 juin 2027",
  outDepart: "17:15",         // format "HH:MM", sert au signalement avant 9 h
  outArrive: "18:45",
  backDate: "vendredi 25 juin 2027",
  backDepart: "08:15",
  backArrive: "11:50",
  priceEur: 328,              // prix total pour 2 personnes, en euros
  source: "Google Flights",
  checkedAt: "12 décembre 2026"
}
```

4. **Ne jamais inventer un prix.** Si une semaine n'a pas encore été relevée, laisser `"options": []` : la page affichera honnêtement « relevé en cours ».
5. Enregistrer, puis pousser le commit sur GitHub (`git add index.html && git commit -m "Relevé prix du <date>" && git push`). GitHub Pages republie automatiquement.

L'affichage se recalcule tout seul : meilleure option préférée en tête (Transavia direct Nantes départ après 9 h, la moins chère), meilleur prix par semaine et écart avec la semaine la moins chère, options préférées triées en premier, départs avant 9 h en rouge.

## Activer GitHub Pages

1. Pousser ce dossier dans un dépôt GitHub (branche `main`), avec `index.html` à la racine du dépôt.
2. Sur GitHub, ouvrir le dépôt → **Settings** → **Pages**.
3. Dans « Build and deployment », choisir **Deploy from a branch**, branche **`main`**, dossier **`/ (root)`**, puis **Save**.
4. Après une minute environ, la page est en ligne à l'adresse `https://<compte>.github.io/<dépôt>/`.

## Donnée de départ

Relevé vérifié le 12 décembre 2026 sur Google Flights : meilleure option de juin, Transavia direct Nantes → Tunis dimanche 20 juin 2027, 17 h 15 → 18 h 45, retour vendredi 25 juin 8 h 15 → 11 h 50, **328 € pour 2 personnes**. Les autres semaines sont en « relevé en cours » tant qu'aucun prix vérifié n'y a été ajouté.

Les prix peuvent évoluer : revérifier avant toute réservation. Cette page ne réserve rien.
