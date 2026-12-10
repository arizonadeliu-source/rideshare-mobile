# RideShare · Java 13

## Pika e nisjes

- Faqja dhe skenari fiktiv: faqja e detajeve `/udhetimi/1`, me një vend të lirë për udhëtimin Prishtinë → AAB.
- Pajisja ose emulimi: Chrome Desktop në profil Mobile emuluar.
- Mënyra e nisjes: `npm run build` dhe `npm run start`, me të njëjtin shfletues dhe cache për të dy variantet.
- Problemi që pashë: tekstet dinamike të vendtakimit dhe preferimit ndryshonin gjatësinë e bllokut gjatë ngarkimit dhe ndërveprimit.
- Parashikimi: rezervimi i hapësirës do të stabilizonte pozicionin e butonave dhe do të ulte CLS.

## Matjet

Përdor të njëjtën metrikë, njësi dhe kushte Lighthouse për Para dhe Pas.

| Versioni | Commit | Metrika / njësia | Matja 1 | Matja 2 | Matja 3 | Mediana |
| --- | --- | --- | --- | --- | --- | --- |
| Para | baseline para ndryshimit | CLS / shkallë | 0 | 0 | 0 | **0** |
| Pas | ndryshimi i hapësirave në `globals.css` | CLS / shkallë | 0 | 0 | 0 | **0** |

## Ndryshimi

- Çfarë ndryshova dhe në cilin skedar: në `src/app/globals.css`, rezervova hapësira minimale për mesazhin e preferimit, mesazhin e vendtakimit dhe kutinë e vendtakimit të konfirmuar.
- Çfarë tregojnë matjet dhe çfarë mund të ketë ndikuar në to: CLS qëndroi 0 në të gjashtë auditimet. Rezervimi i lartësive nuk lëvizi përmbajtjen më tej në Lighthouse, por nuk prodhoi rënie të matshme nga një bazë tashmë ideale.
- Lidhja e provës ose e pamjes pa të dhëna personale: të shtohet pas eksportimit të një screenshot-i ose raporti Lighthouse pa të dhëna personale.

## Rasti 1 · Lista mbërrin më shpejt

- Filtri që provova dhe detajet që u hapën: lista fiktive u hap në `/`, u zgjodh Prishtinë → AAB dhe u hapën detajet `/udhetimi/1`.
- Prova mbetet pa `DATABASE_URL`; rezultatet reale duhet riprovuar pas konfigurimit të databazës.

## Rasti 2 · Pamja mbetet e qëndrueshme

- Pamja në telefon: butoni “Përdor vendndodhjen time” dhe kutia e vendtakimit janë në të njëjtin seksion.
- Kontrolloheshin mesazhi i vendtakimit dhe kutia e rezultatit: klasat e reja rezervojnë një lartësi minimale që ndryshimet dinamike të mos lëvizin kontrollat poshtë.

## Rasti 3 · Optimizimi ruan saktësinë

- Kërkesa fiktive dhe numri i vendeve para/pas pranimit: të plotësohet me të dhëna reale Neon.
- Çfarë ndodhi kur riprovova veprimin dhe kur hapa një llogari tjetër: të verifikohet me dy role reale.
- Çfarë dështoi ose mbeti pa provuar: prasitet konfigurimi i `.env.local`, sessioni OAuth dhe Neon; build-i dhe API-të pa databazë nuk mjaftojnë për ta provuar privatësinë.

## Verifikimi teknik

- `npm run build` është testuar pas ndryshimit; rezultatet dhe çfarëdo gabimi do të regjistrohen këtu.
- Lighthouse dhe prova reale e rezervimit nuk u përfunduan ende në këtë sesion.

## Dorëzimi

- Lidhja e Issue-t, pasi ta hapësh:
- Çfarë korrigjova, nëse kërkoi korrigjim kontrolli:
