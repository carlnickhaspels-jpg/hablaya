# Anchors — <PROJECTNAAM>

> Topologie koopt geen waarheid. Een graaf waarin elke node een andere node bewaakt kan
> volledig consistent zijn en tegelijk niets geverifieerd hebben.
>
> Anchors zijn de dingen waarmee je niet kunt discussiëren.

**Verplicht bestand.** Een graaf zonder ingevulde anchors wordt niet uitgevoerd.

---

## 1. Harde anchors — draaiden, niet "zouden moeten"

Dingen die je kunt uitvoeren en die een objectieve uitslag geven.

| Anchor | Commando / meting | Groen betekent |
|--------|-------------------|----------------|
| Testsuite | `<testcommando>` | <…> |
| Build | `<buildcommando>` | <…> |
| Lint / types | `<lintcommando>` | <…> |
| <…> | <…> | <…> |

> "De test slaagde" telt. "De test zou moeten slagen" telt niet.

---

## 2. Zakelijke anchors — buiten de repo

Cijfers die niet terug kunnen praten en niet uit AI-output komen.

| Anchor | Waar het vandaan komt | Waarom het niet kan liegen |
|--------|------------------------|-----------------------------|
| <omzet die op de rekening landde> | <bron> | <…> |
| <klanten die bleven> | <bron> | <…> |
| <…> | <…> | <…> |

---

## 3. Bevroren regels

Regels die buiten bereik blijven — **juist** omdat een optimizer ze zou willen verzwakken
om te winnen.

- [ ] <bv. testdrempel mag nooit verlaagd worden om groen te worden>
- [ ] <bv. tests mogen niet geskipt of ge-`xfail`d worden>
- [ ] <bv. `main` blijft onaangeraakt>
- [ ] <bv. productie-config en `.env` blijven onaangeraakt>
- [ ] <bv. security-checks mogen niet uitgezet worden>

---

## 4. Circulaire verificatie — bekende valkuilen hier

Waar in dít project zou een controle per ongeluk zijn eigen bron kunnen controleren?

| Risico | Waarom het circulair is | Wat we in plaats daarvan meten |
|--------|--------------------------|--------------------------------|
| <de audit toetst cijfers aan cijfers uit hetzelfde systeem> | <…> | <…> |

---

## 5. Wat géén anchor is

- Een agent die zegt dat hij klaar is
- Een samenvatting van een andere agent
- Een rapport dat is opgesteld uit dezelfde bron als de controle
- "Ziet er goed uit"
- Een testrun waarvan de output niet is bekeken

> Beoordeel de graaf op cijfers die niet terug kunnen praten en hij blijft geaard.
> Laat hem zijn eigen rapporten nakijken en hij wordt zelfverzekerd fout.
