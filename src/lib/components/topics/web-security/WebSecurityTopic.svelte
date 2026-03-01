<script lang="ts">
	import { Section, KeyTerm, DiagramContainer } from '$lib/components/ui';
	import CorsExplainer from './CorsExplainer.svelte';
	import XssAttack from './XssAttack.svelte';
	import CsrfAttack from './CsrfAttack.svelte';
	import CspHeaders from './CspHeaders.svelte';
	import OtherVulnerabilities from './OtherVulnerabilities.svelte';

	const keyTerms = [
		{
			term: 'Same-Origin Policy (SOP)',
			definition: 'A browser security model that blocks scripts on one origin (protocol + host + port) from reading resources on a different origin. It\'s the foundation all browser security builds upon. CORS is the controlled mechanism to selectively relax it.',
			color: 'blue' as const
		},
		{
			term: 'CORS (Cross-Origin Resource Sharing)',
			definition: 'An HTTP header-based mechanism that allows servers to declare which origins are permitted to access their resources. Simple requests are sent directly; non-simple requests trigger a preflight OPTIONS check first.',
			color: 'cyan' as const
		},
		{
			term: 'XSS (Cross-Site Scripting)',
			definition: 'An injection attack where malicious scripts are injected into trusted web pages. Three variants: Reflected (server echoes input back), Stored (payload saved to DB and served to all users), DOM-Based (payload never hits the server — injected via client-side JavaScript).',
			color: 'orange' as const
		},
		{
			term: 'CSRF (Cross-Site Request Forgery)',
			definition: 'An attack that tricks a user\'s browser into making unwanted state-changing requests to a site where they\'re authenticated. The browser automatically attaches cookies, making the forged request look legitimate. Defenses: SameSite cookies, CSRF tokens, Origin header checks.',
			color: 'purple' as const
		},
		{
			term: 'Content Security Policy (CSP)',
			definition: 'An HTTP response header that instructs the browser which content sources are trusted. Acts as a powerful second line of defense against XSS — even injected scripts can\'t load or execute if blocked by CSP. Key: start with report-only mode, then enforce.',
			color: 'green' as const
		},
		{
			term: 'SQL Injection',
			definition: 'An attack where malicious SQL code is inserted into a query via user input. Can bypass authentication, exfiltrate data, or destroy tables. Prevention: always use parameterized queries / prepared statements — never concatenate user input into SQL.',
			color: 'yellow' as const
		},
		{
			term: 'Clickjacking',
			definition: 'An attack that embeds a target site in a transparent iframe, overlaid on a decoy page. Users click visible elements on the decoy but interact with the hidden target. Defense: X-Frame-Options: DENY or CSP frame-ancestors \'none\'.',
			color: 'orange' as const
		},
		{
			term: 'IDOR (Insecure Direct Object Reference)',
			definition: 'A broken access control vulnerability where an API exposes internal object IDs in URLs without verifying the requester owns that object. Prevention: always scope DB queries to the authenticated user — never trust client-provided IDs as authorization.',
			color: 'pink' as const
		},
		{
			term: 'HSTS (HTTP Strict Transport Security)',
			definition: 'A response header that tells browsers to only connect via HTTPS for a specified duration. Prevents SSL stripping and HTTP downgrade attacks. Syntax: Strict-Transport-Security: max-age=31536000; includeSubDomains.',
			color: 'cyan' as const
		},
		{
			term: 'Nonce (CSP)',
			definition: 'A random, single-use value generated per HTTP request, embedded in both the CSP header and allowed inline script/style tags. Only scripts with the matching nonce attribute are allowed to execute — effectively making inline script injection harmless.',
			color: 'blue' as const
		}
	];
</script>

<div class="space-y-12">
	<!-- Overview -->
	<Section title="Web Security Fundamentals" subtitle="Understanding, preventing, and defending against the most common web attacks">
		<div class="prose prose-invert max-w-none">
			<p class="text-gray-300 leading-relaxed">
				Web security is about protecting users and data from attackers who try to exploit vulnerabilities in web applications.
				Most attacks fall into a few categories: <strong class="text-accent-orange">injecting code</strong> (XSS, SQL injection),
				<strong class="text-accent-purple">forging requests</strong> (CSRF), <strong class="text-accent-blue">bypassing origin restrictions</strong> (CORS misconfiguration),
				and <strong class="text-accent-green">abusing broken access controls</strong> (IDOR, open redirect).
			</p>
			<p class="text-gray-400 mt-4">
				Understanding these attacks from the attacker's perspective is the most effective way to build robust defenses.
				The OWASP Top 10 is the industry-standard reference for the most critical web application security risks.
			</p>
		</div>

		<!-- Threat overview cards -->
		<div class="grid grid-cols-2 sm:grid-cols-4 gap-3 mt-6">
			{#each [
				{ icon: '🌐', name: 'CORS', desc: 'Cross-origin access control', color: 'border-accent-blue/30 bg-accent-blue/5', textColor: 'text-accent-blue' },
				{ icon: '💉', name: 'XSS', desc: 'Script injection attacks', color: 'border-accent-orange/30 bg-accent-orange/5', textColor: 'text-accent-orange' },
				{ icon: '🎭', name: 'CSRF', desc: 'Forged cross-site requests', color: 'border-accent-purple/30 bg-accent-purple/5', textColor: 'text-accent-purple' },
				{ icon: '🛡️', name: 'CSP', desc: 'Content source policies', color: 'border-accent-green/30 bg-accent-green/5', textColor: 'text-accent-green' }
			] as card}
				<div class="p-3 rounded-lg border {card.color} text-center">
					<div class="text-2xl mb-1">{card.icon}</div>
					<div class="font-medium text-sm {card.textColor}">{card.name}</div>
					<div class="text-xs text-gray-500 mt-0.5">{card.desc}</div>
				</div>
			{/each}
		</div>
	</Section>

	<!-- CORS -->
	<Section title="CORS — Cross-Origin Resource Sharing" subtitle="How browsers enforce and relax the Same-Origin Policy">
		<DiagramContainer
			title="Same-Origin Policy & CORS"
			description="Explore how origins are compared, simple requests, and the preflight mechanism"
		>
			<CorsExplainer />
		</DiagramContainer>
	</Section>

	<!-- XSS -->
	<Section title="XSS — Cross-Site Scripting" subtitle="Injecting malicious scripts into trusted pages">
		<DiagramContainer
			title="XSS Attack Types & Defenses"
			description="Step through Reflected, Stored, and DOM-Based XSS — see the attack and the fix"
		>
			<XssAttack />
		</DiagramContainer>
	</Section>

	<!-- CSRF -->
	<Section title="CSRF — Cross-Site Request Forgery" subtitle="Tricking browsers into making unwanted authenticated requests">
		<DiagramContainer
			title="CSRF Attack Flow"
			description="Follow the attack from login to forged request, then explore each defense"
		>
			<CsrfAttack />
		</DiagramContainer>
	</Section>

	<!-- CSP -->
	<Section title="Content Security Policy" subtitle="Telling the browser which sources to trust">
		<DiagramContainer
			title="CSP Directives"
			description="Click each directive to learn what it controls and how to configure it"
		>
			<CspHeaders />
		</DiagramContainer>
	</Section>

	<!-- Other Vulnerabilities -->
	<Section title="Other Common Vulnerabilities" subtitle="SQL injection, clickjacking, IDOR, security headers, and more">
		<OtherVulnerabilities />
	</Section>

	<!-- Key Terms -->
	<Section title="Key Terms to Remember" subtitle="Master these terms for technical interviews">
		<div class="grid grid-cols-1 md:grid-cols-2 gap-3">
			{#each keyTerms as { term, definition, color }}
				<KeyTerm {term} {definition} {color} />
			{/each}
		</div>
	</Section>
</div>
