<script lang="ts">
  import {
    initBooleanFilterFromUrl,
    setBooleanUrlParam,
  } from '../utils/url-filter-state';

  import Badge from './Badge.svelte';

  import type { CampaignStatus } from '@achm/schemas';

  interface PlotlineItem {
    slug: string;
    title: string;
    cardText: string | undefined;
    campaignStatus: CampaignStatus;
  }

  interface Props {
    plotlines: PlotlineItem[];
  }

  const { plotlines }: Props = $props();

  let showInactive = $state(initBooleanFilterFromUrl('show-inactive'));

  $effect(() => {
    setBooleanUrlParam('show-inactive', showInactive);
  });

  const inactiveCount = $derived(
    plotlines.filter((p) => p.campaignStatus === 'inactive').length,
  );

  const visible = $derived(
    plotlines.filter((p) => showInactive || p.campaignStatus !== 'inactive'),
  );
</script>

<div class="field show-inactive-field">
  <label class="checkbox">
    <input type="checkbox" bind:checked={showInactive} />
    View inactive ({inactiveCount})
  </label>
</div>

{#if visible.length === 0}
  <p>No plotlines found.</p>
{/if}

<section class="columns is-multiline">
  {#each visible as plotline (plotline.slug)}
    <div class="column is-one-third">
      <a href={`/gm-reference/plotlines/${plotline.slug}`} class="box">
        <h2 class="title is-3">{plotline.title}</h2>
        {#if plotline.campaignStatus === 'inactive'}
          <div class="inactive-badge"><Badge color="gray">inactive</Badge></div>
        {/if}
        {#if plotline.cardText}
          <p>{plotline.cardText}</p>
        {/if}
      </a>
    </div>
  {/each}
</section>

<style>
  .show-inactive-field .checkbox {
    font-size: 0.875rem;
  }

  /* Mirrors Card.astro so the cards look the same as before */
  h2.title.is-3 {
    margin-top: 0;
    margin-bottom: 0.25rem;
    text-align: center;
  }

  a.box {
    display: block;
    color: inherit;
    text-decoration: none;
    text-align: center;
  }

  .inactive-badge {
    margin-bottom: 0.5rem;
  }
</style>
