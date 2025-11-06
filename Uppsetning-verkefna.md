Ef þú hefur ekki náð í repoið þarftu að keyra eftirfarandi til að tryggja að allt virki.

```bash
git clone git@github.com:ForritunarkeppniFramhaldsskolanna/FK2026.git
cd FK2026
git submodule update --init --recursive
```

Fyrsta skrefið er að skipta yfir á `main` og búa til branch þaðan fyrir verkefnið.

```bash
git switch main
git pull
git switch -c problems/<problemid>
```

Hér er `<problemid>` að vísa í það sem þekkist sem `shortname`.
Þetta er venjulega bara ASCII útgáfan af upprunalegum titli án bila, til dæmis `Hár þröskuldur` yrði `harthroskuldur` og `Maraþon` gæti orðið `marathon2` af því `marathon` var þegar í notkun á Kattis.
Þetta er ekki gildi sem er notað til að einkenna verkefnið, í það er UUID notað. Þetta er til að hafa nöfn á möppum og slóðum og slíku.

Öll verkefnin eru geymd undir `problems` og má þar finna verkefni undir nafninu `example`.
Hentugt er að afrita möppuna og vinna út frá því þar sem inní henni er algengasti strúkturinn uppsettur.

```bash
cd problems
cp -r example <problemid>
cd <problemid>
```

Verkefnin eru sett saman af nokkrum þáttum, sem koma fram hér í þægilegri röð fyrir uppsetningu:

- [`problem.yaml`](https://github.com/ForritunarkeppniFramhaldsskolanna/wiki/wiki/problem.yaml)
- [`problem_statement`](https://github.com/ForritunarkeppniFramhaldsskolanna/wiki/wiki/problem_statement)
- [`submissions`](https://github.com/ForritunarkeppniFramhaldsskolanna/wiki/wiki/submissions)
- [`input_validators`](https://github.com/ForritunarkeppniFramhaldsskolanna/wiki/wiki/input_validators)
- [`data`](https://github.com/ForritunarkeppniFramhaldsskolanna/wiki/wiki/data)
- [`output_validators`](https://github.com/ForritunarkeppniFramhaldsskolanna/wiki/wiki/output_validators) (valkvæmt)
- [`attachments`](https://github.com/ForritunarkeppniFramhaldsskolanna/wiki/wiki/attachments) (valkvæmt)
- [`include`](https://github.com/ForritunarkeppniFramhaldsskolanna/wiki/wiki/include) (valkvæmt)

Þegar allt er uppsett má keyra `verifyproblem .` inní möppunni fyrir verkefnið.
Ef það eru engar varúðir eða villur þá er einnig sniðugt að fara í grunnmöppuna á repoinu og keyra `./scripts/check_problem.sh problems/<problemid>`
Þar eru fleiri athuganir framkvæmdar til að tryggja gæði.