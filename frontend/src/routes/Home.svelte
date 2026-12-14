<script lang="ts">
  import { onMount } from 'svelte';
  import { api, type DashboardData, type Task } from '../lib/api';
  import Hero from '../components/home/Hero.svelte';
  import ContinueLearning from '../components/home/ContinueLearning.svelte';
  import LearningProgress from '../components/home/LearningProgress.svelte';
  import FeaturedProjects from '../components/home/FeaturedProjects.svelte';
  import TodayTasks from '../components/home/TodayTasks.svelte';
  import RecentActivity from '../components/home/RecentActivity.svelte';
  import CareerStatus from '../components/home/CareerStatus.svelte';

  let d = $state<DashboardData | null>(null);
  let loadError = $state(false);
  let taskError = $state(false);
  let loading = $state(false);
  let saving = $state(false);
  const modules = [
    { href: '#/learning', label: '学习', hint: '继续当前路线' },
    { href: '#/lab', label: 'Linux Lab', hint: '查看练习' },
    { href: '#/projects', label: '项目', hint: '查看进度与成果' },
    { href: '#/career', label: '求职', hint: '查看投递与面试' },
  ];

  onMount(() => { void load(); });

  async function load() {
    if (loading) return;
    loading = true;
    try {
      d = (await api.get<{ data: DashboardData }>('/api/dashboard')).data;
      loadError = false;
    } catch {
      loadError = true;
    } finally {
      loading = false;
    }
  }

  async function handleTaskToggle(task: Task, done: boolean) {
    if (saving || loading) return;
    saving = true;
    taskError = false;
    try {
      await api.patch(`/api/tasks/${task.id}`, { status: done ? 'done' : 'todo' });
      // Reflect a confirmed write even when the subsequent refresh fails.
      if (done && d) {
        d.today_tasks = d.today_tasks.filter((t) => t.id !== task.id);
        d.continue_learning = d.continue_learning.filter((t) => t.id !== task.id);
      }
      await load();
    } catch {
      taskError = true;
    } finally {
      saving = false;
    }
  }
</script>

<div class="page">
  {#if d?.hero}
    <Hero hero={d.hero} />
  {:else}
    <section class="welcome">
      <p>个人工作台</p>
      <h1>Miglore OS</h1>
      <p>在这里继续学习、练习 Linux，或查看你的项目。</p>
    </section>
  {/if}

  <nav class="module-grid" aria-label="快捷入口">
    {#each modules as module (module.href)}
      <a class="module" href={module.href}>
        <span class="module-title">{module.label}<span aria-hidden="true">↗</span></span>
        <span class="module-hint">{module.hint}</span>
      </a>
    {/each}
  </nav>

  {#if loadError}
    <div class="notice">
      <p role="status">{d ? '刷新失败，当前显示上次加载的数据。' : '暂时无法加载工作台数据。你仍可使用上方的快捷入口。'}</p>
      <button type="button" class="retry" disabled={loading || saving} onclick={load}>重新加载</button>
    </div>
  {/if}

  {#if d}
    <div class="two-col">
      <div class="task-panel">
        {#if taskError}
          <p class="task-error" role="alert">未能确认任务已保存，请重试。</p>
        {/if}
        <TodayTasks tasks={d.today_tasks} onToggle={handleTaskToggle} disabled={saving || loading} />
      </div>
      <RecentActivity logs={d.recent_activity} />
    </div>

    <ContinueLearning tasks={d.continue_learning} />
    <LearningProgress skills={d.learning_progress} />
    <FeaturedProjects projects={d.featured_projects} />
    <CareerStatus stats={d.career_status} />
  {:else if !loadError}
    <div class="loading" role="status">
      <p>正在加载工作台…</p>
      <div class="skeleton" aria-hidden="true"></div>
    </div>
  {/if}
</div>

<style>
  .welcome {
    padding: clamp(1.5rem, 5vw, 3rem);
    margin: var(--sp-6) 0 var(--sp-5);
    border-radius: var(--r-lg);
    background: var(--grad-hero);
    color: #fff;
  }
  .welcome h1 { font-size: var(--fs-title); line-height: 1.15; margin: var(--sp-2) 0; }
  .module-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: var(--sp-3);
    margin: var(--sp-5) 0 var(--sp-6);
  }
  .module {
    display: grid;
    gap: var(--sp-1);
    padding: var(--sp-3) var(--sp-4);
    background: var(--c-surface);
    border: 1px solid var(--c-border);
    border-radius: var(--r-md);
    overflow-wrap: anywhere;
  }
  .module:hover, .module:focus-visible { border-color: var(--c-primary); }
  .module-title { display: flex; justify-content: space-between; gap: var(--sp-1); font-weight: 700; }
  .module-title span { color: var(--c-primary); }
  .module-hint { color: var(--c-text-2); font-size: var(--fs-small); }
  .two-col {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--sp-5);
    margin-bottom: var(--sp-7);
    align-items: start;
  }
  .task-panel { min-width: 0; }
  .loading, .notice { margin: var(--sp-5) 0; }
  .loading .skeleton { height: 120px; margin-top: var(--sp-2); }
  .notice, .task-error {
    padding: var(--sp-3) var(--sp-4);
    background: var(--c-surface);
    border: 1px solid var(--c-border);
    border-radius: var(--r-md);
  }
  .task-error { margin-bottom: var(--sp-3); color: #b91c1c; }
  .retry { min-height: 44px; font-weight: 700; color: var(--c-primary); }
  .retry:disabled { opacity: .55; cursor: wait; }
  @media (max-width: 760px) {
    .two-col { grid-template-columns: minmax(0, 1fr); }
    .module-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  }
  @media (prefers-reduced-motion: reduce) {
    .loading .skeleton { animation: none; }
  }
</style>
