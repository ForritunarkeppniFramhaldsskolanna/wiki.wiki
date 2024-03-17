Hér eru gögnin búin til. Við notum oftast `testdata_tools` til að aðstoða við þetta.
Hér er `bash` scripta að nafni `generator` keyrð til þess að búa til gögnin.

**Athugið**: Það þarf að keyra hana handvirkt áður en `verifyproblem` er keyrt með `./generator`. Við setjum ekki secret möppuna í git söguna til að minnka gagnaflæði.

Hún inniheldur lýsingar fyrir stigahópana.
Oftast skrifum við einnig python forrit sem sér um að búa til hvert prófunartilvik og getur `generator` kallað í hana.
Í `generator` skal stilla fyrir hvern hóp `input_validator_flags` þar sem á við, til að tryggja að mörkin séu þétt í hverjum hóp fyrir sig. Skipunin fyrir þetta er `limits` í `testdata_tools`.
Það sama má gera við `output_validator_flags` ef að yfirferð úttflaks á að vera mismunandi milli hópa. Skipunin fyrir það er `output_validator_flags`.
Ef sérstök prufutilvik eru skrifuð til að brjóta einhverjar lausnir skal nota `desc "Your description here"` á eftir `tc` skipuninni til að lýsa hvað er verið að prófa í prufutilvikinu.
Þá verður lýsingin á prufutilvikinu sýnileg í yfirferðarkerfinu fyrir notendur með aukin réttindi.
Ef vilji er fyrir því að veita aðstoð fyrir keppendur/notendur sem eru að fá villu á tilteknu prufutilviki, má nota `hint "Your hint here"` á eftir tc skipuninni til að gefa vísbendingu.
Sú lýsing verður sýnileg í yfirferðakerfinu fyrir þann sem skilar inn lausn, gefið að hún fái rangt á þessu tiltekna prufutilviki.

Í undirmöppunni `sample` þarf handvirkt að breyta `*.in` skránum, sem eru inntökin fyrir sýnidæmin.
Það er hægt að fikta meira í stillingunum í `testdata.yaml` en sjaldgæft að þurfi að gera það.
Ef þörf er á að gera það, er líklegt að það henti betur að skrifa eigin generator scriptu sem nýtir ekki `testdata_tools`.

Þegar allt er uppsett má keyra `verifyproblem .` inní möppunni fyrir verkefnið.
Ef það eru engar varúðir eða villur þá er einnig sniðugt að fara í grunnmöppuna á repoinu og keyra `./scripts/check_problem.sh problems/<problemid>`
Þar eru fleiri athuganir framkvæmdar til að tryggja gæði.
