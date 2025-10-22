## Erfiðleikastig

**Athugið: Nöfn erfiðleikastiga voru valin vegna þess að þau eru hentug og náttúruleg. Fólk getur haft mismunandi skoðanir um erfiðleika og líklegt er að framhaldsskólanemar muni vera ósammála okkur um einhverja röðun. Við erum hér að miða við hvernig við flokkum verkefni fyrir Alfa deildina, sem er hugsuð sem undanfari ólympíuleikaþátttöku. Þessi staðall er bæði skrifaður fyrir dæmahöfunda til að flokka verkefni og fyrir keppendur til að vita hverju við búumst við frá þeim í kunnáttu.**

*Lausnarhlutfall* getur annaðhvort þýtt hlutfall keppanda sem leysa verkefnið uppá 100 stig eða áætlaður meðalstigafjöldi á fimm klukkutímum fyrir verkefnið eitt og sér. Það er ekki mjög nákvæm vísindi heldur gróft viðmið. Hér er miðað við hlutfall keppenda í Alfa, Beta og Delta.

Þegar minnst er á *gagnagrindur* hérna er notast við nöfnin í C++ innbyggða kóðasafninu.

*Skilvirkni* getur vísað í að lágmarka tímaflækju, minnisflækju eða fjölda aðgerða í (oftast) gagnvirkum (e. interactive) verkefnum.

Einnig má sjá upplýsingar um hvað námsefnið fyrir IOI keppnina er [hér](https://ioinformatics.org/page/syllabus/12) og fyrir EJOI [hér](https://2025.ejoi.org/syllabus/).

### Very trivial (Mjög fáfengilegt)

- Lausnarhlutfall: `~100%`
- Þetta eru dæmin sem allir ættu að geta leyst eftir nokkrar vikur af forritunarkennslu.
- Inntak er sett upp þannig það þarf ekki að framkvæma neina vinnslu nema að breyta í rétta týpu. Til dæmis: að þurfa að breyta í heiltölu er í lagi en að þurfa að skipta línu á tóka eins og ` ` eða `, ` er ekki í lagi. Oftast þýðir þetta að hver inntakseining kemur fyrir á sér línu.
- Úttak er sett upp á svipaðan máta og inntak. Ekki er þörf á að skipta því upp á neinn sniðugan máta. Reynum líka oftast að hafa bara eina úttakseiningu í þessum dæmum.
- Engar lykkjur skulu vera nauðsynlegar. Reynum að forðast endurteknar aðgerðir í heild sinni, en ef það þarf að þá skal vera föst inntaksstærð til að vinna með. 
- Engin endurkvæmni.
- Bara grunntýpur (int, bool, float) og strengir. Engar gagnagrindur aðrar en strengir.
- Fyrir strengi höldum við okkur einungis við einfaldar innbyggðar aðgerðir eins og lengd og vísa í gildi með fasta.
- Það má krefjast vísun í strengi með fastan vísi, til dæmis fremst eða aftast.
- Það er undantekning að dæmi sé annað en `implementation`, lýsingin ætti að gefa reikniritið svona um það bil, það er **oftast** engin *þraut*.
- Það er hins vegar leyfilegt að krefjast lesskilnings á dæmalýsingu.
- Dæmi um gömul verkefni þessum hóp eru:
- - [Velkomin](https://open.kattis.com/problems/velkomin)
- - [Lubbi Lærir](https://open.kattis.com/problems/lubbilaerir)
- - [Flýtibaka](https://open.kattis.com/problems/flytibaka)
- - [Leggja Saman](https://open.kattis.com/problems/leggjasaman)

### Trivial (Fáfengilegt)

- Lausnarhlutfall: `~95-100%`
- Inntaki og úttaki er ennþá haldið á einfaldasta formi.
- Frá og með hér má krefjast einfaldrar flæðisstýringar með `if-else` skipunum.
- Hér bætist einnig við `for`-lykkjur með fastan fjölda ítrana, sem má vissulega leysa án lykkja en nægrar þrjósku, getur verið allt að hundrað ítranir sem þarf að skrifa út handvirkt annars.
- Það er undantekning að dæmi sé annað en `implementation`, lýsingin ætti að gefa reikniritið svona um það bil, það er **oftast** engin *þraut*.
- Hér má biðja um að vísa í strengi með ekki föstum vísi.
- Dæmi um gömul verkefni þessum hóp eru:
- - [Hipp Hipp](https://iceland.kattis.com/problems/hipphipp)
- - [Veður - Vindhraði](https://open.kattis.com/problems/vedurvindhradi)
- - [Millifærsla](https://open.kattis.com/problems/millifaersla)

### Very easy (Mjög auðvelt)

- Lausnarhlutfall: `~90-95%`
- Inntaki og úttaki er ennþá haldið á einfaldasta formi.
- Lykkjur eru leyfilegar hér, en forðumst flókin skilyrði og hreiðrun (e. nesting). Lykkjurnar ættu að vera einfaldar, t.d. `for i in range(n)` lykkjur, ekki þörf á `while` lykkjum.
- Ennþá engin endurkvæmni.
- Leyfðar gagnagrindur eru nú `array` (kyrrleg fylki) og `vector` (kvikleg fylki). Strengir eru ýmist kyrrleg eða kvikleg fylki eftir forritunarmálum.
- Leyfum aðeins flóknari innbyggðar aðgerðir og einnig að vísa inn í gagnagrind með breytu. Aðgerðir ættu að vera einfaldar samt sem áður.
- Það er undantekning að dæmi sé annað en `implementation`, lýsingin ætti að gefa reikniritið svona um það bil, það er **oftast** engin *þraut*.
- Dæmi um gömul verkefni þessum hóp eru: 
- - [Ullen Dullen Doff](https://open.kattis.com/problems/ullendullendoff)
- - [Takk fyrir mig](https://iceland.kattis.com/problems/takkfyrirmig)

### Easy (Auðvelt)

- Lausnarhlutfall: `~75-90%`
- Inntak og úttak má núna innihalda margar einingar á einni línu. Þörf á t.d. `str.split` í Python til að lesa inn inntak er í lagi.
- Lykkjur mega vera flóknari núna. Tvöföld lykkja er í lagi ef báðar lykkjur eru `for i in range(n)` lykkjur, `while` lykkjur líka leyfðar núna.
- Ennþá engin endurkvæmni.
- Leyfum núna flóknari vinnslu með gagnagrindurnar úr fyrri flokk og bætum við associative array (dict).
- Verkefnin mega núna innihalda *þraut* og vera meira en bara útfærsla en þá á útfærslan að vera einföld á móti.
- Áhersla er enn á réttleika, en ekki skilvirkni, þó smá aðgreining er í lagi.
- Dæmi um gömul verkefni þessum hóp eru: 
- - [ASCII Kassi](https://open.kattis.com/problems/asciikassi)
- - [Framvindustika](https://open.kattis.com/problems/framvindustika)
- - [Tok Tik](https://iceland.kattis.com/problems/toktik)
- - [Skammstöfun](https://open.kattis.com/problems/skammstofun)

### Easy-Medium (Millilétt)
- Lausnarhlutfall: `~60-75%`
- Takmarkanir á lykkjum farnar.
- Leyfum núna notkun á innbyggðum gagnagrindum, en notkunin ætti að vera einföld.
- Fólk er oft gráðugt í að leysa verkefni með gráðugri aðferð, þannig verkefni með gráðuga lausn mega vera hér ef þau eru einföld.
- Þyngri `implementation` verkefni og *þrautir* sem krefjast ekki þekkingu á almennum lausnaraðferðum eða flóknari gagnagrindum.
- Undantekning er einföld Complete Search, til dæmis að skoða öll pör,
- Jafnari áhersla á réttleika og tímaflækju.
- Smá stærðfræði má koma inn hér, einfaldar talningar og slíkt.
- Dæmi um gömul verkefni þessum hóp eru: 
- - [Ball](https://open.kattis.com/problems/ball)
- - [Matarinnkaup](https://open.kattis.com/problems/matarinnkaup)
- - [Guillaume](https://open.kattis.com/problems/guillaume)
- - [Háhýsi](https://iceland.kattis.com/problems/iceland.hahysi)

### Medium (Millistig)
- Lausnarhlutfall: `~40-60%`
- Endurkvæmni leyfileg.
- Problem solving paradigms mega koma inn hér:
  - Complete search
  - Binary Search
  - Greedy
  - DP (Einvítt með fastan fjölda skrefa frá hverri stöðu, t.d. prefix sum)
- Áhersla á skilvirkni fyrir full stig
- Dæmi um gömul verkefni þessum hóp eru:
- - [Samlokur](https://open.kattis.com/problems/samlokur) (Gráðugt)
- - [Sannvirði](https://open.kattis.com/problems/sannvirdi) (Helmingunarleit)
- - [Veggjakalli](https://iceland.kattis.com/problems/veggjakalli) (Prefix sum/einföld kvik bestun)
- - [Aldursröðun](https://open.kattis.com/problems/aldursrodun) (Tæmandi leit)

### Medium-Hard (Millierfitt)
- Lausnarhlutfall: `~25-40%`
- Hér mega net koma til sögunnar. BFS og DFS þá helst. Einnig einfaldari gagnagrindur eins og union find eða kvik millierfiða kvika bestun.
- Dæmi um gömul verkefni þessum hóp eru: 
- - [Vinir](https://iceland.kattis.com/problems/iceland.vinir) (Union find)
- - [Stikl](https://open.kattis.com/problems/stikl) (Sparse table/Millierfið kvik bestun)
- - [Brýr](https://iceland.kattis.com/problems/bryr) (BFS/Dijkstra)

### Hard (Erfitt)
- Lausnarhlutfall: `~10-25%`
- Hér fara oft dæmi sem nota þyngri reiknirit, en á staðlaðan máta, eða þyngri dæmi sem nota enga sérþekkingu.
- Dæmi um gömul verkefni þessum hóp eru:
- - [Þarasöfnun](https://open.kattis.com/problems/tharasofnun) (Þungt, engin sérþekking)
- - [Rúnnfræði](https://open.kattis.com/problems/runnfraedi) (Þungt, engin sérþekking)
- - [Snóker](https://open.kattis.com/problems/snoker) (Rúmfræðisérþekking)
- - [Pönnukökur](https://iceland.kattis.com/problems/iceland.ponnukokur) (Sérþekking á gagnagrind)
- - [Formúlublað](https://iceland.kattis.com/problems/iceland.formulublad) (Sérþekking á kvikri bestun)

### Very Hard (Mjög erfitt)
- Lausnarhlutfall: `~5-10%`
- Oft helsti munurinn á verkefnum hér og í hard, er að hér er ætlast til að forrita þurfi sérgagnagrindur, reiknirit, þyngri tölvuhögunarskilning eða þyngri stærðfræði.
- Dæmi um gömul verkefni þessum hóp eru:
- - [Kolkrabbaleikarnir](https://open.kattis.com/problems/kolkrabbaleikarnir) (Þung kvik bestun með þyngri stærðfræði)
- - [Níulegasti grunnurinn](https://open.kattis.com/problems/niulegastigrunnurinn) (Þyngri stærðfræði)
- - [Enn Eitt EEEE Erfiði](https://open.kattis.com/problems/eeee) (Þyngri tölvuhögunarskilningur)
- - [Veður - Vegakerfi](https://open.kattis.com/problems/vedurvegakerfi) (Sérútfærð gagnagrind)
- - [Ríkjafræði 2](https://open.kattis.com/problems/rikjafraedi2) (Offline reiknirit, óvenjuleg beiting reiknirits)

### Too Hard (Of erfitt)
- Lausnarhlutfall: `~0-5%`
- Verkefni sem við búumst ekki við að neinn keppandi leysi fyrir full stig.
- Mögulega sniðugra að senda sem *Task proposal* á NOI, BOI eða IOI, en ekkert endilega.
- Oftast höfum við allavega eitt svona verkefnið með til þess að geta keppendur geti fiktað við það.
- Oft verkefni þar sem stigagjöf er sett upp þannig keppendur geti hægt og rólega fengið aðeins hærri stig (1 stig aukalega í einu) með því að fikta meira og meira.
- Dæmi um gömul verkefni þessum hóp eru:
- - [Lykilorð](https://open.kattis.com/problems/lykilord)
- - [Orðla](https://open.kattis.com/problems/ordla)
- - [Skattmann](https://open.kattis.com/problems/skattmann)