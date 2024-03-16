## Leiðbeiningar

### Dæmahugmyndir
- Dæmahugmyndir skulu fara undir issues. Þar skal setja allar upplýsingar.
- Umræður eiga sér stað undir issue þá þar sem hægt er að ræða allt hvað varðar hugmyndina.
- Fólk getur líka gefið thumbs up eða thumbs down á issue eftir því hvort þeim finnst það eiga heima í keppninni.
- Issue fyrir dæmi skal merkja með idea og svo erfiðleikastigi. Ef erfiðleikastigið er óvíst má merkja með öllum erfiðleikastigum sem gætu átt við.
- Planið er að staðla erfiðleikastigin þannig það verði enginn vafi.
- Þegar það er búið að ákveða problem id skal uppfæra nafnið á issue-inu í það.

### Dæmagerð
- Notast er við [problemtools](https://github.com/Kattis/problemtools) fyrir dæmagerð.
- Til að taka að sér dæmagerð skal byrja að filtera issues með `no:assignee`, velja dæmi og assigna það á sig.
- Þægilegt er að afrita example möppuna og vinna út frá henni.
- Þegar kemur að útfærslu dæma skal gera sér branch. T.d. ef planið er að útfæra dæmið í issue "addition" skal gera `git switch -c issues/addition` frá main branch. Breytingum fyrir dæmið er þá pushað á þetta branch.
- Þegar útfærsla er tilbúin að einhverju leiti má búa til pull request.
- Gott er að keyra check problem scriptuna áður en það er pushað og laga villur sem koma upp. `./scripts/check_problem.sh problems/<problem_name>`
  Mæli samt með að gera `cp ./scripts/pre-commit ./.git/hooks/pre-commit` til að forðast að keyra check script manually.
- Ekki vera feimin við að skrá aðra sem "Requested reviewer"

### Yfirferð
- Aðrir dæmahöfundar fara yfir pull requestið og gera ábendingar um hvað gæti þurft að endurskoða eða laga.
- Forgangsraða: Awaiting review by you or your team > Review required > Not reviewed by you
- Hvert dæmi skal vera yfirfarið af minnsta kosti tveimur öðrum aðilum, en best væri að fá fleiri.
- Yfirferð felst að mestu leiti í að:
  - Ræða núverandi útfærslu/uppsetningu
  - Fara yfir allar skrár.
  - Bæta við accepted lausn.
  - Bæta við hlutlausnum, þar á meðal lausnum sem sýna pitfalls, WA, TLE, etc.
- Þegar bætt er við lausn má það vera röng lausn, hlutlausn eða full lausn. Reynið að hafa forritunarmálin fjölbreytt þar sem þið getið. Mikilvægast er að staðfesta að Python og Java virki, en önnur algeng mál sem keppendur nota eru C++, C#, C, Rust og JavaScript.
- Hlutyfirferð er betri en engin yfirferð. Láta vita hvað var farið yfir / ekki farið yfir í kommenti.
- Yfirferðarmanneskja samþykkir svo pull requestið þegar hún er sátt.
- Þegar pull request er samþykkt skal bíða með merge, yfirdómari (admin) sér um að klára merge.


## Hvernig er verkefni sett upp?

Ef þú hefur ekki náð í repoið þarftu að keyra eftirfarandi til að tryggja að allt virki.

```bash
git clone git@github.com:ForritunarkeppniFramhaldsskolanna/FK2025.git
cd FK2025
git submodule update --init --recursive
```

Fyrsta skrefið er að skipta yfir á `main` og búa til branch þaðan fyrir verkefnið.

```bash
git switch main
git pull
git checkout -b issues/<problemid>
```

Öll verkefnin eru geymd undir `problems` og má þar finna verkefni undir nafninu `example`.
Hentugt er að afrita möppuna og vinna út frá því þar sem inní henni er algengasti strúkturinn uppsettur.

```bash
cd problems
cp -r example <problemid>
cd <problemid>
```

Verkefnin eru sett saman af nokkrum þáttum:
- `attachments` (í sérstökum tilfellum)
- `data`
- `include` (í sérstökum tilfellum)
- `input_validators`
- `output_validators` (í sérstökum tilfellum)
- `problem_statement`
- `problem.yaml`
- `submissions`

Skoðum hvert og eitt fyrir sig.

### problem.yaml

Fyrsta sem skal skoða er `yaml` skráin.
Þessi skrá inniheldur stillingar og metadata fyrir verkefnið.
Almenna uppsettningin er 

```yaml
author: Jón Gunnarsson, Gunna Jónsdóttir
source: Forritunarkeppni Framhaldsskólanna 2023
rights_owner: Forritunarkeppni Framhaldsskólanna
license: cc by-sa
type: scoring
grading:
    show_test_data_groups: true
```

Það eru nokkrar aðrar stillingar í boði til dæmis er hægt að bæta við `validation: custom interactive` ef dómarinn á að vera gagnvirkur gegn lausn keppandans.

### problem_statement

Hér eru verkefnalýsingar geymdar fyrir verkefnið.
LaTeX er notað til að setja upp verkefnalýsingar og fyrstu línurnar gefa upp nafn verkefnis og mynd sem fylgir.
Hér er dæmi sem lýsir strúktúr skránnar.

```latex
\problemname{Nafn á verkefni}
\illustration{image_file_without_extension}{Mynd fengin af \href{https://flickr.com/blah/blah/1234}{flickr.com}}

Hér kemur almenn lýsing.

Hún er oftast nokkrar efnisgreinar.

\section*{Inntak}
Hér er lýst hvernig á að les inn inntakið. Forminu skal lýsa þannig það sé ótvírætt.
Til dæmis: Inntak er ein lína með einni heiltölu $n$.

\section*{Úttak}
Hér er lýst hvernig á að skrifa út úttakið. Forminu skal lýsa þannig það sé ótvírætt.
Til dæmis: Úttak er ein lína með einni heiltölu $m$, þar sem $m$ uppfyllir $n + m = 0$.

\section*{Stigagjöf}
Hér er venjulega bara tafla sem lýsir stigagjöfinn eftir stigahópum.
Í örfáum verkefnum er frekar notað texta til að lýsa stigagjöfinni, 
til dæmis ef dómarinn á að gera upp á milli misgóðra svara eins besta svar við TSP.
\begin{tabular}{|l|l|l|}
\hline
Hópur & Stig & Takmarkanir \\ \hline
1     & 40   & $n = 0$ \\ \hline
2     & 30   & $0 \leq  n \leq 10**9$ \\ \hline
3     & 30   & $-10**9 \leq n \leq 10**9 \\ \hline
\end{tabular}
```

Hér geta verið margar skrár en þær sem eru notaðar fyrir verkefnið eru allar á forminu `problem.<lang>.tex`.
Tungumálið er skráð samkvæmt tveggja stafa kóða eða ISO 639-1.
Við krefjumst þess að verkefnið sé með íslenska lýsingu og helst enska þýðingu líka.

### submissions

Undir þessarri möppu eru nokkrar undirmöppur, `accepted`, `partially_accepted`, `wrong_answer`, `time_limit_exceeded` og `run_time_error`
Þegar mögulegt er, þá nefnum við lausnir með afturskeyti sem lýsir fjölda stiga sem hún á að fá, t.d. `arnar_naive_50.py` eða `atli_smart_100.cpp`.

#### accepted

Hér fara allar lausnir sem fá 100 stig. Það þarf að vera að minnsta kosti ein lausn hér.
Lausnirnar sem eru hér ákvarða tímamörkin sem verkefnið fær.
Hægasti tími lausnar hér er margfaldaður með gildi (5 er default) og svo er rúnað upp til að fá tímatakmörk í sekúndum.
Eins og er höfum við þá kröfu að hvert dæmi sé með accepted lausn í Python og C++.
Ráðlegt er að prófa Java/C# lausn ef mikið input/output er í verkefninu.

#### partially_accepted

Hér fara allar lausnir sem ná ekki 100 stigum og ekki 0 stigum.
Mikilvægt er að það sé lausn fyrir hvern stigahóp.

#### wrong_answer

Hér fara allar lausnir sem fá niðurstöðuna Wrong Answer (WA) og því einnig 0 stig.
Hér skal vera minnst ein lausn.

#### time_limit_exceeded

Hér fara allar lausnir sem fá niðurstöðuna Time Limit Exceeded (TLE) og því einnig 0 stig.
Hér skal vera minnst ein lausn nema þegar verkefnið snýst að engu leiti um tímaflækjustig.

#### run_time_error

Hér fara allar lausnir sem fá niðurstöðuna Run Time Error (RTE) og því einnig 0 stig.
Athugaðu að Memory Limit Exceeded (MLE) er stundum túlkað sem RTE.

### input_validators

Þegar búið er að skrifa lýsingu þar sem inntaksstærðir verkefnis hafa komið fram að þá er gott að skrifa forrit til að tryggja að gögnin uppfylli skilyrðin.
Hér er annaðhvort hægt að nota `.ctd` skrár eða skrifa forrit sem les inn gögn og hættir keyrslu með exit code 42 ef allt er í góðu.

### data

Hér eru gögnin búin til. Við notum oftast `testdata_tools` til að aðstoða við þetta.
Hér er `bash` scripta að nafni `generator` keyrð til þess að búa til gögnin.

**Athugið**: Það þarf að keyra hana handvirkt áður en `verifyproblem` er keyrt með `./generator`. Við setjum ekki secret möppuna í git söguna til að minnka gagnaflæði.

Hún inniheldur lýsingar fyrir stigahópana.
Oftast skrifum við einnig python forrit sem sér um að búa til hvert prófunartilvik og getur `generator` kallað í hana.
Í `generator` skal stilla fyrir hvern hóp `input_validator_flags` þar sem á við, til að tryggja að mörkin séu þétt í hverjum hóp fyrir sig. Skipunin fyrir þetta er `limits` í `testdata_tools`.
Það sama má gera við `output_validator_flags` ef að yfirferð úttflaks á að vera mismunandi milli hópa. Skipunin fyrir það er `output_validator_flags`.
Ef sérstök prufutilvik eru skrifuð til að brjóta einhverjar lausnir skal nota `desc "Your description here"` á eftir `tc` skipuninni til að lýsa hvað er verið að prófa í prufutilvikinu.
Þá verður lýsingin á prufutilvikinu sýnileg í yfirferðarkerfinu.

Í undirmöppunni `sample` þarf handvirkt að breyta `*.in` skránum, sem eru inntökin fyrir sýnidæmin.
Það er hægt að fikta meira í stillingunum í `testdata.yaml` en sjaldgæft að þurfi að gera það.

Þegar allt er uppsett má keyra `verifyproblem .` inní möppunni fyrir verkefnið.
Ef það eru engar varúðir eða villur þá er einnig sniðugt að fara í grunnmöppuna á repoinu og keyra `./scripts/check_problem.sh problems/<problemid>`
Þar eru fleiri athuganir framkvæmdar til að tryggja gæði.

