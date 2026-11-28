<script lang="ts">
  import type { Work } from "@/utils/cms";

  interface Props {
    work: Work;
    maxWidthClass?: string;
  }

  const { work, maxWidthClass = "" }: Props = $props();
</script>

<p class={`text-muted text-xs leading-relaxed italic ${maxWidthClass}`}>
  Shot on {work.date} at {work.locationName}
  <br />
  with {work.deviceName}
  {#if work.lensName}+ {work.lensName}{/if}
</p>
<p class="font-reenie-beanie text-3xl">Raymond Wu</p>
