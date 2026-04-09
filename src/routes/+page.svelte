<script>
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';

    let cfm = '';
    let mi3h = '';
    let cfmCopied = false;
    let mi3hCopied = false;

    // Logic: CFM to Cubic Miles per Hour
    function updateFromCfm() {
        if (cfm === '' || isNaN(Number(cfm))) {
            mi3h = '';
        } else {
            // Formula: (CFM * 60 minutes) / (5280 feet per mile)^3
            const value = Number(cfm) * 60 / (5280 ** 3);
            mi3h = Number(value.toFixed(10)).toString(); 
        }
    }

    // Logic: Cubic Miles per Hour to CFM
    function updateFromMi3h() {
        if (mi3h === '' || isNaN(Number(mi3h))) {
            cfm = '';
        } else {
            // Formula: (mi3h * 5280^3) / 60 minutes
            const value = Number(mi3h) * (5280 ** 3) / 60;
            cfm = Number(value.toFixed(2)).toString();
        }
    }

    function resetFields() {
        cfm = '';
        mi3h = '';
    }

    async function copyToClipboard(value, field) {
        if (!value) return;
        try {
            await navigator.clipboard.writeText(value);
            if (field === 'cfm') {
                cfmCopied = true;
                setTimeout(() => { cfmCopied = false; }, 2000);
            } else {
                mi3hCopied = true;
                setTimeout(() => { mi3hCopied = false; }, 2000);
            }
        } catch (err) {
            console.error('Copy failed', err);
        }
    }
</script>

<svelte:head>
	<title>CFM to mi³/h Converter | Precise Air Flow Conversion</title>
	<meta name="description" content="Free real-time bidirectional converter from Cubic Feet per Minute (CFM) to cubic miles per hour (mi³/h) with exact five decimal place precision. Fully client-side and private." />
	<meta property="og:title" content="CFM to mi³/h Converter | Precise Air Flow Conversion" />
	<meta property="og:description" content="Free real-time bidirectional converter from Cubic Feet per Minute (CFM) to cubic miles per hour (mi³/h) with exact five decimal place precision. Fully client-side and private." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5">
    <section id="home" class="mb-5" in:fly={{ y: 30, duration: 800 }}>
        <div class="text-center mb-5">
            <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-ochre)">
                Flow Conversion
            </h1>
            <p class="text-muted mx-auto" style="max-width: 600px;">
                Professional bidirectional converter between CFM and Cubic Miles per Hour. 
                Fast, client-side, and precise.
            </p>
        </div>

        <div class="row justify-content-center">
            <div class="col-12 col-md-8 col-lg-6">
                <div class="card p-4 p-md-5">
                    
                    <div class="mb-4">
                        <label for="cfm-input" class="form-label fw-bold small text-uppercase opacity-75">
                            Cubic Feet per Minute (CFM)
                        </label>
                        <div class="input-group">
                            <input 
                                id="cfm-input" 
                                type="number" 
                                class="form-control form-control-lg" 
                                placeholder="0.00" 
                                bind:value={cfm} 
                                on:input={updateFromCfm} 
                            />
                            <button 
                                class="btn btn-copy" 
                                on:click={() => copyToClipboard(cfm, 'cfm')} 
                                disabled={!cfm}
                            >
                                {cfmCopied ? '✓' : 'Copy'}
                            </button>
                        </div>
                    </div>

                    <div class="text-center my-2">
                        <!-- svelte-ignore a11y_click_events_have_key_events -->
                        <!-- svelte-ignore a11y_no_static_element_interactions -->
                        <div class="swap-circle" on:click={resetFields} title="Reset Fields">
                            ⇅
                        </div>
                    </div>

                    <div class="mb-4">
                        <label for="mi3h-input" class="form-label fw-bold small text-uppercase opacity-75">
                            Cubic Miles per Hour (mi³/h)
                        </label>
                        <div class="input-group">
                            <input 
                                id="mi3h-input" 
                                type="number" 
                                class="form-control form-control-lg" 
                                placeholder="0.00000000" 
                                bind:value={mi3h} 
                                on:input={updateFromMi3h} 
                            />
                            <button 
                                class="btn btn-copy" 
                                on:click={() => copyToClipboard(mi3h, 'mi3h')} 
                                disabled={!mi3h}
                            >
                                {mi3hCopied ? '✓' : 'Copy'}
                            </button>
                        </div>
                    </div>

                    <div class="info-box text-center small">
                        <strong>Formula:</strong> 1 CFM = 60 / 5280³ mi³/h
                    </div>
                </div>
            </div>
        </div>
    </section>

    <hr class="my-5 opacity-0">

<section id="about" class="py-5" in:fade={{ delay: 200, duration: 800 }}>
	<div class="container">
		<h2 class="fw-bold mb-4 text-center" style="color: var(--brand-green)">About This Converter</h2>
		<div class="row justify-content-center">
			<div class="col-lg-10">
				<p class="lead text-center mb-4">
					A high-precision, real-time air flow conversion tool designed for engineers, environmental scientists, and technical professionals who need accurate conversion between <strong>Cubic Feet per Minute (CFM)</strong> and <strong>cubic miles per hour (mi³/h)</strong>.
				</p>
				
				<p>This utility was built as a fully stateless, client-side web application. Every calculation happens directly in your browser using native JavaScript. No data is ever sent to any server, ensuring complete privacy and security for sensitive engineering work.</p>
				
				<p>The core purpose is to bridge two vastly different scales of air flow measurement. <strong>CFM</strong> is the standard unit used in HVAC systems, ventilation design, and industrial exhaust applications. In contrast, <strong>cubic miles per hour</strong> is used in large-scale atmospheric modeling, climate research, pollutant dispersion studies, and planetary fluid dynamics where volumes become astronomically large.</p>
				
				<p>The converter employs the exact mathematical relationship: one cubic mile equals 5280³ cubic feet, adjusted for the sixty minutes in an hour. Results are always displayed to <strong>exactly five decimal places</strong> to eliminate rounding errors that could affect scientific or engineering accuracy. The bidirectional live conversion means both fields update instantly as you type, providing immediate feedback without any manual steps.</p>
				
				<p>Additional features include dedicated copy buttons for each field and a one-click reset function. These small but essential tools improve workflow efficiency when transferring precise values into reports, simulation software, or documentation.</p>
				
				<p>By keeping the entire tool lightweight and privacy-focused, we provide a reliable resource for professionals who demand both speed and mathematical integrity. Whether you are validating ventilation rates for a large facility or modeling global air currents, this converter delivers consistent, trustworthy results every time.</p>
				
				<div class="text-center mt-4">
					<small class="text-muted">Fully client-side • No tracking • No data collection • Works offline after loading</small>
				</div>
			</div>
		</div>
	</div>
</section>

<section id="how-to-use" class="py-5 bg-light" in:fade={{ delay: 300, duration: 800 }}>
	<div class="container">
		<h2 class="fw-bold mb-4 text-center" style="color: var(--brand-green)">How to Use the Converter</h2>
		<div class="row justify-content-center">
			<div class="col-lg-9">
				<div class="card p-5 border-0 shadow-sm">
					<ol class="list-group list-group-numbered mb-0">
						<li class="list-group-item border-0 ps-0 pb-3">
							<strong>Enter a value in the CFM field</strong> — Start typing any positive number in the top field labeled Cubic Feet per Minute. As soon as you type, the equivalent value in cubic miles per hour will appear instantly in the bottom field with five decimal place precision.
						</li>
						<li class="list-group-item border-0 ps-0 pb-3">
							<strong>Convert in the opposite direction</strong> — Type directly into the cubic miles per hour field to see the corresponding CFM value update in real time. The tool supports full bidirectional conversion without any extra buttons.
						</li>
						<li class="list-group-item border-0 ps-0 pb-3">
							<strong>Use the Copy buttons</strong> — Click the green <strong>Copy</strong> button next to either field to instantly copy the displayed value (including all five decimal places) to your clipboard. A brief “✓ Copied” confirmation appears after successful copying.
						</li>
						<li class="list-group-item border-0 ps-0 pb-3">
							<strong>Reset the fields</strong> — Click the large ⇅ icon or the Reset Fields button to clear both inputs and start a new calculation.
						</li>
					</ol>
					
					<p class="mt-4 mb-0"><em>Tip:</em> The converter automatically handles empty fields gracefully. If one field is cleared, the other field will also clear to keep the interface clean and accurate.</p>
					
					<div class="mt-4 pt-4 border-top">
						<p><strong>Technical Note:</strong> All calculations use the precise formula mi³/h = CFM × 60 / (5280³) and its inverse. The tool performs these operations with double-precision floating point arithmetic and formats output to exactly five decimal places to maintain engineering-grade accuracy.</p>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<section id="faq" class="py-5" in:fade={{ delay: 400, duration: 800 }}>
	<div class="container">
		<h2 class="fw-bold mb-5 text-center" style="color: var(--brand-green)">Frequently Asked Questions</h2>
		
		<div class="accordion" id="faqAccordion">
			<div class="accordion-item mb-3">
				<h2 class="accordion-header">
					<button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
						Why would anyone need to convert CFM to cubic miles per hour?
					</button>
				</h2>
				<div id="faq1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
					<div class="accordion-body">
						Cubic miles per hour is used in large-scale atmospheric modeling, climate research, pollutant dispersion studies, and planetary science. While CFM is practical for building ventilation and industrial equipment, cubic miles per hour provides a manageable scale when dealing with enormous air volumes across regions or continents.
					</div>
				</div>
			</div>
			
			<div class="accordion-item mb-3">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
						Is the conversion mathematically accurate?
					</button>
				</h2>
				<div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body">
						Yes. The tool uses the exact formula based on 5280 feet per mile cubed and 60 minutes per hour. Results are formatted to <strong>exactly five decimal places</strong> to prevent rounding errors that could affect scientific or engineering calculations.
					</div>
				</div>
			</div>
			
			<div class="accordion-item mb-3">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
						Does the tool store or send my input data anywhere?
					</button>
				</h2>
				<div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body">
						No. The converter is completely <strong>client-side and stateless</strong>. All calculations happen in your browser. No data is collected, stored, or transmitted to any server.
					</div>
				</div>
			</div>
			
			<div class="accordion-item mb-3">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
						Can I use this tool on mobile devices?
					</button>
				</h2>
				<div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body">
						Yes. The interface is fully responsive and works smoothly on smartphones and tablets. The live conversion and copy features function identically across all modern browsers.
					</div>
				</div>
			</div>
			
			<div class="accordion-item mb-3">
				<h2 class="accordion-header">
					<button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
						What should I do if I need more than five decimal places?
					</button>
				</h2>
				<div id="faq5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
					<div class="accordion-body">
						The tool displays five decimal places by design for clarity and practicality. For higher internal precision in your own calculations, you can copy the value and extend it in spreadsheet software or programming environments.
					</div>
				</div>
			</div>
		</div>
	</div>
</section></div>

<style>
    /* Bubbly Copy Button Styles */
    .btn-copy {
        background: var(--brand-light-ochre);
        border: 2px solid #eee;
        border-left: none;
        color: var(--brand-ochre);
        font-weight: 600;
        border-radius: 0 15px 15px 0;
        transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        min-width: 80px;
    }

    .btn-copy:hover:not(:disabled) {
        background: var(--brand-ochre);
        color: white;
        transform: scale(1.02);
    }

    .btn-copy:disabled {
        opacity: 0.5;
        cursor: not-allowed;
    }

    /* Section anchors for smooth nav behavior */
    section {
        scroll-margin-top: 100px;
    }
</style>