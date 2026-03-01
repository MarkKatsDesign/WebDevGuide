<script lang="ts">
	import { fly } from 'svelte/transition';

	let activeTab: 'sessions' | 'jwt' | 'oauth' = 'sessions';

	interface ComparisonRow {
		aspect: string;
		sessions: { value: string; good: boolean | null };
		jwt: { value: string; good: boolean | null };
		oauth: { value: string; good: boolean | null };
	}

	const rows: ComparisonRow[] = [
		{
			aspect: 'State',
			sessions: { value: 'Stateful — server stores session', good: null },
			jwt: { value: 'Stateless — server stores nothing', good: null },
			oauth: { value: 'Stateless tokens, stateful consent', good: null }
		},
		{
			aspect: 'Scalability',
			sessions: { value: 'Needs shared session store (Redis)', good: false },
			jwt: { value: 'Scales easily — no DB lookup per request', good: true },
			oauth: { value: 'Scales well with token introspection', good: true }
		},
		{
			aspect: 'Token Revocation',
			sessions: { value: 'Instant — delete session from store', good: true },
			jwt: { value: 'Hard — must wait for expiry or use denylist', good: false },
			oauth: { value: 'Yes — revoke refresh token at auth server', good: true }
		},
		{
			aspect: 'Security (XSS)',
			sessions: { value: 'HttpOnly cookie protects session ID', good: true },
			jwt: { value: 'Risky if stored in localStorage', good: false },
			oauth: { value: 'Access token exposure risk on client', good: null }
		},
		{
			aspect: 'Security (CSRF)',
			sessions: { value: 'Vulnerable without SameSite/CSRF token', good: false },
			jwt: { value: 'Safe if stored in Authorization header', good: true },
			oauth: { value: 'State parameter prevents CSRF', good: true }
		},
		{
			aspect: 'Cross-Domain / SSO',
			sessions: { value: 'Difficult — cookies are same-origin', good: false },
			jwt: { value: 'Works across domains via Authorization header', good: true },
			oauth: { value: 'Designed for this — powers SSO', good: true }
		},
		{
			aspect: 'Third-Party Auth',
			sessions: { value: 'Not designed for it', good: false },
			jwt: { value: 'Can be used but not standard', good: null },
			oauth: { value: 'Primary use case — "Login with Google"', good: true }
		},
		{
			aspect: 'Complexity',
			sessions: { value: 'Simple to implement', good: true },
			jwt: { value: 'Moderate — key management matters', good: null },
			oauth: { value: 'Complex — multiple parties and flows', good: false }
		}
	];

	const tabs = [
		{ id: 'sessions' as const, label: 'Sessions', color: 'accent-blue' },
		{ id: 'jwt' as const, label: 'JWT', color: 'accent-purple' },
		{ id: 'oauth' as const, label: 'OAuth 2.0', color: 'accent-orange' }
	];

	const tabColors: Record<string, string> = {
		'accent-blue': 'bg-accent-blue/20 text-accent-blue border-accent-blue/30',
		'accent-purple': 'bg-accent-purple/20 text-accent-purple border-accent-purple/30',
		'accent-orange': 'bg-accent-orange/20 text-accent-orange border-accent-orange/30'
	};

	const tabInactive = 'bg-dark-800/50 text-gray-400 border-dark-700 hover:border-dark-600';
</script>

<div class="space-y-6">
	<!-- Tab Switcher -->
	<div class="flex gap-2 flex-wrap">
		{#each tabs as tab}
			<button
				class="px-4 py-2 rounded-lg text-sm font-medium transition-all border
					{activeTab === tab.id ? tabColors[tab.color] : tabInactive}"
				on:click={() => activeTab = tab.id}
			>
				{tab.label}
			</button>
		{/each}
	</div>

	<!-- Use Case Summary -->
	{#key activeTab}
		<div in:fly={{ y: 10, duration: 200 }}>
			{#if activeTab === 'sessions'}
				<div class="p-4 rounded-lg bg-accent-blue/5 border border-accent-blue/20">
					<div class="font-medium text-accent-blue mb-1">Sessions & Cookies</div>
					<p class="text-sm text-gray-400">Best for traditional web apps where all requests go to the same server or server cluster. Simple, battle-tested, instant logout. Requires a shared session store for multi-server setups.</p>
					<div class="mt-2 text-xs text-gray-500">Used by: Django, Rails, Express, PHP applications</div>
				</div>
			{:else if activeTab === 'jwt'}
				<div class="p-4 rounded-lg bg-accent-purple/5 border border-accent-purple/20">
					<div class="font-medium text-accent-purple mb-1">JSON Web Tokens (JWT)</div>
					<p class="text-sm text-gray-400">Best for microservices, APIs consumed by mobile/SPA clients, and distributed systems. Self-contained tokens eliminate DB lookups. The tradeoff is complexity around revocation.</p>
					<div class="mt-2 text-xs text-gray-500">Used by: REST APIs, mobile backends, microservice auth</div>
				</div>
			{:else}
				<div class="p-4 rounded-lg bg-accent-orange/5 border border-accent-orange/20">
					<div class="font-medium text-accent-orange mb-1">OAuth 2.0 / OpenID Connect</div>
					<p class="text-sm text-gray-400">Best when users need to grant your app access to a third-party service, or for Single Sign-On across multiple apps. OpenID Connect (OIDC) adds identity on top of OAuth for authentication.</p>
					<div class="mt-2 text-xs text-gray-500">Used by: "Login with Google/GitHub", enterprise SSO, API authorization</div>
				</div>
			{/if}
		</div>
	{/key}

	<!-- Comparison Table -->
	<div class="space-y-2">
		{#each rows as row, i}
			<div
				class="p-4 rounded-lg border border-dark-700 bg-dark-800/30"
				in:fly={{ y: 8, delay: i * 30 }}
			>
				<div class="text-sm font-medium text-white mb-3">{row.aspect}</div>
				<div class="grid grid-cols-1 md:grid-cols-3 gap-3">
					{#each [
						{ key: 'sessions', data: row.sessions, color: 'accent-blue' },
						{ key: 'jwt', data: row.jwt, color: 'accent-purple' },
						{ key: 'oauth', data: row.oauth, color: 'accent-orange' }
					] as col}
						<div class="p-3 rounded bg-dark-900/50 border
							{activeTab === col.key ? 'border-' + col.color + '/40' : 'border-dark-700'}">
							<div class="flex items-center gap-1.5 mb-1">
								<span class="text-xs font-mono text-{col.color}">
									{col.key === 'sessions' ? 'Sessions' : col.key === 'jwt' ? 'JWT' : 'OAuth'}
								</span>
								{#if col.data.good === true}
									<span class="text-accent-green text-xs">✓</span>
								{:else if col.data.good === false}
									<span class="text-red-400 text-xs">✗</span>
								{/if}
							</div>
							<p class="text-xs text-gray-400">{col.data.value}</p>
						</div>
					{/each}
				</div>
			</div>
		{/each}
	</div>

	<!-- Recommendation -->
	<div class="p-4 rounded-lg bg-dark-800/50 border border-dark-700">
		<div class="flex items-start gap-3">
			<div class="text-xl">💡</div>
			<div>
				<h4 class="text-sm font-medium text-white">Choosing the Right Approach</h4>
				<ul class="text-sm text-gray-400 mt-2 space-y-1">
					<li>• <strong class="text-accent-blue">Sessions</strong> — Traditional server-rendered apps, simple setups, need instant revocation</li>
					<li>• <strong class="text-accent-purple">JWT</strong> — APIs, microservices, mobile backends, cross-domain auth</li>
					<li>• <strong class="text-accent-orange">OAuth 2.0 + OIDC</strong> — Third-party login, enterprise SSO, delegated access</li>
					<li>• <strong class="text-gray-300">Many apps combine</strong> — e.g., OAuth login that issues a session cookie</li>
				</ul>
			</div>
		</div>
	</div>
</div>
