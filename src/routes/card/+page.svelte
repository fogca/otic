<script lang="ts">
	import { onMount } from 'svelte';
	import frontUrl from '$lib/assets/card/front.svg';
	import backUrl from '$lib/assets/card/back.svg';

	// Business card 91 × 55 mm (Illustrator artboard 257.9 × 155.9).
	const TILT_MAX = 9; // deg, the most the card leans from the pointer / gyro
	const GYRO_RANGE = 25; // deg of phone tilt that maps to TILT_MAX
	const EASE = 0.12; // how fast the card follows the tilt target

	let flips = $state(0); // each tap adds a half turn, always the same way
	let hinted = $state(true);
	let rx = $state(0);
	let ry = $state(0);
	let ready = $state(false);

	let targetX = 0;
	let targetY = 0;
	let gyroOn = false;

	const flip = () => {
		flips += 1;
		hinted = false;
		enableGyro();
	};

	const onKey = (e: KeyboardEvent) => {
		if (e.key === 'Enter' || e.key === ' ') {
			e.preventDefault();
			flip();
		}
	};

	/** iOS asks for motion access on a user gesture; elsewhere it just works. */
	async function enableGyro() {
		if (gyroOn || typeof DeviceOrientationEvent === 'undefined') return;
		const req = (DeviceOrientationEvent as unknown as { requestPermission?: () => Promise<string> })
			.requestPermission;
		try {
			if (req && (await req.call(DeviceOrientationEvent)) !== 'granted') return;
		} catch {
			return;
		}
		gyroOn = true;
		addEventListener('deviceorientation', onTilt);
	}

	const clamp = (v: number) => Math.max(-1, Math.min(1, v));

	function onTilt(e: DeviceOrientationEvent) {
		if (e.beta == null || e.gamma == null) return;
		// Relative to holding the phone about 45° from flat.
		targetY = clamp(e.gamma / GYRO_RANGE) * TILT_MAX;
		targetX = clamp(-(e.beta - 45) / GYRO_RANGE) * TILT_MAX;
	}

	function onPointer(e: PointerEvent) {
		if (gyroOn || e.pointerType === 'touch') return;
		targetY = clamp((e.clientX / innerWidth - 0.5) * 2) * TILT_MAX;
		targetX = clamp(-(e.clientY / innerHeight - 0.5) * 2) * TILT_MAX;
	}

	onMount(() => {
		ready = true;
		const still = matchMedia('(prefers-reduced-motion: reduce)').matches;
		let raf = 0;
		const tick = () => {
			if (!still) {
				rx += (targetX - rx) * EASE;
				ry += (targetY - ry) * EASE;
			}
			raf = requestAnimationFrame(tick);
		};
		raf = requestAnimationFrame(tick);
		// Motion permission is only granted from a gesture on iOS, but other
		// browsers can start right away.
		const needsGesture =
			typeof DeviceOrientationEvent !== 'undefined' &&
			typeof (DeviceOrientationEvent as unknown as { requestPermission?: unknown }).requestPermission ===
				'function';
		if (!needsGesture) enableGyro();
		return () => {
			cancelAnimationFrame(raf);
			removeEventListener('deviceorientation', onTilt);
		};
	});

	// Light slides across the card as it leans.
	const glare = $derived(`${50 + ry * 4}% ${50 - rx * 4}%`);
</script>

<svelte:head>
	<title>Takumi Isobe</title>
	<meta name="robots" content="noindex" />
	<link rel="manifest" href="/card.webmanifest" />
	<meta name="apple-mobile-web-app-capable" content="yes" />
	<meta name="mobile-web-app-capable" content="yes" />
	<meta name="apple-mobile-web-app-title" content="Card" />
	<meta name="apple-mobile-web-app-status-bar-style" content="default" />
	<meta name="theme-color" content="#dddddd" />
	<link rel="apple-touch-icon" href="/icon-512.png" />
</svelte:head>

<svelte:window onpointermove={onPointer} />

<main class="Card">
	<h1 class="sr">Takumi Isobe — 磯部 拓</h1>

	<div class="stage" class:ready>
		<div class="shadow" style:transform="translate({ry * -2.2}px, {rx * 2.2}px) scale({1 - Math.abs(rx + ry) * 0.004})"></div>
		<div class="scene">
			<div
				class="card"
				role="button"
				tabindex="0"
				aria-label="名刺を裏返す / Flip the card"
				onclick={flip}
				onkeydown={onKey}
				style:transform="rotateX({rx}deg) rotateY({ry + flips * 180}deg)"
				style:--glare={glare}
			>
				<img class="face front" src={frontUrl} width="258" height="156" alt="" draggable="false" />
				<img class="face back" src={backUrl} width="258" height="156" alt="" draggable="false" />
			</div>
		</div>
	</div>

	<p class="hint" class:gone={!hinted} aria-hidden="true">Tap</p>
</main>

<style>
	:global(html:has(.Card)),
	:global(html:has(.Card) body) {
		background: #ddd;
		overscroll-behavior: none;
	}

	.Card {
		position: fixed;
		inset: 0;
		display: grid;
		place-items: center;
		overflow: hidden;
		background: #ddd;
		-webkit-user-select: none;
		user-select: none;
		-webkit-touch-callout: none;
		-webkit-tap-highlight-color: transparent;
		padding: env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom)
			env(safe-area-inset-left);
	}

	.sr {
		position: absolute;
		width: 1px;
		height: 1px;
		overflow: hidden;
		clip-path: inset(50%);
		white-space: nowrap;
	}

	.stage {
		position: relative;
		width: min(92vw, 560px);
		aspect-ratio: 257.9 / 155.9;
		opacity: 0;
		transform: translateY(24px) scale(0.96);
		transition:
			opacity 0.9s cubic-bezier(0.22, 1, 0.36, 1),
			transform 0.9s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.stage.ready {
		opacity: 1;
		transform: none;
	}

	/* Soft contact shadow on the "table" that drifts opposite the lean. */
	.shadow {
		position: absolute;
		inset: 6% 4% -4%;
		border-radius: 6%;
		background: rgba(0, 0, 0, 0.35);
		filter: blur(26px);
		will-change: transform;
	}

	.scene {
		position: absolute;
		inset: 0;
		perspective: 1100px;
	}

	.card {
		position: absolute;
		inset: 0;
		cursor: pointer;
		outline: none;
		transform-style: preserve-3d;
		transition: transform 0.9s cubic-bezier(0.34, 1.2, 0.5, 1);
		will-change: transform;
	}

	/* The lean follows the finger/pointer closely; only the flip eases. */
	.card:focus-visible {
		outline: 2px solid #000;
		outline-offset: 8px;
		border-radius: 4%;
	}

	.face {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		-webkit-backface-visibility: hidden;
		backface-visibility: hidden;
		pointer-events: none;
	}

	.back {
		transform: rotateY(180deg);
	}

	/* A sheen that slides with the lean, clipped to the card's own shape by
	   masking with the face artwork. */
	.card::after {
		content: '';
		position: absolute;
		inset: 0;
		border-radius: 4.2%;
		background: radial-gradient(
			circle at var(--glare, 50% 50%),
			rgba(255, 255, 255, 0.55),
			rgba(255, 255, 255, 0) 55%
		);
		mix-blend-mode: soft-light;
		pointer-events: none;
		transform: translateZ(1px);
	}

	.hint {
		position: absolute;
		bottom: calc(env(safe-area-inset-bottom) + 28px);
		font: 400 11px/1 var(--font-en, system-ui);
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: rgba(0, 0, 0, 0.45);
		transition: opacity 0.6s ease;
	}

	.hint.gone {
		opacity: 0;
	}

	@media (prefers-reduced-motion: reduce) {
		.stage,
		.card {
			transition-duration: 0.01s;
		}
	}
</style>
