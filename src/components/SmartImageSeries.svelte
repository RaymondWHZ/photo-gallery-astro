<script lang="ts">
  import type { Action } from "svelte/action";
  import Tag from "./Tag.svelte";

  interface Props {
    additionalClasses?: string;
    image: string;
    alt: string;
    priority?: boolean;
    sizes?: string;
    widths?: number[];
    defaultWidth?: number;
  }

  const {
    additionalClasses = "",
    image,
    alt,
    priority = false,
    sizes = "100vw",
    widths = [480, 800, 1200, 1600, 2000],
    defaultWidth = 1600,
  }: Props = $props();

  const microSrc = $derived(`${image}&width=200`);
  const fullSrc = $derived(`${image}&width=${defaultWidth}`);
  const srcSet = $derived(
    widths.map((w) => `${image}&width=${w} ${w}w`).join(", "),
  );

  let loaded = $state(false);
  let showLoading = $state(false);

  const trackLoad: Action<HTMLImageElement> = (el) => {
    if (el.complete && el.naturalWidth > 0) {
      loaded = true;
      return;
    }

    const onDone = () => {
      loaded = true;
    };

    el.addEventListener("load", onDone, { once: true });
    el.addEventListener("error", onDone, { once: true });

    return {
      destroy() {
        el.removeEventListener("load", onDone);
        el.removeEventListener("error", onDone);
      },
    };
  };

  $effect(() => {
    if (loaded) {
      showLoading = false;
      return;
    }

    const timeout = setTimeout(() => {
      if (!loaded) {
        showLoading = true;
      }
    }, 500);

    return () => {
      clearTimeout(timeout);
    };
  });
</script>

<div class={`relative overflow-clip ${additionalClasses}`}>
  {#if showLoading}
    <div
      class="pointer-events-none absolute inset-0 flex items-center justify-center"
      role="status"
    >
      <Tag>IMAGE LOADING ...</Tag>
    </div>
  {/if}
  <!-- Lightweight micro image reserves intrinsic aspect ratio when CMS omits pixel dimensions -->
  <img
    src={microSrc}
    alt=""
    aria-hidden="true"
    loading={priority ? "eager" : "lazy"}
    decoding="async"
    class="block h-auto w-full opacity-0"
  />
  <img
    use:trackLoad
    src={fullSrc}
    srcset={srcSet}
    {sizes}
    {alt}
    fetchpriority={priority ? "high" : undefined}
    loading={priority ? "eager" : "lazy"}
    decoding="async"
    class="absolute inset-0 block h-full w-full"
  />
</div>
