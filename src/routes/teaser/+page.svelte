<script lang="ts">
	import { onMount, tick } from 'svelte';
	import { browser } from '$app/environment';
	import LogoDotCom from '$lib/components/LogoDotCom.svelte';
	import { typeText } from '$lib/actions/typeText';

	// Intro sequence: the logo fades in first; only once that finishes does
	// the tagline's typewriter start.
	let logoEl = $state<HTMLDivElement | null>(null);
	let taglineEl = $state<HTMLParagraphElement | null>(null);
	let logoRevealed = $state(false);

	onMount(() => {
		if (!browser) return;

		const prefersReducedMotion = window.matchMedia(
			'(prefers-reduced-motion: reduce)'
		).matches;
		if (prefersReducedMotion) {
			logoRevealed = true;
			return;
		}

		let cancelled = false;
		import('gsap').then(async ({ gsap }) => {
			if (cancelled) return;
			// Same defensive wait Loader.svelte's own GSAP reveal uses:
			// tick() alone isn't reliably enough for bind:this + a real
			// paint to have settled before a tween starts (confirmed live
			// there as a genuine race, not a theoretical one — see that
			// file's comment on this exact wait).
			await tick();
			if (cancelled) return;
			await new Promise((resolve) =>
				requestAnimationFrame(() => requestAnimationFrame(resolve))
			);
			if (cancelled || !logoEl) return;

			// Plain fade-in, the whole wordmark as one block — no stagger,
			// no per-glyph anything.
			gsap.set(logoEl, { opacity: 0 });
			gsap.to(logoEl, {
				opacity: 1,
				duration: 0.5,
				ease: 'power2.out',
				onComplete: () => {
					logoRevealed = true;
				}
			});
		});

		return () => {
			cancelled = true;
		};
	});

	// typeText is a plain function, not exclusively a use:-directive action
	// — called directly here (instead of declared via use:typeText on the
	// element) so its start can be gated on logoRevealed rather than firing
	// on mount.
	$effect(() => {
		if (!browser || !logoRevealed || !taglineEl) return;
		typeText(taglineEl);
	});
</script>

<svelte:head>
	<title>OTIC</title>
	<meta name="robots" content="noindex" />
</svelte:head>

<main class="Teaser">
	<div class="stage">
		<!-- Hidden from AT: the tagline carries the page's text. -->
		<div class="mark-layer" aria-hidden="true">
			<div class="logo" bind:this={logoEl}>
				<LogoDotCom />
			</div>
		</div>
	</div>

	<p class="tagline" class:is-visible={logoRevealed} lang="en" bind:this={taglineEl}>
		Our Digital Archive will be launching in December.
	</p>
</main>

<style>
	.Teaser {
		position: relative;
		width: 100%;
		min-height: 100vh;
		min-height: 100dvh;
		display: flex;
		flex-direction: column;
		background: var(--color-bg);
		/* Belt-and-braces on top of base.css's global html/body
		   overflow-x:hidden: the SP logo's un-rotated box (see below) lays
		   out WIDE (currently 80vh) before the rotate transform is applied
		   (transforms affect paint, not layout), so the box itself is far
		   wider than the viewport pre-rotation. */
		overflow: hidden;
	}

	/* On PC, fills whatever height .tagline's own flex space leaves. On SP
	   .tagline is pulled out of flow entirely (see the max-width:1023px
	   block), so this fills the Teaser column's full height there — the
	   mark centres itself inside this box either way. */
	.Teaser .stage {
		position: relative;
		flex: 1 1 auto;
		min-height: 0;
	}

	.Teaser .mark-layer {
		position: absolute;
		inset: 0;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.Teaser .logo {
		/* flex:none, not the default shrink:1 — .mark-layer is a flex
		   container, and a flex item's explicit width is only a starting
		   point the algorithm is free to shrink from. Without this, the
		   vh/vw widths below get silently squeezed down to whatever fits
		   .mark-layer's own box (its viewport-width box, well under either)
		   instead of actually rendering at that size — confirmed via
		   getBoundingClientRect before this fix: 390px wide (== 100vw)
		   instead of the intended size. */
		flex: none;
		color: var(--color-text);
	}
	.Teaser .logo :global(svg) {
		display: block;
		width: 100%;
		height: auto;
	}

	.Teaser .tagline {
		flex: none;
		padding: 24px var(--padding);
		font-family: var(--font-en);
		font-size: var(--fs-h6);
		/* --fw-medium resolves to exactly 400 in the current scale. */
		font-weight: var(--fw-medium);
		font-variation-settings: 'wght' 500;
		line-height: var(--lh-en);
		color: var(--color-text);
		text-align: center;
		letter-spacing: 0.03em;
		text-transform: uppercase;
		/* Hidden until the logo's typewriter finishes (.is-visible is
		   toggled by the same logoRevealed flag) — fades in just as
		   typeText() clears the static text and starts re-typing it, so
		   what actually fades into view is the cursor, immediately
		   followed by the characters. */
		opacity: 0;
		transition: opacity 0.4s var(--ease-default);
	}
	.Teaser .tagline.is-visible {
		opacity: 1;
	}

	/* Not scoped to .tagline — the logo's own SVG cursor rect (added at
	   runtime, see the script above) needs the same blink. */
	.Teaser :global(.type-cursor) {
		animation: type-blink 1s step-end infinite;
	}

	@keyframes type-blink {
		50% {
			opacity: 0;
		}
	}

	@media (max-width: 1023px) {
		/* Rotate the wordmark on its own centre — a rotate leaves the
		   centre point fixed, so this stays centred inside .mark-layer's
		   flex box without any extra offset math. Sizing the UN-rotated box
		   to 80vh wide is deliberate: after the 90° turn that width becomes
		   the mark's on-screen HEIGHT, so it reads as a slender wordmark
		   spanning 80% of the viewport top-to-bottom. */
		.Teaser .logo {
			width: 80vh;
			transform: rotate(90deg);
		}

		/* Pinned to the bottom edge, out of .stage's flex space — .stage
		   (flex:1 1 auto) now fills the Teaser column's full height, since
		   this no longer reserves its own row. Painting order needs no
		   explicit z-index: both this and .stage are positioned elements
		   (non-static) and direct children of .Teaser, so at equal z-index
		   (auto) the later one in DOM order — this — paints on top. */
		.Teaser .tagline {
			position: absolute;
			top: auto;
			bottom: 0;
			left: 50%;
			transform: translateX(-50%);
			width: 100%;
			/* viewport-fit=cover (set site-wide in app.html) lets this box
			   extend into iOS Safari's bottom safe area — without the
			   env() term the text sits right under the floating tab bar,
			   same fix as .corner-logo in +layout.svelte. */
			padding-bottom: calc(20px + env(safe-area-inset-bottom, 0px));
		}
	}

	@media (min-width: 1024px) {
		.Teaser .logo {
			width: 90vw;
		}
	}
</style>
