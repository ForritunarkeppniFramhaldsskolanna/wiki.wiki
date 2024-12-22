Fyrsta sem skal skoða er `problem.yaml` skráin.

Þessi skrá inniheldur stillingar og metadata fyrir verkefnið.
Dæmi frá FK2024 er

```yaml
name: Trapizza
author: Arnar Bjarni Arnarson, Eva Natalía Elvarsdóttir
source: Forritunarkeppni Framhaldsskólanna 2024
rights_owner: Forritunarkeppni Framhaldsskólanna
license: cc by-sa
type: scoring
scoring:
    show_test_data_groups: true
limits:
    time_multiplier: 2
keywords: geometry
```

Það eru nokkrar aðrar stillingar í boði en förum gegnum þetta eitt atriði í einu.

## Name

Nafn verkefnisins. Með bilum, sérstöfum, allann pakkann. Nafnið eins og það á að birtast á síðunni, ekki eins og það er í URL endilega.

## Author

Höfundar verkefnis, aðskildir með kommum. Þarf ekki kommu ef það er aðeins einn höfundur. Viljum fá fullt nafn á hverjum höfundi.
Allir sem komu marktækt að dæmahugmynd eða uppsetningu verkefnis teljast höfundar.

## Source

Keppnin eða áfanginn eða hvað sem er annað sem dæmið er gert fyrir. Fyrir forritunarkeppni framhaldsskólanna er þetta `Forritunarkeppni Framhaldsskólanna 20XX`, fyrir áfanga gæti það verið til dæmis `TÖL607G HÍ 20XX`.

## Rights_owner

Eigandi dæmisins. Fyrir forritunarkeppni framhaldsskólanna er þetta `Forritunarkeppni Framhaldsskólanna`. En til dæmis verkefni samin á vinnutíma stofnunar ætti að setja þá stofnun hér, til dæmis `Háskóli Íslands`.

## License

Höfundaréttur dæmis. Höfum ávallt `cc by-sa` í forritunarkeppni framhaldsskólanna, sjá má önnur license sem eru í boði [hér](https://www.kattis.com/problem-package-format/spec/legacy.html#license).

## Type

Ákvarðar hvort dæmið sé pass/fail (getur bara fengið rétt eða rangt) eða scoring (færð stig, almennt 0 til 100). Default er `pass-fail`. Í forritunarkeppni framhaldsskólanna eru öll dæmi `scoring`, en í háskólakeppnum eru almennt öll dæmi `pass-fail`.

## UUID

Einstakt gildi til að einkenna verkefnið. Hægt að nota hvernig UUID sem er, til dæmis frá [þessarri vefsíðu](https://www.uuidgenerator.net/).

## Grading

Hér er hægt að stilla `show_test_data_groups`, sem ákvarðar hvort notandi fái að sjá test data groups þegar hann skilar inn lausn. Í forritunarkeppni framhaldsskólanna höfum við þetta ávallt sem `true`.

## Limits

Hér er hægt að stilla ýmis limits sem við koma dæminu, sjá má allt sem kemur til greina [hér](https://www.kattis.com/problem-package-format/spec/legacy.html#limits). Það sem kemur oftast upp er að setja `time_multiplier` sem sirka 2, því default er 5. Ef hafð er python lausn eða lausn í öðru "hægu" forritunarmáli með í dæminu er 5 overkill. Annað sem kemur einstaka sinnum upp er að stilla hámarksúttaksstærð, hámarksforritslengd og hámarksminnisnotkun. Einnig er hægt að stilla `time_safety_margin` sem er tæknileg stilling sem hefur áhrif á hversu lengi til viðbótar lausn fær að keyra eftir að tíma er lokið, það er notað sem viðmið til að meta hvort lausnir séu nálægt því að vera of hægar eða of hraðar.

## Keywords

Leyfir admins og kennurum að fletta upp dæmum eftir lausnaraðferð eða efni. Gefið sem keywords aðskilin með bilum. Til dæmis fyrir dæmið EEEE eru keywords `bitmask graph reachability`.

## Validator_flags

Ef default validator er notaður, sem skoðar einfaldlega hvort úttak dómara sé jafnt úttaki keppanda (upp að smávægilegum breytingum eins og auka bili eða öðrum rithætti fyrir kommutölur), er hægt að stilla hegðun hans með `validator_flags`. Til dæmis gerir `space_change_sensitive` þannig að hann hunsi ekki mun á bilum og öðru whitespace. Einnig gerir `case_sensitive` svo að hann verði case sensitive, annað en vanalega. Til dæmis í asciikassi2 er línan `validator_flags: space_change_sensitive case_sensitive`.

Hin flaggin tengjast kommutölum. Ef allar kommutölur þurfa að vera réttar upp að beinni skekkju x (sem sagt þær þurfa að vera mest x frá réttu svari) má nota `float_tolerance_absolute x`. Ef þær þurfa að vera réttar upp að hlutfallslegri skekkju x (t.d. ef x er 0.01 mega svör mest vera 1% frá x) má nota `float_tolerance_relative x`. Almennt dugar hvoru tveggja samt, s.s. svarið þarf að hafa annað hvort lága hlutfallslega eða beina skekkju. Þá er notað `float_tolerance x`.

## Validation

Ef ekki dugar að nota default validator, til dæmis því það eru mörg ólík rétt svör sem eiga öll að vera samþykkt, eða dæmið er gagnvirkt, þarf að nota eiginn validator. Ef svo er þarf að setja `validation: custom`. Ef validator á að gefa mishá stig eftir því hversu rétt svarið er, þarf að setja `score` fyrir aftan, og ef það er gagnvirkt þarf að setja `interactive` fyrir aftan. Til dæmis er línan `validation: custom score interactive` í [Gullpeningastaflar](https://open.kattis.com/problems/gullpeningastaflar) því það er bæði gefið stig út frá fjölda fyrirspurna í úttaki og er það gagnvirkt þar að auki til að svara fyrirspurnum.