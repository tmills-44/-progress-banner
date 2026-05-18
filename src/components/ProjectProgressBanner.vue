<template>
  <div class="ppb-wrap" :class="{ 'ppb-wrap--stuck': isStuck }">

    <!-- ── Collapsed header (sticky) ────────────────────────────────── -->
    <div class="ppb-header" ref="headerEl">
      <div class="ppb-header-left" @click="expanded = !expanded">

        <div class="ppb-identity">
          <span class="ppb-name">{{ project.name }}</span>
          <span class="ppb-meta">{{ project.sponsor }} · {{ project.location }} · PM: {{ project.pm }}</span>
        </div>

        <div class="ppb-divider" />

        <!-- Mini phase rail — dots are individually clickable -->
        <div class="ppb-mini-rail">
          <template v-for="(phase, i) in phases" :key="phase.id">
            <div
              class="ppb-mini-phase"
              @click.stop="onDotClick(phase)"
              :title="phase.label + (phase.date ? ' · ' + phase.date : '')"
            >
              <div class="ppb-mini-dot" :class="phase.status" />
              <span class="ppb-mini-label" :class="phase.status">{{ phase.short }}</span>
              <span v-if="phase.date" class="ppb-mini-date">{{ phase.date }}</span>
            </div>
            <div v-if="i < phases.length - 1"
              class="ppb-mini-connector"
              :class="connectorClass(i)"
            />
          </template>
        </div>
      </div>

      <div class="ppb-header-right">
        <span v-if="activePhase" class="ppb-badge ppb-badge--active">
          <i class="ti ti-point-filled"></i>
          {{ activePhase.label }} — Active
        </span>
        <span v-if="pullableCount > 0" class="ppb-badge ppb-badge--data">
          <i class="ti ti-layers-intersect"></i>
          {{ pullableCount }} with data
        </span>
        <button class="ppb-toggle" type="button" @click="expanded = !expanded">
          {{ expanded ? 'Close' : 'Details' }}
          <i class="ti" :class="expanded ? 'ti-chevron-up' : 'ti-chevron-down'"></i>
        </button>
      </div>
    </div>

    <!-- ── Expanded phase cards ─────────────────────────────────────── -->
    <transition name="ppb-expand">
      <div v-if="expanded" class="ppb-cards">
        <div
          v-for="phase in phases"
          :key="phase.id"
          class="ppb-card"
          :class="phase.status"
        >
          <div class="ppb-card-top">
            <i class="ti ppb-card-icon" :class="phase.icon"></i>
            <span class="ppb-card-name">{{ phase.label }}</span>
          </div>

          <div class="ppb-card-status">
            <span class="ppb-card-dot" :class="phase.status"></span>
            {{ statusLabel(phase.status) }}
          </div>

          <div class="ppb-card-detail">

            <!-- Active -->
            <template v-if="phase.status === 'active'">
              <div class="ppb-detail-row">
                <span class="ppb-detail-key">Assigned</span>
                <span class="ppb-detail-val">{{ phase.assignee ?? project.pm }}</span>
              </div>
              <div v-if="phase.due" class="ppb-detail-row">
                <span class="ppb-detail-key">Due</span>
                <span class="ppb-detail-val">{{ phase.due }}</span>
              </div>
            </template>

            <!-- Done + survey synopsis -->
            <template v-else-if="phase.status === 'done' && phase.survey">
              <div class="ppb-detail-row">
                <span class="ppb-detail-key">Completed</span>
                <span class="ppb-detail-val">{{ phase.completedOn }}</span>
              </div>
              <div class="ppb-survey-synopsis">
                <div v-for="item in phase.survey" :key="item.label" class="ppb-synopsis-row">
                  <span class="ppb-synopsis-key">{{ item.label }}</span>
                  <span class="ppb-synopsis-val">{{ item.value }}</span>
                </div>
              </div>
            </template>

            <!-- Done plain -->
            <template v-else-if="phase.status === 'done'">
              <div class="ppb-detail-row">
                <span class="ppb-detail-key">Completed</span>
                <span class="ppb-detail-val">{{ phase.completedOn ?? '—' }}</span>
              </div>
            </template>

            <!-- Has-data: Estimate baselines -->
            <template v-else-if="phase.status === 'has-data' && phase.baselines">
              <div class="ppb-detail-row">
                <span class="ppb-detail-key">Active</span>
                <span class="ppb-detail-val ppb-baseline-active">{{ phase.baselines.active }}</span>
              </div>
              <div class="ppb-detail-row">
                <span class="ppb-detail-key">Snapshots</span>
                <span class="ppb-detail-val">{{ phase.baselines.templates.length }}T · {{ phase.baselines.coas.length }}C · {{ phase.baselines.saved.length }}S</span>
              </div>
              <button class="ppb-action-btn ppb-action-btn--blue" type="button" @click.stop="openPullPanel(phase)">
                <i class="ti ti-history"></i> Switch Baseline
              </button>
            </template>

            <!-- Has-data: MEL -->
            <template v-else-if="phase.status === 'has-data' && phase.mel">
              <div class="ppb-detail-row">
                <span class="ppb-detail-key">MEL ref</span>
                <span class="ppb-detail-val ppb-mono">{{ phase.mel.ref }}</span>
              </div>
              <div class="ppb-detail-row">
                <span class="ppb-detail-key">Sent</span>
                <span class="ppb-detail-val">{{ phase.mel.sentDate }}</span>
              </div>
              <div class="ppb-detail-row">
                <span class="ppb-detail-key">COAs</span>
                <span class="ppb-detail-val">{{ phase.mel.coas.length }} options</span>
              </div>
              <button class="ppb-action-btn ppb-action-btn--amber" type="button" @click.stop="openPullPanel(phase)">
                <i class="ti ti-file-spreadsheet"></i> View MEL
              </button>
            </template>

            <!-- Has-data: purchase orders -->
            <template v-else-if="phase.status === 'has-data' && phase.orders">
              <div v-for="order in phase.orders" :key="order.po" class="ppb-detail-row">
                <span class="ppb-detail-key">{{ order.type }}</span>
                <span class="ppb-detail-val ppb-mono">{{ order.po }}</span>
              </div>
              <div class="ppb-detail-row" style="margin-top:4px;">
                <span class="ppb-detail-key">Items</span>
                <span class="ppb-detail-val">{{ phase.orders.reduce((s,o) => s + o.items.length, 0) }} line items</span>
              </div>
              <button class="ppb-action-btn ppb-action-btn--amber" type="button" @click.stop="openPullPanel(phase)">
                <i class="ti ti-download"></i> Pull into ROM
              </button>
            </template>

            <!-- Not started -->
            <template v-else>
              <span class="ppb-detail-empty">Not started</span>
              <span v-if="phase.date" class="ppb-detail-target">Target: {{ phase.date }}</span>
            </template>

          </div>
        </div>
      </div>
    </transition>

    <!-- ── Side panel (overlay + slide-in) ─────────────────────────── -->
    <div v-if="pullPanel" class="ppb-overlay" @click="pullPanel = null" />
    <transition name="ppb-slide">
      <div v-if="pullPanel" class="ppb-pull-panel">

        <div class="ppb-pull-header">
          <div>
            <div class="ppb-pull-title">
              <i class="ti" :class="pullPanel.icon"></i>
              {{ pullPanel.label }}
            </div>
            <div class="ppb-pull-sub">{{ panelSubtitle }}</div>
          </div>
          <button class="ppb-pull-close" type="button" @click="pullPanel = null">
            <i class="ti ti-x"></i>
          </button>
        </div>

        <!-- Baseline picker -->
        <template v-if="pullPanel.baselines">
          <div class="ppb-panel-tabs">
            <button v-for="tab in baselineTabs" :key="tab.id"
              class="ppb-panel-tab" :class="{ 'ppb-panel-tab--active': baselineTab === tab.id }"
              type="button" @click="baselineTab = tab.id">
              {{ tab.label }}
              <span class="ppb-panel-tab-count">{{ tab.count }}</span>
            </button>
          </div>
          <div class="ppb-pull-body">
            <template v-if="baselineTab === 'templates'">
              <div v-for="t in pullPanel.baselines.templates" :key="t.id"
                class="ppb-baseline-row" :class="{ 'ppb-baseline-row--active': pullPanel.baselines.active === t.name }"
                @click="selectBaseline(t.name)">
                <div class="ppb-baseline-row-left">
                  <i class="ti ti-layout-grid ppb-baseline-icon"></i>
                  <div>
                    <div class="ppb-baseline-name">{{ t.name }}</div>
                    <div class="ppb-baseline-meta">{{ t.description }}</div>
                  </div>
                </div>
                <span v-if="pullPanel.baselines.active === t.name" class="ppb-baseline-active-tag">Active</span>
                <button v-else class="ppb-baseline-select-btn" type="button">Select</button>
              </div>
            </template>
            <template v-if="baselineTab === 'coas'">
              <div v-for="c in pullPanel.baselines.coas" :key="c.id"
                class="ppb-baseline-row" :class="{ 'ppb-baseline-row--active': pullPanel.baselines.active === c.name }"
                @click="selectBaseline(c.name)">
                <div class="ppb-baseline-row-left">
                  <i class="ti ti-list-check ppb-baseline-icon"></i>
                  <div>
                    <div class="ppb-baseline-name">{{ c.name }}</div>
                    <div class="ppb-baseline-meta">{{ c.lineItems }} line items · {{ c.total }}</div>
                  </div>
                </div>
                <span v-if="pullPanel.baselines.active === c.name" class="ppb-baseline-active-tag">Active</span>
                <button v-else class="ppb-baseline-select-btn" type="button">Select</button>
              </div>
            </template>
            <template v-if="baselineTab === 'saved'">
              <div v-for="s in pullPanel.baselines.saved" :key="s.id"
                class="ppb-baseline-row" :class="{ 'ppb-baseline-row--active': pullPanel.baselines.active === s.name }"
                @click="selectBaseline(s.name)">
                <div class="ppb-baseline-row-left">
                  <i class="ti ti-device-floppy ppb-baseline-icon"></i>
                  <div>
                    <div class="ppb-baseline-name">{{ s.name }}</div>
                    <div class="ppb-baseline-meta">Saved {{ s.savedOn }} · {{ s.total }}</div>
                  </div>
                </div>
                <span v-if="pullPanel.baselines.active === s.name" class="ppb-baseline-active-tag">Active</span>
                <button v-else class="ppb-baseline-select-btn" type="button">Select</button>
              </div>
            </template>
          </div>
          <div class="ppb-pull-footer">
            <span class="ppb-pull-count">Active: <strong>{{ pullPanel.baselines.active }}</strong></span>
            <button class="ppb-btn ppb-btn--ghost" type="button" @click="pullPanel = null">Close</button>
          </div>
        </template>

        <!-- MEL panel -->
        <template v-else-if="pullPanel.mel">
          <div class="ppb-mel-sent-bar">
            <i class="ti ti-send"></i>
            <span>Sent MEL: <strong>{{ pullPanel.mel.ref }}</strong></span>
            <span class="ppb-mel-sent-date">{{ pullPanel.mel.sentDate }}</span>
            <span class="ppb-mel-sent-badge">Submitted</span>
          </div>
          <div class="ppb-panel-tabs">
            <button v-for="(coa, i) in pullPanel.mel.coas" :key="coa.name"
              class="ppb-panel-tab" :class="{ 'ppb-panel-tab--active': melTab === i }"
              type="button" @click="melTab = i">
              {{ coa.name }}
              <span class="ppb-panel-tab-count">{{ coa.items.length }}</span>
            </button>
          </div>
          <div class="ppb-pull-body">
            <div class="ppb-pull-order">
              <div class="ppb-pull-order-head">
                <span class="ppb-pull-po">{{ pullPanel.mel.coas[melTab].name }}</span>
                <span class="ppb-pull-type">MEL COA</span>
                <label class="ppb-select-all">
                  <input type="checkbox" :checked="isMelCoaAllSelected(pullPanel.mel.coas[melTab])"
                    @change="toggleMelCoa(pullPanel.mel.coas[melTab], $event.target.checked)" />
                  Select all
                </label>
              </div>
              <div class="ppb-pull-items">
                <label v-for="item in pullPanel.mel.coas[melTab].items" :key="item.id"
                  class="ppb-pull-item" :class="{ 'ppb-pull-item--on': selectedItems.has(item.id) }">
                  <input type="checkbox" :checked="selectedItems.has(item.id)"
                    @change="toggleItem(item.id, $event.target.checked)" />
                  <div class="ppb-pull-item-text">
                    <span class="ppb-pull-item-desc">{{ item.description }}</span>
                    <span class="ppb-pull-item-meta">{{ item.partNumber }} · {{ item.vendor }} · ${{ item.unitCost.toLocaleString() }}</span>
                  </div>
                </label>
              </div>
            </div>
          </div>
          <div class="ppb-pull-footer">
            <span class="ppb-pull-count">{{ selectedItems.size }} item{{ selectedItems.size !== 1 ? 's' : '' }} selected</span>
            <div style="display:flex;gap:8px;">
              <button class="ppb-btn ppb-btn--ghost" type="button" @click="pullPanel = null">Cancel</button>
              <button class="ppb-btn ppb-btn--primary" type="button" :disabled="selectedItems.size === 0" @click="confirmPull">
                <i class="ti ti-circle-check"></i> Import to Material tab
              </button>
            </div>
          </div>
        </template>

        <!-- Purchase orders panel -->
        <template v-else-if="pullPanel.orders">
          <div class="ppb-pull-body">
            <div v-for="order in pullPanel.orders" :key="order.po" class="ppb-pull-order">
              <div class="ppb-pull-order-head">
                <span class="ppb-pull-po">{{ order.po }}</span>
                <span class="ppb-pull-type">{{ order.type }}</span>
                <label class="ppb-select-all">
                  <input type="checkbox" :checked="isOrderAllSelected(order)"
                    @change="toggleOrder(order, $event.target.checked)" />
                  Select all
                </label>
              </div>
              <div class="ppb-pull-items">
                <label v-for="item in order.items" :key="item.id"
                  class="ppb-pull-item" :class="{ 'ppb-pull-item--on': selectedItems.has(item.id) }">
                  <input type="checkbox" :checked="selectedItems.has(item.id)"
                    @change="toggleItem(item.id, $event.target.checked)" />
                  <div class="ppb-pull-item-text">
                    <span class="ppb-pull-item-desc">{{ item.description }}</span>
                    <span class="ppb-pull-item-meta">{{ item.partNumber }} · {{ item.vendor }} · ${{ item.unitCost.toLocaleString() }}</span>
                  </div>
                </label>
              </div>
            </div>
          </div>
          <div class="ppb-pull-footer">
            <span class="ppb-pull-count">{{ selectedItems.size }} item{{ selectedItems.size !== 1 ? 's' : '' }} selected</span>
            <div style="display:flex;gap:8px;">
              <button class="ppb-btn ppb-btn--ghost" type="button" @click="pullPanel = null">Cancel</button>
              <button class="ppb-btn ppb-btn--primary" type="button" :disabled="selectedItems.size === 0" @click="confirmPull">
                <i class="ti ti-circle-check"></i> Import to Material tab
              </button>
            </div>
          </div>
        </template>

      </div>
    </transition>

    <!-- ── Toast ───────────────────────────────────────────────────── -->
    <transition name="ppb-toast">
      <div v-if="toast" class="ppb-toast">
        <i class="ti ti-circle-check"></i> {{ toast }}
      </div>
    </transition>

  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const project = ref({
  name: 'Fort Bragg – Bldg 12 VTC',
  sponsor: 'US Army', location: 'Fort Bragg, NC', pm: 'J. Mills',
})

const phases = ref([
  {
    id: 'survey', label: 'Survey', short: 'Survey', icon: 'ti-clipboard-list',
    status: 'done', date: 'May 9', completedOn: 'May 9, 2026',
    survey: [
      { label: 'Displays',  value: '4 × 65" 4K' },
      { label: 'Inputs',    value: '8 (4 HDMI, 2 HDBaseT, 2 USB-C)' },
      { label: 'Switcher',  value: 'Crestron DM-MD8×8' },
      { label: 'Control',   value: 'Crestron TSW-770' },
      { label: 'Audio',     value: 'Biamp Tesira FORTE' },
    ],
  },
  {
    id: 'design', label: 'Design', short: 'Design', icon: 'ti-ruler-2',
    status: 'has-data', date: 'May 14',
    mel: {
      ref: 'MEL-2026-041', sentDate: 'May 14, 2026',
      coas: [
        {
          name: 'COA A — Full AV',
          items: [
            { id: 'm1', description: 'Crestron DM-MD8×8 Switcher',   partNumber: 'DM-MD8X8',    vendor: 'Crestron', unitCost: 7200 },
            { id: 'm2', description: 'Crestron TSW-770 Touch Screen', partNumber: 'TSW-770-B-S', vendor: 'Crestron', unitCost: 1850 },
            { id: 'm3', description: 'Biamp Tesira FORTE AI DSP',     partNumber: 'FORTE-AI',    vendor: 'Biamp',    unitCost: 3400 },
            { id: 'm4', description: '65" 4K UHD Display (qty 4)',    partNumber: 'UN65TU8000',  vendor: 'Samsung',  unitCost: 1350 },
            { id: 'm5', description: 'Shure MXA910 Ceiling Array Mic',partNumber: 'MXA910-A',   vendor: 'Shure',    unitCost: 2100 },
          ],
        },
        {
          name: 'COA B — Basic AV',
          items: [
            { id: 'm6', description: 'Extron SW4 HD 4K HDMI Switcher',partNumber: '60-1689-01', vendor: 'Extron',   unitCost: 980  },
            { id: 'm7', description: 'Crestron TSW-560 Touch Screen', partNumber: 'TSW-560-B-S',vendor: 'Crestron', unitCost: 820  },
            { id: 'm8', description: '65" 4K UHD Display (qty 4)',    partNumber: 'UN65TU8000', vendor: 'Samsung',  unitCost: 1350 },
            { id: 'm9', description: 'Yamaha RM-CG Ceiling Mic',      partNumber: 'RM-CG',      vendor: 'Yamaha',   unitCost: 990  },
          ],
        },
      ],
    },
  },
  {
    id: 'estimate', label: 'Estimate', short: 'Est.', icon: 'ti-calculator',
    status: 'has-data', date: 'May 17',
    baselines: {
      active: 'COA A — Full AV',
      templates: [
        { id: 't1', name: 'Baseline A', description: 'Minimal labor, no subcontractor' },
        { id: 't2', name: 'Baseline B', description: 'Standard AV integration package' },
        { id: 't3', name: 'Baseline C', description: 'Full AV + IT + security scope' },
        { id: 't4', name: 'Baseline D', description: 'Large-venue / auditorium package' },
      ],
      coas: [
        { id: 'c1', name: 'COA A — Full AV',  lineItems: 42, total: '$487,200' },
        { id: 'c2', name: 'COA B — Basic AV', lineItems: 28, total: '$214,600' },
      ],
      saved: [
        { id: 's1', name: 'Snapshot — May 9 (post-survey)', savedOn: 'May 9, 2026',  total: '$412,000' },
        { id: 's2', name: 'Snapshot — May 14 (pre-MEL)',    savedOn: 'May 14, 2026', total: '$487,200' },
        { id: 's3', name: 'Snapshot — May 16 (Gov review)', savedOn: 'May 16, 2026', total: '$451,800' },
      ],
    },
  },
  {
    id: 'buy', label: 'Engineering / Buy', short: 'Eng.', icon: 'ti-cpu',
    status: 'has-data', date: 'Jun 1',
    orders: [
      {
        po: 'PO-2026-0441', type: 'Milling Order',
        items: [
          { id: 'i1', description: 'Custom rack panel 3U',     partNumber: 'CP-3U-19',  vendor: 'Middle Atlantic', unitCost: 420  },
          { id: 'i2', description: 'Rack-mount UPS 1500VA',    partNumber: 'SUA1500RM', vendor: 'APC',             unitCost: 1140 },
          { id: 'i3', description: 'Patch panel 24-port Cat6', partNumber: 'PP-C6-24',  vendor: 'Belden',          unitCost: 88   },
        ],
      },
      {
        po: 'PO-2026-0398', type: 'Purchase Order',
        items: [
          { id: 'i4', description: 'Conference codec XT+',  partNumber: 'CTS-CODEC',  vendor: 'Cisco',   unitCost: 8400 },
          { id: 'i5', description: '65" 4K display',        partNumber: 'UN65TU8000', vendor: 'Samsung', unitCost: 1350 },
        ],
      },
    ],
  },
  { id: 'shipping', label: 'Shipping', short: 'Ship',   icon: 'ti-package',        status: 'pending', date: 'Jul 15' },
  { id: 'staging',  label: 'Staging',  short: 'Stage',  icon: 'ti-device-desktop', status: 'pending', date: 'Aug 4'  },
  { id: 'install',  label: 'Install',  short: 'Install',icon: 'ti-tool',           status: 'pending', date: 'Aug 18' },
  { id: 'closeout', label: 'Closeout', short: 'Close',  icon: 'ti-circle-check',   status: 'pending', date: 'Sep 5'  },
])

// ── UI state ──────────────────────────────────────────────────────────
const expanded      = ref(true)
const pullPanel     = ref(null)
const selectedItems = ref(new Set())
const melTab        = ref(0)
const baselineTab   = ref('coas')
const toast         = ref(null)
const headerEl      = ref(null)
const isStuck       = ref(false)

// ── Sticky detection ──────────────────────────────────────────────────
let observer
onMounted(() => {
  if (!headerEl.value) return
  const sentinel = document.createElement('div')
  sentinel.style.cssText = 'position:absolute;top:0;height:1px;pointer-events:none'
  headerEl.value.parentElement?.insertBefore(sentinel, headerEl.value)
  observer = new IntersectionObserver(
    ([e]) => { isStuck.value = e.intersectionRatio < 1 },
    { threshold: [1] }
  )
  observer.observe(sentinel)
})
onUnmounted(() => observer?.disconnect())

// ── Computed ──────────────────────────────────────────────────────────
const activePhase   = computed(() => phases.value.find(p => p.status === 'active'))
const pullableCount = computed(() => phases.value.filter(p => p.status === 'has-data' || (p.status === 'done' && p.survey)).length)
const doneUpTo      = computed(() => {
  let last = -1
  phases.value.forEach((p, i) => { if (p.status === 'done' || p.status === 'has-data' || p.status === 'active') last = i })
  return last
})

const panelSubtitle = computed(() => {
  if (!pullPanel.value) return ''
  if (pullPanel.value.baselines) return 'Pick the baseline snapshot to work from'
  if (pullPanel.value.mel)       return 'Select items to import as material line items'
  if (pullPanel.value.orders)    return 'Select items to import as material line items'
  return ''
})

const baselineTabs = computed(() => {
  if (!pullPanel.value?.baselines) return []
  const b = pullPanel.value.baselines
  return [
    { id: 'coas',      label: 'COA Versions',    count: b.coas.length },
    { id: 'saved',     label: 'Saved Snapshots', count: b.saved.length },
    { id: 'templates', label: 'Templates',        count: b.templates.length },
  ]
})

// ── Helpers ───────────────────────────────────────────────────────────
function statusLabel(s) {
  return { active: 'Active', done: 'Complete', 'has-data': 'Data available', pending: 'Not started' }[s] ?? s
}

function connectorClass(i) {
  const a = phases.value[i].status
  const b = phases.value[i + 1].status
  if (a === 'done' && (b === 'done' || b === 'has-data' || b === 'active')) return 'filled'
  if (a === 'has-data' && (b === 'has-data' || b === 'active')) return 'filled'
  return ''
}

function onDotClick(phase) {
  if (phase.status === 'pending') {
    expanded.value = true
    return
  }
  if (phase.mel || phase.orders || phase.baselines) {
    openPullPanel(phase)
  } else {
    expanded.value = !expanded.value
  }
}

function openPullPanel(phase) {
  pullPanel.value = phase
  selectedItems.value = new Set()
  melTab.value = 0
  baselineTab.value = 'coas'
}

function selectBaseline(name) {
  const phase = phases.value.find(p => p.id === 'estimate')
  if (phase?.baselines) phase.baselines.active = name
  if (pullPanel.value?.baselines) pullPanel.value.baselines.active = name
  pullPanel.value = null
  toast.value = `Baseline set: ${name}`
  setTimeout(() => { toast.value = null }, 3000)
}

function isOrderAllSelected(order) {
  return order.items.every(i => selectedItems.value.has(i.id))
}
function toggleOrder(order, checked) {
  const s = new Set(selectedItems.value)
  order.items.forEach(i => checked ? s.add(i.id) : s.delete(i.id))
  selectedItems.value = s
}
function isMelCoaAllSelected(coa) {
  return coa.items.every(i => selectedItems.value.has(i.id))
}
function toggleMelCoa(coa, checked) {
  const s = new Set(selectedItems.value)
  coa.items.forEach(i => checked ? s.add(i.id) : s.delete(i.id))
  selectedItems.value = s
}
function toggleItem(id, checked) {
  const s = new Set(selectedItems.value)
  checked ? s.add(id) : s.delete(id)
  selectedItems.value = s
}
function confirmPull() {
  const count = selectedItems.value.size
  pullPanel.value = null
  selectedItems.value = new Set()
  toast.value = `${count} item${count !== 1 ? 's' : ''} imported to Material tab`
  setTimeout(() => { toast.value = null }, 3000)
}
</script>

<style scoped>
/* ── Wrapper + sticky ── */
.ppb-wrap {
  position: sticky;
  top: 0;
  z-index: 20;
  font-family: 'Inter', -apple-system, 'Segoe UI', sans-serif;
  transition: box-shadow 0.2s;
}
.ppb-wrap--stuck {
  box-shadow: 0 2px 12px rgba(26,33,51,0.12);
}

/* ── Header row ── */
.ppb-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 8px 18px;
  min-height: 44px;
  background: var(--rom-accent-bg);
  border-bottom: 1px solid var(--rom-border);
  user-select: none;
}

.ppb-header-left {
  display: flex; align-items: center; gap: 16px; flex: 1; min-width: 0;
  cursor: pointer;
}

/* Identity */
.ppb-identity { display: flex; flex-direction: column; gap: 1px; flex-shrink: 0; }
.ppb-name { font-size: 12px; font-weight: 700; color: var(--rom-text); white-space: nowrap; }
.ppb-meta { font-size: 10px; color: var(--rom-text-muted); white-space: nowrap; }
.ppb-divider { width: 1px; height: 28px; background: var(--rom-border); flex-shrink: 0; }

/* Mini rail */
.ppb-mini-rail { display: flex; align-items: center; flex: 1; min-width: 0; }
.ppb-mini-phase {
  display: flex; flex-direction: column; align-items: center; gap: 2px;
  cursor: pointer;
  padding: 3px 4px;
  border-radius: 4px;
  transition: background 0.12s;
}
.ppb-mini-phase:hover { background: rgba(26,95,180,0.08); }

.ppb-mini-dot {
  width: 10px; height: 10px; border-radius: 50%;
  background: var(--rom-border);
  border: 2px solid var(--rom-border);
  transition: transform 0.15s, box-shadow 0.15s;
}
.ppb-mini-phase:hover .ppb-mini-dot { transform: scale(1.25); }
.ppb-mini-dot.active   { background: var(--rom-accent); border-color: var(--rom-accent); box-shadow: 0 0 0 3px rgba(26,95,180,0.2); }
.ppb-mini-dot.done     { background: #16a34a; border-color: #16a34a; }
.ppb-mini-dot.has-data { background: #d97706; border-color: #d97706; box-shadow: 0 0 0 3px rgba(217,119,6,0.18); }

.ppb-mini-label {
  font-size: 9px; color: var(--rom-text-faint); white-space: nowrap; line-height: 1; font-weight: 500;
}
.ppb-mini-label.active   { color: var(--rom-accent); font-weight: 700; }
.ppb-mini-label.done     { color: #16a34a; font-weight: 600; }
.ppb-mini-label.has-data { color: #d97706; font-weight: 700; }

.ppb-mini-date {
  font-size: 8px; color: var(--rom-text-faint); white-space: nowrap; line-height: 1;
  font-family: ui-monospace, Consolas, monospace;
}

.ppb-mini-connector {
  flex: 1; height: 2px;
  background: var(--rom-border);
  margin-bottom: 18px;
  min-width: 8px;
  transition: background 0.3s;
  border-radius: 1px;
}
.ppb-mini-connector.filled { background: #16a34a; }

/* Right side */
.ppb-header-right { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
.ppb-badge {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: 11px; font-weight: 600;
  border-radius: 20px; padding: 3px 11px; white-space: nowrap;
}
.ppb-badge .ti { font-size: 11px; }
.ppb-badge--active { background: rgba(26,95,180,0.1); color: var(--rom-accent); border: 1px solid rgba(26,95,180,0.25); }
.ppb-badge--data   { background: rgba(217,119,6,0.1);  color: #b45309;           border: 1px solid rgba(217,119,6,0.28); }

.ppb-toggle {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: 11px; font-weight: 600;
  color: var(--rom-accent-dark);
  background: var(--rom-surface); border: 1px solid var(--rom-border);
  border-radius: 4px; padding: 4px 11px;
  cursor: pointer; font-family: inherit;
  transition: background 0.12s, border-color 0.12s;
}
.ppb-toggle:hover { background: var(--rom-surface-alt); border-color: var(--rom-accent); }
.ppb-toggle .ti { font-size: 11px; }

/* ── Expanded cards grid ── */
.ppb-cards {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  border-bottom: 1px solid var(--rom-border);
}
.ppb-card {
  padding: 14px 14px 16px;
  background: var(--rom-surface);
  border-right: 1px solid var(--rom-border);
  border-left: 3px solid transparent;
  display: flex; flex-direction: column; gap: 7px;
  transition: background 0.12s;
  min-height: 160px;
}
.ppb-card:last-child { border-right: none; }
.ppb-card:hover { background: var(--rom-surface-alt); }

/* State left-border treatments */
.ppb-card.active   { border-left-color: var(--rom-accent);  background: rgba(26,95,180,0.03); }
.ppb-card.done     { border-left-color: #16a34a;             background: rgba(22,163,74,0.03); }
.ppb-card.has-data { border-left-color: #d97706;             background: rgba(217,119,6,0.03); }

.ppb-card-top { display: flex; align-items: center; gap: 6px; }
.ppb-card-icon { font-size: 14px; color: var(--rom-text-faint); }
.ppb-card.active   .ppb-card-icon { color: var(--rom-accent); }
.ppb-card.has-data .ppb-card-icon { color: #d97706; }
.ppb-card.done     .ppb-card-icon { color: #16a34a; }

.ppb-card-name {
  font-size: 10px; font-weight: 800;
  color: var(--rom-text-muted);
  text-transform: uppercase; letter-spacing: 0.06em; line-height: 1.2;
}
.ppb-card.active   .ppb-card-name { color: var(--rom-accent-dark); }
.ppb-card.has-data .ppb-card-name { color: #92400e; }
.ppb-card.done     .ppb-card-name { color: #14532d; }

.ppb-card-status {
  display: flex; align-items: center; gap: 5px;
  font-size: 10px; font-weight: 600; color: var(--rom-text-faint);
}
.ppb-card.active   .ppb-card-status { color: var(--rom-accent); }
.ppb-card.has-data .ppb-card-status { color: #d97706; }
.ppb-card.done     .ppb-card-status { color: #16a34a; }

.ppb-card-dot {
  width: 6px; height: 6px; border-radius: 50%; background: var(--rom-border); flex-shrink: 0;
}
.ppb-card-dot.active   { background: var(--rom-accent); }
.ppb-card-dot.has-data { background: #f59e0b; }
.ppb-card-dot.done     { background: #22c55e; }

.ppb-card-detail {
  font-size: 11px; color: var(--rom-text-muted);
  border-top: 1px solid var(--rom-border);
  padding-top: 8px; margin-top: 2px;
  display: flex; flex-direction: column; gap: 5px;
  flex: 1;
}
.ppb-detail-row { display: flex; justify-content: space-between; gap: 4px; align-items: baseline; }
.ppb-detail-key { font-size: 9px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.05em; color: var(--rom-text-faint); flex-shrink: 0; }
.ppb-detail-val { color: var(--rom-text); font-weight: 600; text-align: right; font-size: 11px; }
.ppb-mono { font-family: ui-monospace, Consolas, monospace; font-size: 9px; }
.ppb-detail-empty { color: var(--rom-text-faint); font-style: italic; font-size: 11px; }
.ppb-detail-target { font-size: 9px; color: var(--rom-text-faint); font-family: ui-monospace, Consolas, monospace; }
.ppb-baseline-active { font-weight: 700; color: var(--rom-accent-dark); font-size: 10px; }

/* Survey synopsis */
.ppb-survey-synopsis { display: flex; flex-direction: column; gap: 4px; margin-top: 3px; padding-top: 5px; border-top: 1px solid var(--rom-border); }
.ppb-synopsis-row { display: flex; justify-content: space-between; gap: 4px; }
.ppb-synopsis-key { font-size: 9px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.04em; color: var(--rom-text-faint); flex-shrink: 0; }
.ppb-synopsis-val { font-size: 10px; color: var(--rom-text); font-weight: 500; text-align: right; }

/* Action buttons */
.ppb-action-btn {
  margin-top: auto; align-self: flex-start;
  display: inline-flex; align-items: center; gap: 4px;
  font-size: 10px; font-weight: 700;
  border-radius: 4px; padding: 5px 10px;
  cursor: pointer; font-family: inherit;
  border: 1px solid; transition: background 0.12s;
}
.ppb-action-btn .ti { font-size: 11px; }
.ppb-action-btn--amber { background: rgba(217,119,6,0.08); color: #92400e; border-color: rgba(217,119,6,0.3); }
.ppb-action-btn--amber:hover { background: rgba(217,119,6,0.16); }
.ppb-action-btn--blue  { background: rgba(26,95,180,0.08); color: var(--rom-accent-dark); border-color: rgba(26,95,180,0.25); }
.ppb-action-btn--blue:hover  { background: rgba(26,95,180,0.15); }

/* ── Expand animation ── */
.ppb-expand-enter-active, .ppb-expand-leave-active {
  transition: max-height 0.25s ease, opacity 0.2s ease;
  max-height: 400px; overflow: hidden;
}
.ppb-expand-enter-from, .ppb-expand-leave-to { max-height: 0; opacity: 0; }

/* ── Overlay + panel ── */
.ppb-overlay { position: fixed; inset: 0; background: rgba(26,33,51,0.28); z-index: 99; }
.ppb-pull-panel {
  position: fixed; top: 0; right: 0; bottom: 0; width: 460px;
  background: var(--rom-surface); border-left: 1px solid var(--rom-border);
  z-index: 100; display: flex; flex-direction: column;
  box-shadow: -6px 0 40px rgba(26,33,51,0.18);
}

.ppb-pull-header {
  display: flex; align-items: flex-start; justify-content: space-between; gap: 12px;
  padding: 18px 20px 14px;
  border-bottom: 1px solid var(--rom-border);
  background: var(--rom-surface-alt); flex-shrink: 0;
}
.ppb-pull-title {
  display: flex; align-items: center; gap: 7px;
  font-size: 14px; font-weight: 700; color: var(--rom-text);
}
.ppb-pull-title .ti { color: var(--rom-accent); font-size: 16px; }
.ppb-pull-sub { font-size: 11px; color: var(--rom-text-muted); margin-top: 3px; }
.ppb-pull-close {
  background: none; border: 1px solid var(--rom-border); border-radius: 4px;
  padding: 5px 7px; cursor: pointer; color: var(--rom-text-muted); font-size: 12px; flex-shrink: 0;
}
.ppb-pull-close:hover { background: var(--rom-border); }

/* MEL sent bar */
.ppb-mel-sent-bar {
  display: flex; align-items: center; gap: 8px;
  padding: 10px 20px; background: var(--rom-info-bg, #e6f1fb);
  border-bottom: 1px solid var(--rom-border);
  font-size: 12px; color: var(--rom-info); flex-shrink: 0;
}
.ppb-mel-sent-bar .ti { font-size: 14px; }
.ppb-mel-sent-date { color: var(--rom-text-muted); margin-left: 2px; }
.ppb-mel-sent-badge { margin-left: auto; font-size: 10px; font-weight: 700; background: var(--rom-info); color: #fff; border-radius: 4px; padding: 2px 8px; }

/* Tabs (shared by MEL and baseline) */
.ppb-panel-tabs {
  display: flex; border-bottom: 1px solid var(--rom-border); flex-shrink: 0;
}
.ppb-panel-tab {
  display: flex; align-items: center; gap: 6px;
  padding: 10px 16px; font-size: 12px; font-weight: 500;
  color: var(--rom-text-muted); background: none; border: none;
  border-bottom: 2px solid transparent; cursor: pointer; font-family: inherit;
  margin-bottom: -1px; transition: color 0.12s, border-color 0.12s;
}
.ppb-panel-tab:hover { color: var(--rom-text); }
.ppb-panel-tab--active { color: var(--rom-accent); border-bottom-color: var(--rom-accent); font-weight: 700; }
.ppb-panel-tab-count {
  font-size: 10px; padding: 1px 6px; background: var(--rom-accent-bg);
  color: var(--rom-accent-dark); border-radius: 8px;
}

.ppb-pull-body { flex: 1; overflow-y: auto; padding: 14px 20px; display: flex; flex-direction: column; gap: 16px; }

/* Baseline rows */
.ppb-baseline-row {
  display: flex; align-items: center; justify-content: space-between; gap: 12px;
  padding: 11px 12px; border-radius: var(--rom-radius);
  border: 1px solid transparent; cursor: pointer; transition: background 0.12s;
}
.ppb-baseline-row:hover { background: var(--rom-surface-alt); border-color: var(--rom-border); }
.ppb-baseline-row--active { background: var(--rom-accent-bg); border-color: rgba(26,95,180,0.25); }
.ppb-baseline-row-left { display: flex; align-items: center; gap: 10px; flex: 1; min-width: 0; }
.ppb-baseline-icon { font-size: 18px; color: var(--rom-text-faint); flex-shrink: 0; }
.ppb-baseline-row--active .ppb-baseline-icon { color: var(--rom-accent); }
.ppb-baseline-name { font-size: 13px; font-weight: 600; color: var(--rom-text); }
.ppb-baseline-meta { font-size: 10px; color: var(--rom-text-muted); margin-top: 2px; }
.ppb-baseline-active-tag { font-size: 10px; font-weight: 700; background: var(--rom-accent); color: #fff; border-radius: 4px; padding: 3px 9px; white-space: nowrap; flex-shrink: 0; }
.ppb-baseline-select-btn {
  font-size: 11px; font-weight: 600; padding: 5px 13px; border-radius: 4px;
  border: 1px solid var(--rom-border); background: var(--rom-surface); color: var(--rom-accent-dark);
  cursor: pointer; font-family: inherit; white-space: nowrap; flex-shrink: 0;
  transition: background 0.12s, border-color 0.12s;
}
.ppb-baseline-select-btn:hover { background: var(--rom-accent-bg); border-color: var(--rom-accent); }

/* Order / item rows */
.ppb-pull-order { display: flex; flex-direction: column; gap: 4px; }
.ppb-pull-order-head { display: flex; align-items: center; gap: 8px; margin-bottom: 6px; }
.ppb-pull-po { font-size: 12px; font-weight: 700; font-family: ui-monospace, Consolas, monospace; color: var(--rom-text); }
.ppb-pull-type { font-size: 10px; font-weight: 600; background: var(--rom-accent-bg); color: var(--rom-accent-dark); border: 1px solid rgba(26,95,180,0.2); border-radius: 4px; padding: 1px 7px; }
.ppb-select-all { display: flex; align-items: center; gap: 5px; font-size: 11px; color: var(--rom-text-muted); cursor: pointer; margin-left: auto; }

.ppb-pull-items { display: flex; flex-direction: column; gap: 2px; }
.ppb-pull-item {
  display: flex; align-items: flex-start; gap: 10px;
  padding: 9px 10px; border-radius: var(--rom-radius);
  cursor: pointer; border: 1px solid transparent; transition: background 0.1s;
}
.ppb-pull-item:hover { background: var(--rom-surface-alt); }
.ppb-pull-item--on { background: var(--rom-accent-bg); border-color: rgba(26,95,180,0.2); }
.ppb-pull-item input[type="checkbox"] { margin-top: 2px; flex-shrink: 0; accent-color: var(--rom-accent); }
.ppb-pull-item-text { display: flex; flex-direction: column; gap: 2px; }
.ppb-pull-item-desc { font-size: 12px; font-weight: 500; color: var(--rom-text); }
.ppb-pull-item-meta { font-size: 10px; color: var(--rom-text-muted); }

.ppb-pull-footer {
  border-top: 1px solid var(--rom-border); padding: 14px 20px;
  display: flex; align-items: center; justify-content: space-between; gap: 12px;
  flex-shrink: 0; background: var(--rom-surface-alt);
}
.ppb-pull-count { font-size: 12px; color: var(--rom-text-muted); }

.ppb-btn {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: 12px; font-weight: 600; padding: 7px 14px;
  border-radius: var(--rom-radius); cursor: pointer; border: 1px solid; font-family: inherit;
  transition: background 0.12s, opacity 0.12s;
}
.ppb-btn:disabled { opacity: 0.4; cursor: default; pointer-events: none; }
.ppb-btn .ti { font-size: 12px; }
.ppb-btn--ghost { background: var(--rom-surface); border-color: var(--rom-border); color: var(--rom-text-muted); }
.ppb-btn--ghost:hover { background: var(--rom-surface-alt); }
.ppb-btn--primary { background: var(--rom-accent); border-color: var(--rom-accent); color: #fff; }
.ppb-btn--primary:hover:not(:disabled) { background: var(--rom-accent-dark); border-color: var(--rom-accent-dark); }

/* ── Slide + toast animations ── */
.ppb-slide-enter-active, .ppb-slide-leave-active { transition: transform 0.22s ease; }
.ppb-slide-enter-from, .ppb-slide-leave-to { transform: translateX(100%); }

.ppb-toast {
  position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%);
  display: flex; align-items: center; gap: 8px;
  background: var(--rom-header-bg); color: #fff;
  font-size: 13px; font-weight: 500; padding: 10px 18px;
  border-radius: var(--rom-radius); box-shadow: 0 4px 20px rgba(0,0,0,0.25);
  z-index: 200; white-space: nowrap;
}
.ppb-toast .ti { color: #7dd3fc; font-size: 14px; }
.ppb-toast-enter-active, .ppb-toast-leave-active { transition: opacity 0.2s, transform 0.2s; }
.ppb-toast-enter-from, .ppb-toast-leave-to { opacity: 0; transform: translateX(-50%) translateY(8px); }
</style>
