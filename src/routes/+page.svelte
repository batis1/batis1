<script lang="ts">
    import { base } from '$app/paths';
    import portrait from '$lib/assets/portrait.webp';
    import extensionShot from '$lib/assets/project-extension.webp';
    import toeflShot from '$lib/assets/project-toefl.webp';
    import cnnShot from '$lib/assets/project-cnn.webp';
	const profile = {
		name: "Mohammed Batis",
		subtitle: "Computer systems and optimization",
		location: "M.Eng. in Computer Science and Technology, Wenzhou University",
		email: "Batis2019@gmail.com",
		x: "https://x.com/m__batis",
		cv: `${base}/mainCV.pdf?v=bw-20261229`,
		github: "https://github.com/batis1",
		scholar: "https://scholar.google.com/citations?user=7lz2lbUAAAAJ&hl=en",
	};

	const education = [
		{
			date: "Sep 2025 – Oct 2026",
			degree: "Doctoral studies in Computer Application Technology",
			school: "University of Science and Technology of China",
			location: "Hefei, China",
			detail: "Voluntarily withdrew in October 2026 without a degree.",
		},
		{
			date: "2022 – 2025",
			degree: "Master of Engineering in Computer Science and Technology",
			school: "Wenzhou University",
			location: "Wenzhou, China",
			detail: "GPA 4.53/5.00. Thesis: Research on the Improved RIME Optimization Algorithm and Its Application for Wrapper-based Feature Selection in Biomedical Data.",
		},
		{
			date: "2018 – 2022",
			degree: "Bachelor of Engineering in Computer Science and Technology",
			school: "Wenzhou University",
			location: "Wenzhou, China",
			detail: "GPA 4.07/5.00. Graduation project: Design and Implementation of a Chinese HSK Test Preparation Platform.",
		},
	];

// Citations: Google Scholar, checked 2026-12-29. Impact factors: 2025 values (2026 release).
const publications = [
    {
        "year": "2026",
        "title": "Random differential RIME optimization for multi-threshold segmentation in dermoscopic skin cancer images",
        "authors": "M. Batis, Q. Shao, L. Liu, A. A. Heidari, H. Chen",
        "venue": "Biomedical Signal Processing and Control, 123, 110533",


        "link": "https://www.sciencedirect.com/science/article/pii/S1746809426010876",
        "citations": 0,
        "citedBy": "",
        "impactFactor": 5.7,

    },
    {
        "year": "2026",
        "title": "Prey capture enhanced Harris hawks optimizer for wrapper-based feature selection in high-dimensional medical data",
        "authors": "M. Batis, Y. Chen, L. Liu, A. A. Heidari, H. Chen",
        "venue": "Computer Methods and Programs in Biomedicine, 277, 109237",


        "link": "https://www.sciencedirect.com/science/article/pii/S0169260726000052",
        "citations": 3,
        "citedBy": "https://scholar.google.com/scholar?oi=bibs&hl=en&cites=13749162886429041367",
        "impactFactor": 6.4,

    },
    {
        "year": "2025",
        "title": "ACGRIME: adaptive chaotic Gaussian RIME optimizer for global optimization and feature selection",
        "authors": "M. Batis, Y. Chen, M. Wang, L. Liu, A. A. Heidari, H. Chen",
        "venue": "Cluster Computing, 28(1), 61",


        "link": "https://link.springer.com/article/10.1007/s10586-024-04716-9",
        "citations": 22,
        "citedBy": "https://scholar.google.com/scholar?oi=bibs&hl=en&cites=13203526887198718385",
        "impactFactor": 5.5,

    }
];

	const projects = [
		{
			date: "2026",
			title: "Learn Chinese with Videos",
			detail: "I built a Chrome extension for studying Chinese through video captions and wrote browser tests to measure dictionary lookup time.",
			link: "https://chromewebstore.google.com/detail/learn-chinese-with-videos/egkcpoiodgammmoiklolddfoknfjjcfb",
			image: extensionShot,
		},
		{
			date: "2022 – Present",
			title: "WHSK: Interactive HSK Preparation Platform",
			detail: "A gamified web platform for Chinese HSK preparation with interactive practice, progress tracking, and software copyright registration in China (2025SR0444242).",
			// whsk.tech no longer resolves (checked 2026-12-29). Add the link back when the site is online.
			link: "",
			image: "",
		},
		{
			date: "2026 – Present",
			title: "Win TOEFL: Interactive TOEFL Practice Platform",
			detail: "I built progress tracking in React and TypeScript. Queued updates and profile merging keep practice records in sync with Supabase.",
			link: "https://wintoefl.vercel.app/reading",
			image: toeflShot,
		},
		{
			date: "2026 – Present",
			title: "CNN Lens: Interactive CNN Visualization",
			detail: "An interactive visual learning tool for exploring convolutional neural networks, from image channels and learned filters to feature maps, dense layers, and class predictions.",
			link: "https://cnn-lens.vercel.app/",
			image: cnnShot,
		},
	];

	const awards = [
        { date: "2025", title: "CAS-ANSO Scholarship at USTC" },
		{
			date: "2022",
			title: "Chinese Government Scholarship at Wenzhou University",
		},
		{ date: "2022", title: "Outstanding International Graduate at Wenzhou University" },
		{
			date: "2022",
			title: "Excellent Graduation Design Award at Wenzhou University",
		},
		{
			date: "2021",
			title: "Zhejiang Government Scholarship at Wenzhou University",
		},
	];

	const skillGroups = [
		{
			category: "Systems",
			skills: "C++, Rust, Python, Linux cgroups, CLP, benchmarking",
		},
		{ category: "Scientific computing", skills: "MATLAB, PyTorch, NumPy, pandas" },
		{ category: "Web development", skills: "TypeScript, React, Node.js, MongoDB, MySQL" },
		{
			category: "Languages",
			skills: "Arabic (native), English, Chinese",
		},
	];
</script>
<svelte:head>
<title>Mohammed Batis | Systems research and optimization</title>
<meta name="description" content="Mohammed Batis studies exact queries over compressed logs for debugging distributed systems. Explore ECO, publications and software projects." />
<meta name="theme-color" content="#ffffff" />
<link rel="canonical" href="https://batis1.github.io/batis1/" />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://batis1.github.io/batis1/" />
<meta property="og:title" content="Mohammed Batis | Systems research and optimization" />
<meta property="og:description" content="Exact queries over compressed logs for debugging distributed systems. ECO, publications and software projects." />
<meta property="og:image" content="https://batis1.github.io/batis1/social.png" />
<meta name="twitter:card" content="summary_large_image" />
</svelte:head>
<a class="skip" href="#research">Skip to content</a>
<nav aria-label="Main navigation" class="wrap" id="top">
<a href="#research">Research</a><a href="#publications">Publications</a><a href="#projects">Projects</a><a href="#education">Education</a><a class="pill" href={profile.cv}>CV PDF</a>
</nav>
<main>
<header class="wrap hero">
<h1>{profile.name}</h1>
<img src={portrait} alt={profile.name} width="400" height="500" fetchpriority="high" />
<p class="lead">I study how the layout and indexing of compressed logs can speed up exact queries for debugging distributed systems.</p>
<p class="role">{profile.subtitle}<br />{profile.location}</p>
<p class="contacts"><a href={`mailto:${profile.email}`}>{profile.email}</a><a href={profile.scholar}>Google Scholar</a><a href={profile.github}>GitHub</a><a href={profile.x}>X @m__batis</a><a class="cv" href={profile.cv}>CV PDF</a></p>
</header>

<section id="research" class="grey" aria-labelledby="research-title"><div class="wrap">
<h2 id="research-title">Research</h2>
<div class="split">
<div>
<h3>ECO: Event Count Optimizer for Compressed Log Archives</h3>
<p class="year">Independent project, 2026</p>
<p>A small study of when a count query can skip compressed log archives. I built a Python optimizer for <span class="nb">CLP-S</span> that uses per-event statistics to decide which archives to read.</p>
<p>On 240 queries across six held-out Loghub systems, total query time fell by 52.7% compared with the native <span class="nb">CLP-S</span> CLI, excluding index construction. The index alone answered 96 of the queries. All 6,000 timed runs returned exact counts.</p>
<p class="contacts"><a href="https://log-eco.vercel.app/">Project website</a><a href="https://github.com/batis1/ECO">Source code</a></p>
</div>
<div>
<h3>What limited the gains</h3>
<ul class="rows limits">
<li>Choosing a strategy for each query saved only 1.5% over a fixed strategy that used the same index.</li>
<li>In a separate test with a Rust streaming reducer, a field check skipped 68 of 72 ordered archives and ran 12.6× faster. Mixing the same records cut the speedup to 1.05×.</li>
<li>I tested six strategies in the C++ archive reader on 37.3 million records. Adaptive routing showed no consistent advantage over fixed two-level blocking.</li>
</ul>
</div>
</div>
</div></section>

<section id="publications" class="wrap" aria-labelledby="publications-title">
<div class="head"><h2 id="publications-title">Publications</h2>
<p>My three first-author papers cover optimization, biomedical feature selection and image segmentation. I tested <a href="https://github.com/batis1/ACGRIME">ACGRIME</a> on 29 benchmark functions and its binary variant on 22 datasets.</p></div>
<ol class="papers">{#each publications as p}<li><span class="year">{p.year}</span><div><h3><a href={p.link}>{#each p.title.split(' ') as word}<span class:nb={word.includes('-')}>{word}</span>{' '}{/each}</a></h3><p><b>M. Batis</b>{p.authors.replace('M. Batis', '')}</p></div><div class="journal"><p class="venue">{p.venue}</p>
<p class="metrics"><span>Impact factor <b>{p.impactFactor}</b></span>{#if p.citations}<a href={p.citedBy}>Cited by <b>{p.citations}</b></a>{:else}<span>No citations yet</span>{/if}</p></div></li>{/each}</ol>
<p class="source">Citations are from Google Scholar, December 2026. Impact factors are the 2025 values.</p>
</section>

<section id="projects" class="grey" aria-labelledby="projects-title"><div class="wrap">
<h2 id="projects-title">Projects</h2>
<div class="projects">{#each projects as p}<article>
<div class="shot">{#if p.image}<img src={p.image} alt="" width="960" height="600" loading="lazy" />{:else}<div class="hanzi" lang="zh" aria-hidden="true"><span>汉</span><span>语</span></div>{/if}</div>
<h3>{#if p.link}<a href={p.link}>{p.title}</a>{:else}{p.title}{/if}</h3><p class="year">{p.date}</p><p>{p.detail}</p></article>{/each}</div>
</div></section>

<section id="education" class="wrap" aria-labelledby="education-title">
<h2 id="education-title">Education</h2>
<ol class="schools">{#each education as e}<li><p class="year">{e.date}</p><h3>{e.degree}</h3><p>{e.school}<br />{e.location}</p><p class="soft">{e.detail}</p></li>{/each}</ol>
</section>

<div class="wrap pair">
<section aria-labelledby="awards-title"><h2 id="awards-title">Honors and awards</h2><ul class="rows">{#each awards as a}<li><span>{a.title}</span><span class="year">{a.date}</span></li>{/each}</ul></section>
<section aria-labelledby="skills-title"><h2 id="skills-title">Skills and languages</h2><dl class="skills">{#each skillGroups as g}<div><dt>{g.category}</dt><dd>{g.skills}</dd></div>{/each}</dl></section>
</div>
</main>
<footer class="dark"><div class="wrap">
<a class="mail" href={`mailto:${profile.email}`}>{profile.email}</a>
<p class="contacts"><a href={profile.cv}>Download CV PDF</a><a href={profile.scholar}>Google Scholar</a><a href={profile.github}>GitHub</a><a href={profile.x}>X @m__batis</a><a href="#top">Back to top</a></p>
</div></footer>
<style>
:global(*) { box-sizing: border-box; min-width: 0; }
:global(html) { scroll-behavior: smooth; -webkit-text-size-adjust: 100%; }
:global(body) { margin: 0; background: #fff; color: #000; color-scheme: light; font: 17px/1.6 "Public Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; -webkit-font-smoothing: antialiased; overflow-x: clip; }
:global(::selection) { background: #000; color: #fff; }
.dark ::selection { background: #fff; color: #000; }
a { color: inherit; text-decoration-thickness: 1px; text-underline-offset: .22em; }
a:hover { text-decoration-thickness: 2px; }
a:focus-visible { outline: 3px solid currentColor; outline-offset: 4px; }
img { display: block; max-width: 100%; height: auto; }
h1, h2, h3, p, ol, ul, dl, dd { margin: 0; padding: 0; }
ol, ul { list-style: none; }
h1, h2, h3, .lead, .mail { font-family: Pagella, "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif; text-wrap: balance; }
h2 { font-size: clamp(28px, 3vw, 36px); line-height: 1.1; letter-spacing: -.015em; }
h3 { font-size: 22px; line-height: 1.28; }
p { text-wrap: pretty; }
.wrap { width: min(1200px, 100% - clamp(40px, 9vw, 128px)); margin-inline: auto; }
.skip { position: fixed; top: 8px; left: 8px; z-index: 5; padding: 10px 18px; background: #000; color: #fff; transform: translateY(-200%); }
.skip:focus { transform: none; }
.year, .soft, .venue { color: #595959; }
.year { font-size: 15px; }
.nb { white-space: nowrap; }

nav { display: flex; align-items: center; gap: 12px 30px; padding-block: 22px; font-size: 16px; }
nav a { text-decoration: none; }
nav a:not(.pill):hover { text-decoration: underline; }
nav .pill { margin-left: auto; }
.pill { display: inline-block; padding: 10px 20px; border: 1.5px solid #000; border-radius: 99px; background: #000; color: #fff; font-weight: 600; text-decoration: none; }
.pill:hover { background: #fff; color: #000; }

.hero { display: grid; grid-template: "photo name contacts" auto "photo lead contacts" auto "photo role contacts" 1fr / 168px minmax(0, 1fr) auto; column-gap: clamp(28px, 3.4vw, 48px); padding-block: clamp(28px, 3.6vw, 48px) clamp(56px, 6vw, 80px); }
h1 { grid-area: name; margin-top: -.12em; font-size: clamp(36px, 3.9vw, 48px); line-height: 1.1; letter-spacing: -.015em; }
.hero img { grid-area: photo; width: 100%; }
.lead { grid-area: lead; max-width: 27em; margin-top: 14px; font-size: clamp(19px, 1.75vw, 22px); line-height: 1.42; }
.role { grid-area: role; align-self: end; padding-top: 14px; font-size: 16px; color: #595959; }
.contacts { display: flex; flex-wrap: wrap; gap: 10px 26px; font-size: 16px; }
.contacts .cv { display: none; }
.hero .contacts { grid-area: contacts; flex-direction: column; flex-wrap: nowrap; align-items: flex-start; }

.dark { background: #000; color: #fff; }
.dark > .wrap { padding-block: clamp(56px, 6.6vw, 92px); }
.split { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 40px clamp(36px, 6vw, 88px); margin-top: 36px; }
.split h3 { font-size: 22px; }
.split .year { margin-top: 6px; }
.split p:not(.year) { margin-top: 16px; }
.split .contacts { margin-top: 22px; }
.limits li { display: block; padding-block: 16px; }
.rows.limits { margin-top: 20px; font-size: inherit; }

section.wrap { padding-block: clamp(56px, 6.6vw, 92px); }
.head { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 24px clamp(36px, 6vw, 88px); align-items: end; }
.papers { margin-top: 36px; }
.papers li { display: grid; grid-template-columns: 72px minmax(0, 1fr) 270px; gap: 8px 32px; padding-block: 30px; border-top: 1px solid #000; }
.papers li:last-child { border-bottom: 1px solid #000; }
.papers .year { padding-top: 4px; }
.papers h3 { font-size: 22px; }
.papers h3 a, .projects h3 a { text-decoration: none; }
.papers h3 a:hover, .projects h3 a:hover { text-decoration: underline; text-decoration-thickness: 1.5px; }
.papers div p { margin-top: 10px; font-size: 16px; }
.papers .venue { margin-top: 0; font-size: 17px; }
.venue { padding-top: 4px; font-family: Pagella, "Palatino Linotype", Palatino, Georgia, serif; font-style: italic; font-size: 17px; line-height: 1.45; }

.metrics { display: flex; flex-wrap: wrap; gap: 6px 20px; margin-top: 10px; font-size: 15px; }
.papers .metrics { margin-top: 10px; font-size: 15px; }
.source { margin-top: 18px; font-size: 14px; color: #595959; }

.grey { background: #f1f1f1; }
.grey > .wrap { padding-block: clamp(56px, 6.6vw, 92px); }
.projects { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 56px clamp(28px, 4vw, 56px); margin-top: 36px; }
.shot { isolation: isolate; overflow: hidden; background: #000; aspect-ratio: 8 / 5; outline: 1px solid #c4c4c4; outline-offset: -1px; }
.shot img { position: relative; z-index: -1; }
.shot img { width: 100%; height: 100%; object-fit: cover; object-position: top; filter: grayscale(1); transition: filter .25s; }
article:hover .shot img, article:focus-within .shot img { filter: none; }
.hanzi { height: 100%; display: flex; align-items: center; justify-content: center; gap: 4%; container-type: size; color: #fff; }
.hanzi span { width: 62cqh; height: 62cqh; display: grid; place-items: center; font: 400 46cqh/1 "KaiTi", "STKaiti", "Kaiti SC", "Noto Serif CJK SC", "Songti SC", serif; border: 1px solid #8a8a8a; background: linear-gradient(#555, #555) 50% / 100% 1px no-repeat, linear-gradient(#555, #555) 50% / 1px 100% no-repeat; }
.projects h3 { margin-top: 20px; }
.projects .year { margin-top: 4px; }
.projects p:last-child { margin-top: 10px; font-size: 16px; }

.schools { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 40px clamp(28px, 4vw, 56px); margin-top: 36px; }
.schools li { padding-top: 20px; border-top: 4px solid #000; }
.schools h3 { margin: 10px 0 12px; }
.schools p { font-size: 16px; }
.schools .soft { margin-top: 12px; }
.pair { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 64px clamp(36px, 6vw, 88px); padding-bottom: clamp(56px, 6.6vw, 92px); }
.rows, .skills { margin-top: 24px; font-size: 16px; }
.rows li { display: flex; justify-content: space-between; gap: 24px; padding-block: 13px; border-top: 1px solid #c4c4c4; }
.rows .year { flex-shrink: 0; }
.skills div { display: grid; grid-template-columns: 170px minmax(0, 1fr); gap: 4px 20px; padding-block: 13px; border-top: 1px solid #c4c4c4; }
.skills dt { font-weight: 700; }
.mail { font-size: clamp(26px, 3vw, 36px); font-weight: 700; line-height: 1.1; letter-spacing: -.02em; text-decoration: none; overflow-wrap: anywhere; }
.mail:hover { text-decoration: underline; }
footer .contacts { margin-top: 32px; }

@media (max-width: 900px) {
.split, .head { grid-template-columns: minmax(0, 1fr); }
.papers li { grid-template-columns: 60px minmax(0, 1fr); }
.papers .journal { grid-column: 2; } .venue { padding-top: 0; }
.schools { grid-template-columns: minmax(0, 1fr); }
.pair { grid-template-columns: minmax(0, 1fr); }
nav { gap: 12px 22px; }
}
@media (max-width: 680px) {
:global(body) { font-size: 16px; }
nav { gap: 0; justify-content: space-between; padding-block: 8px; font-size: 15px; }
nav a:not(.pill) { padding-block: 12px; }
nav .pill { display: none; }
.contacts .cv { display: inline; }
.hero { grid-template: "photo name" auto "lead lead" auto "role role" auto "contacts contacts" auto / 88px minmax(0, 1fr); gap: 20px 18px; padding-top: 20px; }
h1 { align-self: center; margin: 0; font-size: clamp(30px, 10vw, 38px); line-height: 1.05; }
.lead { margin-top: 0; font-size: 20px; } .role { padding-top: 0; }
.hero .contacts { flex-flow: row wrap; gap: 12px 24px; }
.papers li { grid-template-columns: minmax(0, 1fr); }
.papers .journal { grid-column: 1; }
.papers h3 { font-size: 20px; }
.projects { grid-template-columns: minmax(0, 1fr); gap: 48px; }
.skills div { grid-template-columns: minmax(0, 1fr); }
}
@media (prefers-reduced-motion: reduce) { :global(html) { scroll-behavior: auto; } .shot img { transition: none; } }
@media print { nav, .skip, .shot, footer { display: none; } .dark { background: #fff; color: #000; } li, article { break-inside: avoid; } }
</style>
