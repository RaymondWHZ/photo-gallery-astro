<script lang="ts">
  import WorkView from "./WorkView.svelte";
  import Tag from "./Tag.svelte";
  import type { Work } from "@/utils/cms";
  import type { Action } from "svelte/action";
  import { onMount } from "svelte";

  interface Props {
    statusDescription?: string;
    feed: Work[];
    mode?: "feed" | "single";
  }

  const { statusDescription = "", feed, mode = "feed" }: Props = $props();

  let index = $state(0);
  let mounted = $state(false);
  let canGoBack = $state(false);

  let innerWidth = $state(0);
  let mouseX = $state(0);
  let mouseY = $state(0);
  let mouseIn = $state(false);
  let mouseOnImage = $state(false);

  const hasNext = $derived(index < feed.length - 1);
  const hasPrev = $derived(index > 0);
  const mouseInRightHalf = $derived(mouseX > innerWidth / 2);

  onMount(() => {
    mounted = true;
    canGoBack = window.history.length > 1;
  });

  function goNext() {
    if (hasNext) index++;
  }

  function goPrev() {
    if (hasPrev) index--;
  }

  function goBack() {
    if (window.history.length > 1) {
      window.history.back();
    } else {
      window.location.href = "/collections";
    }
  }

  const canvasNavigation: Action<HTMLElement> = (node) => {
    let pointerDownTime = 0;

    const onPointerDown = (e: PointerEvent) => {
      if (e.pointerType !== "mouse" || e.button !== 0) return;
      pointerDownTime = Date.now();
    };

    const onPointerUp = (e: PointerEvent) => {
      if (e.pointerType !== "mouse" || e.button !== 0) return;
      if (Date.now() - pointerDownTime > 200) return;
      if (window.getSelection()?.toString()) return;

      const target = e.target as HTMLElement | null;
      if (target?.closest("a, button")) return;

      if (mode === "feed") {
        if (e.clientX > innerWidth / 2) {
          goNext();
        } else {
          goPrev();
        }
      } else if (mode === "single") {
        goBack();
      }
    };

    const onPointerMove = (e: PointerEvent) => {
      if (e.pointerType !== "mouse") return;
      mouseX = e.clientX;
      mouseY = e.clientY;
      mouseIn = true;
    };

    const onPointerLeave = () => {
      mouseIn = false;
    };

    node.addEventListener("pointerdown", onPointerDown);
    node.addEventListener("pointerup", onPointerUp);
    node.addEventListener("pointermove", onPointerMove);
    node.addEventListener("pointerleave", onPointerLeave);

    return {
      destroy() {
        node.removeEventListener("pointerdown", onPointerDown);
        node.removeEventListener("pointerup", onPointerUp);
        node.removeEventListener("pointermove", onPointerMove);
        node.removeEventListener("pointerleave", onPointerLeave);
      },
    };
  };
</script>

<svelte:window
  bind:innerWidth
  onkeydown={(e) => {
    if (mode !== "feed") return;
    if (e.key === "ArrowRight") goNext();
    if (e.key === "ArrowLeft") goPrev();
  }}
/>

<svelte:head>
  {#if mounted && hasNext}
    <link
      rel="preload"
      as="image"
      href={`${feed[index + 1].image}&width=200`}
      fetchpriority="low"
    />
    <link
      rel="preload"
      as="image"
      href={`${feed[index + 1].image}&width=1600`}
      fetchpriority="low"
    />
  {/if}
</svelte:head>

<div
  use:canvasNavigation
  class="px-safe-screen flex w-full flex-1 flex-col items-center"
>
  <div class="max-w-content mb-4 flex w-full flex-wrap items-center gap-2">
    {#if mode === "feed"}
      <div class="feed-controls">
        <button
          type="button"
          onclick={goPrev}
          disabled={!hasPrev}
          class={`px-2 py-1 text-xs ${
            hasPrev
              ? "bg-tag text-tag-ink cursor-pointer"
              : "bg-tag-disabled text-tag-ink cursor-not-allowed"
          }`}
        >
          <span aria-hidden="true">←</span> Previous work
        </button>
        <button
          type="button"
          onclick={goNext}
          disabled={!hasNext}
          class={`px-2 py-1 text-xs ${
            hasNext
              ? "bg-tag text-tag-ink cursor-pointer"
              : "bg-tag-disabled text-tag-ink cursor-not-allowed"
          }`}
        >
          Next work <span aria-hidden="true">→</span>
        </button>
      </div>
    {:else if mode === "single"}
      <div class="feed-controls">
        <button
          type="button"
          onclick={goBack}
          class="bg-tag text-tag-ink cursor-pointer px-2 py-1 text-xs"
        >
          {canGoBack ? "Return" : "All collections"}
          <span aria-hidden="true">↵</span>
        </button>
      </div>
    {/if}
  </div>

  <div class="max-w-content bg-surface flex w-full flex-1 flex-col">
    <WorkView
      {statusDescription}
      work={feed[index]}
      onmouseenterimage={() => (mouseOnImage = true)}
      onmouseleaveimage={() => (mouseOnImage = false)}
    />
  </div>
</div>

{#if mouseIn}
  {#if mouseOnImage}
    <Tag x={mouseX} y={mouseY}>CLICK TO VIEW LARGE IMAGE「」</Tag>
  {:else if mode === "feed"}
    {#if mouseInRightHalf}
      {#if hasNext}
        <Tag x={mouseX} y={mouseY}>CLICK HERE TO VIEW NEXT →</Tag>
      {:else}
        <Tag disabled x={mouseX} y={mouseY}>YOU'VE REACHED THE END!</Tag>
      {/if}
    {:else if hasPrev}
      <Tag x={mouseX} y={mouseY}>CLICK HERE TO VIEW PREVIOUS ←</Tag>
    {:else}
      <Tag disabled x={mouseX} y={mouseY}>
        NO PREVIOUS; CLICK RIGHT HALF TO VIEW NEXT
      </Tag>
    {/if}
  {:else if mode === "single" && canGoBack}
    <Tag x={mouseX} y={mouseY}>CLICK HERE TO RETURN ↵</Tag>
  {/if}
{/if}
