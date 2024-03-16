Hér eru verkefnalýsingar geymdar fyrir verkefnið.
LaTeX er notað til að setja upp verkefnalýsingar og fyrstu línurnar gefa upp nafn verkefnis og mynd sem fylgir.
Hér er dæmi sem lýsir strúktúr skránnar.

```latex
\problemname{Nafn á verkefni}
\illustration{image_file_without_extension}{Mynd fengin af \href{https://flickr.com/blah/blah/1234}{flickr.com}}

Hér kemur almenn lýsing.

Hún er oftast nokkrar efnisgreinar.

\section*{Inntak}
Hér er lýst hvernig á að lesa inntakið inn í forritið.
Forminu á inntakinu skal almennt séð lýsa þannig það sé ótvírætt og óþarfi á sýnidæmum.
Í örfáum tilvikum er inntaksformið það flókið að lýsingin þarf ekki að vera fullkomin,
en þá má vísa í sýnidæmi fyrir frekari útskýringar.
Til dæmis: Inntak er ein lína með einni heiltölu $n$.

\section*{Úttak}
Hér er lýst hvernig á að skrifa út úttakið.
Forminu á úttakinu skal almennt séð lýsa þannig það sé ótvírætt og óþarfi á sýnidæmum.
Í örfáum tilvikum er úttaksformið það flókið að lýsingin þarf ekki að vera fullkomin,
en þá má vísa í sýnidæmi fyrir frekari útskýringar.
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
3     & 30   & $-10**9 \leq n \leq 10**9$ \\ \hline
\end{tabular}

\section*{Útskýringar á sýnidæmum}
Þessum hluta er mjög oft sleppt.
Ef erfitt getur verið að túlka sýnidæmin þá bætum við stundum við efnisgreinum sem útskýra hvert og eitt þeirra.
Þetta getur verið mjög nytsamlegt þegar það er óljóst af hverju úttakið er það sem það er.
Algengustu dæmi um þetta er þegar skrifa skal svar modulus eitthvað gildi, þá sérstaklega ef það er almennt brot nema skrifað með modular inverse í stað deilingu.
Önnur algeng dæmi eru þegar sýnidæmin eru stór, meira en 5 línur í inntaki og/eða úttaki um það bil.
```

Hér geta verið margar skrár, en þær sem eru notaðar fyrir verkefnalýsinguna sjálfa eru allar á forminu `problem.<lang>.tex`.
Tungumálið er skráð samkvæmt tveggja stafa kóða eða [ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1).
Við krefjumst þess að verkefnin í Forritunarkeppni Framhaldsskólanna séu með íslenska lýsingu og enska þýðingu á lýsingunni.