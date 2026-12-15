# Graaf — <PROJECTNAAM>

> Ingevuld door `/graph-init` of `/graph-scan`. Niet met de hand slordig bijwerken:
> als de code verschuift, draai `/graph-scan` opnieuw.

**Status:** ⬜ leeg / 🟡 concept / 🟢 goedgekeurd
**Laatst bijgewerkt:** <datum>
**Type:** nieuw project / bestaand project

---

## 1. Doel

**Deliverable:** <wat levert dit op, in welke vorm>

**Doel van de huidige graaf:** <wat wil je nú bereiken>

---

## 2. Stack & commando's

| Wat | Waarde |
|-----|--------|
| Taal / framework | <…> |
| Package manager | <…> |
| Testcommando | `<…>` |
| Buildcommando | `<…>` |
| Lintcommando | `<…>` |

---

## 3. De graaf

### Fan-out as

Waarlangs splitst het werk? <per bestand / per module / per concurrent / per invalshoek / …>

### Lagen

```
LAAG 1 (parallel, geen onderlinge edges):
  - <node A>
  - <node B>
  - <node C>

LAAG 2 (reduce — gewone code, geen model):
  - <dedupe / tellen / groeperen>

LAAG 3 (verify — VERSE context per bevinding):
  - <checker: klopt het / is het actueel / bestaat de bron>

LAAG 4 (synthesize):
  - <één agent schrijft het eindresultaat>
```

### Geknipte nep-pijlen

| Van → naar | Waarom geknipt |
|------------|----------------|
| <b → c> | <c leest de output van b nooit> |

### Verborgen edges (gedeelde resources)

| Nodes | Gedeeld | Oplossing |
|-------|---------|-----------|
| <a, b> | <schrijven beide naar report.md> | <worktree-isolatie / edge toegevoegd> |

---

## 4. Node-contracten

Zie `NODES.md`.

---

## 5. Caps

```text
CAP_FILES:     20
CAP_AGENTS:    15
CAP_ROUNDS:    3
CAP_BUDGET:    <bedrag of n.v.t.>
ON_CAP_HIT:    stop en rapporteer wat is overgeslagen — nooit stil afkappen
```

---

## 6. Human gates

De graaf stopt hier en vraagt:

- [ ] <commit / push>
- [ ] <PR mergen>
- [ ] <deploy>
- [ ] <verwijderen of overschrijven>
- [ ] <extern versturen of publiceren>
- [ ] <geld uitgeven>

---

## 7. Toegang

**Mag raken:** <repos, mappen, API's, data>

**Mag NOOIT raken:** <verboden zones — zie ook ANCHORS.md §bevroren regels>

---

## 8. Output

**Locatie:** <pad>
**Vorm:** <markdown rapport / PR / bestanden / samenvatting in chat>

---

## 9. Anchors

Zie `ANCHORS.md`. **Zonder ingevulde anchors is deze graaf niet goedgekeurd.**
