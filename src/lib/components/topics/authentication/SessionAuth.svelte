<script lang="ts">
	import { onMount } from 'svelte';
	import { fly, fade } from 'svelte/transition';

	let step = 0;
	let isPlaying = true;
	let intervalId: ReturnType<typeof setInterval>;

	const steps = [
		{
			id: 0,
			title: 'Login Request',
			description: 'User submits credentials (username + password) over HTTPS to the server.',
			from: 'client',
			color: 'blue',
			code: `POST /login HTTP/1.1
Content-Type: application/json

{
  "username": "alice",
  "password": "hunter2"
}`
		},
		{
			id: 1,
			title: 'Server Creates Session',
			description: 'Server validates credentials, creates a session record in the session store (Redis, DB, memory), and generates a random session ID.',
			from: 'server',
			color: 'green',
			code: `// Server-side (Node.js / Express)
const sessionId = crypto.randomUUID();
await sessionStore.set(sessionId, {
  userId: user.id,
  createdAt: Date.now(),
  expiresAt: Date.now() + 24 * 60 * 60 * 1000
});`
		},
		{
			id: 2,
			title: 'Session Cookie Returned',
			description: 'Server sends back a Set-Cookie header with the session ID. HttpOnly prevents JS access; Secure ensures HTTPS only.',
			from: 'server',
			color: 'purple',
			code: `HTTP/1.1 200 OK
Set-Cookie: sessionId=abc123xyz;
  HttpOnly;
  Secure;
  SameSite=Strict;
  Path=/;
  Max-Age=86400`
		},
		{
			id: 3,
			title: 'Authenticated Request',
			description: 'Browser automatically attaches the session cookie to every subsequent request to the same origin.',
			from: 'client',
			color: 'cyan',
			code: `GET /api/profile HTTP/1.1
Cookie: sessionId=abc123xyz`
		},
		{
			id: 4,
			title: 'Server Validates Session',
			description: 'Server looks up the session ID in the session store. If found and not expired, the request is authorized.',
			from: 'server',
			color: 'orange',
			code: `// Server validates each request
const session = await sessionStore.get(
  req.cookies.sessionId
);
if (!session || session.expiresAt < Date.now()) {
  return res.status(401).json({ error: 'Unauthorized' });
}
// Attach user to request
req.user = await User.findById(session.userId);`
		}
	];

	const colorMap: Record<string, string> = {
		blue: 'border-accent-blue bg-accent-blue/10',
		green: 'border-accent-green bg-accent-green/10',
		purple: 'border-accent-purple bg-accent-purple/10',
		cyan: 'border-accent-cyan bg-accent-cyan/10',
		orange: 'border-accent-orange bg-accent-orange/10'
	};

	const dotColorMap: Record<string, string> = {
		blue: 'bg-accent-blue',
		green: 'bg-accent-green',
		purple: 'bg-accent-purple',
		cyan: 'bg-accent-cyan',
		orange: 'bg-accent-orange'
	};

	function startAnimation() {
		intervalId = setInterval(() => {
			step = (step + 1) % steps.length;
		}, 4000);
	}

	function togglePlay() {
		isPlaying = !isPlaying;
		if (isPlaying) startAnimation();
		else clearInterval(intervalId);
	}

	function goToStep(s: number) {
		step = s;
		if (isPlaying) {
			clearInterval(intervalId);
			startAnimation();
		}
	}

	onMount(() => {
		startAnimation();
		return () => clearInterval(intervalId);
	});
</script>

<div class="space-y-6">
	<!-- Diagram -->
	<div class="relative">
		<div class="flex justify-between items-start mb-8">
			<!-- Client -->
			<div class="w-28 text-center">
				<div
					class="w-16 h-16 mx-auto rounded-xl border-2 flex items-center justify-center transition-all duration-300
						{steps[step].from === 'client' ? 'border-accent-blue bg-accent-blue/10 scale-105' : 'border-dark-600 bg-dark-800'}"
				>
					<svg class="w-8 h-8 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
					</svg>
				</div>
				<div class="mt-2 text-sm font-medium text-gray-300">Browser</div>
			</div>

			<!-- Connection Line -->
			<div class="flex-1 px-4 relative">
				<div class="absolute top-8 left-0 right-0 h-0.5 bg-dark-600"></div>
				{#key step}
					{#if steps[step].from === 'client'}
						<div class="absolute top-5 left-0" in:fly={{ x: -50, duration: 500 }}>
							<div class="px-3 py-1.5 rounded border text-xs font-mono whitespace-nowrap {colorMap[steps[step].color]}">
								{steps[step].title}
							</div>
						</div>
					{:else}
						<div class="absolute top-5 right-0" in:fly={{ x: 50, duration: 500 }}>
							<div class="px-3 py-1.5 rounded border text-xs font-mono whitespace-nowrap {colorMap[steps[step].color]}">
								{steps[step].title}
							</div>
						</div>
					{/if}
				{/key}
			</div>

			<!-- Server -->
			<div class="w-28 text-center">
				<div
					class="w-16 h-16 mx-auto rounded-xl border-2 flex items-center justify-center transition-all duration-300
						{steps[step].from === 'server' ? 'border-accent-green bg-accent-green/10 scale-105' : 'border-dark-600 bg-dark-800'}"
				>
					<svg class="w-8 h-8 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M5 12h14M5 12a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v4a2 2 0 01-2 2M5 12a2 2 0 00-2 2v4a2 2 0 002 2h14a2 2 0 002-2v-4a2 2 0 00-2-2m-2-4h.01M17 16h.01" />
					</svg>
				</div>
				<div class="mt-2 text-sm font-medium text-gray-300">Server</div>
				<!-- Session Store indicator -->
				<div class="mt-2 text-xs text-gray-500">+ Session Store</div>
			</div>
		</div>

		<!-- Step Dots -->
		<div class="flex justify-center gap-2 mb-4">
			{#each steps as s}
				<button
					on:click={() => goToStep(s.id)}
					class="w-8 h-2 rounded-full transition-all
						{step === s.id ? dotColorMap[steps[step].color] : 'bg-dark-600 hover:bg-dark-500'}"
				></button>
			{/each}
		</div>

		<!-- Step Info -->
		{#key step}
			<div
				class="text-center p-4 rounded-lg border {colorMap[steps[step].color]}"
				in:fly={{ y: 10, duration: 200 }}
			>
				<div class="font-medium text-white">Step {step + 1}: {steps[step].title}</div>
				<p class="text-sm text-gray-400 mt-1">{steps[step].description}</p>
			</div>
		{/key}

		<!-- Code Preview -->
		{#key step}
			<div class="mt-4" in:fly={{ y: 10, duration: 200 }}>
				<pre class="p-4 rounded-lg bg-dark-900 text-sm text-gray-300 overflow-x-auto"><code>{steps[step].code}</code></pre>
			</div>
		{/key}
	</div>

	<!-- Controls -->
	<div class="flex justify-center">
		<button
			on:click={togglePlay}
			class="flex items-center gap-2 px-4 py-2 rounded-lg bg-dark-700 hover:bg-dark-600 transition-colors text-sm"
		>
			{#if isPlaying}
				<svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
					<path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zM7 8a1 1 0 012 0v4a1 1 0 11-2 0V8zm5-1a1 1 0 00-1 1v4a1 1 0 102 0V8a1 1 0 00-1-1z" clip-rule="evenodd" />
				</svg>
				Pause
			{:else}
				<svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
					<path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
				</svg>
				Play
			{/if}
		</button>
	</div>

	<!-- Cookie Attributes -->
	<div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
		{#each [
			{ attr: 'HttpOnly', desc: 'Cookie cannot be accessed by JavaScript. Prevents XSS attacks from stealing the session ID.', color: 'border-accent-blue' },
			{ attr: 'Secure', desc: 'Cookie is only sent over HTTPS connections. Prevents interception on unsecured networks.', color: 'border-accent-green' },
			{ attr: 'SameSite=Strict', desc: 'Cookie is not sent with cross-site requests. The primary defense against CSRF attacks.', color: 'border-accent-purple' },
			{ attr: 'Max-Age / Expires', desc: 'Sets when the cookie expires. Session cookies (no Max-Age) expire when the browser closes.', color: 'border-accent-orange' }
		] as item}
			<div class="p-3 rounded-lg bg-dark-800/50 border {item.color}/30">
				<div class="text-sm font-mono font-medium text-white mb-1">{item.attr}</div>
				<p class="text-xs text-gray-400">{item.desc}</p>
			</div>
		{/each}
	</div>
</div>
