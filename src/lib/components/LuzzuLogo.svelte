<script lang="ts">
  interface Props {
    size?: number;
    className?: string;
  }

  let { size = 64, className = '' }: Props = $props();
</script>

<svg
  class={className}
  width={size}
  height={size}
  viewBox="0 0 120 120"
  xmlns="http://www.w3.org/2000/svg"
  aria-label="Luzzu boat logo"
  role="img"
>
  <defs>
    <linearGradient id="hullGradient" x1="0%" y1="0%" x2="0%" y2="100%">
      <stop offset="0%" stop-color="#f4d03f" />
      <stop offset="100%" stop-color="#ffd700" />
    </linearGradient>
    <linearGradient id="sailGradient" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#76d7c4" />
      <stop offset="100%" stop-color="#1b4f72" />
    </linearGradient>
  </defs>

  <!-- Water -->
  <path d="M5 95 Q30 85 60 95 Q90 105 115 95 L115 108 Q90 118 60 108 Q30 98 5 108 Z" fill="#76d7c4" opacity="0.7" />

  <!-- Boat hull -->
  <path
    d="M15 90 Q60 105 105 90 L98 75 Q60 82 22 75 Z"
    fill="url(#hullGradient)"
    stroke="#154360"
    stroke-width="2"
  />

  <!-- Decorative stripes on hull -->
  <path d="M28 78 L32 88" stroke="#1b4f72" stroke-width="3" stroke-linecap="round" />
  <path d="M92 78 L88 88" stroke="#1b4f72" stroke-width="3" stroke-linecap="round" />
  <path d="M50 80 L50 90" stroke="#ffffff" stroke-width="3" stroke-linecap="round" />
  <path d="M70 80 L70 90" stroke="#ffffff" stroke-width="3" stroke-linecap="round" />

  <!-- Mast -->
  <line x1="60" y1="75" x2="60" y2="20" stroke="#154360" stroke-width="3" stroke-linecap="round" />

  <!-- Sail -->
  <path
    d="M64 24 Q95 40 95 70 L64 70 Z"
    fill="url(#sailGradient)"
    stroke="#154360"
    stroke-width="2"
  />

  <!-- Sun -->
  <circle cx="95" cy="28" r="10" fill="#ffd700" opacity="0.9" />

  <!-- Eye of Osiris on hull -->
  <g transform="translate(60, 84)">
    <ellipse cx="0" cy="0" rx="6" ry="3.5" fill="#ffffff" stroke="#154360" stroke-width="1.5" />
    <circle cx="0" cy="0" r="2" fill="#154360" />
  </g>
</svg>
