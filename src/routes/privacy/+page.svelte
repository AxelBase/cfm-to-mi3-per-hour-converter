<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | CFM to mi³/h Air Flow Converter</title>
	<meta name="description" content="Our Privacy Policy explains how the CFM to mi³/h Converter protects your privacy with a strict no-data-collection approach." />
	<meta property="og:title" content="Privacy Policy | CFM to mi³/h Air Flow Converter" />
	<meta property="og:description" content="Our Privacy Policy explains how the CFM to mi³/h Converter protects your privacy with a strict no-data-collection approach." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Privacy Policy</p>
	</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: April 09, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>CFM to mi³/h Air Flow Converter</strong>, a simple, client-side web utility. This Privacy Policy explains our practices regarding any information related to your use of the tool. We are strongly committed to protecting user privacy and operate on a strict <strong>privacy-first principle</strong>.</p>

		<p>Because this converter runs entirely in your web browser, <strong>we do not collect, store, transmit, or process any personal data or user input</strong>. All calculations and conversions happen locally on your device.</p>

		<h2>2. Information We Do Not Collect</h2>
		<p>We do not collect any of the following:</p>
		<ul>
			<li><strong>Personal Identifiable Information (PII)</strong> — names, email addresses, or any contact details.</li>
			<li><strong>Usage or Technical Data</strong> — IP addresses, browser type, device information, or location data.</li>
			<li><strong>Input Data</strong> — Any CFM or mi³/h values you enter are processed only in your browser and are never sent to our servers or any third party.</li>
			<li><strong>Analytics or Tracking Data</strong> — We do not use cookies, Google Analytics, tracking pixels, or any monitoring tools.</li>
		</ul>
		<p>Your data remains completely under your control at all times.</p>

		<h2>3. How the Tool Works</h2>
		<p>All conversion calculations between <strong>Cubic Feet per Minute (CFM)</strong> and <strong>cubic miles per hour (mi³/h)</strong> are performed locally using JavaScript. The tool updates both fields in real time as you type, with results formatted to five decimal places. No information ever leaves your device.</p>

		<p>Features such as the copy buttons and reset function also operate entirely client-side. The page may use temporary browser memory during your session, but this data is cleared when you close or refresh the page.</p>

		<h2>4. Third-Party Services</h2>
		<p>The tool uses Bootstrap via CDN for styling only. These external resources do not track users or collect any data from this converter. No advertising networks, analytics providers, or external APIs are integrated.</p>

		<h2>5. Cookies and Tracking Technologies</h2>
		<p>This website <strong>does not use cookies</strong> or any form of tracking technology. The entire experience is stateless and privacy-friendly.</p>

		<h2>6. Data Security</h2>
		<p>Since we do not collect or store any data, there is no risk of data breaches from our side. We recommend that you follow general best practices such as using updated browsers and avoiding sharing sensitive calculations publicly.</p>

		<h2>7. Children’s Privacy</h2>
		<p>The converter is intended for general use and is not directed at children under the age of 13. We do not knowingly collect information from children.</p>

		<h2>8. Changes to This Privacy Policy</h2>
		<p>We may update this Privacy Policy occasionally. Any changes will be posted on this page with a new effective date. Continued use of the tool after changes constitutes acceptance of the updated policy.</p>

		<h2>9. Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, please feel free to reach out via the contact information provided on the main website.</p>

		<p class="italic-note">By using the CFM to mi³/h Air Flow Converter, you acknowledge and agree to this Privacy Policy. Your privacy and data security remain our top priority.</p>
	</article>
</div>

<style>
	.post-layout {
		max-width: 800px;
		margin: 0 auto;
		padding-top: 3rem;
		padding-bottom: 5rem;
	}

	.breadcrumbs {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		margin-bottom: 2.5rem;
		font-size: 0.95rem;
		color: #666;
		font-weight: 500;
	}

	.breadcrumbs a {
		color: var(--brand-green);
		text-decoration: none;
		padding: 6px 14px;
		background: rgba(40, 167, 69, 0.08);
		border-radius: 9999px;
		transition: all 0.25s ease;
	}

	.breadcrumbs a:hover {
		background: var(--brand-green);
		color: white;
		transform: translateY(-1px);
	}

	.breadcrumbs span {
		color: #999;
		font-weight: 400;
		margin: 0 4px;
	}

	.breadcrumbs p {
		margin: 0;
		color: #444;
		font-weight: 600;
	}

	.prose {
		line-height: 1.8;
		background: white;
		padding: 2.5rem;
		border-radius: 20px;
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.06);
	}

	.prose .post-meta {
		color: #777;
		font-size: 0.95rem;
		margin-bottom: 2.5rem;
		border-bottom: 1px solid #eee;
		padding-bottom: 1.25rem;
	}

	.prose h1, .prose h2 {
		color: var(--brand-green);
		font-weight: 700;
	}

	.prose h1 {
		font-size: 2.75rem;
		margin-bottom: 0.75rem;
		line-height: 1.2;
	}

	.prose h2 {
		margin-top: 3rem;
		margin-bottom: 1.5rem;
		padding-bottom: 0.5rem;
		position: relative;
	}

	.prose h2::after {
		content: '';
		position: absolute;
		bottom: 0;
		left: 0;
		width: 65px;
		height: 4px;
		background: var(--brand-green);
		border-radius: 10px;
	}

	.prose p {
		color: #444;
		margin-bottom: 1.5rem;
		font-size: 1.08rem;
	}

	.prose .italic-note {
		font-style: italic;
		color: var(--brand-green);
		text-align: center;
		margin-top: 4rem;
		padding: 20px 25px;
		background: rgba(40, 167, 69, 0.06);
		border-radius: 16px;
		border-left: 5px solid var(--brand-green);
	}

	/* Responsive */
	@media (max-width: 768px) {
		.prose {
			padding: 1.75rem;
		}
		.prose h1 {
			font-size: 2.2rem;
		}
	}
</style>