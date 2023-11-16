# Card layout 

## 🔭 Analyseren
> maandag 13 november 2023

Aan het begin van het analyseren begonnen we met onderzoeken welke componenten de site momenteel bevatten. 

<img width="882" alt="Schermafbeelding 2023-11-14 om 11 29 02" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/03d24b87-e735-4226-854a-c46c5e8b0e46">

<img width="778" alt="Schermafbeelding 2023-11-14 om 11 29 50" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/4df12dbb-e019-4f48-86bc-2c43cf37c8c7">


## 🎨 Ontwerpen

### Morfologische kaart
> maandag 13 november 2023

Voor het ontwerpen ben ik eerst begonnen met een morfologische kaart op te zetten met opties aan de x-as en parameters aan de y-as. 

![Schermafbeelding 2023-11-14 om 11 27 53](https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/eeca6ecb-2865-446e-b66b-fa313fc2e1a1)

Nadat mijn docenten mijn morfologische kaart hadden ontdekt, kreeg ik erg goede feedback en diende mijn kaart als voorbeeld voor anderen. Zo zei mijn docent Justus ook dat die het als lesmateriaal kon gebruiken voor toekomstige studenten. Ik stuurde hem nog persoonlijk de kaart. 

![Schermafbeelding 2023-11-16 om 21 35 54](https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/cc9897e7-024d-484b-a432-7ff7d76e6843)

### Schetsen
> dinsdag 14 november 2023

Vervolgens ben ik aan de hand van de morfologische kaart verschillende schetsen gaan maken. 

Zo had ik hieronder een aantal schetsen gemaakt waarin er een paar input elementen te zien zijn. 

<img width="542" alt="Schermafbeelding 2023-11-16 om 15 16 08" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/649d59a7-f12f-4a10-b5e6-9893f6be2626">

Ook heb ik met verschillende stijlen geëxperimenteerd. waaronder een box-shadow, duotoon, blob design etc. 

<img width="486" alt="Schermafbeelding 2023-11-16 om 15 16 01" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/0c382b6d-e143-482b-a568-b2faf6147b46">

<img width="439" alt="Schermafbeelding 2023-11-16 om 15 15 53" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/af0edaf8-01ec-40b5-b79d-bc51d786d4ce">

### Breakdownschets
> dinsdag 14 november 2023

Na het schetsen heb ik de breakdown geschetst om de html, css en eventuele javascript in kaart te brengen.
![Schermafbeelding 2023-11-16 om 21 26 59](https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/651fdf2a-8e09-4c74-9acd-9058f3eb598e)

## 🏗️ Bouwen
> woensdag 15 november & donderdag 16 november 2023

Voor het bouwen heb ik in html een SvelteKit logica geschreven om de data in te laden en er statische html opmaak van te maken.

### html
In html had ik, met een beetje hulp van SvelteKit, een loop gemaakt om de list-items te genereren. Om zo de data uit Hygraph in te laden.

```html
<article id="custom-view" class="grid-overview">
        {#if data && data.wishes && data.wishes.length > 0}
            <ul>
                {#each data.wishes as wish}
                    <li>
                        <img src={wish.image.url} alt="Afbeelding van {wish.heading}" />
                        <a href="/">
                            <h3>{wish.heading}</h3>
                        </a>
                    </li>
                {/each}
            </ul>
        {:else}
            <p>Geen wensen gevonden.</p>
        {/if}
    </article>
```

### css

In css had ik meerdere media-queries gemaakt om de rasterweergave en lijstweergave te stijlen per scherm.

```css
    @media (min-width: 440px) {
        .grid-overview ul {
            grid-template-columns: 1fr 1fr;
        }
    }

    @media (min-width: 500px) {
        .list-overview ul li {
            grid-template-columns: 12rem 1fr;
        }   
    }

    @media (min-width: 628px) {
        .grid-overview ul {
            grid-template-columns: 1fr 1fr 1fr;
        }
    }
```

### javascript

Met javascript had ik de enhancement gemaakt dat er tussen twee weergaves geswichted kon worden.

```js
onMount(() => {
        document.documentElement.classList.add("javascriptEnabled");

        const listSwitch = document.querySelector('#listSwitch');
        const gridSwitch = document.querySelector('#gridSwitch');
        const customView = document.querySelector('#custom-view');

        const layoutView = document.querySelector('.layout-view')

        listSwitch.addEventListener('click', () => {
            customView.classList.remove('grid-overview');
            customView.classList.add('list-overview');
        });

        gridSwitch.addEventListener('click', () => {
            customView.classList.remove('list-overview');
            customView.classList.add('grid-overview');
        });

    });
```

## 📊 Testen
> donderdag 16 november 2023

### Toegankelijkheid

Donderdag had ik mijn code getest met Lighthouse. Daar kreeg ik met de eerste test een goed resultaat.

<img width="213" alt="Schermafbeelding 2023-11-16 om 13 58 59" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/2a9e0582-92ec-4d87-a421-077c7d0934a3">

Op toegankelijkheid valt nog wat te verbeteren. Namelijk dat de `buttons` geen toegankelijke naam hadden. 

<img width="644" alt="Schermafbeelding 2023-11-16 om 14 00 14" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/43e646d4-5183-4632-87b3-b28391859464">

Dit loste ik op door er een `<span>` toe te voegen en deze te verbergen.

```html 
<button id="listSwitch">
 <svg xmlns="http://www.w3.org/2000/svg" width="32" height="24" fill="none">
  <rect width="24" height="4" x="8" fill="" rx="2" /><rect
	width="6"
	height="4"
	fill=""
	rx="2"/>
  <rect width="24" height="4" x="8" y="10" fill="" rx="2" /><rect
	width="6"
	height="4"
	y="10"
	fill=""
	rx="2"/>
  <rect width="24" height="4" x="8" y="20" fill="" rx="2" /><rect
	width="6"
	height="4"
	y="20"
	fill=""
	rx="2"/>
 </svg>
 <span>Schakel over op lijstweergave</span>
</button>
```

```html
<button id="gridSwitch">
 <svg xmlns="http://www.w3.org/2000/svg" width="26" height="26" fill="none"><path fill="" fill-rule="evenodd" 
  d="M3.429 0H8.57A3.429 3.429 0 0   1 12 3.429V8.57A3.429 3.429 0 0 1 8.571 12H3.43A3.429 3.429 0 0 1 0 8.571V3.43A3.429 3.429 0 0 1 3.429 0Zm0 2.571a.857.857 0 0 0-.858.858V8.57c0 .474.384.858.858.858H8.57a.857.857 0 0 0 .858-.858V3.43a.857.857 0 0 0-.858-.858H3.43ZM17.429 0h5.142A3.429 3.429 0 0 1 26 3.429V8.57A3.429 3.429 0 0 1 22.571 12H17.43A3.429 3.429 0 0 1 14 8.571V3.43A3.429 3.429 0 0 1 17.429 0Zm0 2.571a.857.857 0 0 0-.858.858V8.57c0 .474.384.858.858.858h5.142a.857.857 0 0 0 .858-.858V3.43a.857.857 0 0 0-.858-.858H17.43ZM3.429 14H8.57A3.429 3.429 0 0 1 12 17.429v5.142A3.429 3.429 0 0 1 8.571 26H3.43A3.429 3.429 0 0 1 0 22.571V17.43A3.429 3.429 0 0 1 3.429 14Zm0 2.571a.857.857 0 0 0-.858.858v5.142c0 .474.384.858.858.858H8.57a.857.857 0 0 0 .858-.858V17.43a.857.857 0 0 0-.858-.858H3.43ZM17.429 14h5.142A3.429 3.429 0 0 1 26 17.429v5.142A3.429 3.429 0 0 1 22.571 26H17.43A3.429 3.429 0 0 1 14 22.571V17.43A3.429 3.429 0 0 1 17.429 14Zm0 2.571a.857.857 0 0 0-.858.858v5.142c0 .474.384.858.858.858h5.142a.857.857 0 0 0 .858-.858V17.43a.857.857 0 0 0-.858-.858H17.43Z" clip-rule="evenodd"/>
 </svg>
<span hidden>Schakel over op rasterweergave</span>
</button>
```

Daar kreeg ik een goeie score voor van 100%.

<img width="404" alt="Schermafbeelding 2023-11-16 om 14 00 46" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/8f7bba30-b3a1-435e-8913-928be3d0a67e">

### Performance

De performance waren best goed voor de eerste test. Het enige waar ik eerst verbetering in zie, zijn de afbeeldingen. Wellicht kan ik in Hygraph meerdere afbeeldingen toevoegen om responsive images toe te passen en de LCP lager krijgen.

<img width="681" alt="Schermafbeelding 2023-11-16 om 14 00 25" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/bf0191e5-afea-4a0a-9449-f53c4e8875ab">



