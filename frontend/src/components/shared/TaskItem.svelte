<script lang="ts">
  import type { Task } from '../../lib/api';

  let {
    task,
    onToggle,
    disabled = false,
  }: {
    task: Task;
    onToggle?: (task: Task, done: boolean) => void;
    disabled?: boolean;
  } = $props();
  const done = $derived(task.status === 'done');

  function handleChange(event: Event) {
    const input = event.currentTarget as HTMLInputElement;
    const next = input.checked;
    input.checked = done;
    onToggle?.(task, next);
  }

  const prioLabel = $derived(task.priority === 3 ? '高' : task.priority === 2 ? '中' : '低');
  const prioClass = $derived(
    task.priority === 3 ? 'p-high' : task.priority === 2 ? 'p-mid' : 'p-low'
  );
  const meta = $derived(task.track_name ?? '');
</script>

<label class="task-item" class:done>
  <input type="checkbox" checked={done} aria-label={task.title}
    disabled={disabled || !onToggle} onchange={handleChange} />
  <span class="task-title">{task.title}</span>
  {#if meta}<span class="task-meta">{meta}</span>{/if}
  <span class="badge {prioClass}">{prioLabel}</span>
</label>

<style>
  .task-item {
    display: flex;
    align-items: center;
    gap: var(--sp-3);
    padding: var(--sp-3) var(--sp-4);
    border-radius: var(--r-md);
    background: var(--c-surface);
    border: 1px solid var(--c-border);
    cursor: pointer;
    transition: background var(--t-fast);
  }
  .task-item:hover { background: var(--c-surface-2); }
  .task-item input { flex: 0 0 18px; width: 18px; height: 18px; accent-color: var(--c-primary); }
  .task-title { flex: 1; min-width: 0; font-weight: 500; overflow-wrap: anywhere; }
  .task-meta { max-width: 34%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-size: var(--fs-micro); color: var(--c-text-3); background: var(--c-bg); padding: 2px 8px; border-radius: 999px; }
  .badge { flex-shrink: 0; }
  .done .task-title { text-decoration: line-through; color: var(--c-text-3); }
  .p-high { background: #fee2e2; color: #b91c1c; }
  .p-mid  { background: #fef3c7; color: #b45309; }
  .p-low  { background: #eef0f6; color: var(--c-text-2); }
</style>
