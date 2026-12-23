# NuAnda Nexus

**Client SFTP per gestionar webs.** NuAnda Nexus és un client SFTP, FTPS i FTP per a Windows i Mac, fet per a qui porta molts webs alhora. Clients, llocs i servidors són en una sola finestra. Abans de substituir un fitxer en desa una còpia, i així, si una publicació surt malament, pots tornar a la versió anterior.

[Pàgina del programa i prova gratuïta de 3 dies](https://nuanda2.com/programari/nuanda-nexus) · En castellà: [README.md](README.md) · En italià: [README.it.md](README.it.md)

> En aquest repositori hi ha la documentació de NuAnda Nexus: què fa, preguntes freqüents i avisos d'errors. Aquí no es descarrega el programa.

![NuAnda Nexus](https://nuanda2.com/img/nuanda-nexus-ca.webp)

## Què és un client SFTP

Un client SFTP és el programa que connecta el teu ordinador amb el servidor on hi ha el teu web. Amb ell veus les carpetes del servidor, puges fitxers nous, baixes els que ja hi ha i en canvies els permisos.

Gairebé tots els clients SFTP fan bé aquesta part. El que és difícil comença quan portes vint o trenta webs: trobar la connexió correcta, no confondre la còpia de proves amb el web real i saber què hi havia en un fitxer abans de canviar-lo. NuAnda Nexus va néixer per a això.

## Tots els clients i servidors en una finestra

A l'esquerra tens la llista de clients. Dins de cadascun, els seus llocs i servidors, que pots agrupar en carpetes: hotels, restaurants o el que et vagi bé. Escrius unes lletres al cercador i arribes al lloc que busques.

![Client SFTP NuAnda Nexus amb la llista de clients, els fitxers de l'ordinador, els del servidor i les transferències](https://nuanda2.com/img/nuanda-nexus-paneles-ca.webp)

Les etiquetes de color estalvien molts ensurts. Un web marcat com a web en desenvolupament es distingeix d'un cop d'ull del que ja està en producció, i pots crear les teves etiquetes. Cada servidor s'obre a la seva pestanya.

## SFTP, FTPS o FTP: quina connexió triar

Depèn del que ofereixi el teu allotjament. NuAnda Nexus treballa amb totes tres:

- **SFTP**: va xifrat i és el que Nexus proposa per defecte. La primera vegada et mostra l'empremta del servidor, i si un dia canvia, s'atura i t'avisa. Pots entrar amb contrasenya o amb clau SSH.
- **FTPS**: és FTP amb xifratge. Nexus comprova el certificat del servidor.
- **FTP**: no xifra res, ni la contrasenya. Fes-lo servir només si el teu allotjament no ofereix res més. Nexus et demana que l'autoritzis.

## Editar un fitxer del servidor sense baixar-lo

Per corregir un telèfon o una línia de codi no cal obrir cap altre programa. Selecciones el fitxer, el canvies al quadre del costat i el deses amb Ctrl+S (⌘S al Mac).

![Edició d'un fitxer PHP del servidor a NuAnda Nexus, amb les versions anteriors a mà](https://nuanda2.com/img/nuanda-nexus-editor-ca.webp)

Si una altra persona ha modificat el mateix fitxer mentre el tenies obert, Nexus ho detecta abans de desar. I quan la feina és més llarga, el pots obrir amb NuAnda Orbita, el nostre editor web.

## Comparar versions abans de tornar enrere

Quan alguna cosa deixa de funcionar, el primer és saber què ha canviat. NuAnda Nexus posa la versió desada a l'esquerra i la del servidor a la dreta, amb les diferències en color.

![Comparació en dues columnes de la versió desada d'un fitxer i la del servidor a NuAnda Nexus](https://nuanda2.com/img/nuanda-nexus-comparar-ca.webp)

Des d'aquí recuperes el fitxer sencer o només el bloc que falla, i la resta dels teus canvis es queda com està.

## Time Machine: desfer una publicació completa

Les tres còpies per fitxer funcionen sempre. Time Machine va més enllà i és opcional: està apagada fins que l'encens en un lloc web.

![Time Machine de NuAnda Nexus amb les publicacions desades i els fitxers que es poden restaurar](https://nuanda2.com/img/nuanda-nexus-time-machine-ca.webp)

A partir d'aquell moment desa cada publicació que fas amb Nexus: fitxers pujats, modificats, esborrats o moguts. Si puges set fitxers i el web s'espatlla, els tornes tots a l'estat anterior alhora, o en tries només alguns. També pots exportar una còpia en ZIP.

Time Machine desa el que canvies des de Nexus, no el web sencer ni la base de dades. Per a això continua fent falta una còpia de seguretat completa, com la que inclou el nostre manteniment web.

## Una alternativa a FileZilla per a qui porta molts webs

Si ja fas servir FileZilla no has de tornar a escriure les connexions: NuAnda Nexus importa els llocs desats, també quan estan protegits amb contrasenya mestra.

Les contrasenyes passen a un fitxer xifrat al teu ordinador. Pots desar a part una clau de recuperació, per si canvies d'equip.

## Com pujar fitxers per SFTP pas a pas

1. **Crea el lloc.** Prem «Nou» i escriu el servidor, l'usuari i la contrasenya o la clau que et va donar el teu allotjament.
2. **Comprova l'empremta.** La primera vegada que et connectes, Nexus te la mostra perquè la confirmis.
3. **Busca la carpeta.** A l'esquerra hi ha els teus fitxers i a la dreta els del servidor.
4. **Arrossega els fitxers** al quadre del servidor. Si algun ja existeix, tries si el substitueixes, l'omets o et quedes amb tots dos.
5. **Mira el web.** Si alguna cosa no va bé, recupera la versió anterior.



## Què fa

- **Dos quadres, ordinador i servidor.** Els teus fitxers a un costat i els del servidor a l'altre. Els passes arrossegant-los o amb les fletxes, i pots quedar-te amb un sol quadre quan vulguis veure el fitxer al costat.
- **Agenda de clients i llocs.** Cada client amb els seus llocs i servidors, en carpetes i amb colors. Les etiquetes diuen si un web està en producció o en desenvolupament, i també pots escriure les teves.
- **Edició amb vista prèvia.** Obres un fitxer del servidor, el corregeixes i el deses amb Ctrl+S (⌘S al Mac). Les imatges es veuen sense haver-les de baixar a mà.
- **Comparació entre versions.** La versió desada i la del servidor, en dues columnes i amb els canvis marcats. Pots recuperar un sol bloc de codi.
- **Tres còpies de cada fitxer.** Abans de substituir un fitxer, Nexus en desa la versió anterior a l'ordinador. Conserva les tres últimes.
- **Accessos xifrats.** Contrasenyes i claus es desen en un fitxer xifrat dins del teu ordinador, protegit per Windows o pel Clauer de macOS.

## Per a qui és

Per a agències, desenvolupadors i tècnics que cuiden webs de diversos clients i necessiten trobar el servidor correcte a la primera. També per a qui porta un sol web i vol poder desfer un canvi.

## Sistemes

Windows, macOS

## Instal·lació

**Windows.** L'instal·lador no porta certificat de signatura de codi: si Windows SmartScreen l'atura, prem «Més informació» › «Executa igualment».

**Mac.** L'instal·lador no porta certificat d'Apple: si macOS el bloqueja la primera vegada, fes clic amb el botó dret al fitxer i tria «Obre».

Després obre el programa i ves a **Configuració › Introdueix el codi** per activar el codi que reps per correu.

## Preguntes freqüents

**Quina diferència hi ha entre SFTP i FTP?**  
L'SFTP xifra la connexió, també la contrasenya i els fitxers. L'FTP no xifra res. Si el teu allotjament ofereix tots dos, fes servir SFTP.

**Puc importar els meus llocs de FileZilla?**  
Sí. NuAnda Nexus importa els llocs desats a FileZilla, fins i tot si fas servir contrasenya mestra.

**On es desen les meves contrasenyes?**  
Al teu ordinador, en un fitxer xifrat que protegeix Windows o, al Mac, el Clauer. No s'envien a NuAnda.

**Quina diferència hi ha amb NuAnda Orbita?**  
Orbita és un editor de pàgines web amb connexió al servidor. Nexus serveix per organitzar molts llocs, moure fitxers i tornar a una versió anterior. Es poden fer servir junts: des de Nexus obres un fitxer a Orbita.

**Time Machine substitueix la còpia de seguretat?**  
No. Desa els fitxers que canvies des de Nexus, però no el web complet ni la base de dades. Continues necessitant una còpia de seguretat a part.

**Funciona en Mac?**  
Sí. Hi ha un instal·lador per a Windows i un altre per a Mac amb xip Apple (M1 o posterior) i macOS 13 o posterior.

**Què faig si el Mac no obre l'instal·lador?**  
L'instal·lador per a Mac no porta certificat d'Apple: se signa al teu propi Mac durant la instal·lació. La primera vegada, fes doble clic al fitxer .pkg i tanca l'avís de macOS. Després ves a Configuració del Sistema › Privacitat i seguretat, fes clic a «Obre igualment» i confirma amb la contrasenya del Mac.

**En quins idiomes està el programa?**  
En català, castellà i italià. El tries quan l'instal·les i el pots canviar després a la configuració.

**Quant costa?**  
39,90 € l'any, IVA no inclòs. Abans el pots provar gratis durant 3 dies, sense targeta.

## Novetats

**Versió actual: 0.7.4** (23/12/2026). Totes les versions: [CHANGELOG.ca.md](CHANGELOG.ca.md).

### 0.7.4 · 23/12/2026

- Doble clic al nom del domini per connectar-te.
- Si la connexió falla, el motiu queda visible.
- Si vas començar amb una agenda buida, pots recuperar els llocs d’abans.

### 0.7.3 · 23/12/2026

- Al Mac els llocs continuen accessibles també després de les actualitzacions.
- Si el Mac nega la clau, Nexus explica què cal fer i permet tornar-ho a provar.

### 0.7.2 · 22/12/2026

- Pots exportar un sol lloc, o només els que triïs, en un fitxer xifrat per obrir-lo amb NuAnda SFTP Bridge o amb Nexus en un altre ordinador.

## Has trobat un error o vols una funció?

Obre un avís a [Issues](../../issues) indicant la versió del programa, el sistema i què ha passat. No hi posis contrasenyes ni dades d'accés.

---

© NuAnda SEO Consulting S.L. · [nuanda2.com](https://nuanda2.com)
