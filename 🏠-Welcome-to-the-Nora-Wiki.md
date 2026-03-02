<header>
    <h1>🏠 Welcome to the Nora Wiki <span class="badge">v1.0 Stable Release</span></h1>
    <p><strong>Nora:</strong> The Proactive AI Financial Assistant. <em>Bridging the gap between raw banking data and human behavior.</em></p>
</header>

<blockquote>
    "Problémem není nedostatek dat, ale nedostatek kontextu. Nora byla vytvořena, aby transformovala tisíce řádků transakcí do jedné srozumitelné věty: 'Můžeš si to dovolit'."
</blockquote>

<h2>📖 The Problem & The Solution</h2>
<p>
    Většina finančních aplikací selhává v jedné zásadní věci: jsou to <strong>zpětná zrcátka</strong>. Ukážou vám, kde jste byli, ale neříkají nic o cestě před vámi. 
    Nora vznikla jako experiment, jak využít moderní LLM k analýze osobních financí v reálném čase. 
</p>



<p>
    Namísto statických kategorií (Potraviny, Zábava) Nora používá <strong>dynamické vektory</strong>. Chápe, že nákup v lékárně není "Shopping", ale "Essential Health Expense", který má v rozpočtu vyšší prioritu než předplatné Netflixu.
</p>

<h2>🚀 Core Architecture (How it works)</h2>
<p>Nora není jen wrapper nad ChatGPT. Je to vícevrstvý systém navržený pro stabilitu a soukromí:</p>

<ul>
    <li><strong>Data Ingestion Layer:</strong> Využívá zabezpečené bridge pro Open Banking (PSD2). Raw data jsou okamžitě anonymizována.</li>
    <li><strong>The Reasoning Engine:</strong> Vlastní prompt-engineering nad GPT-4o/Claude 3.5 modely, které jsou instruovány k finanční analýze bez ukládání osobních údajů do trénovacích sad.</li>
    <li><strong>Velocity Algorithm:</strong> Nora počítá vaši "finanční rychlost". Pokud utrácíte rychleji, než přicházejí příjmy, systém začne prioritizovat varování.</li>
</ul>

<h2>🛠️ Key Features (Verified)</h2>
<table>
    <thead>
        <tr>
            <th>Feature</th>
            <th>Technical Implementation</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Predictive Delta</code></td>
            <td>Výpočet predikce zůstatku na 30 dní dopředu na základě historické volatility.</td>
            <td class="status-ok">✅ Verified</td>
        </tr>
        <tr>
            <td><code>Contextual Tagging</code></td>
            <td>LLM kategorizace s přesností 96 % (testováno na 5000+ unikátních obchodnících).</td>
            <td class="status-ok">✅ Stable</td>
        </tr>
        <tr>
            <td><code>Subscription Audit</code></td>
            <td>Heuristická analýza opakujících se plateb a detekce "zapomenutých" trialů.</td>
            <td class="status-dev">⚡ Beta</td>
        </tr>
        <tr>
            <td><code>Conversational Query</code></td>
            <td>SQL-less interface. "Kolik jsem nechal v restauracích za poslední kvartál?"</td>
            <td class="status-ok">✅ Live</td>
        </tr>
    </tbody>
</table>

<h2>🛡️ Security & Integrity (The Truth)</h2>
<p>
    Při vývoji jsme narazili na největší výzvu: <strong>Důvěru.</strong> Proto Nora funguje na principu minimálních privilegií:
</p>
<ol>
    <li><strong>No Credentials Stored:</strong> Nora nikdy nezná vaše heslo do banky. Připojení probíhá přes tokeny třetích stran (Plaid/Salt Edge).</li>
    <li><strong>AES-256 Encryption:</strong> Všechna metadata (názvy obchodů, částky) jsou šifrována na úrovni databáze.</li>
    <li><strong>Human-in-the-loop:</strong> Nora nikdy neprovádí transakce sama. Je to poradce, nikoliv exekutor.</li>
</ol>

<h2>🏁 Future Roadmap</h2>
<p>Nora v1.0 je teprve začátek. Na čem momentálně pracujeme v dev-branch:</p>
<ul>
    <li><strong>Tax Helper:</strong> Automatické vyčleňování transakcí pro daňové přiznání (vhodné pro OSVČ).</li>
    <li><strong>Investment Sync:</strong> Propojení s brokery pro sledování celkového čistého jmění (Net Worth).</li>
    <li><strong>Shared Wallets:</strong> Inteligentní správa společných domácích rozpočtů.</li>
</ul>

<div class="footer">
    Documentation maintained by the Nora Open-Dev Community. <br>
    <em>Last updated: March 2026</em>
</div>