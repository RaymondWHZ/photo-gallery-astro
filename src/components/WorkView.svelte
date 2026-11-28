<script lang="ts">
  import type { Work } from "@/utils/cms";
  import MetaSection from "@/components/MetaSection.svelte";
  import DescSection from "@/components/DescSection.svelte";
  import SmartImageSeries from "./SmartImageSeries.svelte";

  interface Props {
    work: Work;
    statusDescription?: string;
    onmouseenterimage?: () => void;
    onmouseleaveimage?: () => void;
  }

  const {
    statusDescription = "",
    work,
    onmouseenterimage,
    onmouseleaveimage,
  }: Props = $props();

  const imageSizes = $derived.by(() => {
    switch (work.display) {
      case "top":
        return "(max-width: 1080px) 100vw, 1000px";
      case "middle":
        return "(max-width: 767px) 100vw, (max-width: 1023px) 60vw, 42dvh";
      case "right":
        return "(max-width: 767px) 100vw, 600px";
      default:
        return "(max-width: 767px) 100vw, 720px";
    }
  });
</script>

{#key work.id}
  <div class="flex h-full flex-col items-center justify-center">
    {#if work.display === "top"}
      <div class="flex w-full flex-col items-start gap-8">
        <a
          href={`/image/${work.id}`}
          target="_blank"
          rel="noopener noreferrer"
          data-astro-prefetch="false"
          aria-label={`View full-size photograph: ${work.title}`}
          class="block w-full"
          onmouseenter={onmouseenterimage}
          onmouseleave={onmouseleaveimage}
        >
          <SmartImageSeries
            additionalClasses="w-full"
            image={work.image}
            alt={work.title}
            sizes={imageSizes}
            priority
          />
        </a>
        <div class="flex w-full max-w-[500px] flex-col items-start gap-3">
          <DescSection {work} {statusDescription} wide />
          <MetaSection {work} />
        </div>
      </div>
    {:else if work.display === "right"}
      <div
        class="grid w-full grid-cols-1 gap-8 md:grid-cols-[minmax(0,350px)_minmax(0,1fr)] md:items-end lg:gap-10"
      >
        <a
          href={`/image/${work.id}`}
          target="_blank"
          rel="noopener noreferrer"
          data-astro-prefetch="false"
          aria-label={`View full-size photograph: ${work.title}`}
          class="block w-full md:order-2 md:max-w-[80dvh] md:justify-self-end"
          onmouseenter={onmouseenterimage}
          onmouseleave={onmouseleaveimage}
        >
          <SmartImageSeries
            additionalClasses="w-full"
            image={work.image}
            alt={work.title}
            sizes={imageSizes}
            priority
          />
        </a>
        <div class="flex flex-col items-start gap-3 md:order-1">
          <DescSection
            {work}
            {statusDescription}
            wide
            maxWidthClass="md:max-w-[350px]"
          />
          <MetaSection {work} />
        </div>
      </div>
    {:else if work.display === "middle"}
      <div
        class="grid w-full grid-cols-1 gap-8 md:grid-cols-[minmax(0,350px)_minmax(0,1fr)] md:items-end lg:grid-cols-[minmax(0,250px)_minmax(0,42dvh)_minmax(0,250px)] lg:items-stretch lg:justify-between lg:gap-10"
      >
        <a
          href={`/image/${work.id}`}
          target="_blank"
          rel="noopener noreferrer"
          data-astro-prefetch="false"
          aria-label={`View full-size photograph: ${work.title}`}
          class="row-start-1 block w-full md:col-start-2 md:row-span-2 md:row-start-1 md:max-w-[80dvh] md:justify-self-end lg:col-start-2 lg:row-span-1 lg:row-start-1 lg:max-w-[42dvh] lg:self-center"
          onmouseenter={onmouseenterimage}
          onmouseleave={onmouseleaveimage}
        >
          <SmartImageSeries
            additionalClasses="w-full"
            image={work.image}
            alt={work.title}
            sizes={imageSizes}
            priority
          />
        </a>
        <div
          class="row-start-2 flex flex-col items-start gap-3 md:col-start-1 md:row-start-1 lg:col-start-1 lg:row-start-1 lg:self-start"
        >
          <DescSection
            {work}
            {statusDescription}
            maxWidthClass="md:max-w-[350px] lg:max-w-[250px]"
          />
        </div>
        <div
          class="row-start-3 flex flex-col items-start gap-3 md:col-start-1 md:row-start-2 lg:col-start-3 lg:row-start-1 lg:self-end"
        >
          <MetaSection {work} maxWidthClass="lg:max-w-[250px]" />
        </div>
      </div>
    {:else}
      <div
        class="flex w-full flex-col gap-8 md:flex-row md:items-end md:justify-between lg:gap-10"
      >
        <a
          href={`/image/${work.id}`}
          target="_blank"
          rel="noopener noreferrer"
          data-astro-prefetch="false"
          aria-label={`View full-size photograph: ${work.title}`}
          class="block w-full md:min-w-0 md:max-w-[110dvh] md:flex-1"
          onmouseenter={onmouseenterimage}
          onmouseleave={onmouseleaveimage}
        >
          <SmartImageSeries
            additionalClasses="w-full"
            image={work.image}
            alt={work.title}
            sizes={imageSizes}
            priority
          />
        </a>
        <div class="flex flex-col items-start gap-3 md:shrink-0">
          <DescSection
            {work}
            {statusDescription}
            maxWidthClass="md:max-w-[250px]"
          />
          <MetaSection {work} />
        </div>
      </div>
    {/if}
  </div>
{/key}
