# thehithouse.dk

Statisk udgave af The Hit House' hjemmeside. Ren HTML og CSS, intet build-trin og ingen afhængigheder.

- `index.html` – hele siden (tekst, CSS og JavaScript til bandet og bookingen)
- `assets/` – billeder, skrifttyper og ikoner
- `404.html`, `robots.txt`, `sitemap.xml`

Ret teksten direkte i `index.html`. Se siden lokalt med `python3 -m http.server`.

## Udgiv med GitHub Pages

1. Settings → Pages → *Deploy from a branch* → `main` / `(root)`.
2. Tjek siden på `https://<brugernavn>.github.io/<repo>/`.
3. Skriv `thehithouse.dk` under *Custom domain*.
4. Ret DNS hos domæneudbyderen: fire A-records for `thehithouse.dk` til
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
   og en CNAME for `www` til `<brugernavn>.github.io`.
   Fjern gamle A/AAAA-records for selve domænet, men **lad MX- og TXT-records være**, da de styrer mailen.
   Peger MX på `thehithouse.dk` selv, så flyt den til et navn, der stadig peger på mailserveren, først.
5. Slå *Enforce HTTPS* til, når certifikatet er klar.

Behold WordPress-siden, til den nye side kører på domænet.

Skrifttyperne Work Sans og Saira er udgivet under SIL Open Font License, Permanent Marker under Apache License 2.0.
