<script>
  import { onMount } from "svelte";

  import ArchiveCard from "./components/ArchiveCard.svelte";
  import AuthorPopup from "./components/AuthorPopup.svelte";
  import CollectionPopup from "./components/CollectionPopup.svelte";
  import data from "./data.js";
  import bios from "./bios";
  import collection from "./collection.js";

  let sortKey = null;
  let ascending = false;
  let search = "";
  let selectedType = "";
  let selectedTerms = new Set();
  let selectedLanguages = "";
  let selectedLoc = "";
  let selectedAuthor = null;
  let selectedAuthorFilter = "";
  let showPopup = false;
  let selectedCollection = null;
  let showCollectionPopup = false;

  let mounted = false;

  function shuffle(arr) {
    const a = [...arr];
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
  }

  const isFeatured = (d) => d.featured?.toLowerCase() === "yes";

  function interleave(featured, others, minGap = 1, maxGap = 2) {
    const out = [];
    let f = 0,
      o = 0;
    while (f < featured.length || o < others.length) {
      if (f < featured.length) out.push(featured[f++]);
      const gap = minGap + Math.floor(Math.random() * (maxGap - minGap + 1));
      for (let k = 0; k < gap && o < others.length; k++) out.push(others[o++]);
    }
    return out;
  }

  const currentYear = new Date().getFullYear();

  function recencyWeight(d) {
    const age = currentYear - Number(d.year);
    return age >= 0 && age <= 2 ? 4 - age : 1;
  }

  function weightedShuffle(arr, weightFn) {
    return arr
      .map((d) => ({ d, k: Math.random() ** (1 / weightFn(d)) }))
      .sort((a, b) => b.k - a.k)
      .map((x) => x.d);
  }

  const isRecent = (d) => {
    const age = currentYear - Number(d.year);
    return age >= 0 && age <= 2;
  };

  function recentFirst(arr) {
    return [
      ...weightedShuffle(arr.filter(isRecent), recencyWeight),
      ...shuffle(arr.filter((d) => !isRecent(d))),
    ];
  }

  const shuffledData = interleave(
    recentFirst(data.filter(isFeatured)),
    recentFirst(data.filter((d) => !isFeatured(d))),
  );

  onMount(() => {
    const params = new URLSearchParams(window.location.search);
    search = params.get("search") || "";

    selectedType = params.get("type") || "";
    selectedLanguages = params.get("lang") || "";
    selectedLoc = params.get("loc") || "";

    const terms = params.get("terms");
    selectedTerms = terms ? new Set(terms.split(",")) : new Set();

    const authorParam = params.get("author");
    if (authorParam) {
      handleAuthorClick(authorParam, true);
    }

    mounted = true;
  });

  export let author = "";
  export let coll = "";
  export let items = [];

  function handleAuthorClick(author, fromURL = false) {
    selectedAuthor = {
      name: author,
      bio: bios[author] || "Biography not available.",
      items: data.filter(
        (item) => Array.isArray(item.authors) && item.authors.includes(author),
      ),
    };
    showPopup = true;

    if (fromURL) {
      selectedAuthorFilter = author;
      search = "";
      selectedType = "";
      selectedLanguages = "";
      selectedLoc = "";
      selectedTerms = new Set();
    }
  }

  function handleCollectionClick(collectionName) {
    selectedCollection = {
      name: collectionName,
      coll: collection[collectionName] || "Description not available.",
      items: data.filter((item) => item.collection === collectionName),
    };
    showCollectionPopup = true;
  }

  function closePopup() {
    showPopup = false;
    selectedAuthor = null;
    showCollectionPopup = false;
    selectedCollection = null;
  }

  const allTypes = [...new Set(data.map((d) => d.type))].sort((a, b) =>
    a.localeCompare(b),
  );
  const allTerms = [...new Set(data.flatMap((d) => d.terms))];
  const visibleTerms = [
    "Traditional ecological knowledge",
    "Women rights",
    "Cartography studies",
  ];
  const allLanguages = [...new Set(data.flatMap((d) => d.languages))].sort(
    (a, b) => a.localeCompare(b),
  );
  const allLoc = [...new Set(data.flatMap((d) => d.location))].sort((a, b) =>
    a.localeCompare(b),
  );

  function toggle(set, val) {
    const next = new Set(set);
    next.has(val) ? next.delete(val) : next.add(val);
    return next;
  }

  $: filteredData = shuffledData.filter((item) => {
    const searchText = [
      item.title,
      item.authors?.join(" "),
      item.terms?.join(" "),
      item.languages?.join(" "),
      item.location?.join(" "),
      item.type,
      item.annotation,
    ]
      .join(" ")
      .toLowerCase();

    const matchSearch = !search || searchText.includes(search.toLowerCase());
    const matchType = !selectedType || item.type === selectedType;
    const matchTerms =
      !selectedTerms.size || item.terms.some((t) => selectedTerms.has(t));
    const matchLang =
      !selectedLanguages ||
      (Array.isArray(item.languages) &&
        item.languages.includes(selectedLanguages));
    const matchLoc =
      !selectedLoc ||
      (Array.isArray(item.location) && item.location.includes(selectedLoc));
    const matchAuthor =
      !selectedAuthorFilter ||
      (Array.isArray(item.authors) &&
        item.authors.includes(selectedAuthorFilter));

    return (
      matchSearch &&
      matchType &&
      matchTerms &&
      matchLang &&
      matchLoc &&
      matchAuthor
    );
  });

  $: sortedData = sortKey
    ? [...filteredData].sort((a, b) => {
        let valA = a[sortKey];
        let valB = b[sortKey];

        // Sort numbers numerically
        if (!isNaN(valA) && !isNaN(valB)) {
          return ascending ? valA - valB : valB - valA;
        }

        // Fallback to string sort
        valA = getSortValue(valA);
        valB = getSortValue(valB);
        return ascending ? valA.localeCompare(valB) : valB.localeCompare(valA);
      })
    : [...filteredData];

  function getSortValue(value) {
    if (Array.isArray(value)) return value.join(", ").toLowerCase();
    return (value ?? "").toString().toLowerCase();
  }

  function sortBy(key) {
    if (sortKey === key) {
      ascending = !ascending;
    } else {
      sortKey = key;
      ascending = true;
    }
  }

  function resetFilters() {
    search = "";
    selectedType = "";
    selectedTerms = new Set();
    selectedLanguages = "";
    selectedLoc = "";
    selectedAuthorFilter = "";
    selectedAuthor = null;
    selectedCollection = null;
    showPopup = false;
    showCollectionPopup = false;
  }

  $: if (mounted) updateURL();

  $: {
    search;
    selectedType;
    selectedLanguages;
    selectedLoc;
    selectedAuthorFilter;
    selectedTerms;

    if (mounted) {
      updateURL();
    }
  }

  function updateURL() {
    if (!mounted) return;

    const params = new URLSearchParams();

    if (search) params.set("search", search);
    if (selectedType) params.set("type", selectedType);
    if (selectedLanguages) params.set("lang", selectedLanguages);
    if (selectedLoc) params.set("loc", selectedLoc);
    if (selectedAuthorFilter) params.set("author", selectedAuthorFilter);

    if (selectedTerms.size > 0) {
      params.set("terms", Array.from(selectedTerms).join(","));
    }

    const query = params.toString();

    const url = query
      ? `${window.location.pathname}?${query}`
      : window.location.pathname;

    window.history.replaceState({}, "", url);
  }

  function printArchive() {
    const esc = (s) =>
      String(s ?? "").replace(
        /[&<>"]/g,
        (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" })[c],
      );

    const items = data.slice().sort((a, b) => Number(b.year) - Number(a.year));
    const years = [...new Set(items.map((d) => d.year))];
    const today = new Date().toLocaleDateString("en-GB", {
      day: "numeric",
      month: "long",
      year: "numeric",
    });

    const entry = (item) => {
      const featured = item.featured?.toLowerCase() === "yes";
      const authors = Array.isArray(item.authors)
        ? item.authors
            .map((a) => a?.trim())
            .filter(Boolean)
            .join(", ")
        : "";
      const title = item.url
        ? `<a href="${esc(item.url)}">${esc(item.title)}</a>`
        : esc(item.title);
      const img = item.featureImage
        ? `<img class="thumb" src="${esc(item.featureImage)}" alt="">`
        : "";
      const qr = item.url
        ? `<img class="qr" src="https://quickchart.io/qr?text=${encodeURIComponent(item.url)}&size=150&margin=0" alt="">`
        : `<span></span>`;

      return `
      <article class="entry${img ? " has-img" : ""}">
        ${img}
        <div class="body">
          <p class="meta">${esc(item.type)}</p>
          <h3>${title}</h3>
          ${featured && item.featureDescription ? `<p class="desc">${item.featureDescription}</p>` : ""}
          ${authors ? `<p class="with">With ${esc(authors)}</p>` : ""}
          ${item.collection ? `<p class="coll">${esc(item.collection)}</p>` : ""}
        </div>
        ${qr}
      </article>`;
    };

    // blocchi "piatti" (titolo anno + lavori): lo script li distribuisce nelle pagine
    const blocks = years
      .map(
        (y) =>
          `<h2 class="year">${esc(y)}</h2>` +
          items
            .filter((d) => d.year === y)
            .map(entry)
            .join(""),
      )
      .join("");

    const html = `<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Alessandro — Archive</title>
  <link href="https://fonts.googleapis.com/css2?family=Libertinus+Sans:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
  <style>
    @page { size: A4; margin: 0; }
    * { box-sizing: border-box; }
    html, body { margin: 0; }
    body {
      font-family: "Libertinus Sans", Georgia, sans-serif;
      font-size: 9.5pt; line-height: 1.35; color: #333;
      -webkit-print-color-adjust: exact; print-color-adjust: exact;
    }
    a { color: inherit; text-decoration: none; }
    p { margin: 0; }

    /* barra in alto */
    .toolbar {
      position: sticky; top: 0; z-index: 10;
      display: flex; justify-content: center; align-items: center; gap: 1rem;
      padding: 0.7rem; background: rgba(249, 250, 246, 0.96); border-bottom: 1px solid #ddd;
      font-size: 0.95rem; color: #666;
    }
    .toolbar button {
      padding: 0.45em 1.3em; border-radius: 10px; border: 1px solid #666;
      background: #f9faf6; font: inherit; color: #333; cursor: pointer;
    }
    .toolbar button:hover:not(:disabled) { background: #e6e6e6; color: #111; }    
    .toolbar button:disabled { opacity: 0.4; cursor: wait; }

    /* avviso durante la generazione */
    .loading {
      position: fixed; inset: 0; z-index: 5;
      display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 0.8rem;
      background: #e9e7e2; font-size: 1.3rem; font-style: italic; color: #555;
    }
    .loading::after {
      content: ""; width: 28px; height: 28px; border-radius: 50%;
      border: 2px solid #d0d0d0; border-top-color: #555;
      animation: spin 0.9s linear infinite;
    }
    @keyframes spin { to { transform: rotate(360deg); } }

    /* contenuto sorgente, fuori schermo finché non è impaginato */
    #source { position: absolute; left: -10000px; top: 0; width: 178mm; }

    /* pagina A4 */
    .page {
      position: relative; width: 210mm; height: 297mm;
      padding: 18mm 16mm 0; background: #fff; overflow: hidden;
    }
    .page .content { height: 255mm; overflow: hidden; }
    .page .footer {
      position: absolute; left: 16mm; right: 16mm; bottom: 11mm;
      display: flex; justify-content: space-between;
      font-size: 7.5pt; color: #999; border-top: 0.5px solid #ddd; padding-top: 2mm;
    }
    .page.first .footer { display: none; }

    /* copertina */
    .cover { height: 255mm; display: flex; flex-direction: column; justify-content: space-between; }
    .cover h1 {
      font-size: 54pt; font-style: italic; font-weight: 400; margin: 30mm 0 10mm;
      letter-spacing: 1px; -webkit-text-stroke: 1px #444; -webkit-text-fill-color: transparent;
    }
    .cover .lead { font-size: 14pt; line-height: 1.35; max-width: 125mm; color: #444; }
    .cover-foot {
      display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 6mm;
      border-top: 1px solid #ccc; padding-top: 4mm; font-size: 9pt; color: #666;
    }
    .cover-foot b { display: block; color: #333; margin-bottom: 1mm; }

    /* anni */
    h2.year {
      font-size: 22pt; font-weight: 400; font-style: italic; margin: 8mm 0 3mm;
      padding-bottom: 2mm; border-bottom: 1.5px solid #222;
      -webkit-text-stroke: 0.6px #444; -webkit-text-fill-color: transparent;
    }
    .cont { font-size: 8pt; font-style: italic; color: #999; padding-bottom: 1.5mm; border-bottom: 1.5px solid #222; }
    .content > :first-child { margin-top: 0; }

    /* singolo lavoro */
    .entry {
      display: grid; grid-template-columns: 1fr 15mm; gap: 5mm;
      padding: 3.5mm 0; border-bottom: 0.5px dotted #bbb;
    }
    .entry.has-img { grid-template-columns: 38mm 1fr 15mm; }
    .thumb { width: 38mm; height: 26mm; object-fit: cover; display: block; filter: grayscale(100%); }
    .qr { width: 15mm; height: 15mm; filter: grayscale(100%); }
    .meta { font-size: 7.5pt; text-transform: uppercase; letter-spacing: 0.08em; color: #888; margin-bottom: 1mm; }
    h3 { font-size: 13.5pt; font-style: italic; font-weight: 400; line-height: 1.1; margin: 0 0 1.5mm; color: #222; }
    .desc { font-size: 10pt; color: #555; margin-bottom: 1.5mm; }
    .with { font-size: 8.5pt; color: #666; }
    .coll {
      display: inline-block; margin-top: 1.5mm; padding: 0.4mm 2mm;
      font-size: 8pt; font-style: italic; background: #ececec; border-radius: 2px;
    }

    /* anteprima a schermo: fogli con bordo + guida dei margini */
    @media screen {
      body { background: #e6e6e6; }
      #pages { display: flex; flex-direction: column; align-items: center; gap: 10mm; padding: 10mm 0 20mm; }
      .page { border: 1px solid #b9b6ae; box-shadow: 0 3px 14px rgba(0, 0, 0, 0.12); }
      .page .content { outline: 1px dashed #d4d4d4; }
    }

    @media print {
      body { background: none; }
      .toolbar, .loading, #source { display: none !important; }
      .page { break-after: page; }
      .page:last-child { break-after: auto; }
    }
  </style>
</head>
<body>
  <div class="toolbar">
    <span id="status">Generating document…</span>
    <button id="print" disabled onclick="window.print()">🖨 Print / Save as PDF</button>
  </div>
  <div class="loading" id="loading">Generating document…</div>

  <div id="pages"></div>

  <div id="source">
    <section class="cover">
      <div>
        <h1>Alessandro</h1>
        <p class="lead">Cartographer, data storyteller and researcher working in solidarity with marginalized, traditional and Indigenous communities. I build maps, investigative platforms and participatory tools that put knowledge back in the hands of the people it belongs to.</p>
      </div>
      <div class="cover-foot">
        <p><b>Archive</b>${esc(years.at(-1))}–${esc(years[0])}<br>${items.length} works</p>
        <p><b>Get in touch</b>hello@alessandromusetta.com<br>alessandro.vado.li</p>
        <p><b>Printed</b>${today}</p>
      </div>
    </section>
    ${blocks}
  </div>

  <script>
    (function () {
      var pages = document.getElementById("pages");

      function newPage() {
        var p = document.createElement("div");
        p.className = "page";
        p.innerHTML = '<div class="content"></div><div class="footer"><span>Alessandro | Archive</span><span class="num"></span></div>';
        pages.appendChild(p);
        return p.querySelector(".content");
      }

      function paginate() {
        var blocks = Array.prototype.slice.call(document.getElementById("source").children);
        var content = newPage();
        var year = "";

        blocks.forEach(function (b) {
          if (b.classList.contains("cover")) {
            content.appendChild(b);
            content.parentNode.classList.add("first");
            content = newPage();
            return;
          }
          if (b.tagName === "H2") year = b.textContent;

          content.appendChild(b);
          if (content.scrollHeight <= content.clientHeight + 1) return;

          // non ci sta: nuova pagina
          content.removeChild(b);
          var orphan = content.lastElementChild;
          var next = newPage();
          if (orphan && orphan.tagName === "H2") {
            next.appendChild(orphan); // il titolo dell'anno non resta solo in fondo alla pagina
          } else if (b.tagName !== "H2") {
            var c = document.createElement("p");
            c.className = "cont";
            c.textContent = year + " — continued";
            next.appendChild(c);
          }
          next.appendChild(b);
          content = next;
        });

        var all = pages.querySelectorAll(".page");
        all.forEach(function (p, i) {
          p.querySelector(".num").textContent = (i + 1) + " / " + all.length;
        });

        document.getElementById("loading").remove();
        document.getElementById("status").textContent = all.length + " A4 pages";
        document.getElementById("print").disabled = false;
      }

      // aspetta immagini e font, altrimenti le misure sono sbagliate
      window.addEventListener("load", function () {
        (document.fonts ? document.fonts.ready : Promise.resolve()).then(paginate);
      });
    })();
  <\/script>
</body>
</html>`;

    const w = window.open("", "_blank");
    w.document.write(html);
    w.document.close();
  }
</script>

<div class="header-section" style="margin-bottom: 10vh;">
  <div class="header-title">
    <h1>
      <a href="/archive/" style="text-decoration:none; color:inherit;">
        Alessandro
      </a>
    </h1>
  </div>
  <div class="header-description" style="text-align: end;">
    <p>
      Cartographer, data storyteller and researcher working in solidarity with
      marginalized, traditional and Indigenous communities. I build maps,
      investigative platforms and participatory tools that put knowledge back in
      the hands of the people it belongs to.
    </p>
    <p style="font-size: 0.9rem;margin-top: 1rem;">
      hello@alessandromusetta.com
    </p>
  </div>
</div>

<!-- 
<div class="archive-section">
  <p>
    <b>Why an archive instead of a promo? </b><br />If you were expecting a
    promo, you've hit an archive. The archive is a personal, intimate,
    authentic, sentimental, non-romanticised, political, urgent, grave
    alternative to a promo, designed to learn about myself and inspire others to
    build together. Aimed at organise ideas, imagine new paths, celebrate fellow
    comrades and build bridges. It opposes the short and simple argument,
    requiring time and an exploratory strategy, along with a generous share of
    curiosity. Fair winds.
  </p>
  <p style="font-size: 0.9rem;">
    <b>Get in touch</b><br />hello@alessandromusetta.com <br /><a
      href="/archive/HgauJwTzvNjsxVS2P3oJX.asc">PGP KEY</a
    ><br />FINGERPRINT: D43A CD45 175E 79EA F11F D448 C90C 1302 EDCB 1889
    <br /><br />
  </p>
</div>
 -->

<div class="filters">
  <input type="text" placeholder="Search…" bind:value={search} />

  <select bind:value={selectedType}>
    <option value="">All Types</option>
    {#each allTypes as type}
      <option value={type}>{type}</option>
    {/each}
  </select>

  <div class="multi-select">
    <div class="filter-title">Featured terms:</div>
    {#each visibleTerms as term}
      <span
        class:selected={selectedTerms.has(term)}
        on:click={() => (selectedTerms = toggle(selectedTerms, term))}
      >
        {term}
      </span>
    {/each}
  </div>

  <select bind:value={selectedLanguages}>
    <option value="">All Languages</option>
    {#each allLanguages as lang}
      <option value={lang}>{lang}</option>
    {/each}
  </select>

  <select bind:value={selectedLoc}>
    <option value="">All Locations</option>
    {#each allLoc as loc}
      <option value={loc}>{loc}</option>
    {/each}
  </select>

  <button on:click={resetFilters}>Reset</button>
</div>

<main class="archive">
  <table>
    <thead>
      <tr>
        <th class="non-sortable">Collection</th>
        <th class="sortable" on:click={() => sortBy("type")}>
          Type <span>
            {sortKey === "type" ? (ascending ? "▲" : "▼") : "▲▼"}
          </span>
        </th>
        <th class="sortable" on:click={() => sortBy("terms")}>
          Terms <span>
            {sortKey === "terms" ? (ascending ? "▲" : "▼") : "▲▼"}
          </span>
        </th>
        <th class="sortable" on:click={() => sortBy("title")}>
          Title <span>
            {sortKey === "title" ? (ascending ? "▲" : "▼") : "▲▼"}
          </span>
        </th>
        <th class="non-sortable"> Co-actors</th>
        <th class="sortable" on:click={() => sortBy("year")}>
          Year<span>{sortKey === "year" ? (ascending ? "▲" : "▼") : "▲▼"}</span>
        </th>
        <th class="non-sortable">Annotation</th>
      </tr>
    </thead>
    <tbody>
      {#if sortedData.length > 0}
        {#each sortedData as item}
          <ArchiveCard
            {item}
            on:filterType={(e) => (selectedType = e.detail)}
            on:filterTerm={(e) =>
              (selectedTerms = toggle(selectedTerms, e.detail))}
            on:authorClick={(e) => handleAuthorClick(e.detail)}
            on:collectionClick={(e) => handleCollectionClick(e.detail)}
          />
        {/each}
      {:else}
        <tr>
          <td colspan="7">
            <div class="no-results">No results found.</div>
          </td>
        </tr>
      {/if}
    </tbody>
  </table>
</main>

{#if showPopup && selectedAuthor}
  <AuthorPopup
    author={selectedAuthor.name}
    bio={selectedAuthor.bio}
    items={selectedAuthor.items}
    onClose={closePopup}
  />
{/if}

{#if showCollectionPopup && selectedCollection}
  <CollectionPopup
    collection={selectedCollection.name}
    coll={selectedCollection.coll}
    items={selectedCollection.items}
    onClose={closePopup}
  />
{/if}

<div class="archive-section">
  <p>
    <b>Why an archive instead of a promo? </b><br />If you were expecting a
    promo, you've hit an archive. The archive is a personal, intimate,
    authentic, sentimental, non-romanticised, political, urgent, grave
    alternative to a promo, designed to learn about myself and inspire others to
    build together. Aimed at organise ideas, imagine new paths, celebrate fellow
    comrades and build bridges. It opposes the short and simple argument,
    requiring time and an exploratory strategy, along with a generous share of
    curiosity. Fair winds.
  </p>
  <p style="font-size: 0.9rem;">
    <b>Get in touch</b><br />hello@alessandromusetta.com <br /><a
      href="/archive/HgauJwTzvNjsxVS2P3oJX.asc"
    >
      PGP KEY
    </a><br />FINGERPRINT: D43A CD45 175E 79EA F11F D448 C90C 1302 EDCB 1889
    <br /><br />
  </p>
</div>

<div class="archive-section">
  <p>
    Some of the projects featured were built in solidarity and jointly with
    Indigenous, traditional and local communities between Latin America and
    Africa, with the purpose of raising awareness of their struggle for the
    cultural and biological survival. Any information and data rights on
    culture, cosmologic view, customary law, arts and crafts, tangible and
    intangible heritage, biodiversity, folklore and commons, remain with these
    Peoples.<br /><br />ALESSANDRO is committed to the development of new modes
    of collaboration, engagement, and partnership with Indigenous peoples for
    the care and stewardship of past and future heritage collections.
    <a
      target="_blank"
      href="https://localcontexts.org/notice/open-to-collaborate/"
    >
      Read more here
    </a>.
  </p>
  <p>
    Archive design is inspired by <a
      target="_blank"
      href="https://rectangle.design/"
    >
      Rectangle
    </a>
    studio. Code is published on
    <a target="_blank" href="https://github.com/lsnmst/archive">GitHub</a>. The
    answer to the question <i>Why an archive instead of a promo?</i> is inspired
    by
    <a target="_blank" href="https://silviolorusso.com/">Silvio Lorusso</a>'s
    words. I thank all the people I have met along the path and those I will
    meet. Archive update 11th June 2026.

    <br /><br /><br /><br />
    <button on:click={printArchive}>
      🖨 If you are looking for a portfolio,<br />please print the archive here
    </button>
  </p>
</div>

<style>
  .header-section {
    display: flex;
    flex-direction: row; /* Ensure horizontal layout */
    justify-content: space-between;
    align-items: flex-start;
    padding: 1rem 0.75rem;
    flex-wrap: nowrap; /* Prevent wrapping on wider screens */
    margin-bottom: 1rem;
    border-bottom: 1px #ccc solid;
  }

  .header-title,
  .header-description {
    flex: 1;
    max-width: 30%;
    padding: 0 10px 0 10px;
  }

  .header-title h1 {
    margin: 0;
    font-size: 2.2rem;
    font-style: italic;
    letter-spacing: 1px;
    -webkit-text-stroke-width: 1px;
    -webkit-text-stroke-color: #444;
    -webkit-text-fill-color: #f0f0f000;
  }

  .header-description p {
    margin: 0;
    font-size: 1.1rem;
    color: #444;
    line-height: 1.2rem;
  }

  .archive-section {
    display: flex;
    flex-direction: row; /* Ensure horizontal layout */
    justify-content: space-around;
    align-items: flex-start;
    padding: 1rem 5rem;
    flex-wrap: nowrap; /* Prevent wrapping on wider screens */
    margin-top: 1rem;
    margin-bottom: 2rem;
  }

  .archive-section p {
    font-size: 1rem;
    line-height: 1rem;
    color: #444;
    max-width: 40vh;
  }

  .archive-section a {
    font-weight: 300;
    text-decoration: underline;
  }

  .archive {
    padding: 0 1em;
    max-width: 100%;
    overflow-x: auto;
    box-sizing: border-box;
    font-family: "Libertinus Sans", sans-serif;
    font-style: normal;
    background-color: #f9faf6;
    text-align: center;
    margin-bottom: 4rem;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.95rem;
  }

  th {
    user-select: none;
    padding: 0.75rem 1rem;
    border-bottom: 2px solid #000;
    font-weight: normal;
    font-size: 0.85rem;
    color: #222;
    white-space: nowrap;
  }

  th.sortable {
    cursor: pointer;
  }

  th.sortable:hover {
    background-color: #f2e4ff;
  }

  th.non-sortable {
    pointer-events: none;
    cursor: default;
    background-color: transparent;
  }

  th span {
    font-size: 0.7em;
    margin-left: 0.25em;
    -webkit-text-fill-color: #ffffff;
    -webkit-text-stroke-width: 1px;
    -webkit-text-stroke-color: rgb(170, 169, 169);
  }

  th:hover {
    background-color: #f0f0f0;
  }

  .filters {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-bottom: 1rem;
    color: #222;
    align-items: center; /* vertical centering */
    justify-content: center; /* horizontal centering */
    text-align: center;
  }

  .filters input,
  .filters select {
    padding: 0.5rem;
    font-size: 0.9rem;
    border: 1px solid #ccc;
    border-radius: 4px;
  }

  .filters button {
    padding: 0.4em 0.75em;
    border-radius: 10px;
    background-color: #f0f0f0;
    cursor: pointer;
    transition: all 0.2s ease;
    font-size: 0.85rem;
    user-select: none;
    border: 1px #a255e9 solid;
  }
  .filters button:hover {
    background-color: #f2e4ff;
    color: #a255e9;
  }

  .archive-section button {
    padding: 0.4em 0.75em;
    border-radius: 10px;
    background-color: #f9faf6;
    cursor: pointer;
    transition: all 0.2s ease;
    font-size: 0.85rem;
    user-select: none;
    border: 1px #a255e9 solid;
  }
  .archive-section button:hover {
    background-color: #f2e4ff;
    color: #a255e9;
  }

  .multi-select {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    align-items: center;
  }

  .multi-select .filter-title {
    font-weight: bold;
    margin-right: 0.5rem;
    color: #333;
  }

  .multi-select span {
    padding: 0.4em 0.75em;
    border-radius: 10px;
    background-color: #f0f0f0;
    cursor: pointer;
    transition: all 0.2s ease;
    font-size: 0.85rem;
    user-select: none;
  }

  .multi-select span.selected {
    background-color: #264653;
    color: white;
    border-color: #264653;
  }

  .multi-select span:hover {
    background-color: #f2e4ff;
    color: #a255e9;
  }

  .no-results {
    text-align: center;
    padding: 2rem;
    color: #666;
    font-style: italic;
  }

  @media screen and (max-width: 768px) {
    .archive {
      width: 98vh;
      width: 98vw;
      padding: 0 !important;
    }
    table {
      min-width: 100vw !important;
    }
    tbody {
      max-width: 100vw !important;
    }
    thead {
      display: none;
    }
    .multi-select {
      display: none;
    }
    .header-section {
      margin-top: 0;
      flex-direction: column;
    }
    .header-title,
    .header-description {
      max-width: 100%;
      display: unset;
      text-align: start !important;
    }
    .archive-section {
      margin-top: 0;
      flex-direction: column;
      padding: 1rem 2rem;
    }
    .filters button {
      padding: 0.75em 0.75em;
    }
  }
</style>
