<script lang="ts">
	import { fly, slide } from 'svelte/transition';

	type Tab = 'sop' | 'simple' | 'preflight';
	let activeTab: Tab = 'sop';

	const simpleRequest = `GET /api/data HTTP/1.1\nOrigin: https://myapp.com\nAccept: application/json`;
	const simpleResponse = `HTTP/1.1 200 OK\nAccess-Control-Allow-Origin: https://myapp.com\nContent-Type: application/json\n\n{ "data": "..." }`;

	const origins = [
		{ url: 'https://example.com/page', origin: 'https://example.com', same: true, note: '' },
		{ url: 'https://example.com/other', origin: 'https://example.com', same: true, note: 'Same protocol, host, port' },
		{ url: 'http://example.com/page', origin: 'http://example.com', same: false, note: 'Different protocol (http vs https)' },
		{ url: 'https://api.example.com/page', origin: 'https://api.example.com', same: false, note: 'Different subdomain' },
		{ url: 'https://other.com/page', origin: 'https://other.com', same: false, note: 'Different host' },
		{ url: 'https://example.com:8080/page', origin: 'https://example.com:8080', same: false, note: 'Different port' }
	];

	let preflightStep = 0;
	const preflightSteps = [
		{
			label: 'Preflight OPTIONS',
			color: 'orange',
			from: 'Browser → Server',
			code: `OPTIONS /api/data HTTP/1.1
Origin: https://myapp.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type, Authorization`
		},
		{
			label: 'Preflight Response',
			color: 'green',
			from: 'Server → Browser',
			code: `HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://myapp.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400`
		},
		{
			label: 'Actual Request',
			color: 'blue',
			from: 'Browser → Server',
			code: `POST /api/data HTTP/1.1
Origin: https://myapp.com
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{ "key": "value" }`
		},
		{
			label: 'Actual Response',
			color: 'cyan',
			from: 'Server → Browser',
			code: `HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://myapp.com
Content-Type: application/json

{ "result": "success" }`
		}
	];

	const colorMap: Record<string, string> = {
		orange: 'border-accent-orange/40 bg-accent-orange/10 text-accent-orange',
		green: 'border-accent-green/40 bg-accent-green/10 text-accent-green',
		blue: 'border-accent-blue/40 bg-accent-blue/10 text-accent-blue',
		cyan: 'border-accent-cyan/40 bg-accent-cyan/10 text-accent-cyan'
	};

	const borderMap: Record<string, string> = {
		orange: 'border-accent-orange/40 bg-accent-orange/5',
		green: 'border-accent-green/40 bg-accent-green/5',
		blue: 'border-accent-blue/40 bg-accent-blue/5',
		cyan: 'border-accent-cyan/40 bg-accent-cyan/5'
	};

	const tabs: { id: Tab; label: string }[] = [
		{ id: 'sop', label: 'Same-Origin Policy' },
		{ id: 'simple', label: 'Simple Request' },
		{ id: 'preflight', label: 'Preflight Request' }
	];
</script>

<div class="space-y-6">
	<!-- Tab switcher -->
	<div class="flex gap-2 flex-wrap">
		{#each tabs as tab}
			<button
				class="px-4 py-2 rounded-lg text-sm font-medium transition-all border
					{activeTab === tab.id
						? 'bg-accent-orange/20 text-accent-orange border-accent-orange/30'
						: 'bg-dark-800/50 text-gray-400 border-dark-700 hover:border-dark-600'}"
				on:click={() => activeTab = tab.id}
			>
				{tab.label}
			</button>
		{/each}
	</div>

	{#key activeTab}
		<div in:fly={{ y: 10, duration: 200 }}>

			<!-- Same-Origin Policy -->
			{#if activeTab === 'sop'}
				<div class="space-y-4">
					<p class="text-sm text-gray-400">
						The <strong class="text-white">Same-Origin Policy</strong> blocks scripts on one origin from reading resources on another.
						An origin is defined by three parts: <strong class="text-accent-orange">protocol</strong> + <strong class="text-accent-blue">host</strong> + <strong class="text-accent-green">port</strong>.
					</p>

					<div class="p-3 rounded-lg bg-dark-900 border border-dark-700 font-mono text-sm">
						<span class="text-accent-orange">https</span><span class="text-gray-500">://</span><span class="text-accent-blue">example.com</span><span class="text-gray-500">:</span><span class="text-accent-green">443</span><span class="text-gray-500">/page</span>
					</div>

					<div class="text-xs text-gray-500 uppercase tracking-wide mb-2">Origin comparisons vs <code class="text-accent-orange">https://example.com</code>:</div>
					<div class="space-y-2">
						{#each origins as o, i}
							<div
								class="flex items-center gap-3 p-3 rounded-lg border {o.same ? 'border-accent-green/20 bg-accent-green/5' : 'border-red-500/20 bg-red-500/5'}"
								in:fly={{ y: 8, delay: i * 40 }}
							>
								<span class="text-base">{o.same ? '✅' : '❌'}</span>
								<code class="text-xs text-gray-300 flex-1">{o.url}</code>
								{#if o.note}
									<span class="text-xs text-gray-500 hidden md:block">{o.note}</span>
								{/if}
							</div>
						{/each}
					</div>

					<div class="p-4 rounded-lg bg-dark-800/50 border border-dark-700">
						<div class="flex items-start gap-3">
							<div class="text-xl">💡</div>
							<p class="text-sm text-gray-400">
								CORS (Cross-Origin Resource Sharing) is the controlled mechanism to <strong class="text-white">relax</strong> the Same-Origin Policy.
								The server explicitly lists which origins it trusts via <code class="text-accent-orange">Access-Control-Allow-Origin</code> headers.
							</p>
						</div>
					</div>
				</div>

			<!-- Simple Request -->
			{:else if activeTab === 'simple'}
				<div class="space-y-4">
					<p class="text-sm text-gray-400">
						A <strong class="text-white">simple request</strong> (GET, POST with certain content types) does not trigger a preflight.
						The browser sends the request and checks the response headers to decide whether to expose the result.
					</p>

					<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
						<div>
							<div class="text-xs text-gray-500 uppercase tracking-wide mb-2">Browser sends:</div>
							<pre class="p-4 rounded-lg bg-dark-900 border border-dark-700 text-sm text-gray-300 overflow-x-auto"><code>{simpleRequest}</code></pre>
						</div>
						<div>
							<div class="text-xs text-gray-500 uppercase tracking-wide mb-2">Server responds:</div>
							<pre class="p-4 rounded-lg bg-dark-900 border border-dark-700 text-sm text-gray-300 overflow-x-auto"><code>{simpleResponse}</code></pre>
						</div>
					</div>

					<div class="space-y-2">
						<div class="text-xs text-gray-500 uppercase tracking-wide">Key CORS response headers:</div>
						{#each [
							{ header: 'Access-Control-Allow-Origin', value: 'https://myapp.com', desc: 'Which origin(s) can read the response. Use * for public APIs (no cookies).' },
							{ header: 'Access-Control-Allow-Credentials', value: 'true', desc: 'Whether cookies/auth headers can be included. Requires explicit origin (not *).' },
							{ header: 'Access-Control-Expose-Headers', value: 'X-Request-Id', desc: 'Which response headers are readable by the browser (beyond safe defaults).' }
						] as h}
							<div class="p-3 rounded-lg bg-dark-800/50 border border-dark-700">
								<code class="text-xs text-accent-orange">{h.header}: {h.value}</code>
								<p class="text-xs text-gray-500 mt-1">{h.desc}</p>
							</div>
						{/each}
					</div>
				</div>

			<!-- Preflight -->
			{:else}
				<div class="space-y-4">
					<p class="text-sm text-gray-400">
						A <strong class="text-white">preflight request</strong> is an automatic <code class="text-accent-orange">OPTIONS</code> check sent before "non-simple" requests
						(e.g., PUT/DELETE, custom headers, <code>application/json</code> body). The server must approve before the actual request is sent.
					</p>

					<!-- Step Dots -->
					<div class="flex gap-2">
						{#each preflightSteps as s, i}
							<button
								on:click={() => preflightStep = i}
								class="flex-1 py-1.5 rounded text-xs font-medium transition-all border
									{preflightStep === i ? colorMap[s.color] : 'bg-dark-800 text-gray-500 border-dark-700 hover:border-dark-600'}"
							>
								{s.label}
							</button>
						{/each}
					</div>

					{#key preflightStep}
						<div in:fly={{ y: 8, duration: 200 }}>
							<div class="flex items-center gap-3 mb-3">
								<span class="text-xs px-2 py-0.5 rounded border {colorMap[preflightSteps[preflightStep].color]}">
									{preflightSteps[preflightStep].from}
								</span>
							</div>
							<pre class="p-4 rounded-lg border text-sm text-gray-300 overflow-x-auto {borderMap[preflightSteps[preflightStep].color]}"><code>{preflightSteps[preflightStep].code}</code></pre>
						</div>
					{/key}

					<div class="p-4 rounded-lg bg-dark-800/50 border border-dark-700">
						<div class="text-sm font-medium text-white mb-2">When is a preflight triggered?</div>
						<div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs text-gray-400">
							<div>• Methods other than GET, HEAD, or POST</div>
							<div>• POST with <code class="text-accent-orange">application/json</code> body</div>
							<div>• Custom headers (e.g. <code class="text-accent-orange">Authorization</code>)</div>
							<div>• <code class="text-accent-orange">Access-Control-Max-Age</code> caches the result</div>
						</div>
					</div>
				</div>
			{/if}
		</div>
	{/key}
</div>
