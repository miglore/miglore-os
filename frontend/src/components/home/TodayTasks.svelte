<script lang="ts">
  import TaskItem from '../shared/TaskItem.svelte';
  import type { Task } from '../../lib/api';

  let {
    tasks,
    onToggle,
    disabled = false,
  }: {
    tasks: Task[];
    onToggle?: (task: Task, done: boolean) => void;
    disabled?: boolean;
  } = $props();

  const sorted = $derived(
    tasks.filter((task) => task.status === 'todo' || task.status === 'in_progress').sort(
      (a, b) => b.priority - a.priority || (a.due_date ?? '').localeCompare(b.due_date ?? '')
    )
  );
</script>

<section class="today">
  <div class="section-head">
    <h2 class="section-title">今日待办</h2>
    <span class="count">{sorted.length} 项待完成</span>
  </div>

  <div class="task-list">
    {#if sorted.length === 0}
      <div class="today-empty">今天已清空 🎉 可以休息或规划明天</div>
    {:else}
      {#each sorted as t (t.id)}
        <TaskItem task={t} onToggle={onToggle} {disabled} />
      {/each}
    {/if}
  </div>
</section>

<style>
  .today { flex: 1; min-width: 0; }
  .task-list { display: flex; flex-direction: column; gap: var(--sp-3); }
  .today-empty {
    padding: var(--sp-5);
    text-align: center;
    color: var(--c-text-2);
    background: var(--c-surface);
    border: 1px dashed var(--c-border);
    border-radius: var(--r-lg);
  }
  .count { color: var(--c-text-2); font-size: var(--fs-small); }
</style>
