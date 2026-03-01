<script lang="ts">
	import { onMount } from 'svelte';
	import { fly, fade } from 'svelte/transition';

	let step = 0;
	let isPlaying = true;
	let intervalId: ReturnType<typeof setInterval>;

	type Actor = 'user' | 'client' | 'authserver' | 'resourceserver';

	interface OAuthStep {
		id: number;
		title: string;
		description: string;
		from: Actor;
		to: Actor;
		color: string;
		code: string;
	}

	const steps: OAuthStep[] = [
		{
			id: 0,
			title: 'Authorization Request',
			description: 'User clicks "Sign in with Google". Client redirects the browser to the Authorization Server with the required parameters.',
			from: 'client',
			to: 'authserver',
			color: 'blue',
			code: `GET https://accounts.google.com/o/oauth2/auth
  ?response_type=code
  &client_id=my-app-123
  &redirect_uri=https://myapp.com/callback
  &scope=openid email profile
  &state=random_csrf_token`
		},
		{
			id: 1,
			title: 'User Authenticates & Consents',
			description: 'Auth Server shows login page and consent screen. User authenticates with Google and grants permission.',
			from: 'user',
			to: 'authserver',
			color: 'green',
			code: `// Auth Server UI shows:
// "MyApp wants to access:
//   ✓ Your name and email
//   ✓ Your profile picture"
//
// User clicks "Allow"`
		},
		{
			id: 2,
			title: 'Authorization Code Returned',
			description: 'Auth Server redirects the browser back to the client\'s redirect_uri with a short-lived authorization code (valid ~10 minutes).',
			from: 'authserver',
			to: 'client',
			color: 'purple',
			code: `HTTP/1.1 302 Found
Location: https://myapp.com/callback
  ?code=SplxlOBeZQQYbYS6WxSbIA
  &state=random_csrf_token`
		},
		{
			id: 3,
			title: 'Code Exchanged for Tokens',
			description: 'Client\'s backend makes a server-to-server POST to exchange the code for tokens. Client secret is never exposed to the browser.',
			from: 'client',
			to: 'authserver',
			color: 'orange',
			code: `POST https://oauth2.googleapis.com/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https://myapp.com/callback
&client_id=my-app-123
&client_secret=super_secret`
		},
		{
			id: 4,
			title: 'Access & Refresh Tokens Issued',
			description: 'Auth Server responds with an access token (short-lived, ~1h) and a refresh token (long-lived, used to get new access tokens).',
			from: 'authserver',
			to: 'client',
			color: 'cyan',
			code: `{
  "access_token":  "ya29.a0AfB_by...",
  "token_type":    "Bearer",
  "expires_in":    3600,
  "refresh_token": "1//06A...",
  "scope":         "openid email profile",
  "id_token":      "eyJhbGci..."
}`
		},
		{
			id: 5,
			title: 'Access Protected Resource',
			description: 'Client uses the access token to call the Resource Server (e.g., Google APIs) on behalf of the user.',
			from: 'client',
			to: 'resourceserver',
			color: 'green',
			code: `GET https://www.googleapis.com/oauth2/v3/userinfo
Authorization: Bearer ya29.a0AfB_by...

// Response:
{
  "sub":     "1234567890",
  "name":    "Alice Smith",
  "email":   "alice@gmail.com",
  "picture": "https://..."
}`
		}
	];

	const colorMap: Record<string, string> = {
		blue: 'border-accent-blue bg-accent-blue/10 text-accent-blue',
		green: 'border-accent-green bg-accent-green/10 text-accent-green',
		purple: 'border-accent-purple bg-accent-purple/10 text-accent-purple',
		orange: 'border-accent-orange bg-accent-orange/10 text-accent-orange',
		cyan: 'border-accent-cyan bg-accent-cyan/10 text-accent-cyan'
	};

	const borderOnlyMap: Record<string, string> = {
		blue: 'border-accent-blue bg-accent-blue/10',
		green: 'border-accent-green bg-accent-green/10',
		purple: 'border-accent-purple bg-accent-purple/10',
		orange: 'border-accent-orange bg-accent-orange/10',
		cyan: 'border-accent-cyan bg-accent-cyan/10'
	};

	const actors: { id: Actor; label: string; sublabel: string; icon: string }[] = [
		{ id: 'user', label: 'User', sublabel: 'Browser', icon: '👤' },
		{ id: 'client', label: 'Client App', sublabel: 'Your Backend', icon: '🖥️' },
		{ id: 'authserver', label: 'Auth Server', sublabel: 'e.g. Google', icon: '🔐' },
		{ id: 'resourceserver', label: 'Resource Server', sublabel: 'e.g. Google APIs', icon: '📦' }
	];

	function isActive(actor: Actor) {
		const s = steps[step];
		return s.from === actor || s.to === actor;
	}

	function startAnimation() {
		intervalId = setInterval(() => {
			step = (step + 1) % steps.length;
		}, 4500);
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
	<!-- Actor Row -->
	<div class="grid grid-cols-4 gap-2">
		{#each actors as actor}
			<div class="text-center">
				<div
					class="w-12 h-12 mx-auto rounded-xl border-2 flex items-center justify-center text-xl transition-all duration-300
						{isActive(actor.id) ? borderOnlyMap[steps[step].color] + ' scale-105' : 'border-dark-600 bg-dark-800'}"
				>
					{actor.icon}
				</div>
				<div class="mt-1 text-xs font-medium text-gray-300">{actor.label}</div>
				<div class="text-xs text-gray-600">{actor.sublabel}</div>
			</div>
		{/each}
	</div>

	<!-- Step Dots -->
	<div class="flex justify-center gap-2">
		{#each steps as s}
			<button
				on:click={() => goToStep(s.id)}
				class="w-8 h-2 rounded-full transition-all
					{step === s.id ? 'bg-accent-purple' : 'bg-dark-600 hover:bg-dark-500'}"
			></button>
		{/each}
	</div>

	<!-- Step Info -->
	{#key step}
		<div
			class="p-4 rounded-lg border {borderOnlyMap[steps[step].color]}"
			in:fly={{ y: 10, duration: 200 }}
		>
			<div class="flex items-center gap-3 mb-2">
				<span class="text-xs font-mono px-2 py-0.5 rounded {colorMap[steps[step].color]}">
					Step {step + 1} / {steps.length}
				</span>
				<span class="font-medium text-white">{steps[step].title}</span>
			</div>
			<p class="text-sm text-gray-400">{steps[step].description}</p>
		</div>
	{/key}

	<!-- Code -->
	{#key step}
		<div in:fly={{ y: 10, duration: 200 }}>
			<pre class="p-4 rounded-lg bg-dark-900 text-sm text-gray-300 overflow-x-auto border border-dark-700"><code>{steps[step].code}</code></pre>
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

	<!-- OAuth Grant Types -->
	<div class="space-y-2">
		<p class="text-xs text-gray-500 uppercase tracking-wide">OAuth 2.0 Grant Types</p>
		<div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
			{#each [
				{
					name: 'Authorization Code',
					badge: 'Recommended',
					badgeColor: 'bg-accent-green/20 text-accent-green',
					desc: 'Used above. Safe for server-side apps. Code is exchanged server-to-server, keeping client_secret out of the browser.'
				},
				{
					name: 'Auth Code + PKCE',
					badge: 'SPAs & Mobile',
					badgeColor: 'bg-accent-blue/20 text-accent-blue',
					desc: 'Authorization Code without a client secret. Uses a code_verifier/code_challenge pair instead. Required for public clients.'
				},
				{
					name: 'Client Credentials',
					badge: 'Machine-to-Machine',
					badgeColor: 'bg-accent-orange/20 text-accent-orange',
					desc: 'No user involved. Service authenticates directly with client_id + client_secret. Used for backend services and APIs.'
				},
				{
					name: 'Implicit (Deprecated)',
					badge: 'Avoid',
					badgeColor: 'bg-red-500/20 text-red-400',
					desc: 'Token returned directly in URL fragment. No longer recommended — replaced by Auth Code + PKCE for SPAs.'
				}
			] as gt}
				<div class="p-3 rounded-lg bg-dark-800/50 border border-dark-700">
					<div class="flex items-center gap-2 mb-1">
						<span class="text-sm font-medium text-white">{gt.name}</span>
						<span class="text-xs px-1.5 py-0.5 rounded {gt.badgeColor}">{gt.badge}</span>
					</div>
					<p class="text-xs text-gray-400">{gt.desc}</p>
				</div>
			{/each}
		</div>
	</div>
</div>
