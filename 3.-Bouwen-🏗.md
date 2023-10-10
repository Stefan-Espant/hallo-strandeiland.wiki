* Reactie component
* Overzichtspagina
* Zoekbalk

## Reactie component
> 28-09-2023 · Stefan

Voor het reactie component is binnen SvelteKit een opzet gemaakt.

```html
<section>
	<article>
		<!-- {#each reactions as reaction} -->
		<figure>
			<svg width="" height="" viewBox="0 0 30 30" fill="none" xmlns="http://www.w3.org/2000/svg">
			[...]
			</svg>
		</figure>
		<blockquote>
			<h2>Kees Hoffman</h2>
			<time datetime="2023-09-27">27 september 2023</time>
			<p>Dit is een citaat of een stukje tekst dat je wilt benadrukken.</p>
		</blockquote>
		<!-- {/each} -->
	</article>
</section>
```

```css
	article {
		width: 20rem;
		background-color: var(--color-secundary);
		display: grid;
		grid-template-columns: 2.5rem 1fr;
		grid-template-rows: 1fr;
		grid-column-gap: var(--unit-small);
		grid-row-gap: 0px;
		padding: var(--unit-small);
		position: relative;
	}

	article h2 {
		font-size: 1rem;
		color: var(--color-primary);
	}
```

## Overzichtspagina
> 05-10-2023 · Stefan

## Zoekbalk
> 10-10-2023 · Stefan

Ook heb ik voor de overzichtspagina een werkende zoekbalk gemaakt. Hiervoor heb ik op de overzichtspagina een geneste javascript functie geschreven. 

```js
	import Navbar from '$lib/components/navigatiebalk/navigatie.svelte';
	import { onMount } from 'svelte';

	export let data;

	let searchInput = null;
	let filteredWishes = data.wishes;

	// Functie om te zoeken
	function searchWishes() {
		const searchTerm = searchInput.value.toLowerCase();
		filteredWishes = data.wishes.filter((wish) => wish.heading.toLowerCase().includes(searchTerm));
	}

	onMount(() => {
		searchInput.addEventListener('input', searchWishes);
	});
```

Ook heb ik binnen html een formulier met een inputveld gemaakt waar de gebruiker een wens kan opzoeken.

```html
<form method="get" action="/">
			<label hidden for="search">Zoeken</label>
			<input bind:this={searchInput} id="search-wishes" type="search" name="q" />
			<button>
				<figure>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="icon icon-tabler icon-tabler-search"
						width="24"
						height="24"
						viewBox="0 0 24 24"
						stroke-width="2"
						stroke="currentColor"
						fill="none"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<path stroke="none" d="M0 0h24v24H0z" fill="none" />
						<path d="M10 10m-7 0a7 7 0 1 0 14 0a7 7 0 1 0 -14 0" />
						<path d="M21 21l-6 -6" />
					</svg>
					<figcaption>zoeken</figcaption>
				</figure>
			</button>
		</form>
```

Met css heb ik tot slot een animatie gemaakt voor de articles dat ze weer verschijnen.

```css
	article {
		width: 20rem;
		display: grid;
		grid-template-columns: 1fr;
		grid-template-rows: 20rem 1fr;
		padding: var(--unit-default);
		border-radius: var(--unit-small);
		background-color: var(--color-secundary);
		animation: fade-in var(--animation-default) ease-in-out;
	}

	@keyframes fade-in {
		from {
			opacity: 0;
			transform: translateY(var(--unit-default)); /* Optioneel: voeg een lichte verticale verschuiving toe */
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}
```
