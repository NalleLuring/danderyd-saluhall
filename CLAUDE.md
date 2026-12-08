# danderyd-saluhall

Statisk Webflow-export som deployas från main till produktion.

- Cache: filer i /images sparas 7 dagar och /css och /js 1 dag i besökarnas webbläsare (vercel.json). Ska en ändrad bild eller CSS synas direkt för återkommande besökare: ge filen ett nytt namn.
- robots.txt spärrar Ahrefs och Semrush (kostar requests utan nytta). sitemap.xml listas manuellt: lägg till nya sidor där.
- Hybrid (dec 2026): www.danderydssaluhall.se serveras från Cloudflare Pages (projektet danderyd-saluhall på Severals Cloudflare-konto). GitHub Action .github/workflows/cloudflare-pages.yml publicerar dit vid varje push till main (kräver hemligheten CLOUDFLARE_API_TOKEN i repot). _headers och _redirects speglar vercel.json. DNS och mejl ligger kvar hos Websupport. Vercel-projektet finns kvar för huvuddomänen, som skickar vidare till www. Ändras cache eller omskrivningar: uppdatera både vercel.json och _headers/_redirects.
