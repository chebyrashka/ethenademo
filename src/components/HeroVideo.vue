<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from "vue";

const props = defineProps({
  eyebrow: {
    type: String,
    default: "Meet Ethena",
  },
  heading: {
    type: String,
    default: "Compliance training that feels tailored from the first click",
  },
  body: {
    type: String,
    default:
      "See how Ethena combines top-rated content, AI-assisted curation, and automation to help teams launch training in days and get to 100% completion.",
  },
  primaryCtaLabel: {
    type: String,
    default: "Request a demo",
  },
  primaryCtaHref: {
    type: String,
    default: "https://www.goethena.com/platform/contact-us/",
  },
  vimeoId: {
    type: String,
    default: "1160226184",
  },
  posterSrc: {
    type: String,
    default: "/images/roxanne.jpg",
  },
  defaultPanelTheme: {
    type: String,
    default: "light",
    validator: (value) => ["light", "dark"].includes(value),
  },
});

const isPlaying = ref(false);
const panelTheme = ref(props.defaultPanelTheme);
const videoFrame = ref(null);

const playerSrc = computed(
  () =>
    `https://player.vimeo.com/video/${props.vimeoId}?autoplay=1&muted=0&controls=1&title=0&byline=0&portrait=0`
);

async function playVideo() {
  isPlaying.value = true;
  await nextTick();
  videoFrame.value?.focus();
}

function resetVideo() {
  isPlaying.value = false;
}

function setPanelTheme(theme) {
  panelTheme.value = theme;
}

function onKeydown(event) {
  if (event.key === "Escape" && isPlaying.value) {
    resetVideo();
  }
}

onMounted(() => {
  window.addEventListener("keydown", onKeydown);
});

onBeforeUnmount(() => {
  window.removeEventListener("keydown", onKeydown);
});
</script>

<template>
  <section class="video-hero" :class="[{ 'is-playing': isPlaying }, `theme-${panelTheme}`]">
    <div class="container">
      <div class="hero-stage">
        <div class="hero-copy">
          <div class="copy-topline">
            <p class="eyebrow">{{ eyebrow }}</p>
            <div class="theme-switch" aria-label="Text section appearance">
              <button
                type="button"
                :aria-pressed="panelTheme === 'light'"
                @click="setPanelTheme('light')"
              >
                Light
              </button>
              <button
                type="button"
                :aria-pressed="panelTheme === 'dark'"
                @click="setPanelTheme('dark')"
              >
                Dark
              </button>
            </div>
          </div>

          <h1>{{ heading }}</h1>

          <div class="copy-body" :aria-hidden="isPlaying">
            <p class="dek">{{ body }}</p>

            <div class="cta-row">
              <a class="button" :href="primaryCtaHref" :tabindex="isPlaying ? -1 : null">
                {{ primaryCtaLabel }}
              </a>
            </div>

            <dl class="proof-points">
              <div>
                <dt>93%</dt>
                <dd>approval rating</dd>
              </div>
              <div>
                <dt>60%</dt>
                <dd>average seat-time reduction</dd>
              </div>
            </dl>
          </div>
        </div>

        <div class="video-panel">
          <iframe
            v-if="isPlaying"
            ref="videoFrame"
            :src="playerSrc"
            title="Video about Ethena compliance training"
            allow="autoplay; fullscreen; picture-in-picture"
            allowfullscreen
            tabindex="-1"
          ></iframe>

          <img :src="posterSrc" alt="" class="poster" :class="{ 'is-hidden': isPlaying }" />

          <button
            v-if="!isPlaying"
            type="button"
            class="play-button"
            aria-label="Play Ethena demo video"
            @click="playVideo"
          >
            <span aria-hidden="true"></span>
          </button>

          <button
            v-if="isPlaying"
            type="button"
            class="close-button"
            aria-label="Close video"
            @click="resetVideo"
          >
            <span aria-hidden="true"></span>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.video-hero {
  --copy-width: minmax(280px, 30%);
  --copy-pad-x: clamp(28px, 4vw, 52px);
  --copy-pad-y: clamp(24px, 3vw, 42px);
  --video-radius: 12px;

  background: var(--color-white-992);
  overflow: clip;
  padding: clamp(56px, 7vw, 96px) 0 clamp(44px, 6vw, 72px);
}

.hero-stage {
  align-items: center;
  display: grid;
  grid-template-columns: var(--copy-width) minmax(0, 1fr);
  min-height: min(680px, calc(100vh - 142px));
  position: relative;
  transition: grid-template-columns 560ms cubic-bezier(0.22, 1, 0.36, 1);
}

.hero-copy {
  background: var(--panel-bg);
  border: 1px solid var(--panel-border);
  border-radius: 8px;
  box-shadow: var(--panel-shadow);
  color: var(--panel-text);
  margin-left: calc(var(--copy-pad-x) * -1);
  margin-right: clamp(-72px, -5vw, -36px);
  padding: var(--copy-pad-y) var(--copy-pad-x);
  position: relative;
  transition:
    opacity 240ms ease,
    transform 420ms ease,
    visibility 240ms ease;
  z-index: 2;
}

.theme-light {
  --panel-bg: var(--color-white-981);
  --panel-border: var(--color-white-935);
  --panel-text: var(--color-black-118);
  --panel-heading: var(--color-black-67);
  --panel-muted: #586069;
  --panel-rule: var(--color-white-935);
  --panel-switch-bg: var(--color-white-935);
  --panel-switch-active-bg: var(--color-white-992);
  --panel-switch-active-text: var(--color-black-67);
  --panel-switch-text: var(--color-black-118);
  --panel-shadow: 0 24px 70px rgba(23, 28, 33, 0.13);
  --panel-primary-bg: var(--color-black-118);
  --panel-primary-text: var(--color-white-992);
  --panel-secondary-text: var(--color-black-67);
}

.theme-dark {
  --panel-bg: var(--color-black-67);
  --panel-border: rgba(253, 252, 251, 0.16);
  --panel-text: var(--color-white-992);
  --panel-heading: var(--color-white-992);
  --panel-muted: rgba(253, 252, 251, 0.72);
  --panel-rule: rgba(253, 252, 251, 0.16);
  --panel-switch-bg: rgba(253, 252, 251, 0.12);
  --panel-switch-active-bg: var(--color-white-992);
  --panel-switch-active-text: var(--color-black-67);
  --panel-switch-text: var(--color-white-992);
  --panel-shadow: 0 28px 90px rgba(23, 28, 33, 0.24);
  --panel-primary-bg: var(--color-white-992);
  --panel-primary-text: var(--color-black-67);
  --panel-secondary-text: var(--color-white-992);
}

.copy-topline {
  align-items: center;
  display: flex;
  gap: 16px;
  justify-content: space-between;
  margin: 0 0 12px;
}

.eyebrow {
  color: var(--color-coral);
  font-size: var(--font-size-body-s);
  font-weight: 700;
  letter-spacing: 0;
  margin: 0;
  text-transform: uppercase;
}

.theme-switch {
  background: var(--panel-switch-bg);
  border: 1px solid var(--panel-rule);
  border-radius: 999px;
  display: inline-flex;
  flex: 0 0 auto;
  padding: 3px;
}

.theme-switch button {
  background: transparent;
  border: 0;
  border-radius: 999px;
  color: var(--panel-switch-text);
  cursor: pointer;
  font: inherit;
  font-size: 0.75rem;
  font-weight: 700;
  line-height: 1;
  min-width: 0;
  padding: 8px 10px;
}

.theme-switch button[aria-pressed="true"] {
  background: var(--panel-switch-active-bg);
  color: var(--panel-switch-active-text);
  box-shadow: 0 4px 14px rgba(23, 28, 33, 0.1);
}

h1 {
  color: var(--panel-heading);
  font-family: var(--font-serif);
  font-size: clamp(2.5rem, 5.2vw, 3.5rem);
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.08;
  margin: 0;
  max-width: 8.5em;
  transition: font-size 420ms ease, max-width 420ms ease;
}

.copy-body {
  max-height: 520px;
  opacity: 1;
  overflow: hidden;
  transition:
    max-height 420ms ease,
    opacity 240ms ease,
    padding 420ms ease,
    visibility 240ms ease;
}

.dek {
  color: var(--panel-text);
  font-size: var(--font-size-body-m);
  line-height: 1.6;
  margin: 28px 0 0;
  max-width: 34rem;
}

.cta-row {
  align-items: center;
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-top: 32px;
}

.proof-points {
  border-top: 1px solid var(--panel-rule);
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  margin: 34px 0 0;
  padding-top: 24px;
}

.proof-points div {
  min-width: 0;
}

.proof-points dt {
  color: var(--panel-heading);
  font-family: var(--font-serif);
  font-size: var(--font-size-h3);
  line-height: 1;
}

.proof-points dd {
  color: var(--panel-muted);
  font-size: var(--font-size-body-s);
  line-height: 1.35;
  margin: 6px 0 0;
}

.video-panel {
  aspect-ratio: 16 / 9;
  background:
    linear-gradient(135deg, rgba(202, 74, 43, 0.16), transparent 42%),
    var(--color-black-67);
  border: 1px solid var(--color-white-935);
  border-radius: var(--video-radius);
  box-shadow: 0 30px 90px rgba(23, 28, 33, 0.18);
  grid-column: 2;
  overflow: hidden;
  position: relative;
  transition:
    grid-column 520ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 520ms cubic-bezier(0.22, 1, 0.36, 1);
  width: 100%;
  z-index: 1;
}

.hero-copy .button {
  background: var(--panel-primary-bg);
  border-color: var(--panel-primary-bg);
  color: var(--panel-primary-text);
}

.hero-copy .button:hover,
.hero-copy .button:focus-visible {
  background: var(--color-coral);
  border-color: var(--color-coral);
  color: var(--color-white-992);
}

.video-panel iframe,
.poster {
  border: 0;
  display: block;
  height: 100%;
  inset: 0;
  object-fit: cover;
  position: absolute;
  width: 100%;
}

.video-panel iframe {
  z-index: 1;
}

.poster {
  mix-blend-mode: normal;
  opacity: 1;
  transition: opacity 240ms ease, visibility 240ms ease;
  z-index: 2;
}

.poster.is-hidden {
  opacity: 0;
  visibility: hidden;
}

.play-button,
.close-button {
  align-items: center;
  border: 0;
  cursor: pointer;
  display: inline-flex;
  justify-content: center;
  min-width: 0;
  position: absolute;
  z-index: 3;
}

.play-button {
  backdrop-filter: blur(16px);
  background: rgba(23, 28, 33, 0.72);
  border-radius: 999px;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.24);
  height: clamp(72px, 8vw, 104px);
  left: 50%;
  padding: 0;
  top: 50%;
  transform: translate(-50%, -50%);
  transition:
    background 180ms ease,
    transform 180ms ease;
  width: clamp(72px, 8vw, 104px);
}

.play-button:hover,
.play-button:focus-visible {
  background: var(--color-coral);
  transform: translate(-50%, -50%) scale(1.04);
}

.play-button span {
  border-bottom: 16px solid transparent;
  border-left: 24px solid var(--color-white-992);
  border-top: 16px solid transparent;
  display: block;
  margin-left: 6px;
}

.close-button {
  background: var(--color-white-992);
  border: 1px solid var(--color-white-935);
  border-radius: 999px;
  height: 44px;
  padding: 0;
  right: 18px;
  top: 18px;
  width: 44px;
}

.close-button:hover,
.close-button:focus-visible {
  background: var(--color-coral);
}

.close-button span,
.close-button span::after {
  background: var(--color-black-67);
  border-radius: 999px;
  content: "";
  display: block;
  height: 2px;
  position: absolute;
  transform: rotate(45deg);
  width: 18px;
}

.close-button span::after {
  transform: rotate(90deg);
}

.close-button:hover span,
.close-button:hover span::after,
.close-button:focus-visible span,
.close-button:focus-visible span::after {
  background: var(--color-white-992);
}

.is-playing .hero-stage {
  grid-template-columns: minmax(190px, 18%) minmax(0, 1fr);
}

.is-playing .hero-copy {
  margin-right: clamp(-28px, -2vw, -16px);
  padding: clamp(20px, 2.4vw, 32px);
  transform: none;
}

.is-playing .copy-topline {
  align-items: flex-start;
  flex-direction: column;
}

.is-playing .theme-switch {
  opacity: 0;
  pointer-events: none;
  position: absolute;
  visibility: hidden;
}

.is-playing h1 {
  font-size: clamp(1.9rem, 2.8vw, 2.45rem);
  line-height: 1.08;
  max-width: 5.6em;
}

.is-playing .copy-body {
  max-height: 0;
  opacity: 0;
  padding: 0;
  pointer-events: none;
  visibility: hidden;
}

.is-playing .video-panel {
  grid-column: 2;
  transform: scale(1);
}

@media (max-width: 1040px) {
  .hero-stage {
    grid-template-columns: minmax(0, 1fr);
    min-height: 0;
  }

  .hero-copy {
    margin: 0 20px -42px;
    max-width: 720px;
  }

  .video-panel {
    grid-column: 1;
  }

  .is-playing .hero-copy {
    transform: translateY(-24px);
  }

  .is-playing .hero-stage {
    grid-template-columns: minmax(0, 1fr);
  }

  .is-playing .hero-copy {
    margin: 0 20px -28px;
    transform: none;
  }

  .is-playing .video-panel {
    grid-column: 1;
  }
}

@media (max-width: 700px) {
  .video-hero {
    padding-top: 32px;
  }

  .container {
    padding-left: 0;
    padding-right: 0;
  }

  .hero-copy {
    border-left: 0;
    border-radius: 0 0 8px 8px;
    border-right: 0;
    margin: 0;
    padding: 24px 20px 26px;
  }

  h1 {
    font-size: clamp(2.35rem, 12vw, 3rem);
  }

  .copy-topline {
    align-items: flex-start;
    flex-direction: column;
  }

  .video-panel {
    border-left: 0;
    border-radius: 0;
    border-right: 0;
  }

  .proof-points {
    grid-template-columns: 1fr;
  }

  .play-button {
    height: 72px;
    width: 72px;
  }

  .play-button span {
    border-bottom-width: 12px;
    border-left-width: 18px;
    border-top-width: 12px;
  }
}
</style>
