<template>
  <div class="relative w-full rounded-xl overflow-hidden border border-border/80 shadow-xl bg-[#0d1424] text-white font-sans select-none transition-all duration-300 hover:shadow-2xl">
    <!-- Browser Chrome Bar -->
    <div class="h-9 px-3.5 bg-[#0a0f1d] border-b border-white/10 flex items-center justify-between gap-3 text-xs">
      <!-- Window Controls -->
      <div class="flex items-center gap-1.5 shrink-0">
        <span class="w-2.5 h-2.5 rounded-full bg-[#ef4444]/90 inline-block"></span>
        <span class="w-2.5 h-2.5 rounded-full bg-[#f59e0b]/90 inline-block"></span>
        <span class="w-2.5 h-2.5 rounded-full bg-[#10b981]/90 inline-block"></span>
      </div>

      <!-- URL Omnibar -->
      <div class="flex-1 max-w-md mx-auto h-6 bg-white/[0.07] rounded-md px-2.5 flex items-center justify-between text-[11px] text-gray-300 border border-white/5">
        <div class="flex items-center gap-1.5 truncate">
          <svg class="w-3 h-3 text-emerald-400 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
            <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
            <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
          </svg>
          <span class="font-mono text-[10.5px] text-gray-200 truncate">
            sfa-management.pwa<span class="text-white/40">/{{ activeTab }}</span>
          </span>
        </div>
        <span class="hidden sm:inline-flex items-center gap-1 text-[9px] font-semibold text-emerald-300 bg-emerald-500/20 px-1.5 py-0.5 rounded shrink-0">
          <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
          INTERACTIVE DEMO
        </span>
      </div>

      <!-- External Launch Link -->
      <a
        :href="demoUrl"
        target="_blank"
        rel="noopener"
        class="shrink-0 inline-flex items-center gap-1 text-[11px] font-medium text-amber-300 hover:text-amber-200 bg-[#D44A1C]/20 hover:bg-[#D44A1C]/35 border border-[#D44A1C]/45 px-2.5 py-1 rounded transition-colors group"
        title="Open full interactive SFA demo app"
      >
        <span>Open App</span>
        <svg class="w-3 h-3 transition-transform group-hover:translate-x-0.5 group-hover:-translate-y-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
        </svg>
      </a>
    </div>

    <!-- App Header & Tab Controls -->
    <div class="px-4 py-2.5 bg-[#111a2e] border-b border-white/5 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2.5">
        <div class="w-7 h-7 rounded-lg bg-gradient-to-tr from-[#D44A1C] to-amber-500 flex items-center justify-center font-bold text-white text-xs shadow-inner">
          <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <span class="text-xs font-bold tracking-tight text-white">Sales Force Automation (SFA)</span>
            <span class="text-[9px] font-mono px-1.5 py-0.5 rounded bg-white/10 text-gray-300">1,088 commits</span>
          </div>
          <p class="text-[10px] text-gray-400">Phnom Penh &amp; Provinces · Field Visits, Stock Aging &amp; ASM</p>
        </div>
      </div>

      <!-- Interactive Tabs -->
      <div class="flex items-center bg-black/35 p-0.5 rounded-lg border border-white/5 text-[11px]">
        <button
          type="button"
          class="px-2.5 py-1 rounded-md transition-all flex items-center gap-1.5"
          :class="activeTab === 'visits' ? 'bg-[#D44A1C] text-white font-semibold shadow-sm' : 'text-gray-400 hover:text-white'"
          @click="activeTab = 'visits'"
        >
          <span>GPS Visits</span>
        </button>
        <button
          type="button"
          class="px-2.5 py-1 rounded-md transition-all flex items-center gap-1.5"
          :class="activeTab === 'stock' ? 'bg-[#D44A1C] text-white font-semibold shadow-sm' : 'text-gray-400 hover:text-white'"
          @click="activeTab = 'stock'"
        >
          <span>Stock &amp; Expiry</span>
        </button>
        <button
          type="button"
          class="px-2.5 py-1 rounded-md transition-all flex items-center gap-1.5"
          :class="activeTab === 'territories' ? 'bg-[#D44A1C] text-white font-semibold shadow-sm' : 'text-gray-400 hover:text-white'"
          @click="activeTab = 'territories'"
        >
          <span>ASM Territories</span>
        </button>
      </div>
    </div>

    <!-- Interactive Canvas -->
    <div class="relative w-full min-h-[320px] sm:min-h-[350px] bg-[#080f1e] p-3.5 sm:p-4">
      <!-- TAB 1: GPS FIELD VISITS & STORE CHECK-IN -->
      <div v-if="activeTab === 'visits'" class="grid grid-cols-1 sm:grid-cols-12 gap-3 h-full">
        <!-- Left: Live Territory GPS Map -->
        <div class="sm:col-span-7 relative rounded-lg overflow-hidden border border-white/10 bg-[#0b1528] min-h-[210px]">
          <svg class="w-full h-full min-h-[220px]" viewBox="0 0 420 260" fill="none" preserveAspectRatio="xMidYMid slice">
            <defs>
              <pattern id="sfa-grid" width="28" height="28" patternUnits="userSpaceOnUse">
                <path d="M 28 0 L 0 0 0 28" fill="none" stroke="rgba(255,255,255,0.04)" stroke-width="1" />
              </pattern>
            </defs>
            <rect width="420" height="260" fill="url(#sfa-grid)" />

            <!-- Stylized Khan Road Arteries -->
            <path d="M 20 190 Q 120 155 210 130 T 400 70" stroke="rgba(255,255,255,0.1)" stroke-width="2.5" fill="none" />
            <path d="M 75 20 Q 150 110 230 165 T 370 245" stroke="rgba(255,255,255,0.08)" stroke-width="2" fill="none" />
            <path d="M 25 75 L 395 160" stroke="rgba(255,255,255,0.06)" stroke-width="1.5" stroke-dasharray="4 4" />

            <!-- Active Field Rep Route Path -->
            <path
              d="M 78 182 L 156 142 L 248 118 L 332 82"
              stroke="#D44A1C"
              stroke-width="2.5"
              stroke-dasharray="6 4"
              fill="none"
            >
              <animate attributeName="stroke-dashoffset" from="20" to="0" dur="1.4s" repeatCount="indefinite" />
            </path>

            <!-- Store Check-In Nodes -->
            <g
              v-for="stop in visitStops"
              :key="stop.id"
              class="cursor-pointer"
              @click="selectedStopId = stop.id"
            >
              <!-- Geofence Ring -->
              <circle
                :cx="stop.x"
                :cy="stop.y"
                :r="selectedStopId === stop.id ? 20 : 12"
                :fill="selectedStopId === stop.id ? 'rgba(212,74,28,0.22)' : 'rgba(16,185,129,0.12)'"
                :stroke="selectedStopId === stop.id ? '#D44A1C' : '#10b981'"
                stroke-width="1"
                stroke-dasharray="3 2"
              />
              <circle
                :cx="stop.x"
                :cy="stop.y"
                r="5.5"
                :fill="stop.status === 'Active' ? '#D44A1C' : '#10b981'"
                stroke="#ffffff"
                stroke-width="1.5"
              />
              <text
                :x="stop.x"
                :y="stop.y - 14"
                text-anchor="middle"
                fill="#E2E8F0"
                font-size="9"
                font-weight="600"
              >
                {{ stop.code }}
              </text>
            </g>
          </svg>

          <!-- Floating Selected Store HUD -->
          <div class="absolute bottom-2.5 left-2.5 right-2.5 bg-[#0a0f1d]/90 backdrop-blur-md border border-white/10 rounded-lg px-3 py-2 flex items-center justify-between gap-2 text-[11px]">
            <div class="truncate">
              <div class="font-semibold text-white truncate">{{ selectedStop.store }}</div>
              <div class="text-[10px] text-gray-400">
                {{ selectedStop.khan }} · Rep: {{ selectedStop.rep }} · {{ selectedStop.duration }}
              </div>
            </div>
            <span
              class="shrink-0 text-[10px] font-mono px-2 py-0.5 rounded font-semibold"
              :class="selectedStop.status === 'Active' ? 'bg-[#D44A1C]/25 text-orange-300 border border-[#D44A1C]/40' : 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/30'"
            >
              {{ selectedStop.status === 'Active' ? 'GPS ON-SITE' : 'VERIFIED' }}
            </span>
          </div>
        </div>

        <!-- Right: Live Visit Timeline -->
        <div class="sm:col-span-5 flex flex-col gap-2">
          <div class="grid grid-cols-2 gap-2">
            <div class="bg-white/[0.04] border border-white/10 rounded-lg p-2.5">
              <div class="text-[10px] text-gray-400 uppercase tracking-wider">Visits Today</div>
              <div class="text-lg font-bold text-white mt-0.5">148 <span class="text-[10px] text-emerald-400 font-normal">/ 160</span></div>
            </div>
            <div class="bg-white/[0.04] border border-white/10 rounded-lg p-2.5">
              <div class="text-[10px] text-gray-400 uppercase tracking-wider">Hit Rate</div>
              <div class="text-lg font-bold text-emerald-400 mt-0.5">86.4%</div>
            </div>
          </div>

          <div class="flex-1 bg-white/[0.03] border border-white/10 rounded-lg p-2.5 space-y-1.5 overflow-hidden">
            <div class="text-[10px] font-mono uppercase tracking-wider text-gray-400 mb-1">
              Click Store to Inspect GPS
            </div>
            <button
              v-for="stop in visitStops"
              :key="stop.id"
              type="button"
              class="w-full text-left px-2.5 py-1.5 rounded-md border transition-all flex items-center justify-between gap-2"
              :class="selectedStopId === stop.id ? 'bg-[#D44A1C]/20 border-[#D44A1C]/50 text-white' : 'bg-white/[0.02] border-white/5 text-gray-300 hover:bg-white/[0.06]'"
              @click="selectedStopId = stop.id"
            >
              <div class="truncate">
                <div class="text-[11px] font-semibold truncate">{{ stop.store }}</div>
                <div class="text-[9.5px] text-gray-400">{{ stop.time }} · {{ stop.orderValue }}</div>
              </div>
              <span class="text-[9px] font-mono px-1.5 py-0.5 rounded bg-white/10 shrink-0">{{ stop.code }}</span>
            </button>
          </div>
        </div>
      </div>

      <!-- TAB 2: STOCK COUNTING & EXPIRY MONITORING -->
      <div v-else-if="activeTab === 'stock'" class="space-y-3">
        <div class="grid grid-cols-3 gap-2.5">
          <div class="bg-white/[0.04] border border-white/10 rounded-lg p-2.5">
            <div class="text-[10px] text-gray-400 uppercase">Audited SKUs</div>
            <div class="text-lg font-bold text-white">1,240</div>
          </div>
          <div class="bg-amber-500/10 border border-amber-500/25 rounded-lg p-2.5">
            <div class="text-[10px] text-amber-300 uppercase">Near Expiry (&lt;30d)</div>
            <div class="text-lg font-bold text-amber-300">18 Cases</div>
          </div>
          <div class="bg-rose-500/10 border border-rose-500/25 rounded-lg p-2.5">
            <div class="text-[10px] text-rose-300 uppercase">Damaged / Return</div>
            <div class="text-lg font-bold text-rose-300">4 Cases</div>
          </div>
        </div>

        <div class="bg-white/[0.03] border border-white/10 rounded-lg overflow-hidden">
          <div class="grid grid-cols-12 px-3 py-2 text-[10px] font-mono uppercase text-gray-400 bg-white/[0.04] border-b border-white/10">
            <div class="col-span-5">SKU Product</div>
            <div class="col-span-2 text-right">On-Shelf</div>
            <div class="col-span-2 text-center">Aging</div>
            <div class="col-span-3 text-right">Action</div>
          </div>
          <div
            v-for="item in stockItems"
            :key="item.sku"
            class="grid grid-cols-12 items-center px-3 py-2 text-[11px] border-b border-white/5 last:border-b-0"
          >
            <div class="col-span-5 pr-2">
              <div class="font-semibold text-white truncate">{{ item.name }}</div>
              <div class="text-[9.5px] text-gray-400 font-mono">{{ item.sku }}</div>
            </div>
            <div class="col-span-2 text-right font-mono text-gray-200">{{ item.qty }} cs</div>
            <div class="col-span-2 text-center">
              <span
                class="text-[9.5px] px-1.5 py-0.5 rounded font-semibold"
                :class="item.alert === 'Fresh' ? 'bg-emerald-500/20 text-emerald-300' : item.alert === 'Expiry' ? 'bg-amber-500/20 text-amber-300' : 'bg-rose-500/20 text-rose-300'"
              >
                {{ item.alert }}
              </span>
            </div>
            <div class="col-span-3 text-right">
              <button
                type="button"
                class="text-[10px] font-semibold px-2.5 py-1 rounded transition-colors"
                :class="reorderedSkus.includes(item.sku) ? 'bg-emerald-500/25 text-emerald-300 border border-emerald-500/40' : 'bg-[#D44A1C] hover:bg-[#b83e15] text-white'"
                @click="toggleReorder(item.sku)"
              >
                {{ reorderedSkus.includes(item.sku) ? '✓ Reordered' : 'Reorder' }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- TAB 3: ASM TERRITORIES & STORE UNIVERSE -->
      <div v-else class="space-y-3">
        <div class="grid grid-cols-3 gap-2.5">
          <div class="bg-white/[0.04] border border-white/10 rounded-lg p-2.5">
            <div class="text-[10px] text-gray-400 uppercase">Store Universe</div>
            <div class="text-lg font-bold text-white">4,860</div>
          </div>
          <div class="bg-white/[0.04] border border-white/10 rounded-lg p-2.5">
            <div class="text-[10px] text-gray-400 uppercase">Provinces / Khans</div>
            <div class="text-lg font-bold text-sky-300">25 / 14</div>
          </div>
          <div class="bg-white/[0.04] border border-white/10 rounded-lg p-2.5">
            <div class="text-[10px] text-gray-400 uppercase">Bulk CSV Sync</div>
            <div class="text-lg font-bold text-emerald-400">100%</div>
          </div>
        </div>

        <div class="space-y-2">
          <div
            v-for="t in territories"
            :key="t.zone"
            class="bg-white/[0.03] border border-white/10 rounded-lg p-2.5"
          >
            <div class="flex items-center justify-between text-[11px] mb-1.5">
              <div>
                <span class="font-semibold text-white">{{ t.zone }}</span>
                <span class="text-gray-400 text-[10px] ml-2">ASM: {{ t.asm }} · {{ t.stores }} stores</span>
              </div>
              <span class="font-mono font-bold text-emerald-300">{{ t.coverage }}%</span>
            </div>
            <div class="w-full h-1.5 bg-white/10 rounded-full overflow-hidden">
              <div
                class="h-full rounded-full bg-gradient-to-r from-[#D44A1C] to-amber-400"
                :style="{ width: t.coverage + '%' }"
              />
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom Telemetry Strip -->
    <div class="px-4 py-2 bg-[#0a0f1d] border-t border-white/10 flex flex-wrap items-center justify-between gap-2 text-[10px] font-mono text-gray-400">
      <span class="flex items-center gap-1.5">
        <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
        Web/PWA · No Native App Required · Offline Cache Ready
      </span>
      <span class="text-gray-500">100% Synthetic Demo Data</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

withDefaults(defineProps<{
  demoUrl?: string
}>(), {
  demoUrl: '/sfa-demo.html',
})

const activeTab = ref<'visits' | 'stock' | 'territories'>('visits')

const visitStops = [
  { id: 1, code: 'ST-01', store: 'Sokha Mini Mart', khan: 'Sen Sok', rep: 'Vanna P.', time: '08:45 AM', duration: '14 min', orderValue: '$420', status: 'Done', x: 78, y: 182 },
  { id: 2, code: 'ST-02', store: 'Kandal Wholesale', khan: 'Toul Kork', rep: 'Vanna P.', time: '09:30 AM', duration: '22 min', orderValue: '$1,180', status: 'Done', x: 156, y: 142 },
  { id: 3, code: 'ST-03', store: 'Borey Peng Huoth Mart', khan: 'Chbar Ampov', rep: 'Dara K.', time: '10:15 AM', duration: '18 min', orderValue: '$690', status: 'Done', x: 248, y: 118 },
  { id: 4, code: 'ST-04', store: 'Meanchey GT Depot', khan: 'Meanchey', rep: 'Sokha M.', time: '11:05 AM', duration: 'Live Now', orderValue: '$940', status: 'Active', x: 332, y: 82 },
]

const selectedStopId = ref(4)
const selectedStop = computed(
  () => visitStops.find(s => s.id === selectedStopId.value) || visitStops[0],
)

const stockItems = [
  { sku: 'AF-FRU-24', name: 'Fruit Plus Assorted 24pk', qty: 42, alert: 'Fresh' },
  { sku: 'AF-MNT-12', name: 'Mint Cool Candy Jar 12pk', qty: 9, alert: 'Expiry' },
  { sku: 'AF-CHW-36', name: 'Chewy Milk Pack 36ct', qty: 28, alert: 'Fresh' },
  { sku: 'AF-JLY-18', name: 'Fruity Jelly Cup Box', qty: 4, alert: 'Damaged' },
]

const reorderedSkus = ref<string[]>([])
const toggleReorder = (sku: string) => {
  if (reorderedSkus.value.includes(sku)) {
    reorderedSkus.value = reorderedSkus.value.filter(s => s !== sku)
  } else {
    reorderedSkus.value.push(sku)
  }
}

const territories = [
  { zone: 'Phnom Penh — Sen Sok & Toul Kork', asm: 'S. Rithy', stores: '1,420', coverage: 94 },
  { zone: 'Phnom Penh — Meanchey & Chbar Ampov', asm: 'K. Sophea', stores: '1,180', coverage: 89 },
  { zone: 'Kandal & Kampong Speu Corridor', asm: 'M. Dara', stores: '1,310', coverage: 84 },
  { zone: 'Siem Reap & Battambang North', asm: 'P. Visal', stores: '950', coverage: 79 },
]
</script>
