<script lang="ts">
	import { onMount } from 'svelte';
	import { fly, fade } from 'svelte/transition';

	let step = 0;
	let isPlaying = true;
	let intervalId: ReturnType<typeof setInterval>;

	const steps = [
		{
			id: 0,
			title: 'Victim Logs In',
			description: 'Victim authenticates to bank.com. The browser stores a session cookie that will be sent automatically with every request to bank.com.',
			actor: 'victim',
			color: 'blue',
			code: `// After successful login:
Set-Cookie: sessionId=abc123; HttpOnly; Secure; Path=/

// Cookie is now stored in the browser and will be
// automatically attached to ALL requests to bank.com`
		},
		{
			id: 1,
			title: 'Victim Visits Evil Site',
			description: 'While still logged in to bank.com, the victim visits evil.com (via a phishing email, malicious ad, or compromised site).',
			actor: 'attacker',
			color: 'red',
			code: `<!-- evil.com serves this page -->
<!-- Victim sees: "Congratulations! You won a prize!" -->

<!-- Hidden auto-submitting form: -->
<form
  action="https://bank.com/transfer"
  method="POST"
  id="csrf-form"
>
  <input type="hidden" name="to"     value="attacker-account" />
  <input type="hidden" name="amount" value="10000" />
</form>

<script>document.getElementById('csrf-form').submit()<\/script>`
		},
		{
			id: 2,
			title: 'Browser Auto-Attaches Cookie',
			description: 'When the form submits to bank.com, the browser automatically attaches the victim\'s session cookie — the request looks completely legitimate to the server.',
			actor: 'browser',
			color: 'orange',
			code: `POST /transfer HTTP/1.1
Host: bank.com
Cookie: sessionId=abc123  ← automatically attached!
Content-Type: application/x-www-form-urlencoded

to=attacker-account&amount=10000

// Server sees a valid session cookie — how can it tell
// this came from evil.com and not bank.com itself?`
		},
		{
			id: 3,
			title: 'Server Processes Request',
			description: 'Without CSRF protection, the server sees a valid session and processes the transfer. The victim\'s money is sent to the attacker.',
			actor: 'server',
			color: 'red',
			code: `// Vulnerable server code:
app.post('/transfer', (req, res) => {
  const session = getSession(req.cookies.sessionId);
  if (!session) return res.status(401).send('Unauthorized');

  // ❌ No check for where the request came from!
  transfer(session.userId, req.body.to, req.body.amount);
  res.send('Transfer complete');
});`
		}
	];

	const colorMap: Record<string, string> = {
		blue: 'border-accent-blue/40 bg-accent-blue/10',
		red: 'border-red-500/40 bg-red-500/10',
		orange: 'border-accent-orange/40 bg-accent-orange/10',
		green: 'border-accent-green/40 bg-accent-green/10'
	};

	const defenses = [
		{
			name: 'SameSite Cookie (Best)',
			badge: 'Recommended',
			color: 'accent-green',
			desc: 'Set SameSite=Strict or SameSite=Lax on session cookies. Browser will not send the cookie with cross-site requests.',
			code: `Set-Cookie: sessionId=abc123;
  SameSite=Strict;  // Never sent cross-site
  // or
  SameSite=Lax;     // Sent only for top-level navigations (GET)
  HttpOnly; Secure`
		},
		{
			name: 'CSRF Token',
			badge: 'Classic Defense',
			color: 'accent-blue',
			desc: 'Server embeds a secret, unpredictable token in every form. On submission, the server verifies the token matches the session.',
			code: `// Server: embed token in form
const csrfToken = crypto.randomBytes(32).toString('hex');
req.session.csrfToken = csrfToken;
// <input type="hidden" name="_csrf" value="\${csrfToken}" />

// Server: validate on POST
app.post('/transfer', (req, res) => {
  if (req.body._csrf !== req.session.csrfToken) {
    return res.status(403).send('CSRF token mismatch');
  }
  // safe to proceed
});`
		},
		{
			name: 'Origin / Referer Check',
			badge: 'Extra Layer',
			color: 'accent-purple',
			desc: 'Verify the Origin or Referer header matches your domain. Easy but can be bypassed if the browser omits headers.',
			code: `app.post('/transfer', (req, res) => {
  const origin = req.headers.origin || req.headers.referer;
  if (!origin?.startsWith('https://bank.com')) {
    return res.status(403).send('Bad Origin');
  }
  // proceed
});`
		}
	];

	let activeDefense = 0;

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
	<!-- Attack Flow -->
	<div class="space-y-4">
		<div class="text-xs text-gray-500 uppercase tracking-wide">Attack Flow</div>

		<!-- Step Buttons -->
		<div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
			{#each steps as s}
				<button
					on:click={() => goToStep(s.id)}
					class="py-2 px-3 rounded-lg border text-xs font-medium transition-all text-left
						{step === s.id ? colorMap[s.color] + ' text-white' : 'border-dark-700 bg-dark-800/50 text-gray-400 hover:border-dark-600'}"
				>
					<span class="block text-gray-500 mb-0.5">Step {s.id + 1}</span>
					{s.title}
				</button>
			{/each}
		</div>

		{#key step}
			<div class="space-y-3" in:fly={{ y: 10, duration: 200 }}>
				<div class="p-4 rounded-lg border {colorMap[steps[step].color]}">
					<div class="font-medium text-white">{steps[step].title}</div>
					<p class="text-sm text-gray-400 mt-1">{steps[step].description}</p>
				</div>
				<pre class="p-4 rounded-lg bg-dark-900 border border-dark-700 text-sm text-gray-300 overflow-x-auto"><code>{steps[step].code}</code></pre>
			</div>
		{/key}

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
	</div>

	<!-- Defenses -->
	<div class="space-y-3">
		<div class="text-xs text-gray-500 uppercase tracking-wide">CSRF Defenses</div>
		<div class="flex flex-wrap gap-2">
			{#each defenses as d, i}
				<button
					on:click={() => activeDefense = i}
					class="px-3 py-1.5 rounded-lg text-sm font-medium transition-all border
						{activeDefense === i
							? 'bg-' + d.color + '/20 text-' + d.color + ' border-' + d.color + '/30'
							: 'bg-dark-800/50 text-gray-400 border-dark-700 hover:border-dark-600'}"
				>
					{d.name}
				</button>
			{/each}
		</div>

		{#key activeDefense}
			<div class="space-y-3" in:fly={{ y: 8, duration: 200 }}>
				<div class="flex items-center gap-2">
					<span class="text-sm text-gray-300">{defenses[activeDefense].desc}</span>
				</div>
				<pre class="p-4 rounded-lg bg-dark-900 border border-accent-green/20 text-sm text-accent-green/90 overflow-x-auto"><code>{defenses[activeDefense].code}</code></pre>
			</div>
		{/key}
	</div>
</div>
