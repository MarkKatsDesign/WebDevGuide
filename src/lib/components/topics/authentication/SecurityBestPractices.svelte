<script lang="ts">
	import { fly, slide } from 'svelte/transition';

	interface Practice {
		title: string;
		severity: 'critical' | 'important' | 'good';
		category: string;
		description: string;
		bad?: string;
		good?: string;
	}

	const practices: Practice[] = [
		{
			title: 'Always Use HTTPS',
			severity: 'critical',
			category: 'Transport',
			description: 'Credentials and tokens sent over plain HTTP can be intercepted by network attackers (MITM). HTTPS encrypts the entire connection.',
			bad: `// Credentials sent in plaintext over HTTP
POST http://myapp.com/login
{ "password": "hunter2" }  // ← visible to anyone on the network`,
			good: `// Always redirect HTTP → HTTPS
// Use HSTS header to enforce it
Strict-Transport-Security: max-age=31536000; includeSubDomains`
		},
		{
			title: 'Hash Passwords with bcrypt / Argon2',
			severity: 'critical',
			category: 'Password Storage',
			description: 'Never store plain-text or MD5/SHA1-hashed passwords. Use slow, salted algorithms designed for passwords that resist brute-force attacks.',
			bad: `// NEVER do this
db.users.insert({ password: "hunter2" });         // plain text
db.users.insert({ password: sha1("hunter2") });   // fast hash, rainbow tables`,
			good: `import bcrypt from 'bcrypt';

// On registration
const hash = await bcrypt.hash(password, 12); // cost factor 12
await db.users.insert({ passwordHash: hash });

// On login
const valid = await bcrypt.compare(inputPassword, user.passwordHash);`
		},
		{
			title: 'Set Proper Cookie Flags',
			severity: 'critical',
			category: 'Session Security',
			description: 'Missing cookie flags are a leading cause of session hijacking and CSRF attacks.',
			bad: `// Cookie with no security flags
Set-Cookie: sessionId=abc123  // vulnerable to XSS and CSRF`,
			good: `Set-Cookie: sessionId=abc123;
  HttpOnly;       // no JS access → blocks XSS token theft
  Secure;         // HTTPS only
  SameSite=Strict; // blocks CSRF
  Path=/;
  Max-Age=86400`
		},
		{
			title: 'Keep JWT Expiry Short',
			severity: 'important',
			category: 'JWT',
			description: 'JWTs cannot be revoked before expiry. Use short-lived access tokens (15min–1h) paired with refresh tokens. Store refresh tokens securely server-side.',
			bad: `// Access token that lasts 30 days — cannot be revoked
jwt.sign({ userId: 1 }, SECRET, { expiresIn: '30d' });`,
			good: `// Short-lived access token + long-lived refresh token
const accessToken = jwt.sign({ userId: 1 }, SECRET, { expiresIn: '15m' });
const refreshToken = jwt.sign({ userId: 1 }, REFRESH_SECRET, { expiresIn: '7d' });

// Store refresh token in DB; invalidate on logout`
		},
		{
			title: 'Validate the OAuth state Parameter',
			severity: 'important',
			category: 'OAuth',
			description: 'The state parameter prevents CSRF attacks during the OAuth flow. Generate a random value, store it in session, and verify it on callback.',
			bad: `// Missing state validation
app.get('/callback', (req, res) => {
  const { code } = req.query; // trusting this code without CSRF check
  exchangeCode(code);
});`,
			good: `// Generate and verify state
app.get('/auth', (req, res) => {
  const state = crypto.randomBytes(16).toString('hex');
  req.session.oauthState = state;
  res.redirect(authUrl + '&state=' + state);
});

app.get('/callback', (req, res) => {
  if (req.query.state !== req.session.oauthState) {
    return res.status(403).send('CSRF detected');
  }
  // Safe to proceed
});`
		},
		{
			title: 'Implement Rate Limiting on Auth Endpoints',
			severity: 'important',
			category: 'Brute Force Protection',
			description: 'Without rate limiting, attackers can try millions of password combinations (brute force) or enumerate valid usernames.',
			good: `import rateLimit from 'express-rate-limit';

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 10,                   // 10 attempts per window
  message: 'Too many login attempts'
});

app.post('/login', loginLimiter, handleLogin);`
		},
		{
			title: 'Use Constant-Time Comparison',
			severity: 'good',
			category: 'Timing Attacks',
			description: 'Regular string comparison (===) short-circuits on the first mismatched character, leaking timing information. Use crypto.timingSafeEqual for secrets.',
			bad: `// Vulnerable to timing attacks
if (providedToken === storedToken) { ... }`,
			good: `import crypto from 'crypto';

// Safe constant-time comparison
const safe = crypto.timingSafeEqual(
  Buffer.from(providedToken),
  Buffer.from(storedToken)
);`
		}
	];

	let expanded: Set<number> = new Set();

	function toggle(i: number) {
		const next = new Set(expanded);
		if (next.has(i)) next.delete(i);
		else next.add(i);
		expanded = next;
	}

	const severityConfig = {
		critical: { label: 'Critical', classes: 'bg-red-500/20 text-red-400', dot: 'bg-red-400' },
		important: { label: 'Important', classes: 'bg-accent-orange/20 text-accent-orange', dot: 'bg-accent-orange' },
		good: { label: 'Best Practice', classes: 'bg-accent-blue/20 text-accent-blue', dot: 'bg-accent-blue' }
	};
</script>

<div class="space-y-3">
	<div class="flex flex-wrap gap-3 mb-2">
		{#each Object.entries(severityConfig) as [key, cfg]}
			<div class="flex items-center gap-2 text-xs">
				<div class="w-2 h-2 rounded-full {cfg.dot}"></div>
				<span class="text-gray-400">{cfg.label}</span>
			</div>
		{/each}
	</div>

	{#each practices as practice, i}
		<div
			class="rounded-lg border border-dark-700 overflow-hidden"
			in:fly={{ y: 8, delay: i * 40 }}
		>
			<button
				class="w-full p-4 flex items-center gap-4 hover:bg-dark-800/50 transition-colors text-left"
				on:click={() => toggle(i)}
			>
				<div class="w-2 h-2 rounded-full flex-shrink-0 {severityConfig[practice.severity].dot}"></div>
				<div class="flex-1 min-w-0">
					<div class="flex items-center gap-2 flex-wrap">
						<span class="font-medium text-white text-sm">{practice.title}</span>
						<span class="text-xs px-2 py-0.5 rounded {severityConfig[practice.severity].classes}">
							{severityConfig[practice.severity].label}
						</span>
					</div>
					<div class="text-xs text-gray-500 mt-0.5">{practice.category}</div>
				</div>
				<svg
					class="w-4 h-4 text-gray-500 flex-shrink-0 transition-transform duration-200 {expanded.has(i) ? 'rotate-180' : ''}"
					fill="none" stroke="currentColor" viewBox="0 0 24 24"
				>
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
				</svg>
			</button>

			{#if expanded.has(i)}
				<div class="border-t border-dark-700 bg-dark-800/30 p-4 space-y-4" transition:slide={{ duration: 200 }}>
					<p class="text-sm text-gray-400">{practice.description}</p>

					{#if practice.bad}
						<div>
							<div class="flex items-center gap-2 mb-2">
								<span class="text-xs text-red-400 font-medium">✗ Vulnerable</span>
							</div>
							<pre class="p-3 rounded bg-dark-900 text-sm text-red-400/80 overflow-x-auto border border-red-500/20"><code>{practice.bad}</code></pre>
						</div>
					{/if}

					{#if practice.good}
						<div>
							<div class="flex items-center gap-2 mb-2">
								<span class="text-xs text-accent-green font-medium">✓ Secure</span>
							</div>
							<pre class="p-3 rounded bg-dark-900 text-sm text-accent-green/80 overflow-x-auto border border-accent-green/20"><code>{practice.good}</code></pre>
						</div>
					{/if}
				</div>
			{/if}
		</div>
	{/each}
</div>
