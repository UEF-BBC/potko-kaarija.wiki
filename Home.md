Pötkökäärijä wiki!
==================

Projektin tavoitteena on automatisoida pötkökäärijä.
Tässä wikissä kerrotaan miten pötkökäärijä toimii, miten se pitäisi automatisoida ja toivottavasti kommentoidaan toteutustakin.

Pötkökäärijän toimintaperiaate
==============================

Pötkökäärijän toimintaperiaate:

1. Käärijän toiseen päähän nostetaan rehupaali (halkaisija 120 cm, pituus reilu 100cm)
2. Hydraylisylinteri työntää paalia eteenpäin käärijässä, kun paalin mitta on siirretty eteenpäin, sylinteri palaa alkupaikkaansa ja käärijään nostetaan uusi paali.
3. Kun ensimmäinen paali saavuttaa käärijän, käärijä alkaa pyöriä ja kierrittää muovia paalin ympäri. Yhden muovin kierroksen aikana **paalin tulee edetä noin 8 cm.**
4. Kun useampia paaleja on kertynyt peräkkäin ensimmäinen laskeutuu maahan rullia pitkin. Käärijä alkaa työntämään itseään eteenpäin kun paalit eivät liu'u maata pitkin.

![Yleiskuvat käärijästä](Images/yleiskuva.jpg)  

![Yleiskuvat käärijästä](Images/yleiskuva.png)  

![Yleiskuvat käärijästä](https://www.dropbox.com/s/ii3ekvfvav1jrbm/yleiskuva.jpg?dl=0)  


Tietoja käärijästä: 80-luvun ihme, johon on itse asennettu polttomoottori, hydraulipumppu ja ohjaushanikat. Alunperin siis kytketty traktorin hydraulijärjestelmään ja ohjattu traktorin vivuilla.  
Lopputuloksena saadaan pitkä pötkö rehua. Muovia säästyy noin puolet verrattuna yksittäisiin paaleihin, koska jokaisen paalin päätyyn ei tarvitse kääriä muovia.

![Valmista pötköä](Images/Lopputulos.jpg)


Osat
====

* Käärijässä on polttomoottori, joka pyörittää 
    * hydraulipumppua ja 
    * sähkögeneraattori, joka lataa 12 voltin akkua.  
* Paaleja työnnetään eteenpäin kahdella hydraulisylinterillä,joiden **työpituus on noin 1.5 metriä**.  
* Käärijää pyöritetään hydraulimoottorilla, joka pyörittää renkasta, joka pyörittää käärijää. Muovi kääriytyy muovirullasta paalin ympärille kun käärijä pyörii.

![Sylinteri](Images/hydraulityontaja.jpg)  

![Käärijä](Images/Kaarija.jpg)  


Hydrauliikka
============

Laitteen hydrauliikka on varsin yksinkertainen.  
1. Polttomoottori pyörittää hydraulipumppua, joka ottaa hydrauliöljyn säiliöstä.
2. Pumpulta öljy menee ohjausvivuille
3. Pumppu on jatkuvatoiminen, eli jos vivut ovat perusasennossa, öljy pääsee vapaasti takaisin säiliöön.
4. Jos vipuja käännetään, öljy ohjautuu joko käärijää pyörittävälle hydraulimoottorille (vipu 1), tai hydraulisylintereihin (vipu 2). Vipu 2 liikuu kahteen suuntaan eli sylinteriä voi ajaa molempiin suuntiin. Mitä enemmän vipua käännetään sitä pienemmäksi vapaan paluun reikä pienenee ja moottorille/sylinterille menevä reikä kasvaa. 
5. Vipuja voi toki kääntää yhtäaikaa. Öljy kulkee aina sitä kautta mitä pääsee helpoimmin. 

![Käärijän hydrauliikkaa](Images/hydrauliikka.jpg)  


Mahdolliset anturit ja ilmaisulaitteet
======================================

1. Narupotentiometri tai vastaava, joka mittaa kuinka ulkona paalia työntävä sylinteri on.  https://en.wikipedia.org/wiki/String_potentiometer. Noin 2 metriä pitkä naru.
2. Käärijän kulmanopeuden mittaus. Esimerkiksi liimataan magneetteja käärijän kylkeen ja lasketaan anturilla ohitustaajuus.
3. Paineanturit kullekin hydraulilaitteelle menevään letkuun, jotta saadaan tietoa mekaanisesta vastuksesta ja sen muutoksista.
4. Mahdollisesti kiihtyvyysanturi, joka aistii kun paali tiputetaan käärijään.
5. Laitteisto, jolla hydrauliventtiilejä säädetään. Ostetaan joko analogiset hydrauliventtiilit, tai solenoidit/vastaavat jotka kääntävät vipuja.
6. Anturi, joka aistii, jos muovi loppuu tai katkeaa. Katkeamisia tapahtuu silloin tällöin. Tätä anturia en vielä tiedä.

Vaatimukset automatisoinnille
=============================

1. Hätäseis käärijän kyljessä
2. Merkkivalo, joka näyttää kun automatisaatio on aktiivinen, esim vilkkuvalo käärijän huipulla.
3. Käärijän pitää tunnistaa kun uusi paali asetetaan traktorilla (kiihtyvyysanturi??), tai käärintäoperaatio pitää voida käynnistää traktorista kaukosäätimellä etänä.
4. Hätäseis kaukosäätimellä traktorista
5. Automatiikan pitää säätää käärijän pyörimisnopeutta ja paalin työntämisnopeutta siten, että yhdellä muovin kierroksella paali liikkuu noin 8 cm eteenpäin. 
6. Paalin liikkuma matka/käärijän kierros -muuttujaa pitää voida muuttaa näppärästi (kaukosäätimestä?).
7. Paalin työntäjä palaa alkupaikkaansa, eli sylinteri menee täyteen mittaansa, kun on työntänyt paalia eteenpäin työetäisyytensä.
8. Käärinnän ja paalin työntämisen on pysähdyttävä jos muovi loppuu tai katkeaa (Miten tämä tunnistetaan?)
9. Selvitetään antureiden ja muiden osien hinnat. Alustava budjetti esim 500€.
10. Käärijää pitää edelleen pystyä käyttämään myös manuaalisesti.


