<script lang="ts">
	import { fly, slide } from 'svelte/transition';

	interface Vulnerability {
		name: string;
		icon: string;
		severity: 'critical' | 'high' | 'medium';
		summary: string;
		attack: string;
		attackCode: string;
		defense: string;
		defenseCode: string;
	}

	const vulns: Vulnerability[] = [
		{
			name: 'SQL Injection',
			icon: '💉',
			severity: 'critical',
			summary: 'Attacker injects SQL code into a query via user input, bypassing authentication or exfiltrating the entire database.',
			attack: 'When user input is concatenated directly into a SQL query, an attacker can terminate the query and append their own SQL. Classic payload: \' OR 1=1 -- to bypass login.',
			attackCode: `// Vulnerable: string concatenation
const query = "SELECT * FROM users WHERE name='" + req.body.name + "'";
// Input: ' OR '1'='1
// Result: SELECT * FROM users WHERE name='' OR '1'='1'
// → returns ALL users!

// Attacker dumps entire table:
// Input: '; DROP TABLE users; --
// Input: ' UNION SELECT username,password FROM users --`,
			defense: 'Use parameterized queries (prepared statements) — the database driver keeps the SQL structure and the user data completely separate.',
			defenseCode: `// Safe: parameterized query (node-postgres)
const result = await db.query(
  'SELECT * FROM users WHERE name = $1',
  [req.body.name]  // ← input is always treated as data, never as SQL
);

// With an ORM (Prisma, TypeORM, Sequelize):
const user = await prisma.user.findFirst({
  where: { name: req.body.name }
});
// ORMs use parameterized queries internally`
		},
		{
			name: 'Clickjacking',
			icon: '🖱️',
			severity: 'high',
			summary: 'Attacker overlays an invisible iframe of the target site over a decoy page, tricking users into clicking UI elements they can\'t see.',
			attack: 'Evil.com embeds bank.com in a transparent iframe, positioned so its "Transfer" button aligns with a visible button on evil.com. The victim clicks what looks like a game button, but actually clicks "Transfer" on their bank.',
			attackCode: `<!-- evil.com -->
<style>
  iframe {
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    opacity: 0;      /* invisible! */
    z-index: 99;
  }
  #decoy-button {
    position: absolute;
    top: 200px; left: 300px;  /* aligned with iframe button */
  }
</style>

<iframe src="https://bank.com/transfer?to=attacker"></iframe>
<button id="decoy-button">Click here to claim your prize!</button>`,
			defense: 'Use the X-Frame-Options header or CSP frame-ancestors directive to prevent your page from being embedded in iframes on other origins.',
			defenseCode: `// Option 1: X-Frame-Options header
X-Frame-Options: DENY            // never frameable
X-Frame-Options: SAMEORIGIN      // only same-origin frames

// Option 2: CSP frame-ancestors (more flexible, supersedes X-Frame-Options)
Content-Security-Policy: frame-ancestors 'none'
Content-Security-Policy: frame-ancestors 'self' https://trusted.com

// Express middleware:
app.use((req, res, next) => {
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('Content-Security-Policy', "frame-ancestors 'none'");
  next();
});`
		},
		{
			name: 'Open Redirect',
			icon: '↪️',
			severity: 'medium',
			summary: 'Attacker abuses a redirect endpoint to send users to a malicious site, using the trusted domain as cover in phishing URLs.',
			attack: 'A redirect endpoint like /login?next=/dashboard that accepts external URLs can be exploited. The attacker sends victims a link that appears to be from a trusted domain but redirects to evil.com.',
			attackCode: `// Vulnerable redirect endpoint:
app.get('/login', (req, res) => {
  if (isLoggedIn(req)) {
    // ❌ Redirects to any URL from the query string
    res.redirect(req.query.next);
  }
});

// Attacker crafts phishing URL:
// https://bank.com/login?next=https://evil.com/fake-login
// Victim sees "bank.com" in the URL — looks safe
// After login, lands on evil.com phishing page`,
			defense: 'Validate redirect targets against an allowlist of trusted paths/domains. Never redirect to arbitrary user-supplied URLs.',
			defenseCode: `// Option 1: Only allow relative paths
app.get('/login', (req, res) => {
  const next = req.query.next || '/dashboard';

  // Ensure it's a relative path (starts with /, not //)
  const safe = next.startsWith('/') && !next.startsWith('//');
  res.redirect(safe ? next : '/dashboard');
});

// Option 2: Allowlist of permitted redirect hosts
const ALLOWED_HOSTS = ['bank.com', 'app.bank.com'];

function isSafeRedirect(url) {
  try {
    const { hostname } = new URL(url, 'https://bank.com');
    return ALLOWED_HOSTS.includes(hostname);
  } catch {
    return false;  // relative paths will throw — handle separately
  }
}`
		},
		{
			name: 'Insecure Direct Object Reference (IDOR)',
			icon: '📂',
			severity: 'high',
			summary: 'API exposes internal object IDs (database IDs) in URLs without checking whether the requesting user owns that object.',
			attack: 'A user sees /api/invoices/1042 for their invoice. By incrementing the ID to /api/invoices/1041 they can access another user\'s invoice — if the server only checks authentication but not authorization.',
			attackCode: `// Vulnerable:
app.get('/api/invoices/:id', authenticate, async (req, res) => {
  const invoice = await Invoice.findById(req.params.id);
  //           ↑ fetches any invoice by ID
  if (!invoice) return res.status(404).send('Not found');
  res.json(invoice);
  // ❌ Never checks if this invoice belongs to req.user!
});`,
			defense: 'Always scope database queries to the authenticated user. Never trust client-provided IDs as an implicit authorization check.',
			defenseCode: `// Safe: scope query to the authenticated user
app.get('/api/invoices/:id', authenticate, async (req, res) => {
  const invoice = await Invoice.findOne({
    _id: req.params.id,
    userId: req.user.id  // ← only returns invoice if user owns it
  });

  if (!invoice) return res.status(404).send('Not found');
  // 404 for both "not found" and "not yours" — don't leak existence
  res.json(invoice);
});`
		},
		{
			name: 'Security Headers',
			icon: '🪖',
			severity: 'medium',
			summary: 'Missing HTTP security headers leave browsers without important protections. A few headers provide significant security wins with minimal effort.',
			attack: 'Without security headers, browsers have no server guidance on security policies — no mixed-content blocking, no MIME-sniffing protection, no referrer control, and no clickjacking protection.',
			attackCode: `// Response without security headers:
HTTP/1.1 200 OK
Content-Type: text/html
// Missing: X-Content-Type-Options → MIME sniffing attacks
// Missing: Strict-Transport-Security → HTTP downgrade
// Missing: Referrer-Policy → URL leakage
// Missing: Permissions-Policy → feature abuse
// Missing: X-Frame-Options → clickjacking`,
			defense: 'Add a baseline set of security headers to every response. Libraries like helmet.js handle this for Express apps.',
			defenseCode: `// Using helmet.js (Node/Express):
import helmet from 'helmet';
app.use(helmet()); // sets sensible defaults for all headers below

// What helmet sets:
Strict-Transport-Security: max-age=15552000; includeSubDomains
// ↑ Forces HTTPS for 180 days — browsers refuse HTTP connections

X-Content-Type-Options: nosniff
// ↑ Prevents MIME-sniffing (e.g., serving .jpg that contains JS)

Referrer-Policy: strict-origin-when-cross-origin
// ↑ Limits URL sent in Referer header to cross-origin requests

Permissions-Policy: camera=(), microphone=(), geolocation=()
// ↑ Disables browser features your site doesn't need

X-Frame-Options: SAMEORIGIN
// ↑ Prevents clickjacking via iframes`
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
		critical: { label: 'Critical', dot: 'bg-red-500', text: 'text-red-400', badge: 'bg-red-500/20 text-red-400' },
		high: { label: 'High', dot: 'bg-accent-orange', text: 'text-accent-orange', badge: 'bg-accent-orange/20 text-accent-orange' },
		medium: { label: 'Medium', dot: 'bg-accent-yellow', text: 'text-accent-yellow', badge: 'bg-accent-yellow/20 text-accent-yellow' }
	};

	let activeCode: Record<number, 'attack' | 'defense'> = {};

	function setCode(i: number, type: 'attack' | 'defense') {
		activeCode = { ...activeCode, [i]: type };
	}
</script>

<div class="space-y-3">
	<!-- Legend -->
	<div class="flex flex-wrap gap-3 mb-2">
		{#each Object.entries(severityConfig) as [key, cfg]}
			<div class="flex items-center gap-2 text-xs">
				<div class="w-2 h-2 rounded-full {cfg.dot}"></div>
				<span class="text-gray-400">{cfg.label}</span>
			</div>
		{/each}
	</div>

	{#each vulns as vuln, i}
		<div
			class="rounded-lg border border-dark-700 overflow-hidden"
			in:fly={{ y: 8, delay: i * 40 }}
		>
			<button
				class="w-full p-4 flex items-center gap-4 hover:bg-dark-800/50 transition-colors text-left"
				on:click={() => toggle(i)}
			>
				<span class="text-xl flex-shrink-0">{vuln.icon}</span>
				<div class="flex-1 min-w-0">
					<div class="flex items-center gap-2 flex-wrap">
						<span class="font-medium text-white text-sm">{vuln.name}</span>
						<span class="text-xs px-2 py-0.5 rounded {severityConfig[vuln.severity].badge}">
							{severityConfig[vuln.severity].label}
						</span>
					</div>
					<p class="text-xs text-gray-500 mt-0.5 line-clamp-1">{vuln.summary}</p>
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
					<p class="text-sm text-gray-400">{vuln.summary}</p>

					<!-- Attack/Defense Toggle -->
					<div class="flex gap-2">
						<button
							on:click={() => setCode(i, 'attack')}
							class="px-3 py-1.5 rounded text-xs font-medium transition-all border
								{(activeCode[i] ?? 'attack') === 'attack'
									? 'bg-red-500/20 text-red-400 border-red-500/30'
									: 'bg-dark-800 text-gray-400 border-dark-700 hover:border-dark-600'}"
						>
							✗ Attack
						</button>
						<button
							on:click={() => setCode(i, 'defense')}
							class="px-3 py-1.5 rounded text-xs font-medium transition-all border
								{activeCode[i] === 'defense'
									? 'bg-accent-green/20 text-accent-green border-accent-green/30'
									: 'bg-dark-800 text-gray-400 border-dark-700 hover:border-dark-600'}"
						>
							✓ Defense
						</button>
					</div>

					{#key (activeCode[i] ?? 'attack')}
						<div in:fly={{ y: 6, duration: 150 }}>
							{#if (activeCode[i] ?? 'attack') === 'attack'}
								<p class="text-xs text-gray-400 mb-2">{vuln.attack}</p>
								<pre class="p-3 rounded bg-dark-900 text-sm text-red-400/80 overflow-x-auto border border-red-500/20"><code>{vuln.attackCode}</code></pre>
							{:else}
								<p class="text-xs text-gray-400 mb-2">{vuln.defense}</p>
								<pre class="p-3 rounded bg-dark-900 text-sm text-accent-green/80 overflow-x-auto border border-accent-green/20"><code>{vuln.defenseCode}</code></pre>
							{/if}
						</div>
					{/key}
				</div>
			{/if}
		</div>
	{/each}
</div>
