# Vsebinski načrt

## Opis aplikacije

Ob zagonu aplikacije se odpre glavno okno z igralno ploščo, na kateri lahko dva igralca igrata [sim](https://en.wikipedia.org/wiki/Sim_(pencil_game)). Vsak od igralcev je lahko človek ali računalnik. 
Človek igra tako, da označi dve različni piki in s tem nariše črto med njima. 

Aplikacija je v enem od treh stanj:

1. Začetek - uporabnik izbere eno od štirih možnostih igranja (če ne izbere ničesar, so privzete nastavitve človek - človek):
   * človek - človek
   * človek - računalnik
   * računalnik - človek
   * računalnik - računalnik
2. Igra - med igro so v oknu naslednji podatki:
   * trenutna pozicija
   * kdo je trenutno na potezi
3. Konec igre - izpiše poraženca in odebeli njegov trikotnik.

Prehodi med stanji:

* Prehod iz začetka v igro: sproži ga uporabnik, ko izbere način igranja
* Prehod iz igre v konec igre: sproži ga uporabniški vmesnik, ko ugotovi, da je igre konec
* Prehod iz konca igre v začetek igre: uporabnik klikne na gumb "nova igra" ali izbere nova igralca
* Prehod iz igre v (novo) igro: uporabnik klikne gumb "nova igra" ali izbere nove igralce

## Struktura programa

Program je implementiran v Pythonu 3 in sestoji iz dveh delov:

1. **Uporabniški vmesnik:** uporablja knjižnico [tkinter](http://infohost.nmt.edu/tcc/help/pubs/tkinter/web/index.html).

2. **Računalniški igralec:** računalnik bo izbiral svoje poteze z algoritmom [minimax](https://en.wikipedia.org/wiki/Minimax) ali [alfa-beta rezanjem](https://en.wikipedia.org/wiki/Alpha–beta_pruning).

### Kako zaženemo program

Glavni program poženemo z

    python sim.py [-- globina n]

kjer je `n` neobvezen parameter, ki pove maksimalno globino za izbrani algoritem.

### Razredi

Vsi razredi so v datoteki `sim.py`, ker gre za zelo preprosto aplikacijo.

#### Razred `Gui`

Razred, v katerem je definiran uporabniški vmesnik. Metode:

* `zacni_igro(self, Igralec_X, Igralec_O)`: začni igrati igro z danimi igralci
* `koncaj_igro(self, zmagovalec, trojak)`: končaj igro z danim zmagovalecem in zmagovalno trojko
* `prekini_igralce(self)`: sporoči igralcem, da morajo nehati razmišljati
* `zapri_okno(self, master)`: metoda se pokliče, ko uporabnik zapre aplikacijo
* `narisi_crto(self, prva_pika, druga_pika, barva, debelina=5)`: nariše črto med pikama s privzeto debelino 5
* `pika_klik(self, poziciija)` 
* `povleci_potezo(self, pozicija)`: povleče potezo
* `razveljavi_potezo(self)`: razveljavi potezo 

#### Razred `Igra`

Objekt tega razreda vsebuje trenutno stanje igre, kakor tudi njeno zgodovino. Ima
naslednje metode:

* `shrani_pozicijo(self)`
* `kopija(self)`: vrne kopijo igre
* `razveljavi(self)`
* `je_veljavna(self, i, j)`: preveri ali je poteza med pikama veljavna
* `je_konec(self)`: vrne trojico (True, porazenec, povezane pike), če je igra končana in (False, None, PRAZNO), če igre še ni konec
* `veljavne_poteze(self)`: vrne seznam veljavnih potez
* `povleci(self, i, j)`: povleče potezo in vrne dvojico pik, če je ta veljavna in vrne None če ni

#### Igralci

Razne vrste igralcev (človek, algoritem minimax, algoritem alfa-beta) predstavimo vsakega
s svojim razredom. Objekt, ki predstavlja igralca, mora imeti naslednje metode:

* `__init__(self, gui)`: konstruktorju podamo objekt `gui`, s katerim lahko dostopa do uporabniškega vmesnika in stanja igre
* `igraj(self)`: GUI pokliče to metodo, ko je igralec na potezi
* `klik(self, i, j)`: GUI pokliče to metodo, če je igralec na potezi in je uporabnik kliknil polje `(i,j)` na plošči
* `prekini(self)`

##### Razred `Clovek`

Igralec je človek, potezo dobi s klikom na miško.

##### Razred `Minimax`

Igralec računalnik, ki igra z metodo minimax.

##### Razred `Alpha_Beta`

Igralec računalnik, ki igra z metodo alpha-beta.
