# Nothing — Terms of Use (Draft) / Termeni de utilizare (Schiță)

**Produced by HyperQuedra. Draft version 0.1 — 2026-12-18. Draft only, not legal advice. Not yet for public release.**

This document has two parts with the same meaning: English first, then Romanian.

---

## ENGLISH

### 1. Draft/test status and acceptance

Nothing by HyperQuedra is a test version. It is still being built and checked. The current build was compiled and self-tested offline, but real-device Olm, Tor, biometric unlock, SQLCipher, camera, microphone, widget, and installer behaviour are not yet verified. Features may fail, change, or be removed. Do not use this test version for very important secrets.

By installing or using the app, you accept these terms. If you do not accept them, do not use the app. If a later public version has different terms, the terms shown with that version will apply.

### 2. What the service is / is not

Nothing is an Android 14 or newer private 1-to-1 test messaging app, in Romanian and English, with a black interface and a green dot. It is for private messages between two people who pair their phones directly.

It is not: a group chat, an AI service, a voice changer, an online-status service, a cloud service, a backup service, or an emergency service. Those features are not in the current scope. Do not rely on the app in an emergency.

### 3. Your duties: device, code, invite, content, lawful use

- Keep your phone safe, locked, and updated. Anyone who can unlock your phone and open the app may be able to read what is on it.
- Keep your 6-digit code secret. Do not share it.
- Only accept invites from people you know. Compare the fingerprint in person or by a trusted voice call, and tap Match only if it is exactly the same. An invite QR code or invite text expires after 5 minutes and can be used only once; if it expires, make a new one. If you see a key-change warning, stop and verify again before continuing.
- You are responsible for what you send. Send only content you have the right to send.
- Use the app only lawfully. Do not use it to harm, threaten, harass, defraud, or break the law.

### 4. Phones-only, Tor, and delivery limits

There is no chat server and no server postbox. Messages go phone to phone. The sender phone holds the encrypted Waiting message, and the receiver phone collects it directly through Tor when both phones, the internet connection, and the app conditions allow it. Internet is needed.

Delivery can be delayed and is not guaranteed. It is not instant delivery. A locked phone, a phone in the background, no internet, or the app not running may delay collection.

- **Waiting** means the message is still on the sender phone.
- **Delivered** means the receiver phone collected and confirmed it; the sender encrypted copy is then deleted.
- **Read/opened** starts the delete timer on the receiver phone.
- Deleting the visible message on the sender phone does not unsend a Waiting message.

### 5. Encryption, privacy, and metadata limits

The app is designed with strong encryption, but it is not unbreakable, and no post-quantum protection is claimed. Risks remain, for example: an unlocked, stolen, or compromised phone; a fake app or fake invite; malware; a trusted recipient copying content; timing or other metadata; and a lost code.

No account, server chat history, or cloud backup is intended. Contact names stay on the phone. Because device and hosting verification is still pending, do not treat privacy as absolute.

### 6. Timer, wipe, lost code, no backup

Timer choices are 1, 5, 10, 15, 20, and 30 minutes. The default is 15 minutes. The timer starts when the receiver opens the message. The timer deletes the message from that phone only. It cannot recall copies, photos, or screenshots. Screenshot blocking is not absolute; another camera or a trusted person can still copy what is shown.

Unlock uses fingerprint or pattern plus a 6-digit code. A wrong code causes delays. If you forget the code, reinstall the app, or change phone, your identity, contacts, and messages are lost and new pairing is needed. There is no backup, export, or recovery in the current design.

Emergency wipe needs a two-step confirmation. It deletes the app identity, contacts, messages, and data on this phone only. It cannot delete copies already delivered to another phone. Reinstalling creates a new identity.

"Check my phone" can show green, yellow, red, or "Cannot check". "Cannot check" means unknown. Unknown must never be called safe.

### 7. Media and content responsibility

You can send one picture, document, or voice message at a time. Size limits: picture 5 MB, document 10 MB, voice 2 MB. Voice has no changer.

For pictures, the app tries to remove metadata by re-encoding the picture. Document internal metadata may remain, so do not send sensitive documents. You are responsible for checking what you send and for having the right to send it.

### 8. Permissions

Permissions are asked only when needed: internet; camera for QR scanning; fingerprint; optional notifications and widget; microphone only while recording voice; a file picker for one chosen file; installing updates; and battery/background running if you allow it. No location, contacts, SMS, calls, or broad file access is intended. You can refuse optional permissions, but some features may then not work.

### 9. Install, updates, and hosting if later published

A signed update check before login and a mandatory-update design exist in code, but public hosting is not published yet and the device installer flow is unverified. There is no live public download or update hosting to rely on at this time.

Only install from a trusted HyperQuedra link or file when one is provided to you. Android may ask your permission to install. If a public host is used later, anyone with the link may download the app, and the host may log IP address, time, and downloads; chat would still need an invite plus fingerprint check.

### 10. Open-source licences

Parts of the app may use open-source software. Those parts stay under their own licences, and nothing in these terms removes rights those licences give you. Licence texts and notices will be included or linked before public release: [TO COMPLETE BEFORE PUBLIC RELEASE: list of open-source components and licence notices].

### 11. Availability, changes, and ending use

The test app may be unavailable, stop working, or change at any time, without notice. Features may be added, changed, or removed. You may stop using the app at any time by deleting it; deleting or wiping the app removes its data from that phone as described above, but cannot remove copies on other phones. We may end the test at any time.

### 12. Liability limits, without removing consumer rights

The test app is provided as it is, with no promise that it will work without errors, deliver every message, or protect every secret. To the extent the law allows, HyperQuedra is not liable for loss caused by using this test version, by delayed or failed delivery, by a lost code, or by copies made by a recipient. Nothing in these terms removes consumer rights or other rights that the law does not allow to be removed.

### 13. Privacy summary

In short: no account is intended; no server chat history or cloud backup is intended; contact names stay on the phone; messages are held encrypted on the sender phone until the receiver phone collects them through Tor; timers and wipe act on one phone only. Metadata and timing risks remain, and device/hosting verification is pending, so privacy is not absolute. A full privacy notice will be completed before public release: [TO COMPLETE BEFORE PUBLIC RELEASE: privacy notice link/text].

### 14. Legal details, contact, and jurisdiction — to complete

These details are not yet decided and must be completed before any public release. They are placeholders, not real details:

- Legal entity / provider name: [TO COMPLETE BEFORE PUBLIC RELEASE]
- Registered address: [TO COMPLETE BEFORE PUBLIC RELEASE]
- Contact email: [TO COMPLETE BEFORE PUBLIC RELEASE]
- Governing law: [TO COMPLETE BEFORE PUBLIC RELEASE]
- Jurisdiction / courts: [TO COMPLETE BEFORE PUBLIC RELEASE]

### 15. Version, date, and changes

Draft version 0.1, dated 2026-12-18. This is a draft for review. Changes will be listed here with a new version number and date before public release. If terms change in a public version, the new terms will be shown with that version.

---

## ROMÂNĂ

### 1. Starea de schiță/test și acceptarea

Nothing by HyperQuedra este o versiune de test. Încă este construită și verificată. Versiunea curentă a fost compilată și auto-testată offline, dar comportamentul pe telefon real pentru Olm, Tor, deblocarea biometrică, SQLCipher, cameră, microfon, widget și instalator nu este încă verificat. Funcțiile pot eșua, se pot schimba sau pot fi eliminate. Nu folosi această versiune de test pentru secrete foarte importante.

Prin instalarea sau folosirea aplicației, accepți acești termeni. Dacă nu îi accepți, nu folosi aplicația. Dacă o versiune publică ulterioară va avea alți termeni, se vor aplica termenii arătați cu acea versiune.

### 2. Ce este / ce nu este serviciul

Nothing este o aplicație de test privată 1-la-1 pentru Android 14 sau mai nou, în română și engleză, cu interfață neagră și punct verde. Este pentru mesaje private între două persoane care își conectează telefoanele direct.

Nu este: chat de grup, serviciu AI, schimbător de voce, serviciu de stare online, serviciu cloud, serviciu de copie de rezervă sau serviciu de urgență. Aceste funcții nu sunt în scopul curent. Nu te baza pe aplicație într-o urgență.

### 3. Obligațiile tale: dispozitiv, cod, invitație, conținut, folosire legală

- Păstrează telefonul în siguranță, blocat și actualizat. Oricine poate debloca telefonul și deschide aplicația poate citi ce este pe el.
- Păstrează codul de 6 cifre secret. Nu îl împărtăși.
- Acceptă invitații doar de la persoane pe care le cunoști. Compară amprenta digitală (fingerprint) în persoană sau printr-un apel vocal de încredere și apasă Match doar dacă este exact aceeași. Un cod QR de invitație sau un text de invitație expiră după 5 minute și poate fi folosit o singură dată; dacă expiră, fă unul nou. Dacă vezi un avertisment de schimbare a cheii, oprește-te și verifică din nou înainte de a continua.
- Ești responsabil pentru ce trimiți. Trimite doar conținut pe care ai dreptul să îl trimiți.
- Folosește aplicația doar legal. Nu o folosi pentru a face rău, a amenința, a hărțui, a înșela sau a încălca legea.

### 4. Doar telefoane, Tor și limitele de livrare

Nu există server de chat și nu există căsuță poștală pe server. Mesajele merg de la telefon la telefon. Telefonul expeditorului păstrează mesajul criptat în așteptare (Waiting), iar telefonul destinatarului îl colectează direct prin Tor atunci când ambele telefoane, conexiunea la internet și condițiile aplicației permit acest lucru. Este nevoie de internet.

Livrarea poate fi întârziată și nu este garantată. Nu este livrare instantanee. Un telefon blocat, un telefon în fundal, lipsa internetului sau aplicația nepornită pot întârzia colectarea.

- **Waiting (În așteptare)** înseamnă că mesajul este încă pe telefonul expeditorului.
- **Delivered (Livrat)** înseamnă că telefonul destinatarului l-a colectat și l-a confirmat; copia criptată de pe telefonul expeditorului este apoi ștearsă.
- **Read/opened (Citit/deschis)** pornește temporizatorul de ștergere pe telefonul destinatarului.
- Ștergerea mesajului vizibil pe telefonul expeditorului nu anulează trimiterea unui mesaj în așteptare.

### 5. Criptare, confidențialitate și limite de metadate

Aplicația este proiectată cu criptare puternică, dar nu este imposibil de spart și nu se pretinde protecție post-cuantică. Rămân riscuri, de exemplu: un telefon deblocat, furat sau compromis; o aplicație falsă sau o invitație falsă; malware; un destinatar de încredere care copiază conținutul; timpul sau alte metadate; și un cod pierdut.

Nu se intenționează cont, istoric de chat pe server sau copie de rezervă în cloud. Numele contactelor rămân pe telefon. Deoarece verificarea pe dispozitiv și a găzduirii este încă în așteptare, nu trata confidențialitatea ca absolută.

### 6. Temporizator, ștergere de urgență, cod pierdut, fără copie de rezervă

Opțiunile de temporizator sunt 1, 5, 10, 15, 20 și 30 de minute. Valoarea implicită este 15 minute. Temporizatorul pornește când destinatarul deschide mesajul. Temporizatorul șterge mesajul doar de pe acel telefon. Nu poate retrage copii, fotografii sau capturi de ecran. Blocarea capturilor de ecran nu este absolută; o altă cameră sau o persoană de încredere poate copia în continuare ce este afișat.

Deblocarea folosește amprenta sau modelul, plus un cod de 6 cifre. Un cod greșit cauzează întârzieri. Dacă uiți codul, reinstalezi aplicația sau schimbi telefonul, identitatea, contactele și mesajele sunt pierdute și este nevoie de o nouă conectare. Nu există copie de rezervă, export sau recuperare în proiectul curent.

Ștergerea de urgență (wipe) cere o confirmare în doi pași. Șterge identitatea, contactele, mesajele și datele aplicației doar de pe acest telefon. Nu poate șterge copiile deja livrate pe alt telefon. Reinstalarea creează o identitate nouă.

„Check my phone" poate arăta verde, galben, roșu sau „Cannot check". „Cannot check" înseamnă necunoscut. Necunoscutul nu trebuie niciodată numit sigur.

### 7. Media și responsabilitatea pentru conținut

Poți trimite câte o imagine, un document sau un mesaj vocal o dată. Limite de mărime: imagine 5 MB, document 10 MB, voce 2 MB. Vocea nu are schimbător.

Pentru imagini, aplicația încearcă să elimine metadatele prin recodarea imaginii. Metadatele interne ale documentelor pot rămâne, așa că nu trimite documente sensibile. Ești responsabil să verifici ce trimiți și să ai dreptul să îl trimiți.

### 8. Permisiuni

Permisiunile sunt cerute doar când este nevoie: internet; cameră pentru scanarea QR; amprentă; notificări și widget opționale; microfon doar în timpul înregistrării vocii; un selector de fișiere pentru un fișier ales; instalarea actualizărilor; și funcționarea cu baterie/în fundal dacă permiți. Nu se intenționează locație, contacte, SMS, apeluri sau acces larg la fișiere. Poți refuza permisiunile opționale, dar unele funcții pot atunci să nu funcționeze.

### 9. Instalare, actualizări și găzduire dacă va fi publicat mai târziu

O verificare semnată a actualizărilor înainte de autentificare și un proiect de actualizare obligatorie există în cod, dar găzduirea publică nu este încă publicată și fluxul de instalare pe dispozitiv este neverificat. În acest moment nu există descărcare publică live sau găzduire de actualizări pe care să te bazezi.

Instalează doar dintr-un link sau fișier HyperQuedra de încredere, atunci când ți se oferă unul. Android îți poate cere permisiunea de instalare. Dacă mai târziu se va folosi o găzduire publică, oricine are linkul va putea descărca aplicația, iar găzduirea poate înregistra adresa IP, timpul și descărcările; chatul ar avea în continuare nevoie de invitație plus verificarea amprentei digitale.

### 10. Licențe open-source

Părți ale aplicației pot folosi software open-source. Acele părți rămân sub licențele lor proprii, iar nimic din acești termeni nu elimină drepturile pe care acele licențe ți le dau. Textele și notificările de licență vor fi incluse sau legate înainte de lansarea publică: [DE COMPLETAT ÎNAINTE DE LANSAREA PUBLICĂ: lista componentelor open-source și notificările de licență].

### 11. Disponibilitate, schimbări și încetarea folosirii

Aplicația de test poate fi indisponibilă, poate înceta să funcționeze sau se poate schimba oricând, fără notificare. Funcțiile pot fi adăugate, schimbate sau eliminate. Poți înceta folosirea aplicației oricând ștergând-o; ștergerea sau ștergerea de urgență a aplicației elimină datele ei de pe acel telefon, așa cum este descris mai sus, dar nu poate elimina copiile de pe alte telefoane. Putem încheia testul oricând.

### 12. Limite de răspundere, fără eliminarea drepturilor consumatorului

Aplicația de test este oferită așa cum este, fără promisiunea că va funcționa fără erori, va livra fiecare mesaj sau va proteja fiecare secret. În măsura permisă de lege, HyperQuedra nu răspunde pentru pierderi cauzate de folosirea acestei versiuni de test, de livrarea întârziată sau eșuată, de un cod pierdut sau de copiile făcute de un destinatar. Nimic din acești termeni nu elimină drepturile consumatorului sau alte drepturi pe care legea nu permite să fie eliminate.

### 13. Rezumat de confidențialitate

Pe scurt: nu se intenționează cont; nu se intenționează istoric de chat pe server sau copie de rezervă în cloud; numele contactelor rămân pe telefon; mesajele sunt păstrate criptate pe telefonul expeditorului până când telefonul destinatarului le colectează prin Tor; temporizatorul și ștergerea de urgență acționează doar pe un telefon. Rămân riscuri de metadate și de timp, iar verificarea pe dispozitiv/găzduire este în așteptare, așa că confidențialitatea nu este absolută. O notificare completă de confidențialitate va fi completată înainte de lansarea publică: [DE COMPLETAT ÎNAINTE DE LANSAREA PUBLICĂ: link/text notificare de confidențialitate].

### 14. Detalii legale, contact și jurisdicție — de completat

Aceste detalii nu sunt încă decise și trebuie completate înainte de orice lansare publică. Sunt spații de completat (placeholders), nu detalii reale:

- Entitate juridică / nume furnizor: [DE COMPLETAT ÎNAINTE DE LANSAREA PUBLICĂ]
- Adresă înregistrată: [DE COMPLETAT ÎNAINTE DE LANSAREA PUBLICĂ]
- Email de contact: [DE COMPLETAT ÎNAINTE DE LANSAREA PUBLICĂ]
- Legea aplicabilă: [DE COMPLETAT ÎNAINTE DE LANSAREA PUBLICĂ]
- Jurisdicție / instanțe: [DE COMPLETAT ÎNAINTE DE LANSAREA PUBLICĂ]

### 15. Versiune, dată și schimbări

Versiune schiță 0.1, datată 2026-12-18. Aceasta este o schiță pentru revizuire. Schimbările vor fi listate aici cu un număr nou de versiune și o dată nouă înainte de lansarea publică. Dacă termenii se schimbă într-o versiune publică, noii termeni vor fi arătați cu acea versiune.
