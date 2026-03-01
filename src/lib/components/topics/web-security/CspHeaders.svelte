<script lang="ts">
	import { fly, slide } from 'svelte/transition';

	interface Directive {
		name: string;
		controls: string;
		example: string;
		notes: string;
		color: string;
	}

	const directives: Directive[] = [
		{
			name: 'default-src',
			controls: 'Fallback for all resource types not explicitly listed',
			example: "default-src 'self'",
			notes: "Use 'self' as a safe default. Only loads resources from the same origin.",
			color: 'accent-blue'
		},
		{
			name: 'script-src',
			controls: 'JavaScript sources — the most important directive',
			example: "script-src 'self' 'nonce-{random}'",
			notes: "Avoid 'unsafe-inline' (allows any inline script). Use nonces or hashes for inline scripts. Never use 'unsafe-eval'.",
			color: 'red'
		},
		{
			name: 'style-src',
			controls: 'CSS stylesheets and inline styles',
			example: "style-src 'self' https://fonts.googleapis.com",
			notes: "'unsafe-inline' is common for legacy sites but weakens protection. Use nonces for inline styles.",
			color: 'accent-purple'
		},
		{
			name: 'img-src',
			controls: 'Image sources (src, srcset)',
			example: "img-src 'self' data: https://cdn.example.com",
			notes: "data: allows base64-encoded images. * allows all origins — avoid unless needed for user-generated content.",
			color: 'accent-cyan'
		},
		{
			name: 'connect-src',
			controls: 'fetch(), XHR, WebSocket, EventSource targets',
			example: "connect-src 'self' https://api.example.com wss://ws.example.com",
			notes: 'Restricts where your JavaScript can make network requests. Blocks data exfiltration to attacker-controlled servers.',
			color: 'accent-orange'
		},
		{
			name: 'font-src',
			controls: 'Web font sources (@font-face)',
			example: "font-src 'self' https://fonts.gstatic.com",
			notes: 'Often paired with style-src. Google Fonts requires both fonts.googleapis.com (style) and fonts.gstatic.com (font).',
			color: 'accent-green'
		},
		{
			name: 'frame-src',
			controls: 'Sources for <iframe> and <frame>',
			example: "frame-src 'none'",
			notes: "'none' prevents your page from embedding iframes (stops clickjacking of embedded content). Use 'self' if you need same-origin iframes.",
			color: 'accent-yellow'
		},
		{
			name: 'form-action',
			controls: 'Where forms can be submitted (<form action>)',
			example: "form-action 'self'",
			notes: 'Prevents form hijacking attacks where an attacker injects a form with action pointing to their server.',
			color: 'accent-pink'
		},
		{
			name: 'upgrade-insecure-requests',
			controls: 'Upgrades HTTP sub-requests to HTTPS',
			example: 'upgrade-insecure-requests',
			notes: 'Automatically upgrades http:// resource URLs to https://. Useful during HTTP → HTTPS migration. No value needed.',
			color: 'accent-blue'
		},
		{
			name: 'report-uri / report-to',
			controls: 'Where to send CSP violation reports',
			example: "report-uri /csp-violations",
			notes: 'The browser POSTs a JSON report when a resource is blocked. Invaluable for monitoring and tuning your policy.',
			color: 'accent-orange'
		}
	];

	let selectedDirective: Directive | null = null;

	const colorTextMap: Record<string, string> = {
		'accent-blue': 'text-accent-blue',
		'red': 'text-red-400',
		'accent-purple': 'text-accent-purple',
		'accent-cyan': 'text-accent-cyan',
		'accent-orange': 'text-accent-orange',
		'accent-green': 'text-accent-green',
		'accent-yellow': 'text-accent-yellow',
		'accent-pink': 'text-accent-pink'
	};

	const colorBgMap: Record<string, string> = {
		'accent-blue': 'bg-accent-blue/10 border-accent-blue/30',
		'red': 'bg-red-500/10 border-red-500/30',
		'accent-purple': 'bg-accent-purple/10 border-accent-purple/30',
		'accent-cyan': 'bg-accent-cyan/10 border-accent-cyan/30',
		'accent-orange': 'bg-accent-orange/10 border-accent-orange/30',
		'accent-green': 'bg-accent-green/10 border-accent-green/30',
		'accent-yellow': 'bg-accent-yellow/10 border-accent-yellow/30',
		'accent-pink': 'bg-accent-pink/10 border-accent-pink/30'
	};

	const fullPolicyExample = `Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-abc123xyz';
  style-src 'self' https://fonts.googleapis.com;
  img-src 'self' data: https://cdn.example.com;
  connect-src 'self' https://api.example.com;
  font-src 'self' https://fonts.gstatic.com;
  frame-src 'none';
  form-action 'self';
  upgrade-insecure-requests;
  report-uri /csp-violations`;

	const reportExample = `// Browser POSTs this when a resource is blocked:
{
  "csp-report": {
    "document-uri": "https://example.com/page",
    "violated-directive": "script-src 'self'",
    "blocked-uri": "https://evil.com/steal.js",
    "source-file": "https://example.com/page",
    "line-number": 42
  }
}`;
</script>

<div class="space-y-6">
	<!-- Intro -->
	<p class="text-sm text-gray-400">
		<strong class="text-white">Content Security Policy</strong> is an HTTP response header that tells the browser
		which sources are trusted. It's the most powerful defense against XSS — even if an attacker injects a script,
		CSP prevents it from loading or executing. Click a directive to learn more.
	</p>

	<!-- Directive Grid -->
	<div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2">
		{#each directives as d, i}
			<button
				on:click={() => selectedDirective = selectedDirective?.name === d.name ? null : d}
				class="p-3 rounded-lg border text-left transition-all
					{selectedDirective?.name === d.name
						? colorBgMap[d.color]
						: 'border-dark-700 bg-dark-800/50 hover:border-dark-600'}"
				in:fly={{ y: 8, delay: i * 30 }}
			>
				<code class="text-xs font-mono {selectedDirective?.name === d.name ? colorTextMap[d.color] : 'text-gray-300'}">
					{d.name}
				</code>
			</button>
		{/each}
	</div>

	<!-- Selected Directive Details -->
	{#if selectedDirective}
		{@const d = selectedDirective}
		<div class="p-4 rounded-lg border {colorBgMap[d.color]}" transition:slide={{ duration: 200 }}>
			<div class="flex items-start justify-between gap-2 mb-3">
				<code class="font-mono font-bold {colorTextMap[d.color]}">{d.name}</code>
				<button
					on:click={() => selectedDirective = null}
					class="text-gray-500 hover:text-gray-300 text-lg leading-none"
				>×</button>
			</div>
			<p class="text-sm text-gray-300 mb-3">{d.controls}</p>
			<div class="grid grid-cols-1 md:grid-cols-2 gap-3">
				<div>
					<div class="text-xs text-gray-500 uppercase tracking-wide mb-1">Example:</div>
					<pre class="p-3 rounded bg-dark-900 text-sm text-gray-300 overflow-x-auto"><code>{d.example}</code></pre>
				</div>
				<div>
					<div class="text-xs text-gray-500 uppercase tracking-wide mb-1">Notes:</div>
					<p class="text-xs text-gray-400 mt-1">{d.notes}</p>
				</div>
			</div>
		</div>
	{/if}

	<!-- Full Policy Example -->
	<div class="space-y-2">
		<div class="text-xs text-gray-500 uppercase tracking-wide">Production-ready CSP example:</div>
		<pre class="p-4 rounded-lg bg-dark-900 border border-accent-green/20 text-sm text-accent-green/90 overflow-x-auto"><code>{fullPolicyExample}</code></pre>
	</div>

	<!-- Report URI -->
	<div class="space-y-2">
		<div class="text-xs text-gray-500 uppercase tracking-wide">CSP violation report (sent automatically by browser):</div>
		<pre class="p-4 rounded-lg bg-dark-900 border border-dark-700 text-sm text-gray-300 overflow-x-auto"><code>{reportExample}</code></pre>
	</div>

	<!-- Quick Tips -->
	<div class="p-4 rounded-lg bg-dark-800/50 border border-dark-700">
		<div class="text-sm font-medium text-white mb-3">Deployment Tips</div>
		<div class="space-y-2">
			{#each [
				{ tip: 'Start with Content-Security-Policy-Report-Only header to test without blocking anything', icon: '1️⃣' },
				{ tip: 'Review violation reports, fix issues, then switch to enforcement mode', icon: '2️⃣' },
				{ tip: "Avoid 'unsafe-inline' for scripts — use nonces or hashes instead", icon: '⚠️' },
				{ tip: "Use Nonce-based CSP: server generates a random nonce per request, adds it to script tags and the CSP header", icon: '🔑' },
				{ tip: 'Test with Google CSP Evaluator or securityheaders.com', icon: '🔍' }
			] as item}
				<div class="flex items-start gap-2 text-sm text-gray-400">
					<span>{item.icon}</span>
					<span>{item.tip}</span>
				</div>
			{/each}
		</div>
	</div>
</div>
