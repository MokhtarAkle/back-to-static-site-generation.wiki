# Analyseren


# Ontwerpen
# Bouwen
>Mohamed

Ik heb de menu knop aangepast zodat je een X ziet wanneer de menu open is en het woord "Menu" Ziet wanneer het menu niet te zien is. Dit heb ik gedaan met een one line if statement. Als mobileDropdownActive true is dan zie je een X en anders "Menu":

```HTML
<button class="Menu" on:click={openMobileMenu}> {mobileDropdownActive ? 'X' : 'Menu'}</button>
			{#if mobileDropdownActive}
				<!-- {#each Link as Item} -->
				<Link href="/berichten" title="berichten"></Link>
				<Link href="/activiteiten" title="Activiteiten"></Link>
				<Link href="/Over strandeiland" title="Over strandeiland"></Link>
				<Link href="/planning" title="Planning"></Link>
				<Link href="/participatieteam" title="participatieteam"></Link>
				<Link href="/personen" title="Personen"></Link>
				<Link href="/organisaties" title="Organisaties"></Link>
				<Link href="/Wensen" title="Wensen"></Link>
				<!-- {/each} -->
			{/if}
```


# Integreren
# Testen