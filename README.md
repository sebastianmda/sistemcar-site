# sistemcar.ro

Site-ul SistemCar Service (tinichigerie, vopsitorie, daune RCA/CASCO), găzduit pe Netlify.

- `index.html` – pagina principală
- `rca.html` – oferta RCA (prin Transilvania Broker de Asigurare)
- `accident.html` – pagina la care duc codurile QR de pe card și sticker (sistemcar.ro/accident): sună, cere tractare cu locația pe WhatsApp, ghid în 5 pași
- Codurile QR duc la `sistemcar.ro/qr/rca`, `/qr/service`, `/qr/flota`; regulile sunt în `netlify.toml`. Sursa apare în mesajul de WhatsApp al clientului, ca „(cod: QR-RCA)”.
- `script.js` – meniu, formulare Netlify (cu micșorarea pozelor sub limita de 8 MB), ferestre legale
- `img/` – pozele înainte/după și imaginea pentru distribuire

Formularele (`contact-daune`, `oferta-rca`, `contact-email`) sunt Netlify Forms.
Orice modificare urcată pe ramura `main` se publică automat, după ce repository-ul e legat de site în Netlify.
