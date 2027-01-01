# Box model prima dei gap

Disegna come si scrive una pagina web: il contenuto sta in blocchi, e lo spazio lo danno `padding` e `margin`.

- **Blocchi**: schermate, sezioni, articoli, card e tutto ciò che scorre dall'alto in basso hanno `display: block`. Chi sta dentro prende da solo la larghezza, e l'altezza viene dal contenuto.
- **Padding**: lo spazio fra il bordo di un riquadro e ciò che contiene.
- **Margin**: lo spazio fra un elemento e quello dopo, quando dipende da che cosa sono: poco fra un titolo e il suo testo, di più fra due sezioni. Dallo sempre dallo stesso lato, di solito con `margin-bottom`.
- I margini verticali vicini in un blocco si fondono, e resta il più grande: non sommarli, e non contare su un margine per distanziare il primo elemento dal bordo, che è compito del padding.
- Per centrare un contenuto largo al massimo una certa misura usa `max-width` e `margin: 0 auto`.
- **Gap**: dentro `grid` e `flex`, dove gli elementi si ripetono alla stessa distanza, come card, voci di un menu o bottoni. Lì i margini non si fondono e si sommano al gap: usa l'uno o gli altri.
- Non usare `flex` in colonna solo per mettere dello spazio fra gli elementi, né riquadri vuoti come distanziatori.
