<script lang="ts">
	import { getSiteConfig } from '#lib/site.config.js';
	import { currentLocale } from '#lib/shared/locale.svelte.js';
	import { reveal } from '#lib/shared/attachments/reveal.js';
	import Hero from '#lib/features/hero/Hero.svelte';
	import FeaturesSection from '#lib/features/features-section/FeaturesSection.svelte';
	import Screenshots from '#lib/features/screenshots/Screenshots.svelte';
	import Download from '#lib/features/download/Download.svelte';
	import Privacy from '#lib/features/privacy/Privacy.svelte';
	import Footer from '#lib/features/footer/Footer.svelte';

	const config = $derived.by(() => {
		currentLocale(); // reactive dependency — re-runs getSiteConfig when locale changes
		return getSiteConfig();
	});
</script>

<main id="main">
	<Hero hero={config.hero} downloads={config.downloads} iconSrc={config.iconSrc} />

	<div {@attach reveal}>
		<FeaturesSection features={config.features} />
	</div>

	<div {@attach reveal}>
		<Screenshots screenshots={config.screenshots} />
	</div>

	<div {@attach reveal}>
		<Download download={config.download} downloads={config.downloads} />
	</div>

	<div {@attach reveal}>
		<Privacy privacy={config.privacy} />
	</div>

	<Footer
		footer={config.footer}
		links={config.links}
		appName={config.appName}
		iconSrc={config.iconSrc}
	/>
</main>
