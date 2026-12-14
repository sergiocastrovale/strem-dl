<script setup lang="ts">
import { ArrowDown, ArrowUp, ArrowUpRight, ClipboardCopy, Download, ExternalLink, FolderOpen, Pause, Play, RotateCcw, Trash2, Zap } from '@lucide/vue'
import { computed, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import CheckBox from '../components/CheckBox.vue'
import EmptyState from '../components/EmptyState.vue'
import { canOpen, linkHost } from '../lib/addon'
import {
  displayName,
  entryMeta,
  formatBytes,
  formatDuration,
  percentOf,
  useDownloads,
  type DownloadEntry,
} from '../lib/downloads'
import { copyText, openLink, showInFolder } from '../lib/platform'
import { metaLine } from '../lib/streamMeta'
import { showToast } from '../lib/toast'

type Filter = 'all' | 'active' | 'failed' | 'finished'
type SortKey = 'name' | 'size' | 'progress' | 'status' | 'speed' | 'eta'

const COLUMNS: { key: SortKey; label: string; right?: boolean }[] = [
  { key: 'name', label: 'Name' },
  { key: 'size', label: 'Size', right: true },
  { key: 'progress', label: 'Progress' },
  { key: 'status', label: 'Status' },
  { key: 'speed', label: 'Speed' },
  { key: 'eta', label: 'ETA' },
]

/** Roughly how far along each status is, for sorting by it. */
const STATUS_ORDER: Record<DownloadEntry['status'], number> = {
  downloading: 0,
  queued: 1,
  paused: 2,
  failed: 3,
  opened: 4,
  done: 5,
}

const STATUS_LABELS: Record<DownloadEntry['status'], string> = {
  opened: 'Opened',
  queued: 'Queued',
  downloading: 'Downloading',
  paused: 'Paused',
  done: 'Done',
  failed: 'Failed',
}

const downloads = useDownloads()
const router = useRouter()
const error = ref<string | null>(null)
const filter = ref<Filter>('all')
/** Null keeps the list's own order: newest first. */
const sort = ref<{ key: SortKey; descending: boolean } | null>(null)
const selected = ref(new Set<string>())
const focused = ref<string | null>(null)
/** Where a shift-click extends from. */
let anchor: string | null = null

const messageOf = (cause: unknown) => (cause instanceof Error ? cause.message : String(cause))
const isFinished = (entry: DownloadEntry) => entry.status === 'done' || entry.status === 'opened'

const all = downloads.items
const countOf = (status: DownloadEntry['status']) => all.value.filter((entry) => entry.status === status).length
const finishedCount = computed(() => all.value.filter(isFinished).length)
const failedCount = computed(() => countOf('failed'))

const filters = computed<{ id: Filter; label: string; count: number }[]>(() => [
  { id: 'all', label: 'All', count: all.value.length },
  { id: 'active', label: 'Active', count: all.value.length - finishedCount.value - failedCount.value },
  { id: 'failed', label: 'Failed', count: failedCount.value },
  { id: 'finished', label: 'Done', count: finishedCount.value },
])

const summary = computed(() =>
  downloads.managed
    ? `${countOf('downloading')} downloading · ${countOf('queued')} queued · ${countOf('done')} done`
    : `${countOf('opened')} opened · Downloads run in the desktop app`,
)

function shows(entry: DownloadEntry): boolean {
  if (filter.value === 'all') return true
  if (filter.value === 'finished') return isFinished(entry)
  if (filter.value === 'failed') return entry.status === 'failed'
  return !isFinished(entry) && entry.status !== 'failed'
}

/** What a column sorts by. Null for nothing to show, which goes last either way. */
function sortValue(entry: DownloadEntry, key: SortKey): string | number | null {
  switch (key) {
    case 'name':
      return displayName(entry).toLocaleLowerCase()
    case 'size':
      return entry.totalBytes ?? (entry.doneBytes || null)
    case 'progress':
      return entry.status === 'opened' ? null : (percentOf(entry) ?? 0)
    case 'status':
      return STATUS_ORDER[entry.status]
    case 'speed':
      return entry.status === 'downloading' ? downloads.speedOf(entry.url) || null : null
    case 'eta':
      return etaSeconds(entry)
  }
}

const visible = computed(() => {
  const rows = all.value.filter(shows)
  const order = sort.value
  if (!order) return rows
  const sign = order.descending ? -1 : 1
  // Stable, so equal rows keep newest first.
  return rows
    .map((entry) => ({ entry, value: sortValue(entry, order.key) }))
    .sort((a, b) => {
      if (a.value === null || b.value === null) return a.value === b.value ? 0 : a.value === null ? 1 : -1
      if (typeof a.value === 'string') return sign * a.value.localeCompare(b.value as string)
      return sign * (a.value - (b.value as number))
    })
    .map(({ entry }) => entry)
})

/** Up, then down, then back to newest first. */
function sortBy(key: SortKey) {
  const current = sort.value
  if (current?.key !== key) sort.value = { key, descending: false }
  else if (!current.descending) sort.value = { key, descending: true }
  else sort.value = null
}

const ariaSort = (key: SortKey) => (sort.value?.key !== key ? 'none' : sort.value.descending ? 'descending' : 'ascending')
const emptyText = computed(() => {
  if (all.value.length) return { title: 'Nothing here with this filter.', hint: 'Pick another filter to see the rest of your downloads.' }
  const hint = downloads.managed ? 'Double-click a link on Home to download it.' : 'Links to files you open on Home show up here.'
  return { title: "You don't have any downloads yet.", hint }
})
const chosen = computed(() => all.value.filter((entry) => selected.value.has(entry.url)))
const detail = computed(() => visible.value.find((entry) => entry.url === focused.value) ?? null)
const canPause = computed(() => chosen.value.some((entry) => entry.status === 'queued' || entry.status === 'downloading'))
const canResume = computed(() => chosen.value.some((entry) => entry.status === 'paused' || entry.status === 'failed'))
const canForce = (entry: DownloadEntry) => entry.status === 'queued' || entry.status === 'paused' || entry.status === 'failed'
const canForceStart = computed(() => downloads.managed && chosen.value.some(canForce))

// Rows hidden by a filter or removed shouldn't stay secretly selected.
watch(visible, (rows) => {
  const shown = new Set(rows.map((entry) => entry.url))
  const kept = [...selected.value].filter((url) => shown.has(url))
  if (kept.length !== selected.value.size) selected.value = new Set(kept)
})

/** The checkbox adds to the selection. Shift adds everything from the last one ticked. */
function toggle(entry: DownloadEntry, event: MouseEvent) {
  const next = new Set(selected.value)
  if (event.shiftKey && anchor) {
    const urls = visible.value.map((row) => row.url)
    const [a, b] = [urls.indexOf(anchor), urls.indexOf(entry.url)].sort((x, y) => x - y)
    if (a >= 0) urls.slice(a, b + 1).forEach((url) => next.add(url))
    else next.add(entry.url)
  } else {
    if (next.has(entry.url)) next.delete(entry.url)
    else next.add(entry.url)
    anchor = entry.url
  }
  selected.value = next
  focused.value = entry.url
}

/** Clicking a row picks only that one, and shows its details. */
function click(entry: DownloadEntry) {
  anchor = entry.url
  focused.value = entry.url
  selected.value = new Set([entry.url])
}

function move(step: number) {
  const rows = visible.value
  if (!rows.length) return
  const current = rows.findIndex((entry) => entry.url === focused.value)
  const index = current < 0 ? 0 : Math.min(rows.length - 1, Math.max(0, current + step))
  anchor = rows[index].url
  focused.value = anchor
  selected.value = new Set([anchor])
  document.getElementById(`download-${index}`)?.scrollIntoView({ block: 'nearest' })
}

async function act(run: () => Promise<unknown>, failure: string) {
  error.value = null
  try {
    await run()
  } catch (cause) {
    error.value = `${failure}: ${messageOf(cause)}`
  }
}

const forceStartChosen = () =>
  act(() => Promise.all(chosen.value.filter(canForce).map((entry) => downloads.forceStart(entry.url))), "Couldn't start")
const retry = (entry: DownloadEntry) => act(() => downloads.resume(entry.url), "Couldn't retry")
const resumeChosen = () => act(() => Promise.all(chosen.value.map((entry) => downloads.resume(entry.url))), "Couldn't resume")
const pauseChosen = () => act(() => Promise.all(chosen.value.map((entry) => downloads.pause(entry.url))), "Couldn't pause")
const removeChosen = () => act(() => Promise.all(chosen.value.map((entry) => downloads.remove(entry.url))), "Couldn't remove")

function open(entry: DownloadEntry) {
  act(async () => {
    if (!canOpen(entry.url)) throw new Error(`can't open this link type: ${entry.url}`)
    await openLink(entry.url)
    await downloads.recordOpened(entry)
    showToast('Opened link in browser')
  }, "Couldn't open the link")
}

function copy(entry: DownloadEntry) {
  act(async () => {
    await copyText(entry.url)
    showToast('Link copied')
  }, "Couldn't copy the link")
}

function reveal(entry: DownloadEntry) {
  const path = entry.filePath
  if (!path) return
  act(async () => {
    await showInFolder(path)
    showToast(`Opened ${path.replace(/[/\\][^/\\]*$/, '')}`)
  }, "Couldn't show the file")
}

/** Pause what's running, start anything else now whatever the limit, and show what's saved. */
function doubleClick(entry: DownloadEntry) {
  if (!downloads.managed) return
  const { status, url } = entry
  if (status === 'done') reveal(entry)
  else if (status === 'downloading') act(() => downloads.pause(url), "Couldn't pause")
  else if (canForce(entry)) act(() => downloads.forceStart(url), "Couldn't start")
}

function browse(entry: DownloadEntry) {
  const query: Record<string, string> = { url: entry.addonUrl }
  if (entry.path.length) query.path = JSON.stringify(entry.path)
  router.push({ name: 'browse', query })
}

const where = (entry: DownloadEntry) => [entry.addonName, ...entry.path.map((segment) => segment.label)].join(' › ')
const when = (entry: DownloadEntry) => new Date(entry.openedAt).toLocaleString(undefined, { dateStyle: 'short', timeStyle: 'short' })

function metaText(entry: DownloadEntry) {
  return metaLine(entryMeta(entry)) || linkHost(entry.url) || ''
}

function sizeText(entry: DownloadEntry) {
  if (entry.totalBytes) return formatBytes(entry.totalBytes)
  return entry.doneBytes ? `${formatBytes(entry.doneBytes)}+` : ''
}

function speedText(entry: DownloadEntry) {
  if (entry.status !== 'downloading') return ''
  const speed = downloads.speedOf(entry.url)
  return speed ? `${formatBytes(speed)}/s` : ''
}

function etaSeconds(entry: DownloadEntry): number | null {
  const speed = downloads.speedOf(entry.url)
  if (entry.status !== 'downloading' || !speed || !entry.totalBytes) return null
  return (entry.totalBytes - entry.doneBytes) / speed
}

function etaText(entry: DownloadEntry) {
  if (entry.status === 'queued') return 'waiting'
  const seconds = etaSeconds(entry)
  return seconds === null ? '' : formatDuration(seconds)
}

const statusText = (entry: DownloadEntry) => (entry.status === 'downloading' && downloads.stageOf(entry.url)) || STATUS_LABELS[entry.status]
</script>

<template>
  <div class="page">
    <div class="header">
      <h1 class="page-title">Downloads</h1>
      <template v-if="all.length">
        <span class="summary">{{ summary }}</span>
        <span class="grow" />
        <button
          class="btn action"
          type="button"
          :disabled="!canForceStart"
          title="Start now, even if more downloads than the limit are running"
          @click="forceStartChosen"
        >
          <Zap :size="13" />Force start
        </button>
        <button class="btn action" type="button" :disabled="!canResume" @click="resumeChosen"><Play :size="13" />Resume</button>
        <button class="btn action" type="button" :disabled="!canPause" @click="pauseChosen"><Pause :size="13" />Pause</button>
        <button class="btn action" type="button" :disabled="!chosen.length" @click="removeChosen"><Trash2 :size="13" />Remove</button>
        <span class="divider" />
        <div class="segmented filters" role="group" aria-label="Show">
          <button
            v-for="option in filters"
            :key="option.id"
            type="button"
            :class="{ on: filter === option.id }"
            :aria-pressed="filter === option.id"
            @click="filter = option.id"
          >
            {{ option.label }}<span class="filter-count mono">{{ option.count }}</span>
          </button>
        </div>
      </template>
    </div>

    <EmptyState v-if="!visible.length" :icon="Download" :title="emptyText.title" :hint="emptyText.hint" />
    <div v-else class="table">
      <div class="columns head mono" role="row">
        <span />
        <button
          v-for="column in COLUMNS"
          :key="column.key"
          class="sort"
          :class="{ right: column.right, on: sort?.key === column.key }"
          type="button"
          role="columnheader"
          :aria-sort="ariaSort(column.key)"
          @click="sortBy(column.key)"
        >
          {{ column.label }}
          <ArrowDown v-if="sort?.key === column.key && sort.descending" :size="12" />
          <ArrowUp v-else-if="sort?.key === column.key" :size="12" />
        </button>
      </div>
      <div
        class="rows"
        tabindex="0"
        role="grid"
        aria-label="Downloads"
        @keydown.down.prevent="move(1)"
        @keydown.up.prevent="move(-1)"
      >
        <div
          v-for="(entry, index) in visible"
          :id="`download-${index}`"
          :key="entry.url"
          class="columns row"
          :class="{ selected: selected.has(entry.url), focused: focused === entry.url }"
          role="row"
          :aria-selected="selected.has(entry.url)"
          @click="click(entry)"
          @dblclick="doubleClick(entry)"
        >
          <CheckBox :state="selected.has(entry.url) ? 'on' : 'off'" :label="`Select ${displayName(entry)}`" @toggle="toggle(entry, $event)" />
          <div class="name">
            <span class="title" :title="displayName(entry)">{{ displayName(entry) }}</span>
            <span class="meta mono">{{ metaText(entry) }}</span>
          </div>
          <span class="size mono right">{{ sizeText(entry) }}</span>
          <div class="progress">
            <template v-if="entry.status !== 'opened'">
              <div class="track" role="progressbar" aria-valuemin="0" aria-valuemax="100" :aria-valuenow="percentOf(entry) ?? undefined">
                <div class="fill" :class="entry.status" :style="{ width: `${percentOf(entry) ?? 0}%` }" />
              </div>
              <span class="percent mono">{{ percentOf(entry) === null ? '' : `${percentOf(entry)}%` }}</span>
            </template>
          </div>
          <span class="status" :class="entry.status" :title="entry.error ?? statusText(entry)">{{ statusText(entry) }}</span>
          <span class="speed mono">{{ speedText(entry) }}</span>
          <span class="eta mono">{{ etaText(entry) }}</span>
        </div>
      </div>
    </div>

    <div v-if="detail" class="details">
      <div class="facts">
        <span class="key">Link</span><span class="value mono" :title="detail.url">{{ detail.url }}</span>
        <template v-if="detail.filePath">
          <span class="key">Saved to</span><span class="value mono" :title="detail.filePath">{{ detail.filePath }}</span>
        </template>
        <template v-if="detail.mediaUrl && detail.mediaUrl !== detail.url">
          <span class="key">Video at</span><span class="value mono" :title="detail.mediaUrl">{{ linkHost(detail.mediaUrl) }}</span>
        </template>
        <span class="key">Addon</span><span class="value plain" :title="where(detail)">{{ where(detail) }}</span>
        <span class="key">Added</span><span class="value plain">{{ when(detail) }}</span>
        <template v-if="detail.error">
          <span class="key">Error</span><span class="value failed">{{ detail.error }}</span>
        </template>
        <template v-if="detail.attempts.length">
          <span class="key">Sources tried</span>
          <span class="value plain tried"><span v-for="attempt in detail.attempts" :key="attempt.name">{{ attempt.name }}: {{ attempt.error }}</span></span>
        </template>
        <template v-if="downloads.noteOf(detail.url)">
          <span class="key">Note</span><span class="value plain">{{ downloads.noteOf(detail.url) }}</span>
        </template>
      </div>
      <div class="detail-actions">
        <button v-if="detail.status === 'failed' && downloads.managed" class="btn detail-action" type="button" @click="retry(detail)"><RotateCcw :size="14" />Retry</button>
        <button v-else class="btn detail-action" type="button" :disabled="detail.status !== 'done' || !downloads.managed" @click="reveal(detail)"><FolderOpen :size="14" />Show in folder</button>
        <button class="btn detail-action" type="button" @click="open(detail)"><ExternalLink :size="14" />Open link</button>
        <button class="btn detail-action" type="button" @click="copy(detail)"><ClipboardCopy :size="14" />Copy link</button>
        <button class="btn-primary detail-action" type="button" @click="browse(detail)"><ArrowUpRight :size="14" />Go to addon</button>
      </div>
    </div>

    <div v-if="error || downloads.error.value" class="error-bar" role="alert">{{ error || downloads.error.value }}</div>
  </div>
</template>

<style scoped>
.page {
  display: flex;
  flex-direction: column;
  height: 100%;
  min-height: 0;
}

.header {
  display: flex;
  flex: none;
  flex-wrap: wrap;
  gap: 8px;
  align-items: center;
  padding: 20px 24px 14px;
}

h1 {
  margin: 0 12px 0 0;
}

.summary {
  color: var(--muted);
  font-size: 14.5px;
}

.grow {
  flex: 1;
}

.action {
  height: 30px;
  padding: 0 10px;
  font-size: 14.5px;
}

.divider {
  flex: none;
  width: 1px;
  height: 20px;
  margin: 0 6px;
  background: var(--field-border);
}

.filters button {
  gap: 6px;
  height: 24px;
  padding: 0 10px;
  font-size: 14px;
  font-weight: 500;
}

.filter-count {
  font-size: 12.5px;
  font-weight: 500;
  opacity: 0.7;
}

.table {
  display: flex;
  flex: 1;
  flex-direction: column;
  min-height: 0;
  overflow: auto hidden;
}

.columns {
  display: grid;
  flex: none;
  grid-template-columns: 36px minmax(120px, 1fr) 80px 200px 120px 90px 80px;
  align-items: center;
  min-width: 726px;
  padding: 0 24px;
}

.head {
  height: 30px;
  color: var(--dim);
  font-size: 12.5px;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  border-bottom: 1px solid var(--border);
}

.right {
  padding-right: 16px;
  text-align: right;
}

.sort {
  display: inline-flex;
  gap: 4px;
  align-items: center;
  height: 100%;
  padding: 0;
  color: inherit;
  font: inherit;
  letter-spacing: inherit;
  text-transform: inherit;
  background: none;
  border: none;
  cursor: pointer;
}

.sort.right {
  justify-content: flex-end;
}

.sort:hover,
.sort.on {
  color: var(--text);
}

.rows {
  flex: 1;
  min-height: 0;
  overflow: hidden auto;
  outline: none;
}

.row {
  height: 54px;
  border-bottom: 1px solid var(--hairline);
  cursor: pointer;
  user-select: none;
}

.row:hover {
  background: var(--row-hover);
}

.row.selected {
  background: var(--row-selected);
}

.row.focused {
  box-shadow: inset 3px 0 0 var(--accent);
}

.name {
  display: flex;
  flex-direction: column;
  gap: 3px;
  min-width: 0;
}

.title {
  overflow: hidden;
  font-weight: 500;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.meta {
  overflow: hidden;
  color: var(--muted);
  font-size: 13px;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.size {
  color: var(--soft);
  font-size: 14px;
}

.progress {
  display: flex;
  gap: 10px;
  align-items: center;
  padding-right: 16px;
}

.track {
  flex: 1;
  height: 8px;
  overflow: hidden;
  background: var(--chip);
  border-radius: 3px;
}

.fill {
  height: 100%;
  background: var(--accent);
  border-radius: 3px;
}

.fill.done {
  background: var(--done-bar);
}

.fill.paused {
  background: var(--star);
}

.fill.failed {
  background: var(--danger);
}

.percent {
  flex: none;
  width: 34px;
  color: var(--secondary);
  font-size: 13px;
  font-weight: 500;
  text-align: right;
}

.status {
  overflow: hidden;
  padding-right: 8px;
  color: var(--secondary);
  font-size: 14.5px;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.status.done {
  color: var(--accent);
}

.status.downloading {
  color: var(--text);
}

.status.paused {
  color: var(--star);
}

.status.failed {
  color: var(--danger);
}

.speed {
  color: var(--soft);
  font-size: 14px;
}

.eta {
  color: var(--muted);
  font-size: 14px;
}

.details {
  display: flex;
  flex: none;
  gap: 24px;
  align-items: flex-start;
  max-height: 45%;
  padding: 16px 24px;
  overflow: auto;
  background: var(--inset);
  border-top: 1px solid var(--border);
}

.facts {
  display: grid;
  flex: 1;
  grid-template-columns: max-content minmax(0, 1fr);
  gap: 10px 16px;
  min-width: 0;
  font-size: 15px;
}

.key {
  color: var(--dim);
}

.value {
  min-width: 0;
  overflow: hidden;
  color: var(--soft);
  font-size: 14.5px;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.value.plain {
  color: var(--text);
  font-size: 15px;
}

.value.failed {
  color: var(--danger);
  font-size: 15px;
  white-space: normal;
  overflow-wrap: anywhere;
}

.tried {
  display: flex;
  flex-direction: column;
  gap: 2px;
  white-space: normal;
}

.detail-actions {
  display: grid;
  flex: none;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
}

.detail-action {
  gap: 7px;
  justify-content: flex-start;
  height: 32px;
  padding: 0 12px;
  font-size: 14.5px;
  font-weight: 500;
}

.detail-action.btn-primary {
  font-weight: 600;
}

.btn.detail-action svg {
  color: var(--soft);
}

.error-bar {
  flex: none;
  padding: 8px 24px;
  color: var(--danger);
  font-size: 14.5px;
  background: var(--inset);
  border-top: 1px solid var(--border);
  overflow-wrap: anywhere;
}
</style>
