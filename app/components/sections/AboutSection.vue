<template>
  <section id="about" class="bg-cream border-t border-border py-16 sm:py-24 lg:py-36">
    <div class="max-w-7xl mx-auto px-6 lg:px-12">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-20 items-start">
        <!-- Left: label + portrait -->
        <div class="lg:col-span-4">
          <div class="lg:sticky lg:top-28">
            <FadeUp>
              <SectionLabel number="01" label="About & Profile" />
            </FadeUp>

            <FadeUp :delay="1">
              <!-- 3D Perspective Animated Portrait Frame -->
              <div class="relative w-full max-w-[280px] sm:max-w-[320px] mx-auto lg:mx-0 mt-6 select-none">
                <div
                  ref="cardStageRef"
                  class="portrait-3d-stage relative"
                  @mousemove="handleCardMouseMove"
                  @mouseenter="isCardHovered = true"
                  @mouseleave="handleCardMouseLeave"
                >
                  <!-- Ambient warm terracotta & ink atmospheric glow behind 3D card -->
                  <div
                    class="absolute -inset-4 rounded-[36px] pointer-events-none transition-opacity duration-500 blur-2xl"
                    :class="isCardHovered ? 'opacity-90' : 'opacity-60'"
                    style="background: radial-gradient(circle at 30% 25%, rgba(212, 74, 28, 0.18), transparent 58%), radial-gradient(circle at 75% 80%, rgba(10, 10, 10, 0.14), transparent 60%);"
                  />

                  <!-- Interactive / Ambient 3D Card Body -->
                  <div
                    class="portrait-3d-card relative"
                    :class="{ 'is-idle': !isCardHovered }"
                    :style="cardTransformStyle"
                  >
                    <!-- Layer 0: Deep Floating Ground Shadow (Z: -38px) -->
                    <div
                      class="portrait-layer-shadow absolute inset-3 rounded-[26px] pointer-events-none"
                      :style="shadowTransformStyle"
                    />

                    <!-- Layer 1: Extruded 3D Backplate Slab (Z: -16px) -->
                    <div
                      class="portrait-layer-backplate absolute inset-0 rounded-[28px] pointer-events-none"
                    />

                    <!-- Layer 2: Rotating 3D Conic Light Rim Bezel (Z: 0px) -->
                    <div class="portrait-3d-bezel relative rounded-[28px] p-[3px] overflow-hidden shadow-2xl shadow-ink/15">
                      <!-- Spinning 360° metallic & terracotta light sweep -->
                      <div class="portrait-conic-spinner" />
                      <!-- Counter-rotating subtle secondary shimmer -->
                      <div class="portrait-conic-spinner-reverse" />

                      <!-- Inner Sculpted 3D Glass Mat -->
                      <div class="relative rounded-[25px] p-2.5 bg-gradient-to-br from-white via-[#FAF8F5] to-[#EFECE6] shadow-[inset_0_1px_1px_rgba(255,255,255,0.95),inset_0_-2px_6px_rgba(10,10,10,0.08)]">
                        <!-- Layer 3: Portrait Image Viewport with Specular Glare -->
                        <div class="portrait-layer-image relative aspect-[3/4] overflow-hidden rounded-[18px] bg-ink/5 ring-1 ring-ink/10">
                          <img
                            src="/images/profile.jpg"
                            alt="Ouk Chhunna — Communication & Graphic Design Leader"
                            class="w-full h-full object-cover object-top transition-transform duration-700 ease-out"
                            :class="isCardHovered ? 'scale-[1.04]' : 'scale-100'"
                            loading="lazy"
                          />

                          <!-- Dynamic 3D Specular Glass Sheen following cursor -->
                          <div
                            class="absolute inset-0 pointer-events-none transition-opacity duration-300"
                            :style="glareStyle"
                          />

                          <!-- Subtle 3D inner edge bevel -->
                          <div class="absolute inset-0 rounded-[18px] pointer-events-none ring-1 ring-inset ring-white/40" />
                        </div>
                      </div>
                    </div>

                    <!-- Layer 4: Elevated Floating 3D Corner Brackets (Z: +26px) -->
                    <div class="portrait-layer-brackets absolute -inset-2 pointer-events-none">
                      <!-- Top-Left 3D Bracket -->
                      <span class="bracket-3d top-0 left-0 border-t-[2.5px] border-l-[2.5px] rounded-tl-[16px]" />
                      <!-- Top-Right 3D Bracket -->
                      <span class="bracket-3d top-0 right-0 border-t-[2.5px] border-r-[2.5px] rounded-tr-[16px] bracket-accent" />
                      <!-- Bottom-Left 3D Bracket -->
                      <span class="bracket-3d bottom-0 left-0 border-b-[2.5px] border-l-[2.5px] rounded-bl-[16px] bracket-accent" />
                      <!-- Bottom-Right 3D Bracket -->
                      <span class="bracket-3d bottom-0 right-0 border-b-[2.5px] border-r-[2.5px] rounded-br-[16px]" />
                    </div>
                  </div>
                </div>

                <!-- Clean, modest Current Position summary -->
                <div class="mt-7 pt-5 border-t border-border space-y-1.5 max-w-[280px] sm:max-w-[320px] mx-auto lg:mx-0 text-center lg:text-left">
                  <p class="font-mono text-xs text-ink-muted uppercase tracking-wider">Current Position</p>
                  <p class="font-display font-700 text-sm text-ink leading-snug">
                    Communication & Graphic Design Leader
                  </p>
                  <p class="font-body text-xs text-ink-secondary">Aprati Foods Cambodia · Nov 2026 – Present</p>
                </div>
              </div>
            </FadeUp>
          </div>
        </div>

        <!-- Right: bio content -->
        <div class="lg:col-span-8 lg:pt-8">
          <FadeUp :delay="1">
            <div class="mb-8">
              <span class="inline-block font-body text-xs tracking-[0.15em] uppercase text-ink-muted mb-3 font-600">
                Professional Profile
              </span>
              <h2 class="font-display font-700 text-3xl sm:text-4xl lg:text-5xl text-ink leading-tight tracking-tight mb-3">
                Full-Stack Software Developer,<br />AI & Business Systems.
              </h2>
              <p class="font-body text-xs sm:text-sm font-600 text-ink-secondary tracking-wide pb-6 border-b border-border">
                Communication & Graphic Design Leader · Full-Stack Developer · AI & Business Systems
              </p>
            </div>
          </FadeUp>

          <!-- Verbatim 5 paragraphs of Professional Profile from Portfolio.txt lines 8-18 -->
          <FadeUp :delay="2">
            <div class="space-y-4 font-body text-[15px] sm:text-base text-ink/85 font-medium leading-relaxed">
              <p>
                Multidisciplinary technology and digital professional with experience across
                <strong class="text-ink font-bold">full-stack software development, enterprise business systems, AI-assisted data analytics, digital content production, and AI-powered creative content creation</strong>.
              </p>
              <p>
                Experienced in independently developing and maintaining production-ready
                <strong class="text-ink font-bold">Web Applications, Progressive Web Apps (PWA), REST APIs, databases, GIS/location-based systems, dashboards, and business automation platforms</strong>.
              </p>
              <p>
                Strong experience delivering digital solutions for
                <strong class="text-ink font-bold">Sales Force Automation (SFA), Route-to-Market (RTM), General Trade (GT), Direct Sales, Retail Store Census, POSM, Logistics, Delivery Management, and B2B E-Commerce</strong>.
              </p>
              <p>
                Extensively use <strong class="text-ink font-bold">AI across software development, data analysis, business operations, and creative production</strong> to accelerate work, automate repetitive tasks, reduce manual workload and resource requirements, and improve overall productivity.
              </p>
              <p>
                Currently leading <strong class="text-ink font-bold">communication strategy, digital marketing, brand management, graphic design management, product launch campaigns, marketing budget planning, POSM, KOL & influencer collaborations, and cross-functional team coordination</strong> alongside photography, video production, motion graphics, and AI-generated marketing content.
              </p>
            </div>
          </FadeUp>

          <!-- Key Stats Traits from Portfolio.txt -->
          <FadeUp :delay="3">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 mt-10 pt-10 border-t border-border">
              <div v-for="trait in traits" :key="trait.label" class="group">
                <p class="font-display font-700 text-3xl text-ink mb-1">{{ trait.value }}</p>
                <p class="font-body text-xs tracking-[0.1em] uppercase text-ink font-600 mb-0.5">{{ trait.label }}</p>
                <p class="font-body text-[11px] text-ink-muted leading-tight">{{ trait.note }}</p>
              </div>
            </div>
          </FadeUp>

          <!-- Three Core Professional Areas from Portfolio.txt lines 21-250 -->
          <FadeUp :delay="4">
            <div class="mt-10 pt-8 border-t border-border">
              <p class="font-display font-700 text-xs tracking-[0.15em] uppercase text-ink mb-4">
                Three Core Professional Areas
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                <div
                  v-for="area in coreAreas"
                  :key="area.number"
                  class="bg-white/60 border border-border p-5 flex flex-col justify-between"
                >
                  <div>
                    <span class="font-display font-800 text-xs text-ink-muted">{{ area.number }}</span>
                    <h3 class="font-display font-700 text-sm text-ink mt-1.5 mb-2 leading-snug">
                      {{ area.title }}
                    </h3>
                    <p class="font-body text-xs text-ink-secondary leading-relaxed">
                      {{ area.summary }}
                    </p>
                  </div>
                </div>
              </div>
            </div>
          </FadeUp>

          <!-- Key Production Achievements from Portfolio.txt lines 498-506 -->
          <FadeUp :delay="5">
            <div class="mt-10 pt-8 border-t border-border">
              <p class="font-display font-700 text-xs tracking-[0.15em] uppercase text-ink mb-4">
                Key Production Achievements
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div
                  v-for="(achieve, aIdx) in keyAchievements"
                  :key="aIdx"
                  class="flex items-start gap-2.5 bg-white/50 border border-border p-3.5"
                >
                  <span class="w-1.5 h-1.5 rounded-full bg-ink shrink-0 mt-1.5" />
                  <p class="font-body text-xs text-ink-secondary leading-relaxed">
                    {{ achieve }}
                  </p>
                </div>
              </div>
            </div>
          </FadeUp>

          <!-- Domain Specializations from Portfolio.txt line 13 -->
          <FadeUp :delay="6">
            <div class="mt-8 pt-6 border-t border-border">
              <p class="font-body text-xs tracking-[0.12em] uppercase text-ink-muted mb-3">Enterprise Domains Delivered</p>
              <div class="flex flex-wrap gap-2">
                <span
                  v-for="domain in domains"
                  :key="domain"
                  class="font-body text-xs text-ink-secondary bg-black/5 border border-border px-3 py-1"
                >
                  {{ domain }}
                </span>
              </div>
            </div>
          </FadeUp>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const cardStageRef = ref<HTMLElement | null>(null)
const isCardHovered = ref(false)
const tiltX = ref(0)
const tiltY = ref(0)
const glareX = ref(50)
const glareY = ref(35)

const handleCardMouseMove = (event: MouseEvent) => {
  const el = cardStageRef.value
  if (!el) return
  const rect = el.getBoundingClientRect()
  const px = (event.clientX - rect.left) / rect.width
  const py = (event.clientY - rect.top) / rect.height
  tiltY.value = (px - 0.5) * 18
  tiltX.value = (0.5 - py) * 16
  glareX.value = px * 100
  glareY.value = py * 100
}

const handleCardMouseLeave = () => {
  isCardHovered.value = false
  tiltX.value = 0
  tiltY.value = 0
  glareX.value = 50
  glareY.value = 35
}

const cardTransformStyle = computed(() => {
  if (!isCardHovered.value) return {}
  return {
    transform: `rotateX(${tiltX.value.toFixed(2)}deg) rotateY(${tiltY.value.toFixed(2)}deg) translateZ(6px)`,
  }
})

const shadowTransformStyle = computed(() => {
  if (!isCardHovered.value) return {}
  return {
    transform: `translate3d(${(-tiltY.value * 1.1).toFixed(1)}px, ${(tiltX.value * 1.1 + 18).toFixed(1)}px, -38px) scale(0.95)`,
  }
})

const glareStyle = computed(() => ({
  opacity: isCardHovered.value ? 0.55 : 0.18,
  background: `radial-gradient(circle at ${glareX.value}% ${glareY.value}%, rgba(255, 255, 255, 0.72) 0%, rgba(255, 255, 255, 0.16) 28%, transparent 62%)`,
}))

const traits = [
  { value: '7+', label: 'Enterprise Platforms', note: 'Developed & deployed in production' },
  { value: '3,900+', label: 'Git Commits', note: 'Tracked across production codebases' },
  { value: 'Full-Stack', label: 'End-to-End Ownership', note: 'Requirements → Architecture → Deploy → Maintain' },
]

const coreAreas = [
  {
    number: '01',
    title: 'Software Development & Solutions Architecture',
    summary: 'Enterprise Web Applications, PWAs, REST APIs with Laravel, MySQL, Leaflet GIS, dynamic routing, and business automation platforms.',
  },
  {
    number: '02',
    title: 'AI, Data Analytics & Intelligent Automation',
    summary: 'AI-assisted development, SQL & Python data processing, sales & operational KPI analytics (SFA, RTM, GT), and performance dashboards.',
  },
  {
    number: '03',
    title: 'Communication, Brand & Graphic Design Leadership',
    summary: 'Communication strategy, digital marketing, social media, graphic design management, product launches, budget planning, POSM, KOL collaborations, and AI creative.',
  },
]

// Exact Key Achievements from Portfolio.txt lines 498-506
const keyAchievements = [
  'Developed and deployed 7+ enterprise production platforms.',
  'Full ownership of software lifecycle from requirements → architecture → development → testing → deployment → maintenance.',
  'Strong experience with Web Applications and Progressive Web Apps (PWA) rather than native mobile application development.',
  'Built systems incorporating GIS, GPS, geolocation, route planning, real-time tracking, dashboards, and business automation.',
  'Combined software engineering, AI data analytics, business operations, and digital media in practical production environments.',
  'Used AI extensively as a productivity multiplier to save time, reduce repetitive work, reduce manual resource requirements, and increase overall project output.',
]

const domains = [
  'Sales Force Automation (SFA)',
  'Route-to-Market (RTM)',
  'General Trade (GT)',
  'Direct Sales & GIS Delivery Routing',
  'Retail Store Census & FMCG Audit',
  'POSM & Merchandising Hangers',
  'Logistics & Delivery Management',
  'B2B Wholesale E-Commerce',
]
</script>

<style scoped>
/* 3D Perspective Stage */
.portrait-3d-stage {
  perspective: 1100px;
}

.portrait-3d-card {
  transform-style: preserve-3d;
  transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1);
  will-change: transform;
}

/* Continuous gentle 3D ambient floating orbit when idle */
.portrait-3d-card.is-idle {
  animation: portrait-3d-float 9s ease-in-out infinite;
}

@keyframes portrait-3d-float {
  0%, 100% {
    transform: rotateX(4deg) rotateY(-6deg) translateY(0px);
  }
  25% {
    transform: rotateX(6deg) rotateY(5deg) translateY(-5px);
  }
  50% {
    transform: rotateX(-3deg) rotateY(7deg) translateY(-2px);
  }
  75% {
    transform: rotateX(-5deg) rotateY(-4deg) translateY(-6px);
  }
}

/* Layer 0: Deep grounded 3D shadow */
.portrait-layer-shadow {
  transform: translate3d(0, 20px, -38px) scale(0.94);
  background: radial-gradient(ellipse at center, rgba(10, 10, 10, 0.28) 0%, rgba(10, 10, 10, 0.08) 55%, transparent 78%);
  filter: blur(18px);
  transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1);
}

/* Layer 1: Physical 3D extruded backplate slab */
.portrait-layer-backplate {
  transform: translate3d(6px, 8px, -16px);
  background: linear-gradient(135deg, rgba(10, 10, 10, 0.85) 0%, rgba(45, 45, 45, 0.72) 55%, rgba(212, 74, 28, 0.55) 100%);
  box-shadow: 0 18px 34px -12px rgba(10, 10, 10, 0.32);
}

/* Layer 2: 3D Rotating Conic Light Rim Bezel */
.portrait-3d-bezel {
  transform: translateZ(0px);
  background: #141414;
}

.portrait-conic-spinner {
  position: absolute;
  inset: -45%;
  background: conic-gradient(
    from 0deg,
    transparent 0deg,
    rgba(255, 255, 255, 0.95) 28deg,
    #D44A1C 62deg,
    rgba(212, 74, 28, 0.15) 110deg,
    transparent 170deg,
    rgba(10, 10, 10, 0.9) 210deg,
    rgba(255, 255, 255, 0.85) 248deg,
    #D44A1C 282deg,
    transparent 330deg
  );
  animation: border-3d-spin 5.5s linear infinite;
}

.portrait-conic-spinner-reverse {
  position: absolute;
  inset: -45%;
  background: conic-gradient(
    from 180deg,
    transparent 0deg,
    rgba(255, 255, 255, 0.45) 40deg,
    transparent 95deg,
    rgba(212, 74, 28, 0.35) 210deg,
    transparent 270deg
  );
  animation: border-3d-spin-reverse 9s linear infinite;
  mix-blend-mode: screen;
}

@keyframes border-3d-spin {
  to {
    transform: rotate(360deg);
  }
}

@keyframes border-3d-spin-reverse {
  to {
    transform: rotate(-360deg);
  }
}

/* Layer 3: Subtle elevated image depth */
.portrait-layer-image {
  transform: translateZ(10px);
}

/* Layer 4: Elevated Floating 3D Architectural Corner Brackets */
.portrait-layer-brackets {
  transform: translateZ(26px);
  transform-style: preserve-3d;
}

.bracket-3d {
  position: absolute;
  width: 24px;
  height: 24px;
  border-color: rgba(10, 10, 10, 0.72);
  filter: drop-shadow(0 6px 8px rgba(10, 10, 10, 0.18));
  animation: bracket-3d-pulse 4s ease-in-out infinite;
}

.bracket-3d.bracket-accent {
  border-color: rgba(212, 74, 28, 0.85);
  animation-delay: 2s;
}

@keyframes bracket-3d-pulse {
  0%, 100% {
    opacity: 0.75;
    transform: scale(1);
  }
  50% {
    opacity: 1;
    transform: scale(1.06);
  }
}

@media (prefers-reduced-motion: reduce) {
  .portrait-3d-card.is-idle,
  .portrait-conic-spinner,
  .portrait-conic-spinner-reverse,
  .bracket-3d {
    animation: none;
  }
}
</style>
