### Dæmahugmyndir
- Dæmahugmyndir skulu fara undir issues. Þar skal setja allar upplýsingar.
- Umræður eiga sér stað undir issue þá þar sem hægt er að ræða allt hvað varðar hugmyndina.
- Fólk getur líka gefið thumbs up eða thumbs down á issue eftir því hvort þeim finnst það eiga heima í keppninni.
- Issue fyrir dæmi skal merkja með Issue Type: Problem Idea og svo erfiðleikastigi. Ef erfiðleikastigið er óvíst má merkja með öllum erfiðleikastigum sem gætu átt við.
- Planið er að staðla erfiðleikastigin þannig það verði enginn vafi.
- Þegar það er búið að ákveða problem id skal uppfæra nafnið á issue-inu í það.

### Dæmagerð
- Notast er við [problemtools](https://github.com/Kattis/problemtools) fyrir dæmagerð.
- Til að taka að sér dæmagerð skal byrja að filtera issues með `no:assignee`, velja dæmi og assigna það á sig.
- Þægilegt er að afrita example möppuna og vinna út frá henni.
- Þegar kemur að útfærslu dæma skal gera sér branch. T.d. ef planið er að útfæra dæmið í issue "addition" skal gera `git switch -c problems/addition` frá main branch. Breytingum fyrir dæmið er þá pushað á þetta branch.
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
  - Bæta við hlutlausnum, þar á meðal lausnum sem sýna pitfalls, WA, TLE (fyrir pass-fail).
- Þegar bætt er við lausn má það vera röng lausn, hlutlausn eða full lausn. Reynið að hafa forritunarmálin fjölbreytt þar sem þið getið. Mikilvægast er að staðfesta að Python og Java virki, en önnur algeng mál sem keppendur nota eru C++, C#, C, Rust og JavaScript.
- Hlutyfirferð er betri en engin yfirferð. Láta vita hvað var farið yfir / ekki farið yfir í kommenti.
- Yfirferðarmanneskja samþykkir svo pull requestið þegar hún er sátt.
- Þegar pull request er samþykkt skal bíða eftir að yfirdómari (admin) klárar merge.