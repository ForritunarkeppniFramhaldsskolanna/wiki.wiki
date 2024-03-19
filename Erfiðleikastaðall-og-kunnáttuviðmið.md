## Erfiðleikastig

Lausnarhlutfall getur annaðhvort þýtt hlutfall keppanda sem leysa verkefnið uppá 100 stig eða áætlaður meðalstigafjöldi á fimm klukkutímum fyrir verkefnið eitt og sér.

Þegar minnst er á gagnagrindur hérna er notast við nöfnin í C++ innbyggða kóðasafninu.

### Trivial (Fáfengilegt)

- Lausnarhlutfall: `~95-100%`
- Þetta eru dæmin sem allir ættu að geta leyst eftir nokkrar vikur af forritunarkennslu.
- Inntak er sett upp þannig það þarf ekki að framkvæma neina vinnslu nema að breyta í rétta týpu. Til dæmis: að þurfa að breyta í heiltölu er í lagi en að þurfa að skipta línu á tóka eins og ` ` eða `, ` er ekki í lagi. Oftast þýðir þetta að hver inntakseining kemur fyrir á sér línu.
- Úttak er sett upp á svipaðan máta og inntak. Ekki er þörf á að skipta því upp á neinn sniðugan máta. Reynum líka oftast að hafa bara eina úttakseiningu í þessum dæmum.
- Engar lykkjur skulu vera nauðsynlegar. Reynum að forðast endurteknar aðgerðir í heild sinni, en ef það þarf að þá skal vera föst inntaksstærð til að vinna með.
- Engin endurkvæmni.
- Bara grunntýpur (int, bool, float) og strengir. Engar gagnagrindur aðrar en strengir.
- Fyrir strengi höldum við okkur einungis við einfaldar innbyggðar aðgerðir eins og lengd og vísa í gildi með fasta.
- Það er undantekning að dæmi sé annað en `ad-hoc`, lýsingin ætti að gefa reikniritið svona um það bil, það er engin *þraut*.
- Dæmi um gömul verkefni þessum hóp eru: TODO

### Very easy (Mjög auðvelt)

- Lausnarhlutfall: `~90-95%`
- Inntaki og úttaki er ennþá haldið á einfaldasta formi.
- Lykkjur eru leyfilegar hér, en forðumst flókin skilyrði og hreiðrun (e. nesting). Lykkjurnar ættu að vera einfaldar, t.d. `for i in range(n)` lykkjur, ekki þörf á `while` lykkjum.
- Engin endurkvæmni.
- Leyfðar gagnagrindur eru `array` (kyrrleg fylki) og `vector` (kvikleg fylki). Strengir eru ýmist kyrrleg eða kvikleg fylki eftir forritunarmálum.
- Leyfum aðeins flóknari innbyggðar aðgerðir og einnig að vísa inn í gagnagrind með breytu. Aðgerðir ættu að vera einfaldar samt sem áður.
- Það er undantekning að dæmi sé annað en `ad-hoc`, lýsingin ætti að gefa reikniritið svona um það bil, það er engin *þraut*.
- Dæmi um gömul verkefni þessum hóp eru: TODO

### Easy (Auðvelt)

- Lausnarhlutfall: `~75-90%`
- Inntak og úttak má núna innihalda margar einingar á einni línu. Þörf á t.d. `str.split` í Python til að lesa inn inntak er í lagi.
- Lykkjur mega vera flóknari núna. Tvöföld lykkja er í lagi ef báðar lykkjur eru `for i in range(n)` lykkjur.
- Engin endurkvæmni.
- Leyfum núna flóknari vinnslu með gagnagrindurnar úr fyrri flokk og bætum við associative array (dict).
- Verkefnin mega núna innihalda *þraut* og vera meira en bara útfærsla en þá á útfærslan að vera einföld á móti.
- Áhersla er enn á réttleika, en ekki tímaflækju, þó smá aðgreining er í lagi.
- Dæmi um gömul verkefni þessum hóp eru: TODO

### Easy-Medium (Millilétt)
- Lausnarhlutfall: `~60-75%`
- Takmarkanir á lykkjum farnar.
- Leyfum núna notkun á innbyggðum gagnagrindum, en notkunin ætti að vera einföld.
- Fólk er oft gráðugt í að leysa hluti gráðugt þannig verkefni með gráðuga lausn mega vera hér ef þau eru einföld.
- Þyngri `ad-hoc` verkefni og *þrautir* sem krefjast ekki þekkingu á almennum lausnaraðferðum eða flóknari gagnagrindum.
  - Undantekning er einföld Complete Search, til dæmis að skoða öll pör
- Jafnari áhersla á réttleika og tímaflækju.
- Dæmi um gömul verkefni þessum hóp eru: TODO

### Medium (Millistig)
- Lausnarhlutfall: `~40-60%`
- Endurkvæmni leyfileg.
- Problem solving paradigms mega koma inn hér:
  - Complete search
  - Binary Search
  - Greedy
  - DP (Einvítt með fastan fjölda skrefa frá hverri stöðu)
- Áhersla á tímaflækju fyrir full stig
- Dæmi um gömul verkefni þessum hóp eru: TODO

### Medium-Hard (Millierfitt)
- Lausnarhlutfall: `~25-40%`
- Hér mega net koma til sögunnar. BFS og DFS þá helst.
- Dæmi um gömul verkefni þessum hóp eru: TODO

### Hard (Erfitt)
- Lausnarhlutfall: `~10-25%`
- Dæmi um gömul verkefni þessum hóp eru: TODO

### Very Hard (Mjög erfitt)
- Lausnarhlutfall: `~5-10%`
- Dæmi um gömul verkefni þessum hóp eru: TODO

### Too Hard (Of erfitt)
- Lausnarhlutfall: `~0-5%`
- Verkefni sem við búumst ekki við að neinn keppandi leysi fyrir full stig.
- Mögulega sniðugra að senda sem *Task proposal* á NOI, BOI eða IOI, en ekkert endilega.
- Oftast höfum við allavega eitt svona verkefnið með til þess að geta keppendur geti fiktað við það.
- Dæmi um gömul verkefni þessum hóp eru:
- - [Lykilorð](https://open.kattis.com/problems/lykilord)
- - [Orðla](https://open.kattis.com/problems/ordla)
- - [Skattmann](https://open.kattis.com/problems/skattmann)