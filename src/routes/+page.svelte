<script lang="ts">
    import { base } from '$app/paths';
    import profilePicture from '$lib/assets/profile-picture.webp';
	const profile = {
		name: "Mohammed Batis",
		subtitle: "Computer systems and optimization",
		location: "M.Eng. in Computer Science and Technology, Wenzhou University",
		email: "Batis2019@gmail.com",
		x: "https://x.com/m__batis",
		cv: `${base}/mainCV.pdf?v=bw-20261229`,
		github: "https://github.com/batis1",
		scholar: "https://scholar.google.com/citations?user=7lz2lbUAAAAJ&hl=en",
		image: profilePicture,
	};

	const education = [
		{
			date: "Sep 2025 - Oct 2026",
			degree: "Doctoral studies in Computer Application Technology",
			school: "University of Science and Technology of China",
			location: "Hefei, China",
			detail: "Voluntarily withdrew in October 2026 without a degree.",
		},
		{
			date: "2022 - 2025",
			degree: "Master of Engineering in Computer Science and Technology",
			school: "Wenzhou University",
			location: "Wenzhou, China",
			detail: "GPA 4.53/5.00. Thesis: Research on the Improved RIME Optimization Algorithm and Its Application for Wrapper-based Feature Selection in Biomedical Data.",
		},
		{
			date: "2018 - 2022",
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
		},
		{
			date: "2022 - Present",
			title: "WHSK: Interactive HSK Preparation Platform",
			detail: "A gamified web platform for Chinese HSK preparation with interactive practice, progress tracking, and software copyright registration in China (2025SR0444242).",
			link: "https://whsk.tech/",
		},
		{
			date: "2026 - Present",
			title: "Win TOEFL: Interactive TOEFL Practice Platform",
			detail: "I built progress tracking in React and TypeScript. Queued updates and profile merging keep practice records in sync with Supabase.",
			link: "https://wintoefl.vercel.app/reading",
		},
		{
			date: "2026 - Present",
			title: "CNN Lens: Interactive CNN Visualization",
			detail: "An interactive visual learning tool for exploring convolutional neural networks, from image channels and learned filters to feature maps, dense layers, and class predictions.",
			link: "https://cnn-lens.vercel.app/",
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
</script>
<svelte:head>
<title>Mohammed Batis | Systems research and optimization</title>
<meta name="description" content="Mohammed Batis studies exact queries over compressed logs for debugging distributed systems. Explore ECO, publications and software projects." />
</svelte:head>
<a class="skip" href="#about">Skip to content</a>
<main id="cv">
<nav aria-label="CV navigation"><a class="monogram" href="#cv">MB</a><div><a href="#about">Research</a><a href="#publications">Publications</a><a href="#projects">Projects</a><a href="#education">Education</a><a href={profile.cv}>CV PDF</a></div></nav>
<header><img src={profile.image} alt={profile.name} width="96" height="96" /><div><h1>{profile.name}</h1><p>{profile.subtitle}</p><span>{profile.location}</span></div></header>
<div class="contacts"><a href={`mailto:${profile.email}`}>{profile.email}</a><a href={profile.scholar}>Google Scholar &nearr;</a><a href={profile.github}>GitHub &nearr;</a><a href={profile.x}>X @m__batis &nearr;</a></div>
<section id="about" aria-labelledby="about-title">
    <h2 id="about-title">Research</h2>
    <p class="intro">I study how the layout and indexing of compressed logs can speed up exact queries for debugging distributed systems.</p>
    <div class="about-topic">
        <h3>ECO · Event Count Optimizer for Compressed Log Archives</h3>
        <p>I built a Python optimizer for CLP-S that uses per-event statistics to skip archives. The index alone answered 96 of 240 queries across six held-out Loghub systems.</p>
        <p>Total query time fell by <strong>52.7%</strong> compared with the native CLP-S CLI, excluding index construction. All 6,000 timed runs returned exact counts.</p>
        <p>In a separate test with a Rust streaming reducer, a field check skipped 68 of 72 ordered archives. The speedup dropped from <strong>12.6×</strong> to 1.05× when I mixed the same records.</p>
        <p>I also tested six strategies in the C++ archive reader on 37.3 million records. Adaptive routing showed no consistent advantage over fixed two-level blocking.</p>
        <div class="links"><a href="https://log-eco.vercel.app/">Project website &nearr;</a><a href="https://github.com/batis1/ECO">Source code &nearr;</a></div>
    </div>
</section>
<section id="publications" aria-labelledby="publications-title">
<div class="section-heading"><h2 id="publications-title">Publications</h2><a href={profile.scholar}>Google Scholar &nearr;</a></div>
<p>My three first-author papers cover optimization, biomedical feature selection and image segmentation. I tested <a href="https://github.com/batis1/ACGRIME">ACGRIME &nearr;</a> on 29 benchmark functions and its binary variant on 22 datasets.</p>
{#each publications as publication}<article class="entry publication"><div class="date">{publication.year}</div><div><h3><a href={publication.link}>{publication.title} <span aria-hidden="true">&nearr;</span></a></h3><p class="muted">{publication.authors}</p><p class="muted">{publication.venue}</p></div></article>{/each}
</section>
<section id="education" aria-labelledby="education-title"><h2 id="education-title">Education</h2>{#each education as item}<article class="entry"><div class="date">{item.date}</div><div><h3>{item.degree}</h3><p>{item.school}</p><p class="muted">{item.location}</p>{#if item.detail}<p class="detail">{item.detail}</p>{/if}</div></article>{/each}</section>
<section id="projects" aria-labelledby="projects-title"><h2 id="projects-title">Projects</h2>{#each projects as project}<article class="entry"><div class="date">{project.date}</div><div><h3><a href={project.link}>{project.title} &nearr;</a></h3><p class="detail">{project.detail}</p></div></article>{/each}</section>
<section aria-labelledby="awards-title"><h2 id="awards-title">Honors & awards</h2>{#each awards as award}<div class="entry award"><div class="date">{award.date}</div><p>{award.title}</p></div>{/each}</section>
<section aria-labelledby="skills-title"><h2 id="skills-title">Skills & languages</h2><dl class="skills">{#each skillGroups as group}<div><dt>{group.category}</dt><dd>{group.skills}</dd></div>{/each}</dl></section>
<footer><span>Mohammed Batis</span><a href={profile.cv}>Download CV PDF &darr;</a><a href="#cv">Back to top &uarr;</a></footer>
</main>
<style>
:global(*) { box-sizing: border-box; }
:global(body) { overflow-x: clip; }
:global(html) { scroll-behavior: smooth; scroll-padding-top: 24px; }
:global(body) { margin: 0; background: #fffcf0; color: #261412; font-family: "Public Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; font-size: 16px; line-height: 1.6; letter-spacing: 0; -webkit-font-smoothing: antialiased; }
:global(a) { color: inherit; text-decoration: none; text-underline-offset: 4px; }
:global(a:hover) { text-decoration: underline; }
:global(a:focus-visible) { outline: 2px solid #326b85; outline-offset: 5px; border-radius: 2px; }
:global(::selection) { background: #d9edf6; color: #261412; }
.skip { position: fixed; top: 8px; left: 8px; padding: 8px 16px; background: #fffcf0; z-index: 5; transform: translateY(-160%); }
.skip:focus { transform: translateY(0); }
main { position: relative; max-width: 800px; margin: 0 auto; min-height: 100vh; }
main::before, main::after { content: ""; position: absolute; top: 0; bottom: 0; width: 1px; background: #e4e0d6; pointer-events: none; }
main::before { left: 16px; }
main::after { right: 16px; }
nav { display: flex; flex-wrap: wrap; gap: 12px 24px; align-items: center; justify-content: space-between; min-height: 64px; padding: 16px 32px; font-size: 13px; }
nav div { display: flex; flex-wrap: wrap; gap: 8px 24px; }
.monogram { font-weight: 700; font-size: 16px; }
header { display: flex; align-items: center; gap: 24px; padding: 48px 32px 32px; }
header img { width: 96px; height: 96px; flex-shrink: 0; border-radius: 50%; object-fit: cover; object-position: center top; mix-blend-mode: multiply; border: 1px solid #e4e0d6; }
h1 { font-size: 30px; line-height: 1.2; font-weight: 600; margin: 0 0 8px; text-wrap: balance; }
header p { margin: 0 0 4px; }
header span { color: #70665e; font-size: 14px; }
.contacts { display: grid; grid-template-columns: 1.35fr 1fr; gap: 12px 24px; padding: 20px 32px; font-size: 14px; }
.contacts a { width: fit-content; overflow-wrap: anywhere; }
section { padding: 30px 32px; }
.contacts, section, footer { position: relative; }
.contacts::before, section::before, footer::before { content: ""; display: block; position: absolute; top: 0; left: 50%; width: 100vw; transform: translateX(-50%); height: 32px; border-block: 1px solid #e4e0d6; background: repeating-linear-gradient(135deg, transparent 0 6px, #e4e0d680 6px 7px); pointer-events: none; }
.contacts { padding-top: 28px; }
footer { margin-top: 10px; }

h2 { font-size: 20px; line-height: 1.4; font-weight: 600; margin: 0 0 20px; }
.intro { margin: 0; max-width: 64ch; text-wrap: pretty; }
strong { font-weight: 600; }
.about-topic { margin-top: 24px; }
.about-topic p { margin: 10px 0; }
.links { display: flex; flex-wrap: wrap; gap: 8px 24px; margin-top: 16px; }
.links a, #publications p a { color: #225d76; font-weight: 600; }
.section-heading { display: flex; align-items: baseline; justify-content: space-between; gap: 16px; }
.section-heading > a { font-size: 13px; color: #70665e; }
.entry { display: grid; grid-template-columns: 116px minmax(0,1fr); gap: 20px; padding: 16px 0; }
.entry:last-child { padding-bottom: 0; }
.date { font-size: 13px; color: #70665e; padding-top: 2px; font-variant-numeric: tabular-nums; }
h3 { font-size: 16px; line-height: 1.5; font-weight: 600; margin: 0 0 5px; text-wrap: pretty; }
.entry p { margin: 3px 0 0; font-size: 14px; }
.entry .detail { margin-top: 8px; color: #70665e; text-wrap: pretty; }
.muted { color: #70665e; }
.publication { padding-block: 22px; }
.publication + .publication { border-top: 0; }
.award { padding-block: 9px; }
.award p { margin: 0; }
.skills { margin: 0; font-size: 14px; }
.skills div { display: grid; grid-template-columns: 160px minmax(0,1fr); gap: 20px; padding: 7px 0; }
.skills dt { color: #70665e; }
.skills dd { margin: 0; }
footer { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 16px; padding: 24px 32px; font-size: 12px; color: #70665e; }
@media (max-width: 560px) {
main::before { left: 4px; }
main::after { right: 4px; }
nav div { display: contents; }
nav div a:last-child { order: -1; margin-left: auto; }
.monogram { order: -2; }
nav { padding: 16px 20px; display: grid; grid-template-columns: repeat(4, auto); gap: 12px 6px; font-size: 12px; }
.monogram, nav div a:last-child { grid-column: span 2; }
header { padding: 32px 20px 24px; gap: 16px; } header img { width: 72px; height: 72px; }
h1 { font-size: 24px; } header p { font-size: 14px; } header span { font-size: 13px; }
.contacts { padding: 18px 20px; grid-template-columns: 1fr; gap: 10px; }
section { padding: 26px 20px; } .entry { grid-template-columns: 1fr; gap: 5px; }
.section-heading > a { font-size: 12px; }
.skills div { grid-template-columns: 1fr; gap: 2px; padding-block: 8px; }
footer { padding: 24px 20px; }
}
.contacts { padding-top: 50px; }
section { padding-top: 52px; }
footer { padding-top: 46px; }
@media (max-width: 560px) {
    .contacts { padding-top: 40px; }
    section { padding-top: 48px; }
}
@media (prefers-reduced-motion: reduce) { :global(html) { scroll-behavior: auto; } }
@media print { :global(body), main { background: white; } main { border: 0; } nav, .skip, footer { display: none; } section { padding-block: 18px; } .entry { break-inside: avoid; } }
</style>
