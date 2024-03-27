Hér eru prufutilvikin búin til.

Hvert prufutilvik samanstendur af mörgum skrám, og skulu skrárnar þá hafa sama nafn án skráarendingar.
Prufutilvik eru alltaf með `<name>.in` skrá sem er inntakið á prufutilvikinu og `<name>.ans` sem inniheldur upplýsingar um rétt svar fyrir gefna inntakið.  
Oftast dugar að hafa lýsandi nafn á prufutilvikinu, en aukalega má setja skrárnar `<name>.hint`, `<name>.desc`, eða `<name>.{jpg,jpeg,png,svg}` til að lýsa gögnunum betur en bara með nafni.  

Sérhvert prufutilvikaflokkur, og þar á meðal `data` mappan notast við skrár sem heita `testdata.yaml` til að stilla flokkinn.
Þessar stillingar erfast.
Það eru tveir aðal flokkar af gögnum: `sample` og `secret`.
Undir `sample` eru sýnidæmin sett og munu þau sjálfkrafa enda í verkefnalýsingu. Þar þarf handvirkt að skrifa `.in` skrárnar.  
Undir `secret` eru földu prufutilvikin sett og má skipta þeim upp í marga hópa með því að búa til möppu fyrir hvern þeirra.
Hér setjum við oftast `bash` skelskriftu að nafni `generator` sem er keyrð til þess að búa til öll gögnin.

**Athugið**: Það þarf að keyra hana handvirkt með
```bash
./generator
```
áður en `verifyproblem` er keyrt.  
Þar sem prufugögn geta verið allt að 100MB fyrir verkefni þá setjum við ekki secret möppuna í git söguna til að minnka gagnaflæði.

Fyrsta skrefið ætti að vera að útfæra forrit sem býr til prufutilvik með því að skrifa út á staðalúttak innihald á einni innstaksskrá.  
Til að byrja með er gott að hafa það einfalt slembiúttak (e. random generation).  
Sama hversu marga stika (e. arguments) forritið tekur við, skal síðasti þeirra ávallt vera fræið (e. seed).  
Almennt séð notum við Python fyrir þessi forrit.  
Til dæmis, segjum að inntak í verkefninu sé ein lína með tveimur tölum, fyrri þeirra er heiltala og seinni er fleytitala.  

```py
#!/usr/bin/python3
# random_generator.py
import random
import sys

random.seed(int(sys.argv[-1]))

the_integer = random.randint(0, 10)
the_float = random.uniform(0, 10)
print(f"{the_integer} {the_float}")
```

Þá er hægt að keyra þetta forrit með `pypy3 random_generator.py <seed>` eða `python3 random_generator.py <seed>` til að búa til inntaksskrár fyrir verkefnið.
Við notum oftast `testdata_tools` til að aðstoða við þetta.  

Dæmi um mjög einfalda uppsetningu á `generator` skelskriftu er:

```bash
#!/usr/bin/env bash
# Define the root of the problem, this file is in a sub-directory so it is the parent directory
PPATH=$(realpath ..)
# Load the testdata_tools library
. ../../../testdata_tools/gen.sh

# The program to use for generating the .ans files matching the .in files.
# The root directory used to find programs is "$PPATH/submissions/accepted/"
use_solution solution_100.py
# or: use_solution solution_100.cpp opt

# declare that we have a program to call called random_generator.py
# we can then reference it without the extension later
compile random_generator.py


samplegroup
# the file sample/1.in must exist for this, generates matching .ans file
sample 1
# the file sample/2.in must exist for this, generates matching .ans file
sample 2

# Simple problem, two groups of inputs, in one n <= 100 and the other n <= 10000.
# The first is worth 30 points, the other 70.
group GA 30

# We pass the constraints of the group to the input validator
limits max_n=100

# reuse sample 1
tc 1

# create 10 random testcases using the previously written python script
for i in {1..10}; do
# Multiple arguments here:
# - first one is the name of the generated test case. A prefix is added so filename will be 001-GA-01.in
# - second one is the name of the program generating the test case
# - all arguments following are arguments passed to the program, here only max_n is passed as argument 1
# - finally, testdata_tools adds a seed which is determined by hashing the name of the test case
tc GA-$i random_generator 100
done;

group GB 70
limits max_n=10000
# As the GA constraints are a subset of the GB constraints, we include that data here as well
include_group GA
# reuse sample 2
tc 2
for i in {1..05}; do
tc GB-$i random_generator 10000
done;
```

Í `generator` skal stilla fyrir hvern hóp `input_validator_flags` þar sem á við, til að tryggja að mörkin séu þétt í hverjum hóp fyrir sig. Skipunin fyrir þetta er `limits` í `testdata_tools`.  
Það sama má gera við `output_validator_flags` ef að yfirferð úttflaks á að vera mismunandi milli hópa. Skipunin fyrir það er `output_validator_flags`.  
Ef sérstök prufutilvik eru skrifuð skal nota `desc "Your description here"` á eftir `tc` skipuninni til að lýsa hvað er verið að prófa í prufutilvikinu.
Þá verður lýsingin á prufutilvikinu sýnileg í yfirferðarkerfinu fyrir notendur með aukin réttindi.  
Ef vilji er fyrir því að veita aðstoð fyrir keppendur/notendur sem eru að fá villu á tilteknu prufutilviki, má nota `hint "Your hint here"` á eftir tc skipuninni til að gefa vísbendingu.
Sú lýsing verður sýnileg í yfirferðakerfinu fyrir þann sem skilar inn lausn, gefið að hún fái rangt á þessu tiltekna prufutilviki.

Það er hægt að fikta meira í stillingunum í `testdata.yaml` en sjaldgæft að þurfi að gera það.
Ef þörf er á að gera það, er líklegt að það henti betur að skrifa eigin generator scriptu sem nýtir ekki `testdata_tools`.
