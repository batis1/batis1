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

const publications = [
    {
        "year": "2026",
        "title": "Random differential RIME optimization for multi-threshold segmentation in dermoscopic skin cancer images",
        "authors": "M. Batis, Q. Shao, L. Liu, A. A. Heidari, H. Chen",
        "venue": "Biomedical Signal Processing and Control, 123, 110533",


        "link": "https://www.sciencedirect.com/science/article/pii/S1746809426010876",

    },
    {
        "year": "2026",
        "title": "Prey capture enhanced Harris hawks optimizer for wrapper-based feature selection in high-dimensional medical data",
        "authors": "M. Batis, Y. Chen, L. Liu, A. A. Heidari, H. Chen",
        "venue": "Computer Methods and Programs in Biomedicine, 277, 109237",


        "link": "https://www.sciencedirect.com/science/article/pii/S0169260726000052",

    },
    {
        "year": "2025",
        "title": "ACGRIME: adaptive chaotic Gaussian RIME optimizer for global optimization and feature selection",
        "authors": "M. Batis, Y. Chen, M. Wang, L. Liu, A. A. Heidari, H. Chen",
        "venue": "Cluster Computing, 28(1), 61",


        "link": "https://link.springer.com/article/10.1007/s10586-024-04716-9",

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
		{
			date: "2022",
			title: "Excellent Graduation Design Award at Wenzhou University",
		},
		{
			date: "2021",
			title: "Zhejiang Government Scholarship at Wenzhou University",
		},
		{ date: "2022", title: "Outstanding International Graduate at Wenzhou University" },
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

	// 72 archives in the ordered-log test: 68 skipped, 4 read. Positions are not meaningful.
	const archives = Array.from({ length: 72 }, (_, i) => i >= 40 && i < 44);
</script>
<svelte:head>
<title>Mohammed Batis | Systems research and optimization</title>
<meta name="description" content="Mohammed Batis studies exact queries over compressed logs for debugging distributed systems. Explore ECO, publications and software projects." />
<meta name="theme-color" content="#ffffff" />
</svelte:head>
<a class="skip" href="#research">Skip to content</a>
<nav aria-label="Main navigation" class="wrap" id="top">
<a class="brand" href="#top">Mohammed Batis</a>
<div><a href="#research">Research</a><a href="#publications">Publications</a><a href="#projects">Projects</a><a href="#education">Education</a><a class="pill" href={profile.cv}>CV PDF</a></div>
</nav>
<main>
<header class="wrap hero">
<div class="intro">
<h1>Mohammed <span>Batis</span></h1>
<p class="lead">I study how the layout and indexing of compressed logs can speed up exact queries for debugging distributed systems.</p>
<p class="role">{profile.subtitle}<br />{profile.location}</p>
<p class="contacts"><a href={`mailto:${profile.email}`}>{profile.email}</a><a href={profile.scholar}>Google Scholar</a><a href={profile.github}>GitHub</a><a href={profile.x}>X</a></p>
</div>
<img src={portrait} alt={profile.name} width="960" height="1168" fetchpriority="high" />
</header>

<section id="research" class="dark" aria-labelledby="research-title"><div class="wrap">
<div class="split">
<div>
<h2 id="research-title">ECO reads fewer archives to answer the same query</h2>
<p class="big">ECO, the Event Count Optimizer for Compressed Log Archives, is a Python optimizer I built for <span class="nb">CLP-S</span>. It uses per-event statistics to skip archives.</p>
<p>The index alone answered 96 of 240 queries across six held-out Loghub systems. All 6,000 timed runs returned exact counts.</p>
<p class="actions"><a class="pill" href="https://log-eco.vercel.app/">Project website</a><a class="pill line" href="https://github.com/batis1/ECO">Source code</a></p>
</div>
<figure>
<div class="field" role="img" aria-label="72 archives drawn as cells. 68 are skipped and 4 are read.">{#each archives as read}<i class:read></i>{/each}</div>
<figcaption><b>68 of 72 archives skipped</b> by a field check on ordered logs, in a separate test with a Rust streaming reducer. White cells are the four it read; their positions are illustrative.</figcaption>
</figure>
</div>
<div class="charts">
<figure>
<h3>Total query time fell by 52.7%</h3>
<dl class="bars"><div><dt>Native CLP-S CLI</dt><dd><i style="width:100%"></i><span>100%</span></dd></div><div><dt>ECO</dt><dd><i class="on" style="width:47.3%"></i><span>47.3%</span></dd></div></dl>
<figcaption>240 count queries. Index construction is excluded.</figcaption>
</figure>
<figure>
<h3>The speedup depends on the order of the logs</h3>
<dl class="bars"><div><dt>Ordered records</dt><dd><i class="on" style="width:100%"></i><span>12.6×</span></dd></div><div><dt>Same records, mixed</dt><dd><i style="width:8.3%"></i><span>1.05×</span></dd></div></dl>
<figcaption>Speedup from the field check in the Rust streaming reducer.</figcaption>
</figure>
</div>
<p class="note">I also tested six strategies in the C++ archive reader on 37.3 million records. Adaptive routing showed no consistent advantage over fixed two-level blocking.</p>
</div></section>

<section id="publications" class="wrap" aria-labelledby="publications-title">
<div class="head"><h2 id="publications-title">Publications</h2>
<p>My three first-author papers cover optimization, biomedical feature selection and image segmentation. I tested <a href="https://github.com/batis1/ACGRIME">ACGRIME</a> on 29 benchmark functions and its binary variant on 22 datasets.</p></div>
<ol class="papers">{#each publications as p}<li><span class="year">{p.year}</span><div><h3><a href={p.link}>{p.title}</a></h3><p><b>M. Batis</b>{p.authors.replace('M. Batis', '')}</p></div><p class="venue">{p.venue}</p></li>{/each}</ol>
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
h1, h2, h3, p, ol, ul, dl, dd, figure { margin: 0; padding: 0; }
ol, ul { list-style: none; }
h1, h2, h3, .lead, .mail { font-family: Pagella, "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif; text-wrap: balance; }
h2 { font-size: clamp(34px, 4.4vw, 56px); line-height: 1.06; letter-spacing: -.015em; }
h3 { font-size: 22px; line-height: 1.28; }
p { text-wrap: pretty; }
.wrap { width: min(1200px, 100% - clamp(40px, 9vw, 128px)); margin-inline: auto; }
.skip { position: fixed; top: 8px; left: 8px; z-index: 5; padding: 10px 18px; background: #000; color: #fff; transform: translateY(-200%); }
.skip:focus { transform: none; }
.year, .soft, .venue { color: #595959; }
.year { font-size: 15px; }
.nb { white-space: nowrap; }

nav { display: flex; align-items: center; justify-content: space-between; gap: 12px 32px; padding-block: 22px; font-size: 16px; }
nav div { display: flex; align-items: center; gap: 30px; }
nav a { text-decoration: none; }
nav a:not(.pill):hover { text-decoration: underline; }
.brand { font-weight: 700; }
.pill { display: inline-block; padding: 10px 20px; border: 1.5px solid #000; border-radius: 99px; background: #000; color: #fff; font-weight: 600; text-decoration: none; }
.pill:hover { background: #fff; color: #000; }

.hero { display: grid; grid-template-columns: minmax(0, 1.25fr) minmax(0, .95fr); gap: clamp(24px, 4vw, 64px); align-items: end; }
.intro { align-self: center; padding-block: 24px 56px; }
h1 { font-size: clamp(56px, 9.4vw, 128px); line-height: .92; letter-spacing: -.035em; }
h1 span { display: block; }
.lead { margin-top: 36px; max-width: 27em; font-size: clamp(21px, 2vw, 26px); line-height: 1.38; }
.role { margin-top: 20px; font-size: 16px; color: #595959; }
.contacts { display: flex; flex-wrap: wrap; gap: 10px 26px; margin-top: 24px; font-size: 16px; }
.hero img { width: 100%; }

.dark { background: #000; color: #fff; }
.dark > .wrap { padding-block: clamp(64px, 8vw, 112px); }
.split { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: clamp(36px, 6vw, 88px); align-items: center; }
.split p { margin-top: 18px; color: #d0d0d0; }
.split .big { margin-top: 28px; font-size: 20px; line-height: 1.5; color: #fff; }
.actions { display: flex; flex-wrap: wrap; gap: 12px; }
.split .actions { margin-top: 32px; }
.dark .pill { border-color: #fff; background: #fff; color: #000; }
.dark .pill:hover, .dark .line { background: #000; color: #fff; }
.dark .line:hover { background: #fff; color: #000; }
figcaption { margin-top: 18px; font-size: 15px; line-height: 1.5; color: #b8b8b8; }
figcaption b { color: #fff; }
.field { display: grid; grid-template-columns: repeat(12, minmax(0, 1fr)); gap: clamp(4px, .6vw, 8px); }
.field i { aspect-ratio: 3 / 4; border: 1px solid #5c5c5c; background: linear-gradient(#5c5c5c, #5c5c5c) 50% 32% / 50% 1px no-repeat, linear-gradient(#5c5c5c, #5c5c5c) 50% 50% / 50% 1px no-repeat, linear-gradient(#5c5c5c, #5c5c5c) 50% 68% / 50% 1px no-repeat; }
.field .read { border-color: #fff; background: linear-gradient(#000, #000) 50% 32% / 50% 1px no-repeat, linear-gradient(#000, #000) 50% 50% / 50% 1px no-repeat, linear-gradient(#000, #000) 50% 68% / 50% 1px no-repeat, #fff; }
.charts { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 48px clamp(36px, 6vw, 88px); margin-top: clamp(56px, 7vw, 96px); padding-top: 40px; border-top: 1px solid #5c5c5c; }
.bars { margin-top: 24px; display: grid; gap: 16px; }
.bars dt { font-size: 15px; color: #d0d0d0; }
.bars dd { display: flex; align-items: center; gap: 14px; margin-top: 6px; padding-right: 74px; }
.bars i { height: 30px; flex-shrink: 0; background: #707070; }
.bars .on { background: #fff; }
.bars span { margin-right: -74px; font-size: 20px; font-weight: 700; font-variant-numeric: tabular-nums; }
.note { margin-top: 48px; max-width: 46em; color: #d0d0d0; }

section.wrap { padding-block: clamp(64px, 8vw, 112px); }
.head { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 24px clamp(36px, 6vw, 88px); align-items: end; }
.papers { margin-top: 48px; }
.papers li { display: grid; grid-template-columns: 72px minmax(0, 1fr) 250px; gap: 8px 32px; padding-block: 30px; border-top: 1px solid #000; }
.papers li:last-child { border-bottom: 1px solid #000; }
.papers .year { padding-top: 4px; }
.papers h3 { font-size: 25px; }
.papers h3 a, .projects h3 a { text-decoration: none; }
.papers h3 a:hover, .projects h3 a:hover { text-decoration: underline; text-decoration-thickness: 1.5px; }
.papers div p { margin-top: 10px; font-size: 16px; }
.venue { padding-top: 4px; font-family: Pagella, "Palatino Linotype", Palatino, Georgia, serif; font-style: italic; font-size: 17px; line-height: 1.45; }

.grey { background: #f1f1f1; }
.grey > .wrap { padding-block: clamp(64px, 8vw, 112px); }
.projects { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 56px clamp(28px, 4vw, 56px); margin-top: 48px; }
.shot { isolation: isolate; overflow: hidden; background: #000; aspect-ratio: 8 / 5; outline: 1px solid #c4c4c4; outline-offset: -1px; }
.shot img { position: relative; z-index: -1; }
.shot img { width: 100%; height: 100%; object-fit: cover; object-position: top; filter: grayscale(1); transition: filter .25s; }
article:hover .shot img, article:focus-within .shot img { filter: none; }
.hanzi { height: 100%; display: flex; align-items: center; justify-content: center; gap: 4%; container-type: size; color: #fff; }
.hanzi span { width: 62cqh; height: 62cqh; display: grid; place-items: center; font: 400 46cqh/1 "KaiTi", "STKaiti", "Kaiti SC", "Noto Serif CJK SC", "Songti SC", serif; border: 1px solid #8a8a8a; background: linear-gradient(#555, #555) 50% / 100% 1px no-repeat, linear-gradient(#555, #555) 50% / 1px 100% no-repeat; }
.projects h3 { margin-top: 22px; font-size: 24px; }
.projects .year { margin-top: 4px; }
.projects p:last-child { margin-top: 10px; font-size: 16px; }

.schools { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 40px clamp(28px, 4vw, 56px); margin-top: 48px; }
.schools li { padding-top: 20px; border-top: 4px solid #000; }
.schools h3 { margin: 10px 0 12px; }
.schools p { font-size: 16px; }
.schools .soft { margin-top: 12px; }
.pair { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 64px clamp(36px, 6vw, 88px); padding-bottom: clamp(64px, 8vw, 112px); }
.pair h2 { font-size: clamp(28px, 3vw, 36px); }
.rows, .skills { margin-top: 24px; font-size: 16px; }
.rows li { display: flex; justify-content: space-between; gap: 24px; padding-block: 13px; border-top: 1px solid #c4c4c4; }
.rows .year { flex-shrink: 0; }
.skills div { display: grid; grid-template-columns: 170px minmax(0, 1fr); gap: 4px 20px; padding-block: 13px; border-top: 1px solid #c4c4c4; }
.skills dt { font-weight: 700; }
.mail { font-size: clamp(27px, 5.4vw, 68px); font-weight: 700; line-height: 1.1; letter-spacing: -.02em; text-decoration: none; overflow-wrap: anywhere; }
.mail:hover { text-decoration: underline; }
footer .contacts { margin-top: 32px; }

@media (max-width: 900px) {
.split, .charts, .head { grid-template-columns: minmax(0, 1fr); }
.papers li { grid-template-columns: 60px minmax(0, 1fr); }
.papers .venue { grid-column: 2; padding-top: 0; }
.schools { grid-template-columns: minmax(0, 1fr); }
.pair { grid-template-columns: minmax(0, 1fr); }
nav div { gap: 20px; }
}
@media (max-width: 680px) {
:global(body) { font-size: 16px; }
nav { display: grid; grid-template-columns: repeat(4, auto); gap: 8px 0; padding-block: 16px; font-size: 15px; }
nav div { display: contents; }
nav .brand { grid-column: 1 / 4; font-size: 16px; }
nav .pill { order: 1; justify-self: end; padding: 8px 14px; }
nav div a:not(.pill) { order: 2; padding-block: 10px; }
nav div a:nth-child(4) { justify-self: end; }
.hero { grid-template-columns: minmax(0, 1fr); gap: 0; }
.intro { padding-block: 32px 12px; }
.lead { margin-top: 26px; }
.hero img { width: min(340px, 88%); margin-inline: auto; }
.papers li { grid-template-columns: minmax(0, 1fr); }
.papers .venue { grid-column: 1; }
.papers h3 { font-size: 21px; }
.projects { grid-template-columns: minmax(0, 1fr); gap: 48px; }
.skills div { grid-template-columns: minmax(0, 1fr); }
}
@media (prefers-reduced-motion: reduce) { :global(html) { scroll-behavior: auto; } .shot img { transition: none; } }
@media print { nav, .skip, .shot, .field, footer { display: none; } .dark { background: #fff; color: #000; } .dark p, .dark dt, .dark figcaption, .dark b { color: #000; } li, article, figure { break-inside: avoid; } }
</style>
