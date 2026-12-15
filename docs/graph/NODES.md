# Node-contracten — <PROJECTNAAM>

> Een node die een muur vrije tekst teruggeeft is een node die alleen een mens kan lezen.
> Een node met een vaste outputvorm kan de volgende node consumeren zonder te gokken.
> Dat is wat 'm bedraadbaar maakt.

Per node: **één** taak, gedefinieerde input, gedefinieerde output.

---

## Sjabloon

```text
▸ NODE: <naam>
LAAG:    <1 fan-out / 2 reduce / 3 verify / 4 synthesize>
JOB:     <één taak, verder niets>
IN:      { <veld>: <type>, ... }        ← meegegeven, nooit aangenomen
OUT:     { <veld>: <type>, ... }
SCHEMA:  afgedwongen — vrije tekst wordt afgekeurd en opnieuw gevraagd
MODEL:   goedkoop / sterk / geen (code)
CONTEXT: gedeeld / VERS        ← verify-nodes altijd VERS
ISOLATIE: nee / worktree       ← worktree als de node bestanden schrijft
FAALT:   <wat er gebeurt als deze node niets teruggeeft>
```

---

## Nodes in dit project

### ▸ <node-naam>

```text
LAAG:     1 fan-out
JOB:      <…>
IN:       { <…> }
OUT:      { <…> }
SCHEMA:   afgedwongen
MODEL:    goedkoop
CONTEXT:  gedeeld
ISOLATIE: <nee / worktree>
FAALT:    null → geteld bij de fan-in guard, gemeld, nooit stil overgeslagen
```

---

### ▸ reduce

```text
LAAG:     2 reduce
JOB:      dedupe / tellen / groeperen
MODEL:    GEEN — gewone code. kost nul tokens.
IN:       alle outputs van laag 1 (incl. nulls)
OUT:      opgeschoonde lijst + telling van uitgevallen nodes
GUARD:    if (results.length < jobs.length) → WARNING met het exacte gat
```

---

### ▸ verify

```text
LAAG:     3 verify
JOB:      probeer de bevinding te weerleggen. return keep | drop + reden.
IN:       ALLEEN de bevinding — nooit de chat van de werker
CONTEXT:  VERS EN LEEG
MODEL:    sterk
BRILLEN:  1. klopt het?  2. is het actueel?  3. bestaat de bron?
PASS:     meerderheid laat 'm leven
```

---

### ▸ synthesize

```text
LAAG:     4 synthesize
JOB:      één eindresultaat schrijven uit wat overleefde
IN:       de overlevers (bij >40 items: eerst gelaagde fan-in via samenvattingen)
OUT:      <de deliverable uit GRAPH.md §8>
MODEL:    sterk
```
