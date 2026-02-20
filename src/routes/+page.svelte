<script>
  import erbProfile from '$lib/assets/erb_profile.jpg';
  import blueFbCover from '$lib/assets/blue_fb_cover_no_text.jpg';
  import extrasCover from '$lib/assets/extras_cover.jpeg';
  import strings from '$lib/assets/strings.jpeg';
</script>

<style>
  section {
    padding-top: 1.5rem;
    padding-bottom: 1.5rem;
    background-color: rgba(1, 1, 50, 1);
  }

  .container {
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 1rem;
    margin-left: auto;
    margin-right: auto;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(1, minmax(0, 1fr));
    gap: 1rem;
  }

  img {
    object-fit: cover;
    width: 100%;
    background-color: rgb(107 114 128);
    aspect-ratio: 1 / 1;
  }

  /* Responsive breakpoints */
  @media (min-width: 640px) {
    .grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (min-width: 1024px) {
    .grid {
      grid-template-columns: repeat(4, minmax(0, 1fr));
    }
  }
</style>

<h1>Welcome to SvelteKit</h1>
<section >
  <div class="container">
    <div class="grid">
      <img src={erbProfile} alt="erb profile"/>
      <img src={blueFbCover} alt="erb choir"/>
      <img src={extrasCover} alt="choir"/>
      <img src={strings} alt="strings"/>
    </div>
  </div>
</section>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>
