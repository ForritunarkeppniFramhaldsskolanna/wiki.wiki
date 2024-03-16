Undir þessarri möppu eru nokkrar undirmöppur, `accepted`, `partially_accepted`, `wrong_answer`, `time_limit_exceeded` og `run_time_error`
Þegar mögulegt er, þá nefnum við lausnir með afturskeyti sem lýsir fjölda stiga sem hún á að fá, t.d. `arnar_naive_50.py` eða `atli_smart_100.cpp`.

#### `accepted`

Hér fara allar lausnir sem fá 100 stig. Það þarf að vera að minnsta kosti ein lausn hér.
Lausnirnar sem eru hér ákvarða tímamörkin sem verkefnið fær.
Hægasti tími lausnar hér er margfaldaður með gildi (5 er default) og svo er rúnað upp til að fá tímatakmörk í sekúndum.
Eins og er höfum við þá kröfu að hvert dæmi sé með accepted lausn í Python og C++.
Ráðlegt er að prófa Java/C# lausn ef mikið input/output er í verkefninu.

#### `partially_accepted`

Hér fara allar lausnir sem ná ekki 100 stigum og ekki 0 stigum.
Mikilvægt er að það sé lausn fyrir hvern stigahóp.

#### `wrong_answer`

Hér fara allar lausnir sem fá niðurstöðuna Wrong Answer (WA) og því einnig 0 stig.
Hér skal vera minnst ein lausn.

#### `time_limit_exceeded`

Hér fara allar lausnir sem fá niðurstöðuna Time Limit Exceeded (TLE) og því einnig 0 stig.
Hér skal vera minnst ein lausn nema þegar verkefnið snýst að engu leiti um tímaflækjustig
eða hægar lausnir eru til staðar í partially_accepted.

#### `run_time_error`

Hér fara allar lausnir sem fá niðurstöðuna Run Time Error (RTE) og því einnig 0 stig.
Athugaðu að Memory Limit Exceeded (MLE) er stundum túlkað sem RTE.