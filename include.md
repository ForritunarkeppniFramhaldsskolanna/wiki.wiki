Mjög sjaldan notað því það þarf að skilgreina hvað er aðgengilegt fyrir hvert forritunarmál, sem er mikil vinna ef styðja á öll mál sem keppendur nota í Forritunarkeppni Framhaldsskólanna.

Þegar kóði á að fylgja öllum skilum í dæmið sem hægt er að kalla í og importa er hann settur í þessa möppu. 
Þá þarf að búa til undirmöppu fyrir gefið forritunarmál og setja skrárnar þar. Til dæmis mætti setja skrá `lib.cpp` í `include/cpp/lib.cpp`.
Athugaðu að ef keppandi/notandi skilar inn skrá sem heitir `lib.cpp` þá yrði hún yfirskrifuð af skránni sem dæmahöfundur skrifaði.

Aðal notagildi fyrir þetta eru:
- Gefa gagnagrunn (skrá) sem forrit má nota í öllum prufutilvikum.
- Gefa keppanda/notanda möguleika á að kalla í föll sem dæmahöfundur skilgreinir. Þá er búið að leysa hlutverkefni fyrir keppanda/notanda eða þröngva notkun á sérstöku falli til að fá upplýsingar án þess að nota output validator.
- Skilgreina svokallaðan driver fyrir forritið. Þá er keppandi/notandi að skila inn kóðasafni sem að forrit frá dæmahöfundi kallar í beint. Forrit dæmahöfundar er þá almennt séð að stýra inntaki og úttaki. Þetta leyfir manni að setja upp kerfi sem svipar til einingaprófana (unittest) eða að framkvæma static validation í forriti dæmahöfunds.