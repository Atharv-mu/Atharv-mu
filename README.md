<svg xmlns="http://www.w3.org/2000/svg" width="1280" height="420" viewBox="0 0 1280 420" role="img" aria-labelledby="title desc">
  <title id="title">GitHub profile banner</title>
  <desc id="desc">Minimal dark developer banner with a concise student introduction and a clean code editor motif.</desc>
  <defs>
    <linearGradient id="background" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#0b1220"/>
      <stop offset="1" stop-color="#111b2e"/>
    </linearGradient>
    <linearGradient id="accent" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="#22d3ee"/>
      <stop offset="1" stop-color="#818cf8"/>
    </linearGradient>
    <linearGradient id="panel" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#17243a"/>
      <stop offset="1" stop-color="#101827"/>
    </linearGradient>
    <pattern id="dots" width="24" height="24" patternUnits="userSpaceOnUse">
      <circle cx="1" cy="1" r="1" fill="#94a3b8" opacity=".18"/>
    </pattern>
  </defs>

  <rect width="1280" height="420" rx="22" fill="url(#background)"/>
  <rect width="1280" height="420" rx="22" fill="url(#dots)" opacity=".45"/>
  <path d="M0 0H1280V6H0Z" fill="url(#accent)"/>
  <circle cx="1120" cy="160" r="270" fill="#2563eb" opacity=".08"/>

  <!-- Intro -->
  <g font-family="Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif">
    <text x="76" y="86" fill="#8da2c0" font-size="13" font-weight="700" letter-spacing="3">GITHUB • DEVELOPER PROFILE</text>
    <text x="76" y="165" fill="#f8fafc" font-size="54" font-weight="750" letter-spacing="-2">Building for the web.</text>
    <rect x="78" y="190" width="68" height="4" rx="2" fill="url(#accent)"/>
    <text x="76" y="240" fill="#cbd5e1" font-size="20" font-weight="500">Third-year Computer Science student</text>
    <text x="76" y="274" fill="#94a3b8" font-size="17">Exploring frontend development and building projects</text>
    <text x="76" y="300" fill="#94a3b8" font-size="17">to turn what I learn into things that work.</text>

    <!-- Skills, shown once -->
    <g font-size="14" font-weight="650">
      <rect x="76" y="338" width="83" height="34" rx="17" fill="#102b39" stroke="#22d3ee" stroke-opacity=".5"/>
      <text x="117.5" y="360" fill="#a5f3fc" text-anchor="middle">React</text>
      <rect x="169" y="338" width="100" height="34" rx="17" fill="#142b25" stroke="#4ade80" stroke-opacity=".45"/>
      <text x="219" y="360" fill="#bbf7d0" text-anchor="middle">Node.js</text>
      <rect x="279" y="338" width="105" height="34" rx="17" fill="#142b25" stroke="#34d399" stroke-opacity=".45"/>
      <text x="331.5" y="360" fill="#a7f3d0" text-anchor="middle">MongoDB</text>
      <rect x="394" y="338" width="105" height="34" rx="17" fill="#211d3b" stroke="#818cf8" stroke-opacity=".5"/>
      <text x="446.5" y="360" fill="#c7d2fe" text-anchor="middle">Express</text>
    </g>
  </g>

  <!-- Restrained code editor panel -->
  <g transform="translate(700 76)">
    <rect width="510" height="268" rx="16" fill="url(#panel)" stroke="#33445f" stroke-width="1.2"/>
    <path d="M0 16Q0 0 16 0H494Q510 0 510 16V46H0Z" fill="#ffffff" opacity=".035"/>
    <circle cx="23" cy="23" r="5" fill="#64748b"/>
    <circle cx="42" cy="23" r="5" fill="#64748b"/>
    <circle cx="61" cy="23" r="5" fill="#64748b"/>
    <text x="255" y="27" text-anchor="middle" fill="#8294ad" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="11">about-me.js</text>
    <path d="M62 62V240" stroke="#2b3a52"/>
    <g font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="14">
      <g fill="#60728e" text-anchor="end">
        <text x="45" y="91">01</text><text x="45" y="123">02</text><text x="45" y="155">03</text><text x="45" y="187">04</text><text x="45" y="219">05</text>
      </g>
      <text x="84" y="91" fill="#c4b5fd">const <tspan fill="#f8fafc">developer</tspan> <tspan fill="#94a3b8">=</tspan> <tspan fill="#f8fafc">{</tspan></text>
      <text x="105" y="123" fill="#94a3b8">year: <tspan fill="#86efac">3</tspan>,</text>
      <text x="105" y="155" fill="#94a3b8">focus: <tspan fill="#67e8f9">"web development"</tspan>,</text>
      <text x="105" y="187" fill="#94a3b8">learning: <tspan fill="#67e8f9">"by building"</tspan></text>
      <text x="84" y="219" fill="#f8fafc">};</text>
    </g>
    <rect x="84" y="239" width="10" height="2" rx="1" fill="#22d3ee"/>
    <text x="106" y="244" fill="#71839e" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="10">curious mind · practical projects</text>
  </g>

  <text x="1205" y="390" text-anchor="end" fill="#52647e" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-size="10" letter-spacing="1.4">LEARN  /  BUILD  /  ITERATE</text>
</svg>
