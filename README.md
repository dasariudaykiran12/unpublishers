# <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>International Journal of Modern Science (IJMS)</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="bg-gray-50 text-gray-800 font-sans flex flex-col min-h-screen">

    <header class="bg-white border-b border-gray-200 sticky top-0 z-50 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20 items-center">
                <div class="flex-shrink-0 cursor-pointer" onclick="showPage('home')">
                    <span class="text-xs uppercase tracking-widest text-blue-600 block font-semibold">ISSN: 2026-X9X9</span>
                    <h1 class="text-xl md:text-2xl font-serif font-bold text-gray-900 tracking-tight">IJMS</h1>
                </div>
                
                <nav class="hidden md:flex space-x-8 text-sm font-medium">
                    <button onclick="showPage('home')" class="nav-link text-blue-600 border-b-2 border-blue-600 px-1 py-2 transition">Home</button>
                    <button onclick="showPage('current')" class="nav-link text-gray-500 hover:text-blue-600 px-1 py-2 transition">Current Issue</button>
                    <button onclick="showPage('archives')" class="nav-link text-gray-500 hover:text-blue-600 px-1 py-2 transition">Archives</button>
                    <a href="#" class="text-gray-500 hover:text-blue-600 px-1 py-2 transition">Editorial Board</a>
                    <a href="#" class="text-gray-500 hover:text-blue-600 px-1 py-2 transition">For Authors</a>
                </nav>

                <div class="hidden md:flex items-center">
                    <a href="#" class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded text-sm font-medium transition shadow-sm">
                        Submit Manuscript
                    </a>
                </div>
            </div>
        </div>
    </header>

    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">
        
        <section id="page-home" class="page-section space-y-12">
            <div class="bg-gradient-to-r flow-root from-slate-900 to-blue-900 text-white rounded-xl p-8 md:p-12 shadow-md">
                <div class="max-w-3xl">
                    <span class="bg-blue-500 text-xs font-bold uppercase tracking-wide px-3 py-1 rounded-full">Call for Papers</span>
                    <h2 class="text-3xl md:text-4xl font-serif font-bold mt-4 mb-4">Volume 14, Issue 3: Open for Submissions</h2>
                    <p class="text-slate-300 mb-6 leading-relaxed">We invite researchers, scientists, and academics to submit their original research papers, review articles, and short communications for our upcoming Fall 2026 issue.</p>
                    <div class="flex flex-wrap gap-4">
                        <a href="#" class="bg-white text-slate-900 px-5 py-2.5 rounded font-medium text-sm hover:bg-gray-100 transition">View Guidelines</a>
                        <a href="#" class="border border-slate-400 text-white px-5 py-2.5 rounded font-medium text-sm hover:bg-white/10 transition">Impact Factor: 4.82</a>
                    </div>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <div class="lg:col-span-2 space-y-8">
                    <div>
                        <h3 class="text-2xl font-serif font-bold text-gray-900 border-b pb-3 mb-4">About the Journal</h3>
                        <p class="text-gray-600 leading-relaxed">The <em>International Journal of Modern Science</em> is a peer-reviewed, open-access journal dedicated to publishing high-quality, groundbreaking research across multidisciplinary sciences. Published quarterly, our mission is to foster global academic exchange and accelerate scientific discovery.</p>
                    </div>

                    <div>
                        <h3 class="text-2xl font-serif font-bold text-gray-900 border-b pb-3 mb-4">Latest Research Highlights</h3>
                        
                        <div class="space-y-6">
                            <div class="bg-white p-6 rounded-lg border border-gray-200 shadow-xs hover:shadow-md transition">
                                <span class="text-xs font-semibold text-emerald-600 bg-emerald-50 px-2.5 py-1 rounded uppercase tracking-wider">Original Research</span>
                                <h4 class="text-lg font-bold font-serif text-gray-900 mt-2 hover:text-blue-600 cursor-pointer">Machine Learning Frameworks for Predicting Quantum Cellular Automation Behaviors</h4>
                                <p class="text-sm text-gray-500 my-1">Dr. Aris Thorne, Prof. Elena Rostova</p>
                                <p class="text-xs text-gray-400 mb-3">Published: June 2026 | DOI: 10.1016/ijms.2026.04.012</p>
                                <p class="text-gray-600 text-sm line-clamp-2">This paper introduces a neural network training paradigm designed specifically to approximate state transitions in complex quantum cell environments, vastly reducing computational overhead...</p>
                                <div class="mt-4 flex gap-4 text-xs font-semibold">
                                    <a href="#" class="text-blue-600 hover:underline"><i class="fa-solid fa-file-pdf mr-1"></i> Full-Text PDF</a>
                                    <a href="#" class="text-gray-500 hover:underline"><i class="fa-solid fa-quote-right mr-1"></i> Cite Article</a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="space-y-6">
                    <div class="bg-white p-6 rounded-lg border border-gray-200">
                        <h4 class="font-bold text-gray-900 uppercase tracking-wider text-xs border-b pb-2 mb-4">Journal Metrics</h4>
                        <table class="w-full text-sm">
                            <tr class="border-b border-gray-100"><td class="py-2 text-gray-500">Impact Factor (2025)</td><td class="py-2 text-right font-bold text-gray-900">4.82</td></tr>
                            <tr class="border-b border-gray-100"><td class="py-2 text-gray-500">CiteScore</td><td class="py-2 text-right font-bold text-gray-900">6.1</td></tr>
                            <tr class="border-b border-gray-100"><td class="py-2 text-gray-500">Acceptance Rate</td><td class="py-2 text-right font-bold text-gray-900">22%</td></tr>
                            <tr><td class="py-2 text-gray-500">Time to First Decision</td><td class="py-2 text-right font-bold text-gray-900">18 days</td></tr>
                        </table>
                    </div>

                    <div class="bg-gray-900 text-white p-6 rounded-lg">
                        <h4 class="font-bold uppercase tracking-wider text-xs text-blue-400 mb-2">Indexing & Abstracting</h4>
                        <p class="text-xs text-gray-400 mb-4">IJMS is covered by major global indexes ensuring maximum visibility for your work.</p>
                        <div class="grid grid-cols-2 gap-2 text-xs font-semibold text-gray-300">
                            <div class="bg-white/5 p-2 rounded text-center">Scopus</div>
                            <div class="bg-white/5 p-2 rounded text-center">Web of Science</div>
                            <div class="bg-white/5 p-2 rounded text-center">PubMed</div>
                            <div class="bg-white/5 p-2 rounded text-center">DOAJ</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="page-current" class="page-section hidden space-y-6">
            <div class="border-b border-gray-200 pb-4">
                <h2 class="text-3xl font-serif font-bold text-gray-900">Current Issue</h2>
                <p class="text-sm text-gray-500">Volume 14, Issue 2 (Summer 2026) — Table of Contents</p>
            </div>

            <div class="space-y-4">
                <div class="bg-white p-6 rounded-lg border border-gray-200">
                    <span class="text-xs text-blue-600 font-bold uppercase tracking-wide">Research Article</span>
                    <h3 class="text-xl font-serif font-bold text-gray-900 mt-1">Socio-Economic Impacts of Automated Vertical Farming in Urban Centers</h3>
                    <p class="text-sm text-gray-600">Maya Lin, David Vance, & Marcus Brody</p>
                    <p class="text-xs text-gray-400 mt-1">Pages: 120-135 | DOI: 10.1016/ijms.2026.02.001</p>
                    <div class="mt-4 flex gap-4 text-xs font-semibold">
                        <a href="#" class="text-blue-600 hover:underline"><i class="fa-solid fa-file-pdf mr-1"></i> PDF (2.4 MB)</a>
                        <a href="#" class="text-gray-500 hover:underline"><i class="fa-solid fa-circle-info mr-1"></i> Abstract & Details</a>
                    </div>
                </div>

                <div class="bg-white p-6 rounded-lg border border-gray-200">
                    <span class="text-xs text-purple-600 font-bold uppercase tracking-wide">Review Paper</span>
                    <h3 class="text-xl font-serif font-bold text-gray-900 mt-1">A Comprehensive Review of Solid-State Electrolytes for Next-Gen Lithium Batteries</h3>
                    <p class="text-sm text-gray-600">Dr. Sarah Jenkins</p>
                    <p class="text-xs text-gray-400 mt-1">Pages: 136-160 | DOI: 10.1016/ijms.2026.02.002</p>
                    <div class="mt-4 flex gap-4 text-xs font-semibold">
                        <a href="#" class="text-blue-600 hover:underline"><i class="fa-solid fa-file-pdf mr-1"></i> PDF (4.1 MB)</a>
                        <a href="#" class="text-gray-500 hover:underline"><i class="fa-solid fa-circle-info mr-1"></i> Abstract & Details</a>
                    </div>
                </div>
            </div>
        </section>

        <section id="page-archives" class="page-section hidden space-y-6">
            <div class="border-b border-gray-200 pb-4">
                <h2 class="text-3xl font-serif font-bold text-gray-900">Journal Archives</h2>
                <p class="text-sm text-gray-500">Browse through past volumes and issues.</p>
            </div>

            <div class="space-y-4">
                <div class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-xs">
                    <div class="bg-gray-100 px-6 py-3 font-bold text-gray-800">2026 (Vol. 14)</div>
                    <ul class="divide-y divide-gray-100">
                        <li class="px-6 py-3 flex justify-between items-center text-sm"><a href="#" class="text-blue-600 hover:underline">Issue 2 (Summer 2026)</a> <span class="text-xs text-gray-400">Current</span></li>
                        <li class="px-6 py-3 flex justify-between items-center text-sm"><a href="#" class="text-blue-600 hover:underline">Issue 1 (Spring 2026)</a> <span class="text-xs text-gray-400">12 Articles</span></li>
                    </ul>
                </div>

                <div class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-xs">
                    <div class="bg-gray-100 px-6 py-3 font-bold text-gray-800">2025 (Vol. 13)</div>
                    <ul class="divide-y divide-gray-100">
                        <li class="px-6 py-3 flex justify-between items-center text-sm"><a href="#" class="text-blue-600 hover:underline">Issue 4 (Winter 2025)</a> <span class="text-xs text-gray-400">15 Articles</span></li>
                        <li class="px-6 py-3 flex justify-between items-center text-sm"><a href="#" class="text-blue-600 hover:underline">Issue 3 (Fall 2025)</a> <span class="text-xs text-gray-400">10 Articles</span></li>
                        <li class="px-6 py-3 flex justify-between items-center text-sm"><a href="#" class="text-blue-600 hover:underline">Issue 2 (Summer 2025)</a> <span class="text-xs text-gray-400">14 Articles</span></li>
                        <li class="px-6 py-3 flex justify-between items-center text-sm"><a href="#" class="text-blue-600 hover:underline">Issue 1 (Spring 2025)</a> <span class="text-xs text-gray-400">11 Articles</span></li>
                    </ul>
                </div>
            </div>
        </section>

    </main>

    <footer class="bg-slate-900 text-slate-400 text-sm mt-12 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 grid grid-cols-1 md:grid-cols-3 gap-8">
            <div>
                <h4 class="text-white font-serif font-semibold text-lg mb-4">IJMS</h4>
                <p class="text-xs leading-relaxed text-slate-400">An international open-access framework promoting rigorous peer-reviewed research across cross-disciplinary channels.</p>
            </div>
            <div>
                <h4 class="text-white font-semibold mb-4">Policies</h4>
                <ul class="space-y-2 text-xs">
                    <li><a href="#" class="hover:text-white transition">Open Access Policy</a></li>
                    <li><a href="#" class="hover:text-white transition">Peer Review Process</a></li>
                    <li><a href="#" class="hover:text-white transition">Ethics & Malpractice Statement</a></li>
                </ul>
            </div>
            <div>
                <h4 class="text-white font-semibold mb-4">Contact</h4>
                <p class="text-xs text-slate-400">Email: editorial@ijms-journal.org<br>Office: Academic Press Plaza, Block C, London, UK</p>
            </div>
        </div>
        <div class="border-t border-slate-800 text-center py-6 text-xs text-slate-500">
            &copy; 2026 International Journal of Modern Science. All Rights Reserved. Published under Creative Commons Attribution 4.0.
        </div>
    </footer>

    <script>
        function showPage(pageId) {
            // Hide all pages
            document.querySelectorAll('.page-section').forEach(section => {
                section.classList.add('hidden');
            });
            // Show requested page
            document.getElementById('page-' + pageId).classList.remove('hidden');

            // Update Active Link styles in header
            const links = document.querySelectorAll('.nav-link');
            links.forEach(link => {
                if(link.textContent.toLowerCase().includes(pageId === 'home' ? 'home' : pageId === 'current' ? 'current' : 'archive')) {
                    link.classList.add('text-blue-600', 'border-b-2', 'border-blue-600');
                    link.classList.remove('text-gray-500');
                } else {
                    link.classList.remove('text-blue-600', 'border-b-2', 'border-blue-600');
                    link.classList.add('text-gray-500');
                }
            });
            // Scroll to top
            window.scrollTo({top: 0, behavior: 'smooth'});
        }
    </script>
</body>
</html>
