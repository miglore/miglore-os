<script lang="ts">
  const NAV = [
    { href: '#/', label: '首页' },
    { href: '#/learning', label: '学习' },
    { href: '#/lab', label: 'Lab' },
    { href: '#/career', label: '求职' },
    { href: '#/projects', label: '项目' },
    { href: '#/tasks', label: '任务' },
    { href: '#/journal', label: '日志' },
    { href: '#/blog', label: 'Blog' },
  ];

  let route = $state(window.location.hash || '#/');

  $effect(() => {
    const onHash = () => {
      route = window.location.hash || '#/';
    };
    window.addEventListener('hashchange', onHash);
    return () => window.removeEventListener('hashchange', onHash);
  });

  // route 是 $state，模板调用时自动追踪依赖，无需 $derived
  const active = (href: string) =>
    route === href || (href !== '#/' && route.startsWith(`${href}/`));
</script>

<header class="header">
  <div class="header-inner">
    <a class="logo" href="#/">
      <span class="logo-mark">M</span>
      <span class="logo-text">Miglore OS</span>
    </a>

    <nav class="nav" aria-label="主导航">
      {#each NAV as item (item.href)}
        <a
          class="nav-link"
          class:is-active={active(item.href)}
          aria-current={active(item.href) ? (route === item.href ? 'page' : 'location') : undefined}
          href={item.href}
        >{item.label}</a>
      {/each}
    </nav>

  </div>
</header>

<style>
  .header {
    position: sticky;
    top: 0;
    z-index: 50;
    background: rgba(244, 245, 250, 0.82);
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    border-bottom: 1px solid var(--c-border);
  }
  .header-inner {
    max-width: var(--page-max);
    margin: 0 auto;
    min-height: var(--header-h);
    padding: 0 var(--sp-5);
    display: flex;
    align-items: center;
    gap: var(--sp-6);
  }
  .logo {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    gap: var(--sp-2);
    font-weight: 700;
    font-size: 1.05rem;
    letter-spacing: -0.02em;
  }
  .logo-mark {
    width: 30px;
    height: 30px;
    border-radius: 9px;
    background: var(--grad-brand);
    color: #fff;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 0.95rem;
    box-shadow: var(--shadow-sm);
  }
  .nav {
    display: flex;
    gap: var(--sp-1);
    flex: 1;
  }
  .nav-link {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 44px;
    padding: 4px 12px;
    white-space: nowrap;
    border-radius: 999px;
    font-size: var(--fs-small);
    font-weight: 500;
    color: var(--c-text-2);
    transition: background var(--t-fast), color var(--t-fast);
  }
  .nav-link:hover { color: var(--c-text); background: var(--c-surface); }
  .nav-link.is-active { color: var(--c-primary); background: var(--c-primary-soft); font-weight: 600; }
  .nav-link:focus-visible { outline: 2px solid var(--c-primary); outline-offset: -3px; }
  @media (max-width: 700px) {
    .header-inner { display: block; padding-top: var(--sp-2); }
    .nav {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 0 var(--sp-1);
      margin: var(--sp-1) 0;
    }
    .nav-link { padding-inline: var(--sp-1); }
  }
</style>
