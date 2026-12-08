# danderyd-saluhall

Statisk Webflow-export som deployas från main till produktion.

- Cache: filer i /images sparas 7 dagar och /css och /js 1 dag i besökarnas webbläsare (vercel.json). Ska en ändrad bild eller CSS synas direkt för återkommande besökare: ge filen ett nytt namn.
- robots.txt spärrar Ahrefs och Semrush (kostar requests utan nytta). sitemap.xml listas manuellt: lägg till nya sidor där.
