<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>
// File: src/routes/+page.svelte

<script>
  import { onMount } from 'svelte';
  import { writable } from 'svelte/store';

  const cards = writable([]);
  const currentIndex = writable(0);
  const showAnswer = writable(false);

  let front = '';
  let back = '';

  function addCard() {
    if (front.trim() && back.trim()) {
      cards.update(c => [...c, {
        front,
        back,
        id: Date.now(),
        efactor: 2.5,
        interval: 1,
        repetitions: 0,
        due_date: new Date().toISOString().split('T')[0]
      }]);
      front = '';
      back = '';
    }
  }

  function toggleAnswer() {
    showAnswer.update(v => !v);
  }

  function nextCard() {
    showAnswer.set(false);
    currentIndex.update(i => (i + 1) % $cards.length);
  }

  function rateCard(quality) {
    cards.update(cs => {
      const i = $currentIndex;
      let card = { ...cs[i] };

      if (quality < 3) {
        card.repetitions = 0;
        card.interval = 1;
      } else {
        card.repetitions += 1;
        if (card.repetitions === 1) {
          card.interval = 1;
        } else if (card.repetitions === 2) {
          card.interval = 6;
        } else {
          card.interval = Math.round(card.interval * card.efactor);
        }
        card.efactor = Math.max(1.3, card.efactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02)));
      }

      card.due_date = new Date(Date.now() + card.interval * 24 * 60 * 60 * 1000).toISOString().split('T')[0];
      cs[i] = card;
      return cs;
    });
    nextCard();
  }
</script>

<main class="p-4 max-w-xl mx-auto">
  <h1 class="text-2xl font-bold mb-4">Flashcard App</h1>

  <div class="mb-4">
    <input type="text" bind:value={front} placeholder="Front" class="border p-2 mr-2" />
    <input type="text" bind:value={back} placeholder="Back" class="border p-2 mr-2" />
    <button on:click={addCard} class="bg-blue-500 text-white px-4 py-2 rounded">Add</button>
  </div>

  {#if $cards.length > 0}
    <div class="border p-4 rounded mb-4">
      <p class="text-lg">{$cards[$currentIndex].front}</p>
      {#if $showAnswer}
        <p class="mt-2 text-green-600">{$cards[$currentIndex].back}</p>
      {/if}
      <button on:click={toggleAnswer} class="mt-2 px-4 py-2 border rounded">{ $showAnswer ? 'Hide' : 'Show' } Answer</button>
    </div>

    {#if $showAnswer}
      <div class="mb-4 space-x-2">
        <button on:click={() => rateCard(1)} class="bg-red-500 text-white px-4 py-2 rounded">Again</button>
        <button on:click={() => rateCard(3)} class="bg-yellow-500 text-white px-4 py-2 rounded">Hard</button>
        <button on:click={() => rateCard(4)} class="bg-blue-500 text-white px-4 py-2 rounded">Good</button>
        <button on:click={() => rateCard(5)} class="bg-green-600 text-white px-4 py-2 rounded">Easy</button>
      </div>
    {/if}

    <button on:click={nextCard} class="bg-gray-700 text-white px-4 py-2 rounded">Next</button>
  {:else}
    <p>No cards yet. Add some!</p>
  {/if}
</main>

<style>
  input {
    width: 45%;
  }
</style>
