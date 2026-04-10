<template>
    <section class="superlatives-section">
      <h2>Superlatives</h2>
  
      <div v-if="loading" class="loading">Loading superlatives...</div>
      <div v-else-if="error" class="error">
        {{ error }}
      </div>
  
      <div v-else class="superlatives-grid">
        <article class="super-card">
          <div class="badge-placeholder"></div>
          <p class="super-label">Most Broadway Credits</p>
          <h3 class="super-name">
            {{ superlatives?.mostBroadwayCredits?.actor || "—" }}
          </h3>
          <p class="super-value">
            {{ superlatives?.mostBroadwayCredits?.broadwayCount || 0 }} shows
          </p>
        </article>
  
        <article class="super-card super-card--span">
          <p class="super-label">Longest Law &amp; Order Span</p>
          <h3 class="super-name">
            {{ superlatives?.longestSpan?.actor || "—" }}
          </h3>
  
          <div class="span-visual">
            <div class="span-line"></div>
          </div>
  
          <div class="span-meta">
            <span>{{ superlatives?.longestSpan?.firstYear || "—" }}</span>
            <span class="span-years">
              {{ superlatives?.longestSpan?.spanYears || 0 }} years
            </span>
            <span>{{ superlatives?.longestSpan?.lastYear || "—" }}</span>
          </div>
        </article>
  
        <article class="super-card">
          <div class="badge-placeholder"></div>
          <p class="super-label">Top Crossover Actor</p>
          <h3 class="super-name">
            {{ superlatives?.topCrossoverActor?.actor || "—" }}
          </h3>
          <p class="super-value">
            {{ superlatives?.topCrossoverActor?.seriesCount || 0 }} series
          </p>
        </article>
  
        <article class="super-card">
          <div class="badge-placeholder"></div>
          <p class="super-label">Chameleon Actor</p>
          <h3 class="super-name">
            {{ superlatives?.chameleonActor?.actor || "—" }}
          </h3>
          <p class="super-value">
            {{ superlatives?.chameleonActor?.characterCount || 0 }} characters
          </p>
        </article>
  
        <article class="super-card">
          <div class="badge-placeholder"></div>
          <p class="super-label">Most Broadway-Packed Episode</p>
          <h3 class="super-name">
            {{ superlatives?.mostBroadwayPackedEpisode?.title || "—" }}
          </h3>
          <p class="super-subvalue">
            {{ superlatives?.mostBroadwayPackedEpisode?.show || "" }}
          </p>
          <p class="super-value">
            {{ superlatives?.mostBroadwayPackedEpisode?.actorCount || 0 }} actors
          </p>
        </article>
      </div>
    </section>
  </template>
  
  <script setup>
  import { useActorStats } from "@/utils/useActorStats";
  
  const { superlatives, loading, error } = useActorStats();
  </script>
  
  <style scoped>
  .superlatives-section {
    padding: 1rem;
  }
  
  .superlatives-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 1.5rem;
  }
  
  .super-card {
    background-color: var(--white);
    padding: 20px;
    border: 2px solid var(--white);
    box-shadow: 9px 9px 0 var(--white);
    border-radius: 7px;
    color: var(--black);
    outline: 3px solid var(--black);
    min-height: 220px;
    display: flex;
    flex-direction: column;
  }
  
  .super-card--span {
    grid-column: span 2;
  }
  
  .badge-placeholder {
    width: 64px;
    height: 64px;
    border-radius: 50%;
    background-color: var(--gray);
    margin-bottom: 1rem;
  }
  
  .super-label {
    margin: 0 0 0.5rem 0;
    font-size: 0.9rem;
    font-weight: 700;
    text-transform: uppercase;
  }
  
  .super-name {
    margin: 0 0 0.75rem 0;
    font-size: 1.75rem;
    line-height: 1.15;
  }
  
  .super-value {
    margin: 0;
    font-size: 1.2rem;
    font-weight: 700;
  }
  
  .super-subvalue {
    margin: 0 0 0.5rem 0;
    font-size: 1rem;
    font-weight: 500;
  }
  
  .span-visual {
    margin: 1.5rem 0 1rem;
  }
  
  .span-line {
    position: relative;
    height: 8px;
    background: var(--gray);
    border-radius: 999px;
  }
  
  .span-line::before,
  .span-line::after {
    content: "";
    position: absolute;
    top: 50%;
    width: 10px;
    height: 120px;
    background: var(--gray);
    transform: translateY(-50%);
  }
  
  .span-line::before {
    left: 0;
  }
  
  .span-line::after {
    right: 0;
  }
  
  .span-meta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
    font-weight: 700;
    margin-top: auto;
  }
  
  .span-years {
    font-size: 1.1rem;
  }
  
  .loading,
  .error {
    text-align: center;
    padding: 2rem;
  }
  
  .error {
    color: var(--red);
  }
  
  h2 {
    margin-bottom: 1rem;
    color: var(--black);
    font-size: 1.3rem;
  }
  
  @media screen and (max-width: 1100px) {
    .superlatives-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  
    .super-card--span {
      grid-column: span 2;
    }
  }
  
  @media screen and (max-width: 700px) {
    .superlatives-grid {
      grid-template-columns: 1fr;
    }
  
    .super-card--span {
      grid-column: span 1;
    }
  
    .span-meta {
      font-size: 0.95rem;
    }
  
    .super-name {
      font-size: 1.4rem;
    }
  }
  </style>