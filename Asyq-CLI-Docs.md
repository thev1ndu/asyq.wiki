<h1 id="top">Asyq CLI — Environment Variable Scanner & .env Generator with AI</h1>

<p>
Asyq is a production-ready CLI tool that scans real project source code to detect environment
variable usage and generates accurate, maintainable <code>.env.example</code> files.
It is designed for modern JavaScript and TypeScript codebases, including monorepos,
with optional AI-assisted documentation.
</p>

<p>
Asyq focuses on correctness, safety, and developer experience.
It only documents environment variables that are actually used in code.
</p>

<hr>

<h2>Table of Contents</h2>
<ul>
  <li><a href="#overview">Overview</a></li>
  <li><a href="#core-principles">Core Principles</a></li>
  <li><a href="#features">Features</a></li>
  <li><a href="#installation">Installation &amp; Execution Modes</a></li>
  <li><a href="#quick-start">Quick Start</a></li>
  <li><a href="#usage">CLI Usage</a></li>
  <li><a href="#monorepo">Monorepo Support</a></li>
  <li><a href="#ai-mode">AI-Assisted Mode</a></li>
  <li><a href="#how-it-works">How It Works</a></li>
  <li><a href="#configuration">Configuration</a></li>
  <li><a href="#security">Security &amp; Privacy</a></li>
  <li><a href="#troubleshooting">Troubleshooting</a></li>
  <li><a href="#faq">FAQ</a></li>
</ul>

<hr>

<h2 id="overview">Overview</h2>

<p>
Maintaining <code>.env.example</code> files manually is error-prone.
Variables are added in code, renamed, or removed — but documentation is often forgotten.
Asyq eliminates this problem by scanning your actual source files
and generating environment documentation automatically.
</p>

<p>
Asyq is suitable for:
</p>

<ul>
  <li>Single-package applications</li>
  <li>Monorepos and multi-workspace repositories</li>
  <li>Frontend, backend, and full-stack projects</li>
  <li>CI/CD validation and developer onboarding</li>
</ul>

<hr>

<h2 id="core-principles">Core Principles</h2>

<ul>
  <li><strong>Source of truth is code</strong> – only variables used in code are documented</li>
  <li><strong>No secrets leaked</strong> – real values are never written or transmitted</li>
  <li><strong>Predictable output</strong> – deterministic ordering and formatting</li>
  <li><strong>Excellent DX</strong> – interactive prompts and clear feedback</li>
</ul>

<hr>

<h2 id="features">Features</h2>

<h3>Accurate Environment Variable Detection</h3>

<p>Asyq scans the following patterns:</p>

<ul>
  <li><code>process.env.VAR_NAME</code></li>
  <li><code>process?.env?.VAR_NAME</code></li>
  <li><code>process.env["VAR_NAME"]</code></li>
  <li><code>import.meta.env.VAR_NAME</code> (Vite, Astro)</li>
  <li><code>Deno.env.get("VAR_NAME")</code></li>
  <li><code>Bun.env.VAR_NAME</code></li>
</ul>

<p>Supported file types:</p>

<ul>
  <li>TypeScript: <code>.ts</code>, <code>.tsx</code></li>
  <li>JavaScript: <code>.js</code>, <code>.jsx</code>, <code>.mjs</code>, <code>.cjs</code></li>
  <li>Config files: <code>.json</code>, <code>.yml</code>, <code>.yaml</code>, <code>.toml</code></li>
</ul>

<h3>Ignored by Default</h3>

<ul>
  <li><code>node_modules</code></li>
  <li><code>dist</code>, <code>build</code></li>
  <li><code>.next</code>, <code>.turbo</code>, <code>.cache</code></li>
  <li><code>.git</code>, coverage folders</li>
</ul>

<hr>

<h2 id="installation">Installation &amp; Execution Modes</h2>

<p>
Asyq supports three execution models to fit different workflows.
</p>

<hr>

<h3>1. Local Installation (Recommended for Projects)</h3>

<p>
Install Asyq as a development dependency.
This ensures consistent behavior across teams and CI environments.
</p>

<pre><code>npm install --save-dev asyq
pnpm add -D asyq
yarn add -D asyq
</code></pre>

<p>Run using your package manager:</p>

<pre><code>npx asyq init
pnpm exec asyq init
yarn asyq init
</code></pre>

<hr>

<h3>2. Global Installation (Frequent CLI Usage)</h3>

<pre><code>npm install -g asyq
pnpm add -g asyq
yarn global add asyq
</code></pre>

<pre><code>asyq init
</code></pre>

<hr>

<h3>3. Zero Install (One-Off Usage)</h3>

<p>
Run Asyq without installing anything:
</p>

<pre><code>npx asyq init
</code></pre>

<p>
This is ideal for experimentation or quick validation.
</p>

<hr>

<h2 id="quick-start">Quick Start</h2>

<pre><code>npx asyq init
</code></pre>

<p>
Asyq will:
</p>

<ol>
  <li>Scan the project</li>
  <li>Detect used environment variables</li>
  <li>Generate <code>.env.example</code></li>
</ol>

<hr>

<h2 id="usage">CLI Usage</h2>

<h3>Basic</h3>
<pre><code>asyq init
</code></pre>

<h3>Options</h3>

<table border="1" cellpadding="6">
  <tr>
    <th>Option</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>--root</td>
    <td>Directory to scan</td>
  </tr>
  <tr>
    <td>--out</td>
    <td>Output filename</td>
  </tr>
  <tr>
    <td>--force</td>
    <td>Overwrite existing file</td>
  </tr>
  <tr>
    <td>--include-lowercase</td>
    <td>Include non-uppercase keys</td>
  </tr>
  <tr>
    <td>--debug</td>
    <td>Verbose scan diagnostics</td>
  </tr>
</table>

<hr>

<h2 id="monorepo">Monorepo Support</h2>

<p>
Asyq automatically detects workspaces from:
</p>

<ul>
  <li><code>pnpm-workspace.yaml</code></li>
  <li><code>package.json</code> workspaces</li>
  <li>Turborepo-style <code>apps/*</code> and <code>packages/*</code></li>
</ul>

<pre><code>asyq init --monorepo
asyq init --monorepo --select
asyq init --monorepo --skip-root
asyq init --monorepo --workspaces "apps/web,apps/api"
</code></pre>

<p>
Each workspace receives its own <code>.env.example</code>.
</p>

<hr>

<h2 id="ai-mode">AI-Assisted Mode</h2>

<p>
AI mode enriches each variable with human-readable documentation.
</p>

<ul>
  <li>Description</li>
  <li>Where to obtain the value</li>
  <li>Example placeholder</li>
  <li>Secret classification</li>
</ul>

<p>Supported models:</p>

<ul>
  <li>GPT-5 / GPT-5-mini / GPT-5-nano</li>
  <li>GPT-4.1 / GPT-4.1-mini / GPT-4.1-nano</li>
</ul>

<hr>

<h2 id="how-it-works">How It Works</h2>

<ol>
  <li>Scan source files</li>
  <li>Extract environment variable usage</li>
  <li>Deduplicate and sort keys</li>
  <li>Optionally generate AI documentation</li>
  <li>Write <code>.env.example</code></li>
</ol>

<hr>

<h2 id="configuration">Configuration</h2>

<h3>OPENAI_API_KEY</h3>

<pre><code>export OPENAI_API_KEY="sk-..."
</code></pre>

<hr>

<h2 id="security">Security &amp; Privacy</h2>

<ul>
  <li>No real environment values are written</li>
  <li>No secrets are logged</li>
  <li>AI mode sends only small usage snippets</li>
  <li>Entire files are never transmitted</li>
</ul>

<hr>

<h2 id="troubleshooting">Troubleshooting</h2>

<h3>No variables detected</h3>
<pre><code>asyq init --debug
</code></pre>

<h3>Output already exists</h3>
<pre><code>asyq init --force
</code></pre>

<hr>

<h2 id="faq">FAQ</h2>

<h3>Is Asyq safe for production?</h3>
<p>Yes. It never exposes secrets and is deterministic.</p>

<h3>Can Asyq be used in CI?</h3>
<p>Yes. It is designed for CI validation.</p>

<hr>

<p>
Created by <a href="https://github.com/thev1ndu">@thev1ndu</a>
</p>