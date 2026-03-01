<script lang="ts">
	import { fly, slide } from 'svelte/transition';

	type JwtPart = 'header' | 'payload' | 'signature';
	let activePart: JwtPart | null = null;

	let flowStep = 0;

	const jwtParts = {
		header: {
			label: 'Header',
			color: 'text-accent-orange',
			bg: 'bg-accent-orange/10 border-accent-orange/30',
			dot: 'bg-accent-orange',
			encoded: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9',
			decoded: `{
  "alg": "HS256",
  "typ": "JWT"
}`,
			explanation: 'Specifies the token type (JWT) and the signing algorithm (HS256 = HMAC-SHA256, RS256 = RSA-SHA256). Base64Url encoded — NOT encrypted.'
		},
		payload: {
			label: 'Payload',
			color: 'text-accent-purple',
			bg: 'bg-accent-purple/10 border-accent-purple/30',
			dot: 'bg-accent-purple',
			encoded: 'eyJ1c2VySWQiOiIxMjMiLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE3MDAwMDAwMDAsImV4cCI6MTcwMDAwODYwMH0',
			decoded: `{
  "userId": "123",
  "role":   "admin",
  "iat":    1700000000,
  "exp":    1700086400
}`,
			explanation: 'Contains "claims" — statements about the user. Standard claims: iss (issuer), sub (subject), exp (expiry), iat (issued at). Base64Url encoded — NOT encrypted. Never store sensitive data here.'
		},
		signature: {
			label: 'Signature',
			color: 'text-accent-cyan',
			bg: 'bg-accent-cyan/10 border-accent-cyan/30',
			dot: 'bg-accent-cyan',
			encoded: 'SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c',
			decoded: `HMACSHA256(
  base64url(header) + "." +
  base64url(payload),
  SECRET_KEY
)`,
			explanation: 'Cryptographic signature that proves the token wasn\'t tampered with. Only valid if you know the secret key. If any character in header or payload changes, the signature becomes invalid.'
		}
	};

	const flowSteps = [
		{
			title: 'Login',
			icon: '🔑',
			description: 'User sends credentials to the server.',
			code: `POST /login
{ "username": "alice", "password": "..." }`
		},
		{
			title: 'JWT Issued',
			icon: '🎫',
			description: 'Server signs a JWT with a secret key and returns it.',
			code: `{
  "accessToken": "eyJhbGci...SflKx",
  "expiresIn": 86400
}`
		},
		{
			title: 'Token Stored',
			icon: '💾',
			description: 'Client stores the JWT (localStorage or httpOnly cookie).',
			code: `// localStorage (XSS risk) — avoid for sensitive apps
localStorage.setItem('token', jwt);

// httpOnly cookie (recommended)
// Server sets: Set-Cookie: token=...; HttpOnly`
		},
		{
			title: 'Authenticated Request',
			icon: '📤',
			description: 'Client sends the JWT in the Authorization header.',
			code: `GET /api/profile
Authorization: Bearer eyJhbGci...SflKx`
		},
		{
			title: 'Server Verifies',
			icon: '✅',
			description: 'Server verifies the signature with its secret key. No database lookup needed.',
			code: `// Server-side verification
const payload = jwt.verify(token, SECRET_KEY);
// If valid → payload.userId, payload.role
// If invalid → throws JsonWebTokenError`
		}
	];

	function togglePart(part: string) {
		const p = part as JwtPart;
		activePart = activePart === p ? null : p;
	}
</script>

<div class="space-y-6">
	<!-- JWT Anatomy -->
	<div>
		<p class="text-sm text-gray-400 mb-3">Click each part to decode it:</p>

		<!-- Token Display -->
		<div class="p-4 rounded-lg bg-dark-900 border border-dark-700 font-mono text-sm break-all leading-relaxed">
			<button
				on:click={() => togglePart('header')}
				class="transition-all {activePart === 'header' ? 'text-accent-orange' : 'text-accent-orange/60 hover:text-accent-orange'}"
			>{jwtParts.header.encoded}</button>
			<span class="text-gray-600">.</span>
			<button
				on:click={() => togglePart('payload')}
				class="transition-all {activePart === 'payload' ? 'text-accent-purple' : 'text-accent-purple/60 hover:text-accent-purple'}"
			>{jwtParts.payload.encoded}</button>
			<span class="text-gray-600">.</span>
			<button
				on:click={() => togglePart('signature')}
				class="transition-all {activePart === 'signature' ? 'text-accent-cyan' : 'text-accent-cyan/60 hover:text-accent-cyan'}"
			>{jwtParts.signature.encoded}</button>
		</div>

		<!-- Part Legend -->
		<div class="flex flex-wrap gap-4 mt-3">
			{#each Object.entries(jwtParts) as [key, part]}
				<button
					on:click={() => togglePart(key)}
					class="flex items-center gap-2 text-xs"
				>
					<div class="w-2 h-2 rounded-full {part.dot}"></div>
					<span class="{activePart === key ? part.color : 'text-gray-400'}">{part.label}</span>
				</button>
			{/each}
		</div>

		<!-- Expanded Part -->
		{#if activePart}
			{@const part = jwtParts[activePart]}
			<div class="mt-4 p-4 rounded-lg border {part.bg}" transition:slide={{ duration: 200 }}>
				<div class="font-medium {part.color} mb-2">{part.label}</div>
				<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
					<div>
						<span class="text-xs text-gray-500 uppercase tracking-wide">Decoded JSON:</span>
						<pre class="mt-2 p-3 rounded bg-dark-900 text-sm text-gray-300 overflow-x-auto"><code>{part.decoded}</code></pre>
					</div>
					<div>
						<span class="text-xs text-gray-500 uppercase tracking-wide">What it means:</span>
						<p class="mt-2 text-sm text-gray-400">{part.explanation}</p>
					</div>
				</div>
			</div>
		{/if}
	</div>

	<!-- Auth Flow -->
	<div>
		<p class="text-sm text-gray-500 uppercase tracking-wide mb-3">JWT Authentication Flow</p>
		<div class="space-y-2">
			{#each flowSteps as fStep, i}
				<button
					class="w-full text-left p-4 rounded-lg border transition-all
						{flowStep === i ? 'border-accent-purple/50 bg-accent-purple/5' : 'border-dark-700 bg-dark-800/30 hover:border-dark-600'}"
					on:click={() => flowStep = flowStep === i ? -1 : i}
					in:fly={{ y: 8, delay: i * 40 }}
				>
					<div class="flex items-center gap-3">
						<div class="w-8 h-8 rounded-full bg-dark-700 flex items-center justify-center text-base">
							{fStep.icon}
						</div>
						<div class="flex-1">
							<span class="text-xs text-gray-500">Step {i + 1}</span>
							<div class="font-medium text-white text-sm">{fStep.title}</div>
						</div>
						<svg
							class="w-4 h-4 text-gray-500 transition-transform duration-200 {flowStep === i ? 'rotate-180' : ''}"
							fill="none" stroke="currentColor" viewBox="0 0 24 24"
						>
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
						</svg>
					</div>

					{#if flowStep === i}
						<div class="mt-3 border-t border-dark-700 pt-3" transition:slide={{ duration: 200 }}>
							<p class="text-sm text-gray-400 mb-2">{fStep.description}</p>
							<pre class="p-3 rounded bg-dark-900 text-sm text-gray-300 overflow-x-auto"><code>{fStep.code}</code></pre>
						</div>
					{/if}
				</button>
			{/each}
		</div>
	</div>

	<!-- Key Insight -->
	<div class="p-4 rounded-lg bg-dark-800/50 border border-dark-700">
		<div class="flex items-start gap-3">
			<div class="text-xl">💡</div>
			<div>
				<h4 class="text-sm font-medium text-white">Stateless by Design</h4>
				<p class="text-sm text-gray-400 mt-1">
					The server doesn't store JWTs. Any server that knows the secret key can verify a token — making JWTs ideal for
					<strong class="text-white">microservices</strong> and <strong class="text-white">horizontal scaling</strong>.
					The downside: tokens cannot be invalidated before expiry without additional infrastructure (a token denylist).
				</p>
			</div>
		</div>
	</div>
</div>
