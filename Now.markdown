---
layout: page
title: Now
permalink: /Now/
---
Updated 11 Nov, 2026 on a hot evening in Dar es Salaam.

# Saanjha 
A lot of this year has been about setting up an ecological repository and syntropic agroforestry project with my family in rural Gujarat. It has been a fun and rewarding journey with many ups and downs.


# Building an online identity
I set up my first intentionally public instagram account (@kabirontap) and discovered how hard it is to "make content". I quickly lost steam and am yet to find it again.


# AI
I have been loving the latest model updates over the past year, and am bullish on AI's transformational power in myself and society at large. At the same time my p(doom) is non zero and my timelines are short, idk how it all pans out.


# Tanzania!
I have spent over a month here in Tanzania since the beginning of October, and I am completely shocked by how (missing the forest for the trees) my image of Africa was. Despite many close friends (and my girlfriend) being from various parts of the continent, tons of youtube,  nothing could have prepared me for the reality of it. It's incredible and amazing. (More in notes)

# Body
After a shoulder injury on a trip to Goa, i have spent the last year really bummed about not going to the gym. but I'm way better now, and should be back soon hell yea

# Music
[last.fm](https://www.last.fm/user/rudrakabir) is basically a direct conduit into what the inside of my head feels like which is kinda wack if you ask me.

I am really enjoying Sabrina Carpenter right now, as well as the movie album from Lakshya.

<section class="now-media" id="now-lastfm-widget" aria-labelledby="now-songs">
  <div class="media-heading">
    <h3 id="now-songs">Recently played</h3>
    <a href="https://www.last.fm/user/rudrakabir" aria-label="View my listening history on Last.fm">Last.fm <span aria-hidden="true">↗</span></a>
  </div>
  <ol class="lastfm-items" aria-label="Recent completed scrobbles"></ol>
  <p class="lastfm-status" role="status"></p>
</section>
<style>
  .now-media { margin: 1.75rem 0 2rem; }
  .now-media .media-heading { display: flex; align-items: baseline; justify-content: space-between; gap: 1rem; margin-bottom: .9rem; }
  .now-media .media-heading h3 { margin: 0; }
  .now-media .media-heading a { white-space: nowrap; font-size: .94rem; }
  .now-media .lastfm-items, .now-media .trakt-items { display: grid; gap: 1rem; padding: 0; margin: 0; list-style: none; }
  .now-media .lastfm-items { grid-template-columns: repeat(5, minmax(0, 1fr)); }
  .now-media .trakt-items { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.5rem; }
  .now-media .media-entry { display: grid; align-content: start; gap: .65rem; min-width: 0; line-height: 1.35; overflow-wrap: anywhere; }
  .now-media .lastfm-items li { position: relative; }
  .now-media .lastfm-items a::after { content: ""; position: absolute; inset: 0; }
  .now-media .lastfm-items a:focus-visible::after { outline: 2px solid currentColor; outline-offset: 4px; }
  .now-media .artwork { min-width: 0; width: 100%; overflow: hidden; display: grid; place-items: center; aspect-ratio: 1; background: #f1f1f1; color: #666; }
  .now-media .artwork img { min-width: 0; min-height: 0; width: 100%; height: 100%; object-fit: cover; }
  .now-media .artwork:empty::before { content: "♫"; font-size: 1.5rem; }
  .now-media .media-title { font-weight: 550; }
  .now-media .media-meta, .now-media time { display: block; color: #595959; font-size: .9rem; margin-top: .2rem; }
  .now-media .watch { grid-template-columns: minmax(0, 34%) minmax(0, 1fr); align-items: center; gap: 1rem; }
  .now-media .watch .artwork { aspect-ratio: 2 / 3; }
  .now-media .watch .artwork:empty::before { content: "▷"; }
  .now-media .watch .media-title { font-size: 1.125rem; }
  .now-media time { font-size: .85rem; margin-top: .5rem; }
  .now-media .lastfm-status:empty { display: none; }
  .now-media .lastfm-status { margin-top: .75rem; }
  @media (max-width: 680px) {
    .now-media .lastfm-items, .now-media .trakt-items { grid-template-columns: 1fr; }
    .now-media .media-entry, .now-media .watch { grid-template-columns: clamp(76px, 23vw, 100px) minmax(0, 1fr); align-items: center; gap: 1rem; }
    .now-media .media-heading h3 { font-size: 1.3rem; }
  }
</style>
<script>
async function loadNowFeed(url, render, unavailable) {
  const key = 'now-v1:' + url;
  for (let attempt = 0; attempt < 2; attempt++) {
    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), 6500);
    try {
      const response = await fetch(url, {
        credentials: 'omit', cache: 'no-cache', signal: controller.signal
      });
      if (!response.ok) {
        if (response.status === 429 || response.status === 403) break;
        throw new Error('HTTP ' + response.status);
      }
      const data = await response.json();
      render(data);
      try { localStorage.setItem(key, JSON.stringify({ saved: Date.now(), data })); } catch (_) {}
      return;
    } catch (_) {
      console.warn('Now feed unavailable or invalid', url, attempt + 1);
    } finally {
      clearTimeout(timer);
    }
    if (!attempt) await new Promise(resolve => setTimeout(resolve, 800));
  }
  try {
    const cached = JSON.parse(localStorage.getItem(key));
    if (cached && Number.isFinite(cached.saved) && Date.now() - cached.saved < 7 * 86400000) {
      render(cached.data);
      unavailable('Showing saved history from ' + new Date(cached.saved).toLocaleDateString() + '.');
      return;
    }
  } catch (_) {}
  unavailable();
}
(() => {
  const widget = document.getElementById('now-lastfm-widget');
  const target = widget.querySelector('.lastfm-items');
  const status = widget.querySelector('.lastfm-status');
  const feed = 'https://raw.githubusercontent.com/rudrakabir/LastFM-Embed/main/lastfm_data.json';
  function safeURL(value, hosts) {
    if (typeof value !== 'string') return null;
    try {
      const url = new URL(value);
      return url.protocol === 'https:' && hosts.includes(url.hostname) &&
        !url.username && !url.password && !url.port && !url.search && !url.hash ? url : null;
    } catch (_) { return null; }
  }
  function card(item) {
    if (!item || typeof item.title !== 'string' || !item.title.trim() ||
        typeof item.artist !== 'string' || !item.artist.trim() ||
        typeof item.album !== 'string' || !Number.isSafeInteger(item.played_at) || item.played_at <= 0) {
      throw new Error('Invalid scrobble');
    }
    const link = safeURL(item.url, ['www.last.fm', 'last.fm']);
    if (!link || !link.pathname.startsWith('/music/')) throw new Error('Invalid track link');
    const row = document.createElement('li');
    row.className = 'media-entry';
    const cover = document.createElement('span');
    cover.className = 'artwork';
    row.append(cover);
    const art = safeURL(item.image, ['lastfm.freetls.fastly.net']);
    if (art && !art.pathname.includes('2a96cbd8b46e442fc41c2b86b821562f')) {
      const image = document.createElement('img');
      image.alt = '';
      image.width = image.height = 140;
      image.loading = 'lazy';
      image.referrerPolicy = 'no-referrer';
      image.addEventListener('error', () => image.remove(), { once: true });
      image.src = art.href;
      cover.append(image);
    }
    const details = document.createElement('div');
    details.className = 'lastfm-details';
    const title = document.createElement('a');
    title.className = 'media-title';
    title.href = link.href;
    // Keep full credits available even when a featured-artist suffix is long.
    title.textContent = item.title.replace(/\s+[([](?:feat\.?|ft\.?)\s+.+[)\]]$/i, '') || item.title;
    title.title = item.title + (item.album ? ' — ' + item.album : '');
    title.setAttribute('aria-label', title.title);
    const meta = document.createElement('div');
    meta.className = 'media-meta';
    meta.textContent = item.artist;
    details.append(title, meta);
    row.append(details);
    return row;
  }
  loadNowFeed(feed, data => {
    if (data.version !== 1 || data.user !== 'rudrakabir' || !Array.isArray(data.items) || data.items.length !== 5) {
      throw new Error('Invalid feed');
    }
    target.replaceChildren(...data.items.map(card));
  }, message => { status.textContent = message || 'Recent tracks are temporarily unavailable.'; });
})();
</script>


# Reading
I am working my way through Human Universals, by Donald Brown. I came across it from the wikipedia article on Human Universals, which I thought was really interesting. Basically, there are certain things that cultures develop independently, called universals. 

<div markdown="0">
  <a class="twitter-timeline" data-height="450" href="https://x.com/rudrakabir">
    Posts by @rudrakabir
  </a>
  <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>
</div>


## X-risk
I am really obsessing over the current issues around the existential risks that are facing humanity right now. We have never been more able to wipe ourselves off the face off the planet, and that this can now be done _on accident_ scares me. 

Includes but not limited to climate change, AI S-risk, and of course the usual suspects of war famine and pestilence.




<section class="now-media" id="now-trakt-widget" aria-labelledby="now-watches">
  <div class="media-heading">
    <h3 id="now-watches">Recently watched</h3>
    <a href="https://trakt.tv/users/rudrakabir/history" aria-label="View my watch history on Trakt">Trakt <span aria-hidden="true">↗</span></a>
  </div>
  <div class="trakt-items"></div>
</section>
<script>
(() => {
  const target = document.querySelector('#now-trakt-widget .trakt-items');
  const feed = 'https://raw.githubusercontent.com/rudrakabir/Trakt-Embed/main/trakt_data.json';
  const dateFormat = new Intl.DateTimeFormat(undefined, {
    day: 'numeric', month: 'short', year: 'numeric', timeZone: 'UTC'
  });
  function card(item) {
    if (!item || typeof item.title !== 'string' || !item.title.trim() ||
        item.date_precision !== 'day' || !/^\d{4}-\d{2}-\d{2}$/.test(item.watched_at)) {
      throw new Error('Invalid Trakt feed entry');
    }
    const watched = new Date(item.watched_at);
    if (Number.isNaN(watched.valueOf()) || watched.toISOString().slice(0, 10) !== item.watched_at) {
      throw new Error('Invalid Trakt watch date');
    }
    const row = document.createElement('div');
    row.className = 'media-entry watch';
    const cover = document.createElement('span');
    cover.className = 'artwork';
    row.append(cover);
    if (typeof item.poster === 'string' && /^https:\/\/image\.tmdb\.org\/t\/p\/w200\/[A-Za-z0-9_.-]+$/.test(item.poster)) {
      const image = document.createElement('img');
      image.width = 120;
      image.height = 180;
      image.addEventListener('error', () => image.remove(), { once: true });
      image.alt = '';
      image.loading = 'lazy';
      image.src = item.poster;
      cover.append(image);
    }
    const details = document.createElement('div');
    const title = document.createElement('div');
    title.className = 'media-title';
    title.textContent = item.title;
    const meta = document.createElement('div');
    meta.className = 'media-meta';
    if (item.type === 'episodes') {
      const code = Number.isInteger(item.season) && Number.isInteger(item.number)
        ? 'S' + item.season + ' E' + item.number : 'Episode';
      meta.textContent = code + (typeof item.episode === 'string' ? ' · ' + item.episode : '');
    } else {
      meta.textContent = 'Film' + (Number.isInteger(item.year) ? ' · ' + item.year : '');
    }
    const time = document.createElement('time');
    time.dateTime = item.watched_at;
    time.textContent = dateFormat.format(watched);
    details.append(title, meta, time);
    row.append(details);
    return row;
  }
  loadNowFeed(feed, data => {
    if (data.version !== 1 || !Array.isArray(data.items) || data.items.length !== 2) {
      throw new Error('Invalid Trakt feed');
    }
    const cards = ['episodes', 'movies'].map(type => card(data.items.find(item => item?.type === type)));
    target.replaceChildren(...cards);
  }, message => {
    if (message) target.append(message);
    else target.textContent = 'Recent watch history is temporarily unavailable.';
  });
})();
</script>

Inspired by [sive.rs](https://sive.rs/now) but with my own spin on it. 
