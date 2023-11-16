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

Na het schetsen heb ik de breakdown geschetst om de html en css in kaart te brengen.

![Schermafbeelding 2023-11-16 om 18 36 57](https://github.com/Stefan-Espant/dont-repeat-yourself-component-building-block/assets/89298385/5df74088-9fa6-4f1c-b5fc-7e02a1d90fde)

## 🏗️ Bouwen
> woensdag 15 november & donderdag 16 november 2023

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
        const listSwitch = document.querySelector('#listSwitch');
        const gridSwitch = document.querySelector('#gridSwitch');
        const customView = document.querySelector('#custom-view');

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
donderdag 16 november 2023
