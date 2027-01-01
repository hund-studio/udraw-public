# Griglia prima di flex

Dove si può, disponi gli elementi con `display: grid` invece di `display: flex`.

- **Griglia**: card, elenchi a colonne, moduli, sezioni affiancate, e tutto ciò che deve restare allineato su più righe. Le colonne si scrivono in `grid-template-columns`; se devono adattarsi allo spazio, con `repeat(auto-fit, minmax(240px, 1fr))` o con una soglia.
- **Flex**: solo una riga o una colonna sola in cui ogni elemento è largo quanto il suo contenuto, come i bottoni di una barra o un'icona col suo testo.
- Non simulare una griglia con righe flex una dentro l'altra, o con larghezze in percentuale.
- Lo spazio fra gli elementi è `gap`, non margini.
