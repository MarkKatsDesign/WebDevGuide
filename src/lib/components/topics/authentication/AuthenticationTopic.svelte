<script lang="ts">
	import { Section, KeyTerm, DiagramContainer } from '$lib/components/ui';
	import SessionAuth from './SessionAuth.svelte';
	import JwtAuth from './JwtAuth.svelte';
	import OAuthFlow from './OAuthFlow.svelte';
	import AuthComparison from './AuthComparison.svelte';
	import SecurityBestPractices from './SecurityBestPractices.svelte';

	const keyTerms = [
		{
			term: 'Authentication vs Authorization',
			definition: 'Authentication (AuthN) answers "Who are you?" — verifying identity via credentials. Authorization (AuthZ) answers "What can you do?" — checking permissions. Authentication must happen before authorization.',
			color: 'purple' as const
		},
		{
			term: 'Session',
			definition: 'A server-side record that links a random session ID to user data. The ID is stored in a cookie; the actual user data lives on the server. Sessions are stateful — the server must store them.',
			color: 'blue' as const
		},
		{
			term: 'JWT (JSON Web Token)',
			definition: 'A self-contained, signed token encoding user claims in three Base64Url-encoded parts: header.payload.signature. The server can verify the token\'s authenticity with a secret key without any database lookup — making it stateless.',
			color: 'purple' as const
		},
		{
			term: 'OAuth 2.0',
			definition: 'An authorization framework that lets users grant a third-party application limited access to a service without exposing their credentials. It defines roles (Resource Owner, Client, Authorization Server, Resource Server) and several grant flows.',
			color: 'orange' as const
		},
		{
			term: 'OpenID Connect (OIDC)',
			definition: 'An identity layer built on top of OAuth 2.0. While OAuth 2.0 only handles authorization, OIDC adds authentication by issuing an ID Token (a signed JWT) that proves who the user is. Powers "Login with Google/GitHub".',
			color: 'cyan' as const
		},
		{
			term: 'Access Token',
			definition: 'A short-lived credential (typically 15min–1h) used to access protected resources. Sent in the Authorization: Bearer header. Should be kept short-lived because it cannot easily be revoked.',
			color: 'green' as const
		},
		{
			term: 'Refresh Token',
			definition: 'A long-lived credential (days/weeks) used to obtain a new access token when the current one expires — without requiring the user to log in again. Must be stored securely (httpOnly cookie or server-side store).',
			color: 'blue' as const
		},
		{
			term: 'PKCE (Proof Key for Code Exchange)',
			definition: 'An extension to the OAuth Authorization Code flow for public clients (SPAs, mobile apps) that don\'t have a client secret. Uses a cryptographic code_verifier/code_challenge pair to prevent authorization code interception.',
			color: 'cyan' as const
		},
		{
			term: 'HttpOnly Cookie',
			definition: 'A cookie flag that prevents JavaScript from accessing the cookie via document.cookie. This is the primary defense against XSS attacks stealing session tokens — the script runs but cannot read the cookie.',
			color: 'orange' as const
		},
		{
			term: 'CSRF (Cross-Site Request Forgery)',
			definition: 'An attack that tricks a user\'s browser into making unwanted requests to a site where they\'re authenticated. Defenses: SameSite cookie flag, CSRF tokens, checking Origin/Referer headers.',
			color: 'yellow' as const
		}
	];
</script>

<div class="space-y-12">
	<!-- Overview -->
	<Section title="Authentication on the Web" subtitle="Proving identity and maintaining state across stateless HTTP">
		<div class="prose prose-invert max-w-none">
			<p class="text-gray-300 leading-relaxed">
				<strong class="text-accent-purple">Authentication</strong> is the process of verifying who a user is.
				HTTP is inherently <strong class="text-accent-cyan">stateless</strong> — each request is independent,
				with no memory of previous interactions. Authentication systems solve this by issuing a credential after
				login that the client presents on every subsequent request.
			</p>
			<p class="text-gray-400 mt-4">
				The three dominant approaches are <strong class="text-accent-blue">session cookies</strong>
				(server stores state), <strong class="text-accent-purple">JWTs</strong>
				(token carries state cryptographically), and <strong class="text-accent-orange">OAuth 2.0</strong>
				(delegate authentication to a trusted third party).
			</p>
		</div>

		<!-- Quick reference cards -->
		<div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mt-6">
			{#each [
				{
					icon: '🍪',
					title: 'Sessions',
					color: 'border-accent-blue/30 bg-accent-blue/5',
					titleColor: 'text-accent-blue',
					points: ['Server stores session', 'Cookie holds ID', 'Instant revocation', 'Same-origin apps']
				},
				{
					icon: '🎫',
					title: 'JWT',
					color: 'border-accent-purple/30 bg-accent-purple/5',
					titleColor: 'text-accent-purple',
					points: ['Stateless token', 'Self-contained', 'No DB lookup', 'APIs & microservices']
				},
				{
					icon: '🔑',
					title: 'OAuth 2.0',
					color: 'border-accent-orange/30 bg-accent-orange/5',
					titleColor: 'text-accent-orange',
					points: ['Delegated access', 'Third-party login', 'Authorization flows', 'SSO & enterprise']
				}
			] as card}
				<div class="p-4 rounded-lg border {card.color}">
					<div class="text-2xl mb-2">{card.icon}</div>
					<div class="font-medium {card.titleColor} mb-2">{card.title}</div>
					<ul class="space-y-1">
						{#each card.points as point}
							<li class="text-xs text-gray-400">• {point}</li>
						{/each}
					</ul>
				</div>
			{/each}
		</div>
	</Section>

	<!-- Sessions -->
	<Section title="Session-Based Authentication" subtitle="The classic, stateful approach using cookies">
		<DiagramContainer
			title="Session Auth Flow"
			description="Watch how a login creates a session and subsequent requests are authenticated"
		>
			<SessionAuth />
		</DiagramContainer>
	</Section>

	<!-- JWT -->
	<Section title="JWT Authentication" subtitle="Stateless tokens that carry signed user claims">
		<DiagramContainer
			title="JWT Structure & Flow"
			description="Click each part of the token to decode it, then step through the auth flow"
		>
			<JwtAuth />
		</DiagramContainer>
	</Section>

	<!-- OAuth 2.0 -->
	<Section title="OAuth 2.0 & OpenID Connect" subtitle="Delegated authorization — 'Login with Google' explained">
		<DiagramContainer
			title="OAuth 2.0 Authorization Code Flow"
			description="Step through the full OAuth flow with four actors: User, Client, Auth Server, and Resource Server"
		>
			<OAuthFlow />
		</DiagramContainer>
	</Section>

	<!-- Comparison -->
	<Section title="Sessions vs JWT vs OAuth" subtitle="Understanding when to use each approach">
		<AuthComparison />
	</Section>

	<!-- Security Best Practices -->
	<Section title="Security Best Practices" subtitle="Common vulnerabilities and how to prevent them">
		<SecurityBestPractices />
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
