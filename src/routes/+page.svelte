<script lang="ts">
import type { PageData } from './$types'
import { copyToClipboard } from '$lib/clipboard'

let { data }: { data: PageData } = $props()

const site = $derived(data.site)
const posts = $derived(data.posts)
const projects = $derived(site?.projects ?? [])
const tech = $derived(site?.tech ?? {})
const links = $derived(site?.links ?? [])
const role = $derived(site?.role ?? 'Title')
const name = $derived(site?.name ?? 'Anon')
const email = $derived(site?.email ?? 'hello@domain.dev')
const status = $derived(site?.status ?? 'Backend delivery, data systems, and integrations')
const resumeLink = $derived(site?.resume_link ?? 'https://resume.raafat.io')
const commissionLink = $derived(site?.commission_link ?? 'https://vertex.raafat.io')
const year = new Date().getFullYear()

let emailCopied = $state(false)

async function copyEmail() {
  const success = await copyToClipboard(email)
  if (success) {
    emailCopied = true
    setTimeout(() => {
      emailCopied = false
    }, 2000)
  } else {
    window.location.href = `mailto:${email}`
  }
}
</script>

<svelte:head>
  <title>{name} | {role}</title>
  <meta name="description" content="{name} - {role}. {status}" />
  <meta property="og:title" content="{name} | {role}" />
  <meta property="og:description" content="{name} - {role}. {status}" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary" />
  <meta name="twitter:title" content="{name} | {role}" />
  <meta name="twitter:description" content="{name} - {role}. {status}" />
</svelte:head>

<a class="skip-link" href="#intro">Skip to content</a>
<main class="page">
  <header class="top-bar reveal" style="--delay: 0.05s">
    <div class="brand">std-folio</div>
    <nav class="nav-links" aria-label="Primary">
      <a href="#intro">Intro</a>
      <a href="#projects">Projects</a>
      <a href="#blogs">Blogs</a>
      <a href="#connect">Connect</a>
    </nav>
  </header>

  <section id="intro" class="intro reveal" style="--delay: 0.1s" aria-labelledby="intro-title">
    <div class="intro-title">{name}</div>
    <dl class="intro-meta">
      <div class="intro-meta-item">
        <span class="mono">{role}</span>
      </div>
    </dl>

    <div class="intro-status">
      <div class="status-split mono">
        <a class="status-action" href={`mailto:${email}`} title="Open email client">
          {email}
        </a>
        <button
          class="status-action-btn"
          type="button"
          onclick={copyEmail}
          title="Copy email to clipboard"
          aria-label="Copy email address"
        >
          {emailCopied ? 'COPIED!' : 'COPY'}
        </button>
      </div>
      <a class="status mono" href={resumeLink} target="_blank" rel="noreferrer">RESUME</a>
      <a
        class="status status-cta mono"
        href={commissionLink}
        target="_blank"
        rel="noreferrer"
        title="Commission an app, website, backend or system through Vertex"
      >
        COMMISSION WORK <span aria-hidden="true">↗</span>
      </a>
    </div>
  </section>

  <section id="projects" class="projects reveal" style="--delay: 0.16s" aria-labelledby="projects-title">
    <header class="section-header">
      <span class="section-index" aria-hidden="true">01</span>
      <h2 id="projects-title">PROJECTS</h2>
    </header>
    <ol class="projects-list">
      {#each projects as project, i}
        <li class="projects-item">
          <a
            class="projects-name"
            href={project.link}
            target="_blank"
            rel="noreferrer"
            aria-label={`Visit ${(project.name ?? 'project').toString()}`}
          >
            {(project.name ?? 'untitled')}
            <span aria-hidden="true">↗</span>
          </a>
          <div class="projects-desc">{project.desc}</div>
          {#if project.stack?.length}
            <ul class="projects-stack" aria-label={`${project.name ?? 'Project'} tech stack`}>
              {#each project.stack as technology}
                <li>
                  {#if tech[technology]}
                    <a
                      href={tech[technology]}
                      target="_blank"
                      rel="noreferrer"
                      aria-label={`${technology} website (opens in a new tab)`}
                    >{technology}</a>
                  {:else}
                    <span>{technology}</span>
                  {/if}
                </li>
              {/each}
            </ul>
          {/if}
        </li>
      {/each}
    </ol>
  </section>

  <section id="blogs" class="blogs reveal" style="--delay: 0.22s" aria-labelledby="blogs-title">
    <header class="section-header">
      <span class="section-index" aria-hidden="true">02</span>
      <h2 id="blogs-title">BLOGS</h2>
      <a class="status mono rss-badge" href="/rss.xml" target="_blank" rel="noreferrer" title="RSS Feed">
        RSS
      </a>
    </header>
    <ul class="blogs-list">
      {#if posts.length}
        {#each posts as post}
          <li>
            <a class="blogs-item" href={`/blog/${post.slug}/`}>
              <span class="blogs-date">{post.date}</span>
              <span class="blogs-title">{post.name}</span>
              <span class="blogs-summary">{post.desc}</span>
            </a>
          </li>
        {/each}
      {:else}
        <li class="blogs-empty">No blog entries yet.</li>
      {/if}
    </ul>
  </section>

  <section class="terminal reveal" style="--delay: 0.28s" aria-labelledby="system-logs-title">
    <h2 id="system-logs-title" class="terminal-header">about this portfolio</h2>
    <p class="terminal-note">
      This portfolio is a self-developed project.
      <br>
      Its content is fully represented as JSON data and rendered by the site.
      <br>
      you can view the current live json <a href="https://raafat.io/data/site.json" target="_blank" rel="noreferrer">data here</a>.
      <br>
      <br>
      or the project <a href="https://github.com/RaafatTurki/stdfolio" target="_blank" rel="noreferrer">source code here</a>
    </p>
  </section>

  <footer id="connect" class="footer reveal" style="--delay: 0.34s">
    <div>{year} {name}. I make computers do stuff.</div>
    <nav class="footer-links" aria-label="Footer">
      {#each links as link}
        <a href={link.url} target="_blank" rel="noreferrer">{link.label}</a>
      {/each}
    </nav>
  </footer>
</main>
