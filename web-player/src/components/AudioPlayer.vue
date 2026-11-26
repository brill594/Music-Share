<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from "vue";

import { formatDurationSeconds } from "@/utils/format";

type PlaybackMode = "stop" | "loop";

const VOLUME_STORAGE_KEY = "music-share:volume";

function readStoredVolume(): number {
  if (typeof window === "undefined") {
    return 1;
  }

  try {
    const raw = window.localStorage.getItem(VOLUME_STORAGE_KEY);
    if (raw === null) {
      return 1;
    }
    const parsed = Number(raw);
    if (Number.isFinite(parsed)) {
      return Math.min(1, Math.max(0, parsed));
    }
  } catch {
    // Ignore storage access errors (e.g. private browsing).
  }

  return 1;
}

function writeStoredVolume(nextVolume: number): void {
  if (typeof window === "undefined") {
    return;
  }

  try {
    window.localStorage.setItem(VOLUME_STORAGE_KEY, nextVolume.toFixed(2));
  } catch {
    // Ignore storage access errors.
  }
}

const props = defineProps<{
  sourceUrl: string;
  trackTitle: string;
  durationMs: number;
}>();

const audioRef = ref<HTMLAudioElement | null>(null);
const isPlaying = ref(false);
const currentTime = ref(0);
const duration = ref(Math.max(props.durationMs / 1000, 0));
const playbackMode = ref<PlaybackMode>("stop");

const initialVolume = readStoredVolume();
const volume = ref(initialVolume);
const isMuted = ref(initialVolume === 0);
const lastNonZeroVolume = ref(initialVolume > 0 ? initialVolume : 0.8);

function syncAudioVolume(): void {
  const audio = audioRef.value;
  if (!audio) {
    return;
  }

  audio.volume = volume.value;
  audio.muted = isMuted.value;
}

onMounted(() => {
  syncAudioVolume();
});

watch(
  () => props.sourceUrl,
  () => {
    isPlaying.value = false;
    currentTime.value = 0;
    duration.value = Math.max(props.durationMs / 1000, 0);

    const audio = audioRef.value;
    if (!audio) {
      return;
    }

    audio.pause();
    audio.currentTime = 0;
    audio.loop = playbackMode.value === "loop";
    syncAudioVolume();
    audio.load();
  },
);

watch(playbackMode, (nextMode) => {
  if (audioRef.value) {
    audioRef.value.loop = nextMode === "loop";
  }
});

const progressPercent = computed(() => {
  if (!duration.value) {
    return 0;
  }

  return Math.min(100, (currentTime.value / duration.value) * 100);
});

const sliderStyle = computed(() => ({
  background: `linear-gradient(90deg, rgba(255, 95, 149, 0.96) 0%, rgba(255, 143, 183, 0.96) ${progressPercent.value}%, rgba(255, 255, 255, 0.14) ${progressPercent.value}%, rgba(255, 255, 255, 0.14) 100%)`,
}));

const effectiveVolume = computed(() => (isMuted.value ? 0 : volume.value));
const effectiveVolumePercent = computed(() => Math.round(effectiveVolume.value * 100));

const volumeSliderStyle = computed(() => ({
  background: `linear-gradient(90deg, rgba(255, 95, 149, 0.94) 0%, rgba(255, 143, 183, 0.94) ${effectiveVolumePercent.value}%, rgba(255, 255, 255, 0.14) ${effectiveVolumePercent.value}%, rgba(255, 255, 255, 0.14) 100%)`,
}));

const volumeLevel = computed<"muted" | "low" | "high">(() => {
  if (effectiveVolume.value <= 0.001) {
    return "muted";
  }
  if (effectiveVolume.value < 0.5) {
    return "low";
  }
  return "high";
});

async function togglePlayback(): Promise<void> {
  const audio = audioRef.value;
  if (!audio) {
    return;
  }

  if (isPlaying.value) {
    audio.pause();
    return;
  }

  try {
    await audio.play();
  } catch {
    isPlaying.value = false;
  }
}

function handleLoadedMetadata(): void {
  const audio = audioRef.value;
  if (!audio) {
    return;
  }

  if (Number.isFinite(audio.duration) && audio.duration > 0) {
    duration.value = audio.duration;
  }
  audio.loop = playbackMode.value === "loop";
  syncAudioVolume();
}

function handleTimeUpdate(): void {
  const audio = audioRef.value;
  if (!audio) {
    return;
  }

  currentTime.value = audio.currentTime;
}

function handlePlay(): void {
  isPlaying.value = true;
}

function handlePause(): void {
  isPlaying.value = false;
}

function handleEnded(): void {
  isPlaying.value = false;
  currentTime.value = duration.value;
}

function handleSeek(event: Event): void {
  const nextValue = Number((event.target as HTMLInputElement).value);
  currentTime.value = nextValue;
  if (audioRef.value) {
    audioRef.value.currentTime = nextValue;
  }
}

function handleVolumeInput(event: Event): void {
  const rawValue = Number((event.target as HTMLInputElement).value);
  const clamped = Math.min(1, Math.max(0, Number.isFinite(rawValue) ? rawValue : 0));
  volume.value = clamped;
  isMuted.value = clamped === 0;
  if (clamped > 0) {
    lastNonZeroVolume.value = clamped;
  }
  writeStoredVolume(clamped);
  syncAudioVolume();
}

function toggleMute(): void {
  if (isMuted.value || volume.value <= 0.001) {
    const restored = lastNonZeroVolume.value > 0 ? lastNonZeroVolume.value : 0.8;
    volume.value = restored;
    isMuted.value = false;
    writeStoredVolume(restored);
  } else {
    lastNonZeroVolume.value = volume.value;
    isMuted.value = true;
  }
  syncAudioVolume();
}

function handleVolumeChange(): void {
  const audio = audioRef.value;
  if (!audio) {
    return;
  }

  volume.value = audio.volume;
  isMuted.value = audio.muted || audio.volume === 0;
  if (audio.volume > 0) {
    lastNonZeroVolume.value = audio.volume;
  }
}

onBeforeUnmount(() => {
  audioRef.value?.pause();
});
</script>

<template>
  <section class="audio-player">
    <audio
      ref="audioRef"
      class="audio-player__native"
      preload="metadata"
      :src="sourceUrl"
      @loadedmetadata="handleLoadedMetadata"
      @timeupdate="handleTimeUpdate"
      @play="handlePlay"
      @pause="handlePause"
      @ended="handleEnded"
      @volumechange="handleVolumeChange"
    />

    <div class="audio-player__header">
      <div>
        <h2 class="audio-player__title">{{ trackTitle }}</h2>
      </div>

      <div class="audio-player__modes" role="group" aria-label="播放模式">
        <button
          :class="['audio-player__mode-button', { 'audio-player__mode-button--active': playbackMode === 'stop' }]"
          type="button"
          @click="playbackMode = 'stop'"
        >
          播放后停止
        </button>
        <button
          :class="['audio-player__mode-button', { 'audio-player__mode-button--active': playbackMode === 'loop' }]"
          type="button"
          @click="playbackMode = 'loop'"
        >
          单曲循环
        </button>
      </div>
    </div>

    <div class="audio-player__timeline">
      <input
        class="audio-player__range"
        type="range"
        min="0"
        :max="duration || 0"
        step="0.1"
        :value="currentTime"
        :style="sliderStyle"
        aria-label="播放进度"
        @input="handleSeek"
      />
      <div class="audio-player__times">
        <span>{{ formatDurationSeconds(currentTime) }}</span>
        <span>{{ formatDurationSeconds(duration) }}</span>
      </div>
    </div>

    <div class="audio-player__footer">
      <div class="audio-player__controls">
        <button
          class="audio-player__primary audio-player__primary--icon"
          type="button"
          :aria-label="isPlaying ? '暂停' : '播放'"
          @click="void togglePlayback()"
        >
          <span
            v-if="!isPlaying"
            class="audio-player__icon audio-player__icon--play"
            aria-hidden="true"
          ></span>
          <span v-else class="audio-player__icon audio-player__icon--pause" aria-hidden="true">
            <span></span>
            <span></span>
          </span>
        </button>
      </div>

      <div class="audio-player__volume" role="group" aria-label="音量控制">
        <button
          class="audio-player__volume-button"
          type="button"
          :aria-label="volumeLevel === 'muted' ? '取消静音' : '静音'"
          :aria-pressed="volumeLevel === 'muted'"
          @click="toggleMute"
        >
          <svg
            v-if="volumeLevel === 'muted'"
            class="audio-player__volume-icon"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" />
            <line x1="22" y1="9" x2="16" y2="15" />
            <line x1="16" y1="9" x2="22" y2="15" />
          </svg>
          <svg
            v-else-if="volumeLevel === 'low'"
            class="audio-player__volume-icon"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" />
            <path d="M15.54 8.46a5 5 0 0 1 0 7.07" />
          </svg>
          <svg
            v-else
            class="audio-player__volume-icon"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" />
            <path d="M15.54 8.46a5 5 0 0 1 0 7.07" />
            <path d="M19.07 4.93a10 10 0 0 1 0 14.14" />
          </svg>
        </button>

        <input
          class="audio-player__range audio-player__volume-range"
          type="range"
          min="0"
          max="1"
          step="0.01"
          :value="effectiveVolume"
          :style="volumeSliderStyle"
          aria-label="音量"
          :aria-valuetext="`${effectiveVolumePercent}%`"
          @input="handleVolumeInput"
        />

        <span class="audio-player__volume-value" aria-hidden="true">
          {{ effectiveVolumePercent }}%
        </span>
      </div>
    </div>
  </section>
</template>

<style scoped>
.audio-player {
  display: grid;
  gap: 22px;
  align-content: center;
  padding: 24px;
  border-radius: 24px;
  background:
    linear-gradient(135deg, rgba(255, 143, 183, 0.12), transparent 42%),
    var(--track-page-panel-bg, rgba(255, 255, 255, 0.04));
  box-shadow: inset 0 0 0 1px var(--track-page-panel-border, rgba(255, 255, 255, 0.06));
  min-height: 348px;
}

.audio-player__native {
  display: none;
}

.audio-player__header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 18px;
}

.audio-player__title {
  margin: 0;
  font-size: clamp(1.4rem, 2vw, 1.9rem);
  color: var(--text);
  text-shadow: var(--track-page-heading-shadow, none);
}

.audio-player__modes {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 10px;
}

.audio-player__mode-button {
  padding: 10px 14px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.1);
  color: var(--track-page-label, var(--muted));
  transition: background 160ms ease, color 160ms ease, transform 160ms ease;
}

.audio-player__mode-button:hover {
  transform: translateY(-1px);
}

.audio-player__mode-button--active {
  background: rgba(255, 143, 183, 0.2);
  color: var(--text);
}

.audio-player__timeline {
  display: grid;
  gap: 12px;
}

.audio-player__range {
  appearance: none;
  width: 100%;
  height: 10px;
  border-radius: 999px;
  outline: none;
  cursor: pointer;
}

.audio-player__range::-webkit-slider-thumb {
  appearance: none;
  width: 20px;
  height: 20px;
  border: 0;
  border-radius: 50%;
  background: #e8fff8;
  box-shadow: 0 0 0 5px rgba(255, 143, 183, 0.22);
}

.audio-player__range::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border: 0;
  border-radius: 50%;
  background: #e8fff8;
  box-shadow: 0 0 0 5px rgba(255, 143, 183, 0.22);
}

.audio-player__times {
  display: flex;
  justify-content: space-between;
  color: var(--text);
  font-size: 0.92rem;
  text-shadow: var(--track-page-heading-shadow, none);
}

.audio-player__footer {
  display: grid;
  gap: 16px;
}

.audio-player__controls {
  display: flex;
  justify-content: center;
  gap: 12px;
}

.audio-player__primary {
  min-width: 110px;
  padding: 12px 26px;
  border-radius: 999px;
  color: var(--text);
}

.audio-player__primary {
  background: linear-gradient(120deg, rgba(255, 194, 217, 0.94), rgba(255, 164, 201, 0.92));
  color: #2d0f1d;
}

.audio-player__primary--icon {
  width: 92px;
  min-width: 92px;
  height: 92px;
  padding: 0;
  display: inline-grid;
  place-items: center;
  border-radius: 50%;
  box-shadow: 0 16px 32px rgba(255, 164, 201, 0.16);
}

.audio-player__icon {
  display: inline-block;
}

.audio-player__icon--play {
  width: 0;
  height: 0;
  margin-left: 6px;
  border-top: 15px solid transparent;
  border-bottom: 15px solid transparent;
  border-left: 24px solid #ffffff;
}

.audio-player__icon--pause {
  display: inline-flex;
  gap: 8px;
}

.audio-player__icon--pause span {
  width: 9px;
  height: 30px;
  border-radius: 999px;
  background: #ffffff;
}

.audio-player__volume {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr) 40px;
  align-items: center;
  gap: 12px;
  padding: 10px 14px;
  border-radius: 999px;
  background:
    linear-gradient(145deg, rgba(255, 255, 255, 0.06), transparent 60%),
    var(--track-page-panel-bg-strong, rgba(12, 10, 14, 0.34));
  box-shadow: inset 0 0 0 1px var(--track-page-panel-border, rgba(255, 255, 255, 0.1));
}

.audio-player__volume-button {
  width: 32px;
  height: 32px;
  padding: 0;
  display: inline-grid;
  place-items: center;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.08);
  color: var(--text);
  transition: background 160ms ease, color 160ms ease, transform 160ms ease;
}

.audio-player__volume-button:hover {
  background: rgba(255, 143, 183, 0.22);
  transform: translateY(-1px);
}

.audio-player__volume-button:active {
  transform: translateY(0);
}

.audio-player__volume-icon {
  width: 17px;
  height: 17px;
  display: block;
}

.audio-player__volume-range {
  height: 6px;
}

.audio-player__volume-range::-webkit-slider-thumb {
  width: 15px;
  height: 15px;
  box-shadow: 0 0 0 4px rgba(255, 143, 183, 0.22);
}

.audio-player__volume-range::-moz-range-thumb {
  width: 15px;
  height: 15px;
  box-shadow: 0 0 0 4px rgba(255, 143, 183, 0.22);
}

.audio-player__volume-value {
  text-align: right;
  font-size: 0.84rem;
  font-variant-numeric: tabular-nums;
  color: var(--track-page-label, var(--muted));
  user-select: none;
}

.app-shell--mobile .audio-player {
  gap: 18px;
  min-height: auto;
  padding: 20px;
  border-radius: 20px;
}

.app-shell--mobile .audio-player__header {
  flex-direction: column;
  gap: 14px;
}

.app-shell--mobile .audio-player__title {
  font-size: clamp(1.24rem, 5vw, 1.65rem);
}

.app-shell--mobile .audio-player__modes {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  width: 100%;
}

.app-shell--mobile .audio-player__mode-button {
  width: 100%;
  padding: 12px 14px;
}

.app-shell--mobile .audio-player__controls {
  display: flex;
  justify-content: center;
  width: 100%;
}

.app-shell--mobile .audio-player__primary {
  min-width: 0;
  width: 84px;
  height: 84px;
  color: #ffffff;
  margin-inline: auto;
}

.app-shell--desktop .audio-player {
  padding-block: 30px;
}

.app-shell--desktop .audio-player__timeline,
.app-shell--desktop .audio-player__footer {
  width: min(100%, 460px);
  justify-self: center;
}

@media (max-width: 720px) {
  .audio-player__header {
    flex-direction: column;
  }
}
</style>
