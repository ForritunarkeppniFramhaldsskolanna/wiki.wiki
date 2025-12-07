Hér eru helstu upplýsingar sem þið þurfið að vita um tólin sem við notum til að samstilla okkur um kóða venjur og tryggja gæði. Tólinn sem talað er um í þessari grein keyra sjálfkrafa í hvert skipti sem sameina á kóða í kóðasöfnum KFFÍ en það er æskilegt að keyra tólin hjá sér áður en kóði er sendur inn.

# Editorconfig

Við styðjumst við [editorconfig](https://editorconfig.org/) til að samstilla ritla hvers og eins, þó svo það sé ekki
krafa að vera með editorconfig sett upp þá getur það leyst óþarfa vandamál á borð við virkni dálkahnapps (tab) og
venditákn (newline). Leiðbeiningar fyrir uppsetningu og nánari upplýsingar má finna [hér](https://editorconfig.org/).

# Python
Við notum [ruff](https://docs.astral.sh/ruff/) til að vera viss um að við séum að fylgja sömu kóðavenjum þegar kemur að python kóða. Sé `ruff` keyrt á skrá sem er partur af kóðasafni fyrir keppni þá mun ruff nota stillingar úr `.ruff.toml` sem er að finna í rót kóðasafns hverrar keppni.

# LaTeX
Uppsettning skjala í LaTeX er endalaust djúp hola og getur reynst erfit að vita hvort eigi að nota "en-dash" eða "em-dash". [chktex](https://www.nongnu.org/chktex/) hjálpar með nákvæmlega það og svo miklu meira sem kemur að uppsetningu latex skjala.

Setja má
```% chktex n```
fyrir ofan línu sem á að hunsa allar viðvaranir af týpu n í þeirri línu.

# C/C++
Ekki hefur en gefist tími til að sitja upp Clang-format og Clang-tidy en þegar tími gefst þá mun það vara við helstu villum sem gerðar eru í C og C++

# Shell / Bash
[shellcheck](https://www.shellcheck.net/)
Við treystum mikið á shell skriptur til að vera viss um að ekkert hafi gleymst eða yfirsést í gerð verkefna. Því er mikilvægt að það séu sem fæstar villur.

# Aspell (Spellcheck)
Við notum Aspell í GitHub Action til að fara yfir stafsetninguna á verkefnalýsingum.
Tólið er ekki fullkomið en höndlar samsett orð á íslensku alveg ágætlega vel.
Stundum þarf að veita undantekningar á orðum sem koma fyrir í verkefnalýsingu, til dæmis fyrir sérnafn, orð á öðru tungumáli eða bara einhversskonar bull.
Þá skal setja það í `problems/{problem}/words_{lang}.txt` skránna undir möppu verkefnisins. Hér er `{lang}` þá ISO 639-2 kóði fyrir tungumálið, til dæmis `is` eða `en`.
Hins vegar, ef undantekningin sem er verið að veita er raunverulega orð í málinu sem einfaldlega vantar í orðabókina, þá má bæta orðinu við í `spellcheck/words_{lang}.txt` í staðin.
