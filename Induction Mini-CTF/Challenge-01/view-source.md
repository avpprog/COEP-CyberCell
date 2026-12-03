```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="robots" content="noindex, nofollow">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Challenge 01: Nothing to See Here | COEP CyberCell</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            cyberDark: '#090d16',
            cyberCard: '#0f172a',
            cyberBorder: '#1e293b',
            accentEmerald: '#10b981',
            accentCyan: '#06b6d4'
          },
          fontFamily: {
            mono: ['ui-monospace', 'SFMono-Regular', 'Menlo', 'Monaco', 'Consolas', 'monospace']
          }
        }
      }
    }
  </script>
  <style>
    body {
      background-color: #090d16;
      background-image: 
        radial-gradient(circle at 50% 0%, rgba(16, 185, 129, 0.08) 0%, transparent 60%),
        linear-gradient(rgba(255,255,255,0.02) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,0.02) 1px, transparent 1px);
      background-size: 100% 100%, 32px 32px, 32px 32px;
    }
  </style>
</head>
<body class="text-slate-300 font-mono min-h-screen flex flex-col justify-between p-4 md:p-8">

  <!-- Top Navigation Bar -->
  <header class="max-w-4xl mx-auto w-full flex items-center justify-between pb-6 border-b border-slate-800">
    <a href="../" class="inline-flex items-center gap-2 text-sm text-cyan-400 hover:text-cyan-300 transition-colors group">
      <svg class="w-4 h-4 transform group-hover:-translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
      </svg>
      <span>[ Back to Mini CTF Hub ]</span>
    </a>
    <span class="text-xs px-2.5 py-1 rounded bg-emerald-950/80 text-emerald-400 border border-emerald-800/80">
      CHALLENGE 01 / 06
    </span>
  </header>

  <!-- Main Terminal Card -->
  <main class="max-w-4xl mx-auto w-full my-auto py-10">
    <div class="bg-slate-900/90 border border-slate-800 rounded-xl overflow-hidden shadow-2xl backdrop-blur-md">
      <!-- Terminal Header -->
      <div class="bg-slate-950/80 px-4 py-3 border-b border-slate-800 flex items-center justify-between">
        <div class="flex items-center space-x-2">
          <span class="w-3 h-3 rounded-full bg-rose-500/80 inline-block"></span>
          <span class="w-3 h-3 rounded-full bg-amber-500/80 inline-block"></span>
          <span class="w-3 h-3 rounded-full bg-emerald-500/80 inline-block"></span>
          <span class="text-xs text-slate-400 ml-2 font-semibold">shell@coep-cybercell:~/challenges/c1</span>
        </div>
        <span class="text-xs text-slate-500">CATEGORY: WEB SOURCE BASICS</span>
      </div>

      <!-- Terminal Body -->
      <div class="p-6 md:p-8 space-y-6">
        <div>
          <h1 class="text-2xl md:text-3xl font-bold text-slate-100 flex items-center gap-3">
            <span class="text-emerald-400">#</span> Nothing to See Here
          </h1>
          <p class="text-slate-400 text-sm mt-2">
            The simplest secrets are often sitting right in front of your eyes.
          </p>
        </div>

        <div class="p-4 rounded-lg bg-slate-950/70 border border-slate-800/80">
          <p class="text-sm text-slate-300 leading-relaxed">
            Welcome, initiate. Our system developers claimed they scrubbed this page completely before deploying to production.
            They swore that no confidential keys or induction flags were rendered on the user interface.
          </p>
          <div class="mt-4 p-3 bg-red-950/30 border border-red-900/50 rounded text-red-300 text-xs flex items-center gap-2">
            <span class="text-red-400 font-bold">SECURITY NOTICE:</span>
            <span>No confidential tokens are visible in the rendered viewport!</span>
          </div>
        </div>

        <div class="space-y-3">
          <h2 class="text-sm font-semibold text-cyan-400 uppercase tracking-wider">Mission Objective</h2>
          <p class="text-xs text-slate-400 leading-relaxed">
            Investigate how your web browser renders this document. What lies underneath the surface structure?
          </p>
          <div class="bg-slate-950 p-4 rounded-lg border border-slate-800 text-xs text-slate-400 space-y-1">
            <p><span class="text-emerald-400">$</span> hint --level 1</p>
            <p class="text-slate-500">"Press Ctrl+U (Windows/Linux) or Cmd+Option+U (macOS), or inspect the DOM elements."</p>
          </div>
        </div>

        <div class="pt-4 border-t border-slate-800/80 flex flex-wrap items-center justify-between text-xs text-slate-500 gap-2">
          <span>Flag Format: <code class="text-emerald-400">COEP{...}</code></span>
          <span>COEP CyberCell Induction CTF 2026</span>
        </div>
      </div>
    </div>
  </main>

  <!--
    ======================================================================
    SECRET FLAG CONCEALED BELOW:
    Good job checking the raw HTML source code!
    COEP{view_source_is_your_friend}
    ======================================================================
  -->

  <!-- Footer -->
  <footer class="max-w-4xl mx-auto w-full text-center text-xs text-slate-600 pt-6">
    &copy; 2026 COEP CyberCell &bull; We hack ethically.
  </footer>

</body>
</html>
```
