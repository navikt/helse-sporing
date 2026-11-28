Sporing
=======

Sporer MYE bedre enn diverse andre sporingstjenester!

---
**Produksjon**:
https://sporing.intern.nav.no

**Development**:
https://sporing.intern.dev.nav.no

---

## Hva appen gjør

Sporing lagrer alle tilstandsendringer for vedtaksperiodene i Spleis, og hva som utløste dem, i en egen database. Ut fra dette tegner appen:

* hele tilstandsmaskinen, slik den faktisk blir brukt. Du kan filtrere på hva som utløste overgangene, og på tidspunkt.
* veien én bestemt vedtaksperiode har gått gjennom tilstandene, inkludert om den ble forkastet.

Grafene vises på nettsiden og kan også hentes som JSON eller i Graphviz-formatet (`.dot`).

## Integrasjoner

- **Mottar** hendelser fra Spleis på rapiden når en vedtaksperiode endrer tilstand eller blir forkastet.
