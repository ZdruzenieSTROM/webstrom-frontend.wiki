# Správa profilu

## Registrácia

### Verzia 1.x
- [x] Ak vyplní používateľ správne dáta, príde mu overovací email a stránka mu oznámi, že mu prišiel
- [x] Verifikačný email obsahuje link, ktorý po kliknutí aktivuje účet a presmeruje užívateľa na rozumnú stránku
- [x] Ak nevyplnil povinné polia upozorníme ho
- [ ] Ak zadal rôzne heslá upozorníme ho a heslá zmažeme
- [x] Ak zaškrtne, že nie je študentom školy, nemusí vyplniť školu a ročník
- [x] Ak zaškrtne, že jeho škola nie je v zozname, bude môcť vyplniť údaje o škole a po registrácie príde vedúcim na mail notifikácia
- [x] Ak je telefónne číslo v nesprávnom formáte upozorníme ho
- [x] Ak je email v nesprávnom formáte upozorníme ho

## Zmena údajov

### Verzia 1.x
- [x] Užívateľ si vie zmeniť heslo
- [ ] Užívateľ si vie zresetovať heslo
- [ ] Užívateľ vie opraviť údaje
- [x] Užívateľ si vie zmeniť školu na takú ktorá nie je v zozname, vyplniť poznámku a vedúci budú notifikaní, že majú školu pridať.
- [x] Užívateľ si vie zmeniť v profile, že už nenavštevuje školu

### Verzia 3.x
- [ ] Užívateľ vie zmeniť svoj email, pri zmene ho musí opäť verifikovať

## Správa profilov vedúcimi

### Verzia 2.x
- [ ] Vedúci (správca obsahu) vie pridať školu 
- [ ] Vedúci (správca obsahu) vie upraviť údaje školy
- [ ] Vedúci (správca obsahu) vie zmeniť účastníkovi školu, a ročník
- [ ] Vedúci vie zaregistrovať účastníka do semestra, ktorý vedúcuje

### Verzia 3.x
- [ ] Vedúci vie vytvoriť profil účastníkovi, ktorý poslal papierove riešenie

### Verzia 4.x
- [ ] Vedúci vie hromadne vytvoriť profily


## Login
- [x] Užívateľ sa vie prihlásiť do svojho účtu
- [ ] Pri prihlásení je možnosť prekliku na registráciu

### Verzia 3.x
- [ ] Po prihlásení redirect na seminár, ktorý je vhodný pre vekovú kategóriu riešiteľa

# Korešpondečná časť

## Riešenie úloh

- [x] Užívateľ si vie zobraziť aktuálne zadania a vidí termín série
- [x] Užívateľ si vie zobraziť staršie zadania
- [ ] Neprihlásenému užívateľovi pri kliknutí na odovzdať sa zobrazí login
- [x] Prihlásený užívateľ pred odovzdaním prvej úlohy dostane na kontrolu svoje údaje
- [ ] Prihláseného používateľa pustí odovzdať úlohu, iba ak má správny ročník na danú súťaž
- [x] Prihlásený užívateľ vie odovzdať úlohu v pdf
- [ ] Ak odovzdá iný formát informujeme ho, že riešenie treba skonvertovať a odporučíme ako
- [ ] Ak odovzdá príliš veľký súbor informujeme ho
- [x] Účastník vie odovzdať po termíne a v takom prípade bude upozornený, že odovzdáva po termíne
- [x] Účastník vidí, že úlohu už odovzdal zo zadaní
- [x] Účastník si vie pozrieť odovzdané riešenie
- [x] Účastník nevie nahrať po termíne (ak uplynuli povolené omeškania)
- [x] Účastník nevie znova odovzdať úlohu ak to v danom stave omeškania nie je povolené
- [ ] Dá sa prekliknúť sa na pravidlá
- [ ] Dá sa prekliknúť na tipy ako dobre riešiť (Možno nejaký handling obsahu)
- [ ] Pri odovzdávaní zobrazíme nejaké usmernenie ako odovzať (iba pdf a nerozmazane odporučiť scan)

## Komentáre k úlohám

### Verzia 1.x
- [x] Prihlásený užívateľ vie pridať komentár k úlohe. Po pridaní ho vidí sivo ako nezverejnený.
- [x] Vedúci daného semináru vie komentár zverejniť
- [x] Vedúci daného semináru vie komentár skryť a komentovať účastníkov komentár
- [x] Vedúci daného semináru vie dodatočne zverejniť skrytý komentár
- [x] Vedúci daného semináru vie skryť zverejnený komentár
- [x] Vedúci daného semináru vie komentovať
- [x] Neprihlásený účastník vidí komentáre a správu, že sa musí prihlásiť aby vedel komentovať
- [x] Prihlasený účastník vidí iba verejné komentáre
- [x] Vedúci daného seminára vidí všetky(aj skryté) komentáre a aj prípadné odpovede na komentáre
- [ ] Vedúci, ktorý nevedúcuje daný seminár vidí komentáre rovnako ako účastník

### Verzia 3.x
- [ ] Ak účastník dal komentár k úlohe, bude notifikovaný ak sa v diskusii stane nejaká akcia

## Opravovanie
- [x] Vedúci daného semináru si vie stiahnuť riešenia v zipku. Riešenia po termíne sú odlíšené
- [x] Vedúci daného semináru vie nahrať opravené riešenia v zipku
- [x] Vedúci daného semináru vie zobraziť riešenie konkrétneho riešiteľa
- [x] Vedúci daného semináru vie nahrať riešenie konkrétneho riešiteľa
- [x] Vedúci daného semináru vie nahrať opravené riešenie konkrétneho riešiteľa
- [x] Vedúci daného semináru vie zapísať body konkrétneho riešiteľa
- [ ] Vedúci daného semináru vie vytvoriť odovzdanie úlohy za daného riešiteľa

### Verzia 3.x
- [ ] Vedúci daného semináru vie označiť najkrajšie riešenia
- [ ] Vedúci daného semináru vie priradiť opravovateľov
- [ ] Vedúci daného semináru vie nahrať vzorák
- [ ] Vedúci daného semináru vie nahrať komentár
- [ ] Vedúci vie spravovať hlasy
- [ ] Vedúci vie nahodiť upozornenie riešiteľa (opozdenia, opisovania, porušenia pravidiel) a vie si to zobraziť

## Správa série
- [x] Vedúci daného semináru vie exportovať riešiteľov daného semestra s kontaktnými údajmi
- [x] Vedúci daného semináru vie generovať poradie do časopisu za sériu
- [x] Vedúci daného semináru vie generovať poradie do časopisu za semester
- [ ] Vedúci daného semináru vie generovať pozvánky
- [ ] Vedúci daného semináru vie generovať ospravedlnenky na školy
- [x] Vedúci daného semináru vie generovať štítky
- [x] Vedúci daného semináru vizuálne vidí stav opravovania úloh v sérií
- [ ] Vedúci daného semináru vie uzavrieť poradie série
- [x] Vedúci daného semináru vie nahrať časopis

### Verzia 3.x
- [ ] Vedúci daného semináru vie hromadne vytvoriť registráciu a úlohy používateľom

## Po opravovaní
- [x] Užívateľ si vie pozrieť svoje opravené riešenie (ak odovzdal)
- [x] Užívateľ si vie pozrieť vzorové riešenie
- [x] Užívateľ si vie zobraziť poradie
- [ ] Užívateľ si vie pozrieť časopis
- [ ] Užívateľ vidí, či je séria uzavretá a poradie finálne
- [ ] Bonifikácia sa spočítala správne

### Verzia 3.x
- [ ] Užívateľ vidí či dostal hlasy
- [ ] Užívateľ vidí, či odovzdal po termíne

## Nahratie semestra
- [ ] Vedúci daného semináru vie vytvoriť semester, ideálne nahratím zdrojáku k úlohám a následným doopravením.
- [ ] Vedúci daného semináru vie upraviť súčtový vzorec, deadliny a povolené omeškania

# Jednodňové súťaže

## Prezeranie súťaže
-  [ ] Ak je zverejnený nový ročník vidno kedy sa bude konať
-  [ ] Ak je otvorená registrácia je na ňu link a je vidno do kedy sa dá registrovať
-  [x] Dá sa prekliknúť na pravidlá súťaže
-  [x] Zobrazuje sa krátky popis súťaže
-  [ ] Dá sa prezerať archív súťaže (staré zadania, brožúry, fotky)


## Administrácia jednodňoviek
-  [ ] Vedúci daného semináru vie vytvoriť nový ročník
-  [ ] Vedúci daného semináru vie nastaviť registráciu
-  [ ] Vedúci daného semináru vie pridať brožúrku, výsledkovku ...

### Verzia 3.x
- [ ] Výsledky sú zobrazované ako poradie série

# Obsah

## Príspevky
- [x] Vedúci (správca obsahu) vie pridať príspevok
- [x] Vedúci (správca obsahu) vie upraviť príspevok
- [ ] Vedúci (správca obsahu) je upozornený chybou ak chce pridať príliš dlhý short_text ... tento patrí do description
- [x] Kadžý vie zobraziť príspevky chronologicky
- [ ] K príspevku sa dajú pripojiť linky

### Verzia 3.x
- [ ] Do banneru sa dá pridať upozornenie

## Menu
- [ ] Vedúci (správca obsahu) vie pridať položku v menu
- [ ] Vedúci (správca obsahu) vie upraviť a odstrániť položku v menu

## Statické stránky
-  [ ] Vedúci (správca obsahu) vie pridať statickú stránku
-  [ ] Vedúci (správca obsahu) vie upraviť statickú stránku
-  [ ] Každý si vie pozrieť zverejnenú statickú stránku
-  [ ] Vedúci si vedia pozrieť nezverejnenú statickú stránku

## Obsah
-  [ ] Existuje stránka o 2 percentách
-  [ ] Existuje stránka s kontaktom
-  [ ] Existuje stránka s informáciami o združení, stiahnutím stanov a prihláškou do združenia
-  [x] Existuje stránka s ochranou osobných údajov  
-  [ ] Existuje rázcestníková stránka na naše aktivity

# Administrácia
- [ ] Pri chybe príde upozornenie na email

# Vizuál
- [ ] Stránku vieme zobraziť na mobile
- [ ] Stránka má favicon a vhodný názov v tabe