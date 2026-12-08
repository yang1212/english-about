<template>
  <div class="sites-page">
    <main class="page-container sites-main">
      <header class="sites-hero">
        <p class="sites-kicker">More Projects</p>
        <h1 class="sites-title">Site Portfolio</h1>
        <p class="sites-desc">
          A growing portfolio of independent web tools and content sites — from AI image browsing and copy-ready symbols
          to fonts, emoji packs, casual puzzles, and wallpaper utilities. Each project is built to be simple, useful,
          and ready to open in one click.
        </p>
      </header>

      <section class="sites-grid">
        <a
          v-for="site in sites"
          :key="site.url"
          :href="site.url"
          class="site-card"
          target="_blank"
          rel="noopener noreferrer"
        >
          <div class="site-card-top">
            <span class="site-icon" aria-hidden="true">
              <i :class="site.icon"></i>
            </span>
            <span class="site-arrow"><i class="fas fa-arrow-right"></i></span>
          </div>
          <h2 class="site-name">{{ site.name }}</h2>
          <p class="site-blurb">{{ site.blurb }}</p>
          <p class="site-url">{{ site.url }}</p>
        </a>
      </section>
    </main>
  </div>
</template>

<script>
export default {
  name: 'SitesPage',
  data() {
    return {
      sites: [
        {
          name: 'AI Gallery',
          url: 'https://ai-yu.org/',
          icon: 'fas fa-images',
          blurb: 'Browse curated AI-generated artwork in a clean gallery layout. Discover styles, collect favorites, and explore visual ideas without signing up.'
        },
        {
          name: 'Simbolos Aesthetic',
          url: 'https://simbolos.beauty/',
          icon: 'fas fa-magic',
          blurb: 'Hand-picked aesthetic symbols for social posts, bios, and design drafts. Copy what you need in one tap and keep your text looking intentional.'
        },
        {
          name: 'pastesymbols',
          url: 'https://pastesymbols.com/',
          icon: 'fas fa-paste',
          blurb: 'A fast symbol library for everyday writing — arrows, stars, bullets, and more. Search, copy, and paste symbols without digging through character maps.'
        },
        {
          name: 'Cutefont',
          url: 'https://fontcute.com/',
          icon: 'fas fa-font',
          blurb: 'Cute and decorative font styles for titles, nicknames, and playful branding. Preview looks quickly and reuse them across posts and designs.'
        },
        {
          name: 'MoonEmojis',
          url: 'https://moonemojis.com/',
          icon: 'fas fa-moon',
          blurb: 'Moon-inspired emoji sets for night themes, soft aesthetics, and chat stickers. Grab a constellation of expressions ready to paste anywhere.'
        },
        {
          name: 'kaomojifaces',
          url: 'https://kaomojifaces.com/',
          icon: 'fas fa-smile',
          blurb: 'Classic Japanese-style kaomoji faces for comments, messages, and captions. Find the right mood — happy, shy, dramatic — and copy it instantly.'
        },
        {
          name: 'watersortpuzzle',
          url: 'https://watersortpuzzle.org/',
          icon: 'fas fa-tint',
          blurb: 'Sort colored water into matching tubes in this calm puzzle game. Short sessions, rising difficulty, and a relaxing break from busy screens.'
        },
        {
          name: 'cutecoloringpages',
          url: 'https://cutecoloringpages.net/',
          icon: 'fas fa-paint-brush',
          blurb: 'Adorable printable and online coloring pages for kids and casual creatives. Pick a theme, color digitally, or print for offline downtime.'
        },
        {
          name: 'phonewallpapersize',
          url: 'https://phonewallpapersize.com/',
          icon: 'fas fa-mobile-alt',
          blurb: 'Quick reference for phone wallpaper sizes across popular devices. Check dimensions before cropping so wallpapers fit cleanly without stretch.'
        }
      ]
    }
  }
}
</script>

<style scoped>
.sites-page {
  --purple: #9154cf;
  --purple-light: #a366d6;
  --text-primary: #1e1b4b;
  --text-secondary: #64748b;
  min-height: calc(100vh - 64px);
  padding: 5.5rem 0 3rem;
  background:
    radial-gradient(ellipse 80% 50% at 50% -10%, rgba(145, 84, 207, 0.08), transparent),
    #f0f2f8;
}

.page-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 0.8rem;
}

.sites-hero {
  margin-bottom: 1.75rem;
}

.sites-kicker {
  margin: 0 0 0.4rem;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--purple);
}

.sites-title {
  margin: 0 0 0.65rem;
  font-size: clamp(1.6rem, 4vw, 2.1rem);
  font-weight: 800;
  letter-spacing: -0.03em;
  color: var(--text-primary);
}

.sites-desc {
  margin: 0;
  max-width: 40rem;
  font-size: 0.95rem;
  line-height: 1.65;
  color: var(--text-secondary);
}

.sites-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.1rem;
}

.site-card {
  display: flex;
  flex-direction: column;
  padding: 1.25rem;
  border-radius: 1rem;
  text-decoration: none;
  color: inherit;
  background: rgba(255, 255, 255, 0.9);
  border: 1px solid rgba(226, 232, 240, 0.95);
  box-shadow: 0 2px 10px rgba(30, 27, 75, 0.05);
  transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
}

.site-card:hover {
  transform: translateY(-4px);
  border-color: rgba(145, 84, 207, 0.22);
  box-shadow: 0 12px 28px rgba(145, 84, 207, 0.12);
}

.site-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.85rem;
}

.site-icon {
  width: 2.4rem;
  height: 2.4rem;
  border-radius: 0.65rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  background: linear-gradient(145deg, #a366d6, #9154cf);
  box-shadow: 0 4px 12px rgba(145, 84, 207, 0.28);
}

.site-arrow {
  width: 1.75rem;
  height: 1.75rem;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 0.65rem;
  color: #94a3b8;
  background: #f1f5f9;
  transition: background 0.2s, color 0.2s;
}

.site-card:hover .site-arrow {
  background: var(--purple);
  color: #fff;
}

.site-name {
  margin: 0 0 0.4rem;
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text-primary);
}

.site-blurb {
  margin: 0 0 0.75rem;
  flex: 1;
  font-size: 0.85rem;
  line-height: 1.55;
  color: var(--text-secondary);
}

.site-url {
  margin: 0;
  font-size: 0.78rem;
  color: var(--purple);
  word-break: break-all;
}

@media (max-width: 1024px) {
  .sites-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .sites-page {
    padding-top: 5rem;
  }

  .sites-grid {
    grid-template-columns: 1fr;
  }
}
</style>
