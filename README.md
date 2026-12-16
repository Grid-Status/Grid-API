<div align="center">
    <img src=".github/images/GridStatusLogo.svg" alt="Grid Status Logo"><br><br>
    <a href="https://github.com/Grid-Status/Grid-API/graphs/contributors">
        <img src="https://img.shields.io/github/contributors-anon/Grid-Status/Grid-API?style=for-the-badge&label=Contributors&color=%23FF1801">
    </a>
    <a href="https://github.com/Grid-Status/Grid-API/forks">
        <img src="https://img.shields.io/github/forks/Grid-Status/Grid-API?style=for-the-badge&label=Forks&color=%23FF1801">
    </a>
    <a href="https://github.com/Grid-Status/Grid-API/stargazers">
        <img src="https://img.shields.io/github/stars/Grid-Status/Grid-API?style=for-the-badge&label=Stars&color=%23FF1801">
    </a>
    <a href="https://github.com/Grid-Status/Grid-API/issues">
        <img src="https://img.shields.io/github/issues/Grid-Status/Grid-API?style=for-the-badge&label=Issues&color=%23FF1801">
    </a>
    <a href="https://github.com/Grid-Status/Grid-API/releases/latest">
        <img src="https://img.shields.io/github/v/release/Grid-Status/Grid-API?style=for-the-badge&label=Version&color=%23FF1801">
    </a>
    <a href="https://github.com/Grid-Status/Grid-API/blob/main/LICENSE.txt">
        <img src="https://img.shields.io/github/license/Grid-Status/Grid-API?style=for-the-badge&label=License&color=%23FF1801">
    </a>
    <a href="https://github.com/Grid-Status/Grid-API/commit">
        <img src="https://img.shields.io/github/last-commit/Grid-Status/Grid-API?style=for-the-badge&label=Last%20Commit&color=%23FF1801">
    </a>
    <a href="https://discord.gg/9ASxAWE3KT">
        <img src="https://img.shields.io/discord/1575261081838944377?style=for-the-badge&logo=discord&logoColor=%23FFFFFF&label=Discord&color=%23FF1801">
    </a>
    <h1>Grid API</h1>
    <p><strong>A free open-source API for comprehensive Formula 1 data.</strong></p>
    <p>
        <a href="https://gridstatus.app/">Website</a>
        &middot;
        <a href="https://api.gridstatus.app/">API Website</a>
        &middot;
        <a href="https://docs.gridstatus.app/">Documentation</a>
        &middot;
        <a href="https://feedback.gridstatus.app/">Report Bugs & Feature Requests</a>
        &middot;
        <a href="https://discord.gg/9ASxAWE3KT/">Discord</a>
    </p>
</div>

> [!NOTE]
> Grid API is in a pre-release stage. The project is not ready and will not work. Please stay tuned for more information by joining our Discord Server.

<details open>
    <summary>Table of Contents</summary>
    <ol>
        <li>
            <a href="#about">About Grid API</a>
            <ul>
                <li><a href="#features">Features</a></li>
                <li><a href="#built-with">Built With</a></li>
            </ul>
        </li>
        <li>
            <a href="#getting-started">Getting Started</a>
            <ul>
                <li><a href="#cloud-hosting">Cloud Hosting</a></li>
                <li><a href="#one-click-hosting">One Click Hosting</a></li>
                <li><a href="#self-hosting">Self-Hosting</a>
                    <ul>
                        <li><a href="#prerequisites">Prerequisites</a></li>
                        <li><a href="#installation">Installation</a></li>
                    </ul>
                </li>
            </ul>
        </li>
        <li>
            <a href="#usage">Usage</a>
            <ul>
                <li><a href="#authentication">Authentication</a></li>
                <li><a href="#core-endpoints">Core Endpoints</a></li>
            </ul>
        </li>
        <li><a href="#contributions">Contributions</a></li>
        <li><a href="#roadmap">Roadmap</a></li>
        <li><a href="#contact">Contact</a></li>
        <li><a href="#acknowledgements">Acknowledgements</a></li>
        <li><a href="#legal">Legal</a></li>
    </ol>
</details>

<h2 id="about">About Grid API</h2>
<p>Grid API is an open-source project for developers that need comprehensive and real-time data for Formula 1.</p>

<h3 id="features">Features</h3>
<table>
    <tr>
        <th>Category</th>
        <th>Features</th>
    </tr>
    <tr>
        <td>Car Telemetry</td>
        <td>Get full comprehensive data of driver's cars including RPM, DRS activation, and brake status.</td>
    </tr>
    <tr>
        <td>Spatial Tracking</td>
        <td>Receive exact coordinates of driver's cars for live 2D/3D maps.</td>
    </tr>
    <tr>
        <td>Timing</td>
        <td>Get data on lap times, sector splits, and sector colours.</td>
    </tr>
    <tr>
        <td>Intervals</td>
        <td>Live racing positions, gaps to the leader, and intervals to the driver ahead.</td>
    </tr>
    <tr>
        <td>Tyre Management</td>
        <td>Current driver's tyre compound, tyre age, and tyre history.</td>
    </tr>
    <tr>
        <td>Pit Lane Analytics</td>
        <td>Pit entry/exit timestamps, stationary duration, and pit lane loss timings.</td>
    </tr>
    <tr>
        <td>Race Control & Status</td>
        <td>Flag Status, Safety Car/VSC deployments, DRS status, and steward penalties.</td>
    </tr>
</table>

<p>View the full list of features <a href="./docs/features.md">here</a>.</p>

<h3 id="built-with">Built With</h3>
<p>This project was built with:</p>
<ul>
    <li>
        <a href="https://bun.sh">
            <img src="https://img.shields.io/badge/Bun-000?logo=bun&logoColor=fff" alt="Bun">
        </a>
    </li>
    <li>
        <a href="https://git-scm.com">
            <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=fff" alt="Git">
        </a>
    </li>
    <li>
        <a href="https://www.postgresql.org">
            <img src="https://img.shields.io/badge/Postgres-%23316192.svg?logo=postgresql&logoColor=white" alt="Postgres">
        </a>
    </li>
    <li>
        <a href="https://www.prisma.io">
            <img src="https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white" alt="Prisma">
        </a>
    </li>
    <li>
        <a href="https://www.typescriptlang.org">
            <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=fff" alt="TypeScript">
        </a>
    </li>
    <li>
        <a href="https://code.visualstudio.com">
            <img src="https://custom-icon-badges.demolab.com/badge/Visual%20Studio%20Code-0078d7.svg?logo=visualstudiocode&logoColor=white" alt="Visual Studio Code">
        </a>
    </li>
</ul>

<h2 id="getting-started">Getting Started</h2>
<p>Getting started with Grid API can't get easier. Choose between three options:</p>
<ul>
    <li>Cloud Hosting</li>
    <li>One Click Hosting</li>
    <li>Self-Hosting</li>
</ul>

<h3 id="cloud-hosting">Cloud Hosting</h3>
<p>The easiest way to use Grid API is through our Cloud Hosting platform, Grid Status. Grid Status has a paid and free plan. Free plans have a 5,000 request limit per month, while paid plans have no limit.</p>

<h3 id="one-click-hosting">One Click Hosting</h3>
<p>You are also able to create a clone of the project and deploy it using Vercel, using the click to deploy button, below.</p>

<h3 id="self-hosting">Self Hosting</h3>
<p>You are free to self-host Grid API if you wish. We have provided steps for you to follow below.</p>

<h4 id="prerequisites">Prerequisites</h4>
<p>To run Grid API, you require the following:</p>
<ul>
    <li>Git</li>
    <li>Bun (&gt;=1.4.0)</li>
</ul>

<h4 id="installation">Installation</h4>
<p>Use the following steps to manually install Grid API.</p>
<ol>
    <li>
        <p><b>Clone the Repository:</b></p>
        <pre><code class="language-bash">git clone https://github.com/Grid-Status/Grid-API</code></pre>
    </li>
    <li>
        <p><b>Install Dependencies:</b></p>
        <pre><code class="language-bash">bun install</code></pre>
    </li>
    <li>
        <p><b>Set Up Environment Variables:</b></p>
        <pre><code class="language-bash">cp .env.example .env</code></pre>
    </li>
    <li>
        <p><b>Start Development Server:</b></p>
        <pre><code class="language-bash">bun run dev</code></pre>
    </li>
</ol>

<h2 id="usage">Usage</h2>
<p>You can interact with the API using your deployment URL, either a Vercel domain, a Grid Status domain, or a localhost/self-hosted URL. We have provided examples below on using the API. Replace <code>&lt;BASE_URL&gt;</code> in the examples below with your active deployment URL. All requests and responses use JSON formatting.</p>

<h3 id="authentication">Authentication</h3>
<p>Generate an API key from either your Grid Status dashboard, or through your self-hosted dashboard, and pass it in the <code>Authorization</code> header for all requests:</p> <pre><code class="language-bash">curl -H "Authorization: Bearer YOUR_API_KEY" https://&lt;BASE_URL&gt;/v1/telemetry</code></pre>

<h3 id="core-endpoints">Core Endpoints</h3>
<table>
    <tr>
        <th>Method</th>
        <th>Endpoint</th>
        <th>Description</th>
        <th>Authentication Required</th>
    </tr>
    <tr>
        <td><code>GET</code></td>
        <td><code>/v1/health</code></td>
        <td>Check the API status and session availability.</td>
        <td>No</td>
    </tr>
    <tr>
        <td><code>GET</code></td>
        <td><code>/v1/telemetry</code></td>
        <td>Retrieve real-time car telemetry (RPM, DRS, brake status).</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>GET</code></td>
        <td><code>/v1/positions</code></td>
        <td>Get live 2D/3D spatial coordinates for all drivers on track.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>GET</code></td>
        <td><code>/v1/timing</code></td>
        <td>Fetch lap times, sector splits, and sector colour statuses.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>GET</code></td>
        <td><code>/v1/intervals</code></td>
        <td>Get live race positions, gaps to leader, and intervals.</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>GET</code></td>
        <td><code>/v1/tyres</code></td>
        <td>Inspect current tyre compounds and tyre age.</td>
        <td>Yes</td>
    </tr>
</table>
<p>Explore the full API reference and query parameters in the <a href="https://docs.gridstatus.app/">Documentation</a>.</p>

<h2 id="contributions">Contributions</h2>
<p>Contributions are what makes Grid API and other repositories a great place to learn and create. We appreciate any contributions to the project very much.</p>

If you want to learn more about contributing, feel free to read our <a href="https://github.com/Grid-Status/Grid-API/blob/main/CONTRIBUTING.md">CONTRIBUTING.md</a> to find out more.

<h3>Top Contributors</h3>
<a href="https://github.com/Grid-Status/Grid-API/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=Grid-Status/Grid-API&max=50" alt="Contributors to Grid API.">
</a>

<h2 id="roadmap">Roadmap</h2>
<p>To view what is going on for Grid API, including what we are planning, and working on, visit our <a href="https://feedback.gridstatus.app">feedback site</a>. You can suggest new features, file bug reports, and support other people's ideas.</p>

<h2 id="contact">Contact</h2>
<p>If you need to contact the maintainers of the repository, you can send a message in the Discord Server or send an email to <a href="mailto:henry@thehenry.dev">henry@thehenry.dev</a>. Any security issues should follow the security policy outlined in <a href="https://github.com/Grid-Status/Grid-API/blob/main/SECURITY.md">SECURITY.md</a></p>

<h2 id="acknowledgements">Acknowledgements</h2>
<p>Us at Grid Status would like to thank the following resources:</p>
<ul>
    <li>Choose an Open Source License</li>
    <li>Shields.io</li>
    <li>gitignore.io</li>
</ul>

<h2 id="legal">Legal</h2>
<p>Copyright (c) 2026 Grid Status. All rights reserved.</p>

> [!IMPORTANT]
> This project is licensed under the GNU General Public License v3.0. You can view the license <a href="https://github.com/Grid-Status/Grid-API/blob/main/LICENSE.txt">here</a>. You are allowed to run the project, study and modify the code, and redistribute copies of the code, however you must still follow the same license.
