# Regneklynge (Java)

Skoleoppgave i objektorientert programmering: en modell av en dataklynge som består av rack, der hvert rack har plass til 12 noder. Programmet leser en fil med noder, fordeler dem i rack og skriver ut nøkkeltall om klyngen. Det finnes også en [Python-versjon](https://github.com/robertegelund/regnecluster-python).

## Klasser

| Klasse | Rolle |
|---|---|
| `Hovedprogram` | Leser inndatafilen og skriver ut statusen |
| `Dataklynge` | Holder rackene og legger nye noder i et rack med ledig plass |
| `Rack` | Et rack med plass til et fast antall noder |
| `Node` | En node med antall prosessorer og minne i GB |

## Inndata

Hver linje i filen beskriver en gruppe like noder:

```
antallNoder prosessorerPerNode minnePerNode
```

For eksempel betyr `450 4 512` 450 noder med 4 prosessorer og 512 GB minne hver. Tomme og ugyldige linjer hoppes over med en melding.

Repoet har fire eksempelfiler: `dataklynge.txt`, `dataklynge2.txt`, `dataklynge3.txt` og `dataklynge4.txt`. `Datasenter.txt` er et tomt skjelett til en senere deloppgave.

## Kjøre programmet

Krever bare en JDK.

```bash
javac -d out *.java
java -cp out Hovedprogram dataklynge.txt   # uten argument brukes dataklynge2.txt
```

Eksempel på utskrift for `dataklynge.txt`:

```
Noder med minst  128 GB: 466
Noder med minst  512 GB: 466
Noder med minst  1024 GB: 16

Antall prosessorer: 1928
Antall rack: 39
```
