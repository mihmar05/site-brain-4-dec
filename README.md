# Brain Institute, Spitalul Monza: pagini noi pentru braininstitute.ro

Pentru Bogdan. Paginile sunt HTML static, cu CSS și JS în fișier. Imaginile sunt în `img/`, cu nume optimizate pentru SEO.

## Actualizare 15 decembrie 2026

| Fișier | Ce s-a schimbat | URL propus |
|---|---|---|
| `Brain_Institute_A_Doua_Opinie.html` | Text nou în primul ecran și la întrebări frecvente | https://braininstitute.ro/second-opinion/ |
| `Brain_Institute_Glioblastom.html` | Foto nouă în header, secțiuni noi (diagnostic molecular, ziua operației, rezultate), întrebări frecvente specifice, recenzii text în locul video-ului | https://braininstitute.ro/glioblastom/ |
| `Brain_Institute_Glioblastom_Informatii_Complete.html` | Ghid complet, 21 de secțiuni, cu surse | https://braininstitute.ro/glioblastom/informatii-complete/ (de adăugat canonical) |
| `Brain_Institute_Link.html` | Pagina „link în bio” pentru TikTok și Instagram (noindex) | https://braininstitute.ro/link |

Cele 4 pagini sunt de sine stătătoare: imaginile sunt incluse în fișier.
Urcă `img/glioblastom-dr-sebastian-pavel-microscop.jpg` la braininstitute.ro/img/: e imaginea de preview (og:image) a paginii Glioblastom.

## De implementat acum (prioritate)

| Fișier | Pagină | URL propus (canonical deja setat) |
|---|---|---|
| `index.html` = `Brain_Institute_Neurochirurgie_Cerebrala.html` | Neurochirurgie cerebrală, pentru pacienți | https://braininstitute.ro/ (sau /neurochirurgie/) |
| `Brain_Institute_Pagina_Sunt_Medic.html` | Sunt medic | https://braininstitute.ro/medici |
| `Brain_Institute_Pagina_Sunt_Student.html` | Sunt student | https://braininstitute.ro/studenti |
| `Brain_Institute_Dr_Anca_Visan.html` | Dr. Anca Vișan | https://braininstitute.ro/dr-anca-visan/ |
| `Brain_Institute_Pagina_Meningiom.html` | Meningiom | https://braininstitute.ro/meningiom/ |
| `Brain_Institute_A_Doua_Opinie.html` | Second opinion (pagina e legată din toate cele de mai sus) | https://braininstitute.ro/second-opinion/ |

Dacă URL-urile live diferă, actualizează `<link rel="canonical">` și `og:` din `<head>`, apoi linkurile interne. Linkurile dintre pagini folosesc acum numele fișierelor (de ex. `Brain_Institute_Pagina_Meningiom.html`) și trebuie înlocuite cu URL-urile finale.

Celelalte fișiere HTML (Glioblastom, Adenom hipofizar, pagini de medici, Ghidul pacientului, Prețuri etc.) sunt incluse ca să funcționeze linkurile. Urmează după.

## Redirecturi 301

- Paginile vechi cu același subiect → URL-urile de mai sus. De exemplu, vechea pagină de meningiom trebuie să ajungă la /meningiom/, nu să rămână pagină dublă.
- Nicio pagină nu trebuie să rămână fără H1. Pagina actuală /neurochirurgie nu are H1.

## documente.braininstitute.ro (pagina „Trimite investigațiile”)

Pagina live a fost verificată pe 7 decembrie 2026. Pe lângă cele 4 puncte de mai jos, trebuie făcute următoarele:

- **Primul ecran:** titlul, paragraful și cele 3 repere se înlocuiesc cu cele din model:
  - titlul „Opinia gratuită a neurochirurgilor, pentru afecțiunile creierului”;
  - paragraful cu RMN-ul cerebral;
  - reperele „Ce trimiți / Cine răspunde / Urgențe”.

  Cine vine din reclamele Meta trebuie să înțeleagă din primul paragraf că pagina e pentru afecțiuni ale creierului și că are nevoie de un RMN al capului.
- **Caseta „Cine suntem”** se adaugă din model.
- **Formularul trebuie să înceapă mai sus.** Acum primul câmp e la aproape 3 ecrane de derulare pe telefon. În model:
  - lista „Înainte să începi” e pliabilă, în pasul 3;
  - textul cu call center-ul e în subsolul paginii;
  - „Cine suntem” vine după formular.
- **Trimiterea se face de pe calculator.** Fișierele RMN sunt prea mari pentru telefon, așa că pagina o spune din primul ecran. Încărcarea imaginilor RMN sau CT rămâne obligatorie.
- **Modelul complet** e în `Brain_Institute_Trimite_Investigatiile_Propunere.html`: structura, textele, designul și câmpurile.
- **Măsurarea:** Meta Pixel nu se vede în pagină; apar doar GTM și Google Analytics. Pentru reclamele Meta e nevoie de:
  - Pixel + Conversions API;
  - un eveniment `Lead` la trimiterea reușită a formularului;
  - aceeași conversie trimisă și în GA4.
- **SEO tehnic:**
  - un singur H1; acum există un H1 ascuns, „Trimite documentele medicale”;
  - meta description și og:title / og:description / og:image, ca linkul să arate bine pe WhatsApp și Facebook;
  - titlul paginii: „Opinia gratuită a neurochirurgilor, pentru afecțiunile creierului | Brain Institute”.
- **Acreditările SRC se scriu în română în textul vizibil:** Centru de Excelență în Neurochirurgie și Centru de Excelență în Chirurgie Minim Invazivă. Denumirile în engleză rămân doar în alt.
- **Mesajele de la încărcarea fișierelor** („Accepted file types…”, „Max. file size…”) trebuie traduse în română.
- **Designul trebuie aliniat la brand:**
  - font Roboto (acum Poppins, Inter și Myriad);
  - pătrate, nu cercuri sau butoane complet rotunjite;
  - fără gradientul verde-albastru din titlu;
  - culorile #055FA4, #14284B, #BBE2F9, #F4F8FC.

### Din propunerea inițială


Modelul este în `Brain_Institute_Trimite_Investigatiile_Propunere.html`. De făcut în formularul real:

1. **Câmp nou, înainte de „Numele complet”:** „Cine trimite investigațiile *”, cu două opțiuni:
   - „Sunt pacient sau aparținător”;
   - „Sunt medic”.

   Câmpul e obligatoriu.
2. **Link-ul `?sursa=medic`:** când URL-ul conține `?sursa=medic`, se bifează automat „Sunt medic”. Pagina „Sunt medic” trimite la https://documente.braininstitute.ro/?sursa=medic.
3. **Subiectul e-mailului:** cazurile trimise de medici primesc în subiect eticheta **[MEDIC]**, ca să fie preluate primele.
4. **Timpi de răspuns afișați:**
   - medici: în cel mult 24 de ore;
   - pacienți: în cel mult 48 de ore;
   - cazurile urgente sunt preluate cu prioritate.

## Formulare și e-mailuri

- **Sunt student:** formularul trimite acum prin `mailto:` la contact@braininstitute.ro. Trebuie un backend real, tot spre contact@braininstitute.ro.
- **Sunt medic, „Programați o vizită”:** trimite acum prin `mailto:` la marketing@braininstitute.ro. Adresa de destinație se confirmă cu Miha.
- **Numerele de WhatsApp nu apar niciodată pe site.** Contacte publice: 021 9968, nch@braininstitute.ro, documente.braininstitute.ro.

## Tehnic

- **Creierul 3D** de pe Meningiom folosește three.js r128 de pe cdnjs (`https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`):
  - se încarcă doar când secțiunea intră în ecran;
  - fără WebGL, rămâne doar lista;
  - dacă CSP-ul site-ului restricționează scripturile, adaugă cdnjs.cloudflare.com.
- **Video-urile YouTube** se încarcă doar la click, de pe youtube-nocookie.com.
- **Fontul** e Roboto, de pe Google Fonts.
- **Datele structurate JSON-LD** sunt în `<head>`: MedicalWebPage, MedicalClinic, Physician, FAQPage, BreadcrumbList. Verifică după publicare cu Rich Results Test.
- **Imaginile** sunt JPEG optimizate (max. 1600 px), iar cele sub primul ecran au `loading="lazy"`. Pe server se pot converti în WebP.
- **Ținta de viteză:** Core Web Vitals în verde pe mobil.
