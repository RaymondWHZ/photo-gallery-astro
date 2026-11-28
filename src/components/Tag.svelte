<script lang="ts">
  import type { Action } from "svelte/action";
  import type { Snippet } from "svelte";

  interface Props {
    disabled?: boolean;
    x?: number;
    y?: number;
    className?: string;
    children: Snippet;
  }

  const { disabled = false, x, y, className = "", children }: Props = $props();

  const isFloating = $derived(x !== undefined && y !== undefined);

  const trackPosition: Action<
    HTMLElement,
    { x?: number; y?: number } | undefined
  > = (node, coords) => {
    const apply = (next?: { x?: number; y?: number }) => {
      if (next?.x !== undefined && next?.y !== undefined) {
        node.style.setProperty("--tag-x", `${next.x}px`);
        node.style.setProperty("--tag-y", `${next.y}px`);
      }
    };
    apply(coords);
    return {
      update: apply,
    };
  };
</script>

<span
  use:trackPosition={{ x, y }}
  aria-hidden={isFloating ? "true" : undefined}
  class={`inline-block px-1.5 py-1 text-xs ${
    disabled ? "bg-tag-disabled text-tag-ink" : "bg-tag text-tag-ink"
  } ${isFloating ? "floating-tag pointer-floating-tag" : ""} ${className}`}
>
  {@render children()}
</span>
