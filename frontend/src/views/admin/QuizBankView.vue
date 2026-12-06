<template>
  <div>
    <div class="page-header">
      <div>
        <h1 class="page-title">문제은행 관리</h1>
        <p class="text-sm text-gray-400 mt-0.5">교육 퀴즈 문항을 등록·관리합니다. 교육 등록 시 문제은행에서 문항을 가져올 수 있습니다.</p>
      </div>
      <div class="flex gap-2">
        <button v-if="selected.size > 0" @click="downloadSelected"
          class="btn-secondary text-sm flex items-center gap-1.5 border-green-300! text-green-700! hover:bg-green-50!">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/>
          </svg>
          선택 문제 다운로드 ({{ selected.size }})
        </button>
        <button v-if="totalElements > 0" @click="downloadAll" :disabled="downloadingAll"
          class="btn-secondary text-sm flex items-center gap-1.5 border-green-300! text-green-700! hover:bg-green-50! disabled:opacity-50"
          :title="hasFilter ? '현재 검색조건에 해당하는 문항을 모두 Excel로 내려받습니다' : '문제은행 전체 문항을 Excel로 내려받습니다'">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/>
          </svg>
          {{ downloadingAll ? '다운로드 중...' : `${hasFilter ? '검색결과' : '전체'} 다운로드 (${totalElements})` }}
        </button>
        <button @click="showBulkModal = true" class="btn-secondary text-sm flex items-center gap-1.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l4-4m0 0l4 4m-4-4v12"/>
          </svg>
          Excel 일괄 등록
        </button>
        <button @click="openCreate" class="btn-primary text-sm flex items-center gap-1.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/>
          </svg>
          문제 추가
        </button>
      </div>
    </div>

    <div class="page-body">

    <!-- 필터 -->
    <div class="card mb-4 flex flex-wrap gap-3 items-end">
      <div class="flex flex-col gap-1">
        <label class="text-xs text-gray-500">분류</label>
        <select v-model="filters.category" @change="search" class="input w-48 text-sm">
          <option value="">전체</option>
          <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
        </select>
      </div>
      <div class="flex flex-col gap-1">
        <label class="text-xs text-gray-500">난이도</label>
        <select v-model="filters.difficulty" @change="search" class="input w-28 text-sm">
          <option value="">전체</option>
          <option value="상">상</option>
          <option value="중">중</option>
          <option value="하">하</option>
        </select>
      </div>
      <div class="flex flex-col gap-1 flex-1 min-w-48">
        <label class="text-xs text-gray-500">문제 검색</label>
        <input v-model="filters.keyword" @input="debouncedSearch" placeholder="문제 내용 검색..." class="input text-sm" />
      </div>
      <span class="text-xs text-gray-400 ml-auto pb-2">총 {{ totalElements }}문항</span>
    </div>

    <!-- 분류별 문제 현황 -->
    <div class="card mb-4">
      <div class="flex items-center justify-between mb-3">
        <h2 class="font-semibold text-gray-800 text-sm">분류별 문제 현황</h2>
        <span class="text-xs text-gray-400">분류를 클릭하면 해당 분류로 필터링됩니다 · 휴지통으로 분류 전체 삭제</span>
      </div>
      <div v-if="categoryStats.length === 0" class="text-xs text-gray-400 py-1">등록된 문제가 없습니다.</div>
      <div v-else class="flex flex-wrap gap-2">
        <div v-for="s in categoryStats" :key="s.category ?? '__none__'"
          class="flex items-center gap-2 pl-3 pr-1.5 py-1.5 rounded-lg border transition-colors"
          :class="filters.category === (s.category ?? '') && s.category !== null
            ? 'border-indigo-300 bg-indigo-50' : 'border-gray-200 bg-gray-50'">
          <button @click="filterByCategory(s.category)" class="flex items-center gap-2">
            <span class="text-sm font-medium" :class="s.category ? 'text-gray-700' : 'text-gray-400 italic'">
              {{ s.category || '미분류' }}
            </span>
            <span class="text-xs font-bold px-1.5 py-0.5 rounded-sm bg-indigo-100 text-indigo-700">{{ s.count }}</span>
          </button>
          <button @click="deleteCategory(s)" :disabled="deletingCategory"
            class="text-gray-400 hover:text-red-500 rounded-sm p-0.5 disabled:opacity-40"
            :title="`'${s.category || '미분류'}' 분류의 문제 전체 삭제`">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 목록 -->
    <div ref="listEl" class="card">
      <div v-if="loading" class="text-center py-10 text-gray-500">로딩 중...</div>
      <div v-else-if="questions.length === 0" class="text-center py-10 text-gray-400">
        등록된 문제가 없습니다. "문제 추가" 또는 "Excel 일괄 등록"으로 문항을 등록하세요.
      </div>
      <template v-else>
        <div class="overflow-x-auto"><table class="w-full text-sm">
          <thead>
            <tr class="border-b">
              <th class="py-3 px-4 w-10">
                <input type="checkbox" class="w-4 h-4 rounded-sm text-primary-500 cursor-pointer"
                  :checked="questions.length > 0 && questions.every(q => selected.has(q.id))"
                  :indeterminate="questions.some(q => selected.has(q.id)) && !questions.every(q => selected.has(q.id))"
                  @change="togglePageAll($event.target.checked)" />
              </th>
              <th class="text-left py-3 px-4 font-semibold text-gray-600 w-16">ID</th>
              <th class="text-left py-3 px-4 font-semibold text-gray-600 w-32">분류</th>
              <th class="text-left py-3 px-4 font-semibold text-gray-600 w-20">난이도</th>
              <th class="text-left py-3 px-4 font-semibold text-gray-600">문제</th>
              <th class="text-left py-3 px-4 font-semibold text-gray-600 w-16">정답</th>
              <th class="text-left py-3 px-4 font-semibold text-gray-600 w-28">등록일</th>
              <th class="py-3 px-4 w-32"></th>
            </tr>
          </thead>
          <tbody>
            <template v-for="q in questions" :key="q.id">
              <tr class="border-b hover:bg-gray-50 cursor-pointer" @click="toggleExpand(q.id)">
                <td class="py-3 px-4" @click.stop>
                  <input type="checkbox" class="w-4 h-4 rounded-sm text-primary-500 cursor-pointer"
                    :checked="selected.has(q.id)" @change="toggleSelect(q)" />
                </td>
                <td class="py-3 px-4 text-gray-400 text-xs">{{ q.id }}</td>
                <td class="py-3 px-4">
                  <span v-if="q.category" class="text-xs font-medium px-2 py-0.5 rounded-sm bg-indigo-100 text-indigo-700">{{ q.category }}</span>
                  <span v-else class="text-xs text-gray-400">-</span>
                </td>
                <td class="py-3 px-4">
                  <span class="text-xs font-bold px-2 py-0.5 rounded-sm" :class="difficultyClass(q.difficulty)">{{ q.difficulty || '중' }}</span>
                </td>
                <td class="py-3 px-4 text-gray-800">
                  <div class="flex items-center gap-1.5">
                    <svg class="w-3.5 h-3.5 text-gray-400 shrink-0 transition-transform"
                      :class="expandedId === q.id ? 'rotate-90' : ''" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
                    </svg>
                    <span class="line-clamp-1">{{ q.question }}</span>
                  </div>
                </td>
                <td class="py-3 px-4">
                  <span class="font-mono font-bold text-primary-600 whitespace-nowrap">{{ formatAnswer(q.correctAnswer) }}</span>
                </td>
                <td class="py-3 px-4 text-gray-400 text-xs whitespace-nowrap">{{ formatDate(q.createdAt) }}</td>
                <td class="py-3 px-4" @click.stop>
                  <div class="flex items-center gap-1 justify-end">
                    <button @click="openEdit(q)"
                      class="text-xs px-2 py-1 rounded-sm border border-gray-200 text-gray-600 hover:bg-gray-50">수정</button>
                    <button @click="confirmDelete(q)"
                      class="text-xs px-2 py-1 rounded-sm border border-red-100 text-red-500 hover:bg-red-50">삭제</button>
                  </div>
                </td>
              </tr>
              <!-- 상세(보기·해설) -->
              <tr v-if="expandedId === q.id" class="border-b bg-gray-50/60">
                <td colspan="2"></td>
                <td colspan="6" class="py-3 px-4">
                  <div class="space-y-1 text-sm">
                    <p v-if="isMultiAnswer(q.correctAnswer)" class="text-[11px] text-indigo-600 font-medium mb-1">
                      복수 정답 문항 — 정답 보기를 모두 선택해야 정답 처리됩니다.
                    </p>
                    <p v-for="letter in OPTION_LETTERS" :key="letter"
                      class="flex gap-2"
                      :class="isCorrectOption(q.correctAnswer, letter) ? 'text-green-700 font-semibold'
                        : (optionOf(q, letter) ? 'text-gray-600' : 'text-gray-400')">
                      <span class="font-mono w-4 shrink-0">{{ letter }}.</span>
                      <span>{{ optionOf(q, letter) || '-' }}</span>
                      <span v-if="isCorrectOption(q.correctAnswer, letter)" class="text-[10px] px-1.5 py-0.5 rounded-sm bg-green-100 text-green-700 font-bold self-center">정답</span>
                    </p>
                    <p v-if="q.explanation" class="mt-2 pt-2 border-t border-gray-200 text-xs text-gray-500">
                      <span class="font-semibold text-gray-600">해설</span> {{ q.explanation }}
                    </p>
                  </div>
                </td>
              </tr>
            </template>
          </tbody>
        </table></div>
      </template>
    </div>

    <!-- 페이지네이션 -->
    <div v-if="totalPages > 1" class="flex justify-center items-center gap-1 mt-4">
      <button @click="goPage(page - 1)" :disabled="page === 0"
        class="px-2 py-1.5 rounded-sm border text-xs text-gray-500 border-gray-300 hover:bg-gray-50 disabled:opacity-30">‹</button>
      <span class="px-3 text-xs text-gray-500">{{ page + 1 }} / {{ totalPages }}</span>
      <button @click="goPage(page + 1)" :disabled="page >= totalPages - 1"
        class="px-2 py-1.5 rounded-sm border text-xs text-gray-500 border-gray-300 hover:bg-gray-50 disabled:opacity-30">›</button>
    </div>

    <!-- 추가/수정 모달 -->
    <div v-if="showForm" class="fixed inset-0 z-50 flex items-center justify-center bg-black/40 p-4">
      <div class="bg-white rounded-xl shadow-xl w-full max-w-2xl p-6 max-h-[90vh] overflow-y-auto">
        <h2 class="text-lg font-bold mb-4">{{ form.id ? '문제 수정' : '문제 추가' }}</h2>
        <div class="space-y-3">
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div>
              <label class="text-sm font-medium text-gray-700">분류</label>
              <input v-model="form.category" list="qb-categories" class="input w-full mt-1" placeholder="예: 개인정보보호" />
              <datalist id="qb-categories">
                <option v-for="c in categories" :key="c" :value="c" />
              </datalist>
            </div>
            <div>
              <label class="text-sm font-medium text-gray-700">난이도 *</label>
              <select v-model="form.difficulty" class="input w-full mt-1">
                <option value="상">상</option>
                <option value="중">중</option>
                <option value="하">하</option>
              </select>
            </div>
            <div>
              <label class="text-sm font-medium text-gray-700">정답 * <span class="text-xs font-normal text-gray-400">(복수 선택 가능)</span></label>
              <div class="flex gap-1.5 mt-1">
                <label v-for="l in OPTION_LETTERS" :key="l"
                  class="flex-1 flex items-center justify-center gap-1 py-2 rounded-lg border text-sm font-medium select-none"
                  :class="[
                    answerLetters.includes(l) ? 'border-primary-500 bg-primary-50 text-primary-700' : 'border-gray-200 text-gray-500',
                    optionFilled(l) ? 'cursor-pointer hover:bg-gray-50' : 'opacity-40 cursor-not-allowed'
                  ]">
                  <input type="checkbox" class="hidden" :value="l" :disabled="!optionFilled(l)"
                    :checked="answerLetters.includes(l)" @change="toggleAnswer(l)" />
                  {{ l }}
                </label>
              </div>
            </div>
          </div>
          <div>
            <label class="text-sm font-medium text-gray-700">문제 *</label>
            <textarea v-model="form.question" rows="2" class="input w-full mt-1" placeholder="문제를 입력하세요"></textarea>
          </div>
          <div v-for="l in OPTION_LETTERS" :key="l">
            <label class="text-sm font-medium text-gray-700">보기 {{ l }}{{ l === 'A' || l === 'B' ? ' *' : '' }}</label>
            <input v-model="form['option' + l]" class="input w-full mt-1" :placeholder="`보기 ${l}`" />
          </div>
          <div>
            <label class="text-sm font-medium text-gray-700">해설 (선택)</label>
            <textarea v-model="form.explanation" rows="2" class="input w-full mt-1" placeholder="정답 해설을 입력하세요"></textarea>
          </div>
        </div>
        <div class="flex justify-end gap-2 mt-5">
          <button @click="showForm = false" class="btn-secondary">취소</button>
          <button @click="submitForm" :disabled="saving || !form.question || !form.optionA || !form.optionB || !answerLetters.length" class="btn-primary">
            {{ saving ? '저장 중...' : '저장' }}
          </button>
        </div>
      </div>
    </div>

    <!-- Excel 일괄 등록 모달 -->
    <BulkImportModal
      v-if="showBulkModal"
      ref="bulkModalRef"
      title="문제은행 Excel 일괄 등록"
      desc="엑셀 템플릿을 다운로드하여 문항을 작성한 후 업로드하세요. 분류·문제·보기A/B·정답(A~E)은 필수이며, 복수 정답은 'A,B'처럼 콤마로 구분하거나 'AB'처럼 붙여 써도 됩니다."
      :template-loading="templateLoading"
      @close="showBulkModal = false; bulkModalRef?.reset()"
      @download-template="downloadTemplate"
      @upload="handleBulkUpload"
    />

    </div><!-- /page-body -->
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useFitPageSize, keepFirstRow } from '@/composables/useFitPageSize'
import * as XLSX from 'xlsx-js-style'
import { safeRows } from '@/utils/spreadsheet'
import { quizBankApi } from '@/api'
import BulkImportModal from '@/components/BulkImportModal.vue'
import { useDebounceFn } from '@vueuse/core'
import { answerLetters as parseAnswer, toAnswerString, formatAnswer, isMultiAnswer, isCorrectOption, OPTION_LETTERS } from '@/utils/quizAnswer'

const questions = ref([])
const categories = ref([])
const categoryStats = ref([])
const deletingCategory = ref(false)
const loading = ref(true)
const page = ref(0)
const totalPages = ref(0)
const totalElements = ref(0)
const filters = ref({ category: '', difficulty: '', keyword: '' })
const expandedId = ref(null)
const downloadingAll = ref(false)

const hasFilter = computed(() =>
  !!(filters.value.category || filters.value.difficulty || filters.value.keyword))

// 목록 조회/다운로드가 동일한 검색조건을 쓰도록 공통화
function activeFilterParams() {
  return {
    ...(filters.value.category && { category: filters.value.category }),
    ...(filters.value.difficulty && { difficulty: filters.value.difficulty }),
    ...(filters.value.keyword && { keyword: filters.value.keyword }),
  }
}

const showForm = ref(false)
const saving = ref(false)
const form = ref(emptyForm())

const showBulkModal = ref(false)
const bulkModalRef = ref(null)
const templateLoading = ref(false)

function emptyForm() {
  return { id: null, category: '', difficulty: '중', question: '', optionA: '', optionB: '', optionC: '', optionD: '', optionE: '', correctAnswer: 'A', explanation: '' }
}

function optionOf(q, letter) { return q['option' + letter] }

// ── 정답(복수 선택 가능) ──
const answerLetters = computed(() => parseAnswer(form.value.correctAnswer))

/** 보기 A·B는 필수라 항상 선택 가능, C~E는 내용이 있을 때만 정답으로 지정할 수 있다. */
function optionFilled(letter) {
  return letter === 'A' || letter === 'B' ? true : !!form.value['option' + letter]?.trim()
}

function toggleAnswer(letter) {
  const next = answerLetters.value.includes(letter)
    ? answerLetters.value.filter(l => l !== letter)
    : [...answerLetters.value, letter]
  form.value.correctAnswer = toAnswerString(next)
}

function difficultyClass(d) {
  return { '상': 'bg-red-100 text-red-600', '중': 'bg-amber-100 text-amber-700', '하': 'bg-green-100 text-green-700' }[d] || 'bg-amber-100 text-amber-700'
}

function toggleExpand(id) { expandedId.value = expandedId.value === id ? null : id }

// ── 선택 & Excel 다운로드 (일괄등록 양식과 동일 형식) ──
const selected = ref(new Map())   // id → 문항 객체 (페이지 이동해도 선택 유지)

function toggleSelect(q) {
  const next = new Map(selected.value)
  if (next.has(q.id)) next.delete(q.id)
  else next.set(q.id, q)
  selected.value = next
}

function togglePageAll(checked) {
  const next = new Map(selected.value)
  for (const q of questions.value) {
    if (checked) next.set(q.id, q)
    else next.delete(q.id)
  }
  selected.value = next
}

// 문항 배열을 일괄등록 양식과 동일한 형식의 Excel로 저장
function exportQuestions(items, scopeLabel) {
  const HEADERS = ['분류', '난이도(상/중/하)*', '문제*', '보기A*', '보기B*', '보기C', '보기D', '보기E',
    '정답(A~E, 복수는 A,B 또는 AB)*', '해설']
  const rows = items.map(q => [
    q.category ?? '', q.difficulty ?? '중', q.question, q.optionA, q.optionB,
    q.optionC ?? '', q.optionD ?? '', q.optionE ?? '',
    toAnswerString(parseAnswer(q.correctAnswer)), q.explanation ?? '',
  ])
  const ws = XLSX.utils.aoa_to_sheet([HEADERS, ...safeRows(rows)])
  // 헤더 스타일 (일괄등록 템플릿과 동일한 느낌)
  for (let c = 0; c < HEADERS.length; c++) {
    const addr = XLSX.utils.encode_cell({ r: 0, c })
    ws[addr].s = { font: { bold: true }, fill: { fgColor: { rgb: 'E5E7EB' } } }
  }
  ws['!cols'] = [{ wch: 14 }, { wch: 14 }, { wch: 60 }, { wch: 30 }, { wch: 30 }, { wch: 30 }, { wch: 30 }, { wch: 30 }, { wch: 24 }, { wch: 40 }]
  const wb = XLSX.utils.book_new()
  XLSX.utils.book_append_sheet(wb, ws, '문제은행')
  const d = new Date().toISOString().slice(0, 10).replace(/-/g, '')
  XLSX.writeFile(wb, `문제은행_${scopeLabel}${items.length}건_${d}.xlsx`)
}

function downloadSelected() {
  const items = [...selected.value.values()].sort((a, b) => a.id - b.id)
  if (!items.length) return
  exportQuestions(items, '선택')
}

// 현재 검색조건(없으면 전체)의 모든 문항을 서버에서 페이지 단위로 모아 다운로드
async function downloadAll() {
  downloadingAll.value = true
  try {
    const CHUNK = 500
    const items = []
    for (let p = 0; ; p++) {
      const res = await quizBankApi.list({ page: p, size: CHUNK, ...activeFilterParams() })
      const content = res.data?.content ?? []
      items.push(...content)
      const totalPages = res.data?.page?.totalPages ?? res.data?.totalPages ?? 0
      if (content.length < CHUNK || p + 1 >= totalPages) break
    }
    if (!items.length) {
      alert('다운로드할 문제가 없습니다.')
      return
    }
    exportQuestions(items, hasFilter.value ? '검색결과' : '전체')
  } catch (e) {
    alert(e || '다운로드에 실패했습니다.')
  } finally {
    downloadingAll.value = false
  }
}

const debouncedSearch = useDebounceFn(() => { page.value = 0; load() }, 400)
function search() { page.value = 0; load() }
function goPage(p) {
  const t = Math.max(0, Math.min(p, totalPages.value - 1))
  if (t !== page.value) { page.value = t; load() }
}

// 한 페이지 건수는 화면 높이에 맞춘다(창 크기가 바뀌면 보던 위치를 유지한 채 재조회).
const { listEl, pageSize, refine: refinePageSize } = useFitPageSize({
  onChange: (size, prev) => { page.value = keepFirstRow(page.value, prev, size); load() }
})

async function load() {
  loading.value = true
  try {
    const res = await quizBankApi.list({ page: page.value, size: pageSize.value, ...activeFilterParams() })
    const d = res.data
    questions.value = d?.content || []
    totalPages.value = d?.page?.totalPages ?? d?.totalPages ?? 0
    totalElements.value = d?.page?.totalElements ?? d?.totalElements ?? questions.value.length
  } catch (e) {
    console.error(e)
  } finally {
    loading.value = false
  }
}

async function loadCategories() {
  try { categories.value = (await quizBankApi.categories()).data ?? [] } catch { categories.value = [] }
}

async function loadStats() {
  try { categoryStats.value = (await quizBankApi.categoryStats()).data ?? [] } catch { categoryStats.value = [] }
}

function filterByCategory(category) {
  // 미분류(null)는 서버 필터가 없으므로 전체만 토글
  const target = category ?? ''
  filters.value.category = filters.value.category === target ? '' : target
  search()
}

async function deleteCategory(stat) {
  const label = stat.category || '미분류'
  if (!confirm(`'${label}' 분류의 문제 ${stat.count}개를 모두 삭제하시겠습니까?\n삭제된 문제는 복구할 수 없습니다.`)) return
  deletingCategory.value = true
  try {
    const res = await quizBankApi.deleteByCategory(stat.category ?? '')
    if (filters.value.category === (stat.category ?? '')) filters.value.category = ''
    page.value = 0
    await Promise.all([load(), loadCategories(), loadStats()])
    alert(`'${label}' 분류의 문제 ${res.data ?? stat.count}개를 삭제했습니다.`)
  } catch (e) {
    alert(e || '삭제에 실패했습니다.')
  } finally {
    deletingCategory.value = false
  }
}

function openCreate() { form.value = emptyForm(); showForm.value = true }
function openEdit(q) {
  form.value = { id: q.id, category: q.category ?? '', difficulty: q.difficulty || '중', question: q.question, optionA: q.optionA, optionB: q.optionB,
    optionC: q.optionC ?? '', optionD: q.optionD ?? '', optionE: q.optionE ?? '',
    correctAnswer: q.correctAnswer, explanation: q.explanation ?? '' }
  showForm.value = true
}

async function submitForm() {
  saving.value = true
  try {
    const { id, ...data } = form.value
    if (id) await quizBankApi.update(id, data)
    else await quizBankApi.create(data)
    showForm.value = false
    load(); loadCategories(); loadStats()
  } catch (e) {
    alert(e || '저장에 실패했습니다.')
  } finally {
    saving.value = false
  }
}

async function confirmDelete(q) {
  if (!confirm(`문제 #${q.id}를 삭제하시겠습니까?`)) return
  try { await quizBankApi.delete(q.id); load(); loadCategories(); loadStats() }
  catch (e) { alert(e || '삭제에 실패했습니다.') }
}

async function downloadTemplate() {
  templateLoading.value = true
  try { await quizBankApi.template() } finally { templateLoading.value = false }
}

async function handleBulkUpload(file, resolve, reject) {
  try {
    const res = await quizBankApi.upload(file)
    const d = res.data ?? {}
    // BulkImportModal 결과 형식({total, success, failed, errors:[{row,message}]})으로 변환
    resolve({
      total: (d.successCount ?? 0) + (d.failCount ?? 0) + (d.skippedCount ?? 0),
      success: d.successCount ?? 0,
      failed: d.failCount ?? 0,
      skipped: d.skippedCount ?? 0,
      errors: (d.errors ?? []).map(msg => {
        const m = String(msg).match(/^(\d+)행:\s*(.*)$/)
        return m ? { row: m[1], message: m[2] } : { row: '-', message: msg }
      }),
    })
    load(); loadCategories(); loadStats()
  } catch (e) {
    reject(typeof e === 'string' ? e : '업로드 중 오류가 발생했습니다.')
  }
}

function formatDate(dt) { return dt ? new Date(dt).toLocaleDateString() : '-' }

onMounted(async () => { await load(); refinePageSize(); loadCategories(); loadStats() })
</script>
