<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | CFM to mi³/h Air Flow Converter</title>
	<meta name="description" content="Terms and Conditions governing the use of the CFM to mi³/h Air Flow Converter web utility." />
	<meta property="og:title" content="Terms and Conditions | CFM to mi³/h Air Flow Converter" />
	<meta property="og:description" content="Terms and Conditions governing the use of the CFM to mi³/h Air Flow Converter web utility." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Terms and Conditions</p>
	</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: April 09, 2026</p>

		<h2>1. Acceptance of Terms</h2>
		<p>By accessing or using the <strong>CFM to mi³/h Air Flow Converter</strong>, you agree to be bound by these Terms and Conditions. If you do not agree, please do not use the tool.</p>

		<h2>2. Description of Service</h2>
		<p>This is a free, client-side web utility that provides live bidirectional conversion between <strong>Cubic Feet per Minute (CFM)</strong> and <strong>cubic miles per hour (mi³/h)</strong> with results displayed to five decimal places. All processing occurs locally in your browser.</p>

		<h2>3. Use of the Tool</h2>
		<p>You may use the converter for personal, educational, or professional purposes. You agree not to use the tool for any unlawful purpose or in any way that could damage, disable, or impair its functionality.</p>

		<h2>4. Accuracy and Limitations</h2>
		<p>While we strive for mathematical accuracy, the tool is provided <strong>“as is”</strong> without any warranties. Calculations are based on standard conversion formulas, but results should be independently verified for critical applications. We are not responsible for any errors, losses, or damages arising from the use of this converter.</p>

		<h2>5. Intellectual Property</h2>
		<p>The design, layout, and code of the CFM to mi³/h Converter are protected by copyright. You may not copy, modify, distribute, or create derivative works without prior written permission, except for personal, non-commercial use.</p>

		<h2>6. No Data Collection</h2>
		<p>As detailed in our <strong>Privacy Policy</strong>, this tool does not collect, store, or transmit any user data. All conversions happen locally on your device.</p>

		<h2>7. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, or consequential damages arising from your use of the converter.</p>

		<h2>8. Modifications</h2>
		<p>We reserve the right to modify or discontinue the tool at any time without notice. We may also update these Terms and Conditions periodically. Continued use after changes constitutes acceptance of the new terms.</p>

		<h2>9. Governing Law</h2>
		<p>These Terms are governed by the laws of the jurisdiction where the user resides, without regard to conflict of law principles.</p>

		<h2>10. Contact</h2>
		<p>If you have any questions about these Terms and Conditions, please contact us through the website.</p>

		<p class="italic-note">Thank you for using the CFM to mi³/h Air Flow Converter. We appreciate your trust and commitment to responsible use of this tool.</p>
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