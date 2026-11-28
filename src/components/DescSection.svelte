<script lang="ts">
  import type { Work } from "@/utils/cms";

  interface Props {
    work: Work;
    statusDescription?: string;
    wide?: boolean;
    maxWidthClass?: string;
  }

  const {
    work,
    statusDescription = "",
    wide = false,
    maxWidthClass = "",
  }: Props = $props();
</script>

{#if statusDescription}
  <p class="text-muted text-xs">{statusDescription}</p>
{/if}

<div
  class={wide
    ? "flex flex-col gap-3 md:flex-row md:flex-wrap md:items-baseline md:gap-x-6"
    : "flex flex-col gap-3"}
>
  <h1 class="text-3xl">{work.title}</h1>
  <ul
    class="flex flex-row flex-wrap gap-2 text-base"
    aria-label="Camera exposure settings"
  >
    <li>{work.shutter}</li>
    <li>f/{work.aperture}</li>
    <li>{work.iso}</li>
  </ul>
</div>

<p class={`text-muted text-xs leading-relaxed ${maxWidthClass}`}>
  {work.description}
</p>
