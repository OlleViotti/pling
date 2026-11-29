# Pling!

En webbapp för att göra egna ringsignaler och meddelandesignaler på iPhone.

**Öppna appen:** https://olleviotti.github.io/pling/

Ljud från Röstmemon: öppna inspelningen, tryck på dela-knappen, välj *Spara i Filer* och välj sedan filen i Pling.

1. Spela in direkt i appen eller välj en ljudfil (WAV, MP3, M4A eller AIFF).
2. Trimma med handtagen på vågformen och finjustera i de inzoomade rutorna för start och slut (±50 ms, snäpper till nollgenomgång).
3. Lägg på effekter. Varje inställning är ett fast värde tills du trycker på kurvknappen – då ritar du en kurva för hur värdet ändras över klippet.
4. Exportera. Spara WAV-filen i Filer, tryck på dela-knappen och välj *Använd som ringsignal*. Max 30 sekunder.

**Effekter:** tonhöjd, EQ, filtersvep, distorsion, bitkross, robotröst, stamning, eko, kompressor, volym och baklänges. Därtill in- och uttoning och normalisering.

**Annat:** färdiga förval, egna förval (sparas i webbläsaren), *Slumpa galna kurvor* och ångra.

Allt körs lokalt i webbläsaren med Web Audio API; ingen ljudfil lämnar telefonen. En enda fil, `index.html`, inga beroenden.

## Publicera

Settings → Pages → *Deploy from a branch* → `main` / `(root)`.
