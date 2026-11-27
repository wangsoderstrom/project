# Sensory Data Donor System — projektsida

En fristående sida som följer den grafiska profilen från A3-diagrammet.

## Filer
- `index.html` — sidan (HTML, CSS och JS i en fil)
- `sdds-vectors.js` — vektorerna från A3:an (nervsystemet, hubben, klamrarna, logomärket), ca 120 KB gzippat
- `media/` — bilder (komprimerade till max 1800 px) och videoloopen (63 KB)
- `fonts/` — **lägg Diagol Grotesk här** (se nedan)

## Typsnitt
Roboto Mono laddas från Google Fonts. Diagol Grotesk måste ni lägga in själva som webbfont,
med exakt dessa filnamn (eller ändra `@font-face` högst upp i `index.html`):

    fonts/DiagolGrotesk-Regular.woff2
    fonts/DiagolGrotesk-Medium.woff2

Kontrollera att er licens täcker webbanvändning. Utan filerna används Helvetica/Arial som reserv.

## Publicering (förslag)
Cargo 2 tillåter inte uppladdning av mappar, så lägg mappen på samma GitHub Pages som
ar.wangsoderstrom.com, t.ex. som `ar.wangsoderstrom.com/sdds/`.

Sedan i Cargo, välj ett av två sätt:

**A. Länka** — gör en projektsida/thumbnail i Cargo som länkar till `https://ar.wangsoderstrom.com/sdds/`.
Enklast och mest robust.

**B. Bädda in** — skapa en Cargo-sida, öppna Code View och klistra in:

    <iframe id="sdds" src="https://ar.wangsoderstrom.com/sdds/" style="width:100%;height:100vh;border:0;display:block" loading="lazy"></iframe>

och lägg detta under Site Settings → CSS/HTML → HTML, så att iframen får rätt höjd automatiskt och knappen "Show the node on the body" glider ner långsamt:

    <script>
    window.addEventListener("message",function(e){
      var f=document.getElementById("sdds"); if(!f||!e.data) return;
      if(e.data.sddsHeight){ f.style.height=e.data.sddsHeight+"px"; f.contentWindow.postMessage({sddsViewport:window.innerHeight},"*"); }
      if(e.data.sddsScrollTo!=null){
        e.source.postMessage({sddsScrollAck:true},"*");
        var start=window.scrollY, end=f.getBoundingClientRect().top+window.scrollY+e.data.sddsScrollTo-60,
            d=end-start, dur=e.data.dur||2600, t0=performance.now();
        var ease=function(t){return t<.5?4*t*t*t:1-Math.pow(-2*t+2,3)/2;};
        (function step(now){var t=Math.min(1,(now-t0)/dur);window.scrollTo(0,start+d*ease(t));if(t<1)requestAnimationFrame(step);})(t0);
      }
    });
    </script>

Sidan har en egen topprad med länk tillbaka till wangsoderstrom.com. Vid inbäddning kan den döljas om ni vill
(ta bort `<header class="top">…</header>`).
