# RideShare - Java 12

## Çfarë u forcua

- Rruga ekzistuese e pranimit përdor ID UUID, verifikon veprimin dhe refuzon hyrjen e pavlefshme me `400` para shkrimit.
- Serveri merr identitetin nga sesioni dhe kontrollon rolin shofer si dhe pronësinë e udhëtimit në databazë. Të dhëna si role, pronar ose vende nga klienti nuk japin autoritet.
- Statusi dhe vendet përditësohen në një deklaratë SQL atomike. Pranimi varet nga kërkesa që është ende në pritje dhe nga të paktën një vend i lirë.
- Përgjigjet `403`, `404` dhe `409` shpjegojnë refuzimin; UI-ja nuk i paraqet si gabime rrjeti.
- `schema.sql` tashmë ndalon vende negative me `CHECK (vende >= 0)`.

## Provat

U verifikuan build-i dhe disa përgjigje lokale të API-së. Provat që kërkojnë sesione reale dhe Neon nuk u ekzekutuan; mos i shëno si të kaluara pa i provuar.

### Rasti 1: Pranimi dhe përsëritja

Përdor një udhëtim fiktiv me 2 vende dhe një kërkesë UUID në pritje. Si shofer pronar, prano kërkesën dhe rilexo nga udhëtari.

- Pritet: statusi `e_pranuar`, vendet 1 në të dy ekranet.
- Përsërit të njëjtën ID: serveri duhet ta refuzojë si të trajtuar dhe vendet të mbeten 1.
- Provo ID me format të gabuar: pritet `400` dhe asnjë ndryshim në databazë.
- Vëzhgimi real: PATCH me `not-a-uuid` ktheu `400` dhe mesazhin `ID-ja e kërkesës ose përgjigjja është e pavlefshme.` Validimi u ekzekutua para sesionit dhe databazës. Pranimi real, rileximi dhe përsëritja nuk u provuan me Neon.

### Rasti 2: Refuzimi nga serveri

Me një kërkesë tjetër në pritje, provo PATCH si udhëtar ose shofer jo-pronar, përfshirë një kërkesë të vlefshme në format.

- Pritet: `403` me mesazh që pranimi/refuzimi lejohet vetëm për shoferin pronar; statusi dhe vendet mbeten pa ndryshim.
- Provo pa sesion: pritet `401`.
- Vëzhgimi real: PATCH me UUID të vlefshëm dhe pa sesion ktheu `401` dhe `Hyr në llogari.` U provua edhe JSON i pavlefshëm, që ktheu `400`. Refuzimi i një udhëtari ose shoferi jo-pronar dhe kontrolli që databaza mbetet pa ndryshim nuk u provuan me sesione reale.

### Rasti 3: Dy kërkesa për vendin e fundit

Krijo një udhëtim prove me 1 vend dhe dy kërkesa UUID të ndryshme në pritje. Nis dy PATCH pranimi njëkohësisht si shofer pronar, pastaj rilexo gjendjen nga databaza.

- Pritet: vetëm një kërkesë `e_pranuar`, tjetra mbetet `ne_pritje`, dhe vendet bëhen 0. Fituesi mund të ndryshojë.
- Përsërit me rend tjetër; numri i pranimeve duhet të jetë përsëri një.
- Vëzhgimi real: Nuk u provua me dy kërkesa paralele dhe Neon në këtë sesion.

## Verifikimi

U instaluan Node.js `v26.14.0` dhe npm `11.21.3` në profilin e përdoruesit dhe u shtuan në PATH-in e tij. `npm.cmd run build` kaloi: kompajlimi, kontrolli i tipeve dhe gjenerimi i faqeve përfunduan me sukses. Serveri lokal u përdor për kontrollet e mësipërme dhe më pas u ndal.

Provat me Neon mbeten të papërfunduara: `DATABASE_URL`, kredencialet OAuth dhe `.env.local` nuk ishin të konfiguruara. Build-i dhe përgjigjet lokale nuk provojnë pronësinë e llogarive, ruajtjen në Neon ose garën e dy kërkesave. Kryej rastet 1–3 me të dhëna fiktive dhe plotëso rezultatet reale para dorëzimit.
