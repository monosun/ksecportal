<template>
  <div>
    <div class="page-header">
      <div>
        <h1 class="page-title">시스템 설정</h1>
        <p class="text-sm text-gray-400 mt-0.5">로고, 세션, 알림, RSS 피드 등 시스템 전반을 설정합니다.</p>
      </div>
    </div>

    <div class="page-body">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">

      <!-- 로고 -->
      <div class="card">
        <h2 class="text-base font-bold text-gray-800 mb-1">로고</h2>
        <p class="text-sm text-gray-400 mb-5">사이드바와 로그인 화면에 표시될 로고 이미지를 업로드하세요.</p>
        <div class="flex items-center gap-5">
          <div class="w-16 h-16 rounded-xl border-2 border-gray-200 flex items-center justify-center bg-gray-50 shrink-0 overflow-hidden">
            <img v-if="ui.effectiveLogoUrl()" :src="ui.effectiveLogoUrl()" alt="Logo" class="max-w-full max-h-full object-contain p-1" />
            <svg v-else class="w-8 h-8 text-gray-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/>
            </svg>
          </div>
          <div class="flex flex-col gap-3">
            <div class="flex gap-2 flex-wrap">
              <label class="cursor-pointer">
                <span class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl border-2 border-gray-200 bg-white text-sm font-semibold text-gray-600 hover:border-gray-300 transition-all">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/>
                  </svg>
                  이미지 업로드
                </span>
                <input type="file" accept="image/*" class="hidden" @change="onLogoUpload" />
              </label>
              <button @click="onSaveLogoToServer"
                :disabled="logoSaving || !ui.effectiveLogoUrl()"
                class="px-4 py-2 rounded-xl border-2 border-primary-200 bg-primary-50 text-sm font-semibold text-primary-600 hover:border-primary-300 disabled:opacity-40 transition-all">
                {{ logoSaving ? '저장 중...' : '서버에 저장' }}
              </button>
              <button v-if="ui.logoUrl" @click="ui.clearLogoUrl()"
                class="px-4 py-2 rounded-xl border-2 border-gray-200 bg-white text-sm font-semibold text-gray-500 hover:border-gray-300 hover:text-red-500 transition-all">
                초기화
              </button>
            </div>
            <p class="text-xs text-gray-400">"서버에 저장" 클릭 시 모든 사용자의 로그인 화면 기본 로고가 변경됩니다.</p>
            <p v-if="logoSaved" class="text-xs text-green-600 font-semibold">서버에 저장되었습니다.</p>
            <div class="flex items-center gap-2">
              <input
                :value="ui.logoText || ui.dbLogoText"
                @input="ui.setLogoText($event.target.value)"
                type="text"
                placeholder="로고 옆 텍스트"
                class="input w-48 text-sm"
              />
              <button @click="onSaveLogoTextToServer"
                :disabled="logoTextSaving"
                class="px-3 py-1.5 rounded-xl border border-primary-200 bg-primary-50 text-xs font-semibold text-primary-600 hover:border-primary-300 disabled:opacity-40 transition-all">
                {{ logoTextSaving ? '저장 중...' : '서버 저장' }}
              </button>
              <span class="text-xs text-gray-400">로고 옆에 표시될 텍스트</span>
            </div>
          </div>
        </div>
      </div>

      <!-- 세션 타임아웃 -->
      <div class="card">
        <h2 class="text-base font-bold text-gray-800 mb-1">세션 타임아웃</h2>
        <p class="text-sm text-gray-400 mb-5">로그인 세션이 유지되는 시간을 설정합니다. 설정 후 다음 로그인부터 적용됩니다.</p>
        <div class="flex items-center gap-4 flex-wrap">
          <div class="flex items-center gap-2">
            <input v-model.number="sessionTimeoutInput" type="number" min="5" max="1440" step="5"
              class="input w-28 text-center text-lg font-bold"
              @change="sessionTimeoutInput = Math.min(1440, Math.max(5, sessionTimeoutInput || 60))"/>
            <span class="text-sm text-gray-600 font-medium">분</span>
          </div>
          <div class="flex gap-2 flex-wrap">
            <button v-for="m in [15, 30, 60, 120, 240, 480]" :key="m"
              @click="sessionTimeoutInput = m"
              class="px-3 py-1.5 rounded-lg border text-xs font-semibold transition-all"
              :class="sessionTimeoutInput === m
                ? 'border-primary-500 bg-primary-50 text-primary-600'
                : 'border-gray-200 text-gray-500 hover:border-gray-300'">
              {{ m >= 60 ? (m / 60) + '시간' : m + '분' }}
            </button>
          </div>
          <button @click="onSaveSessionTimeout" :disabled="sessionTimeoutSaving"
            class="btn-primary text-sm px-5 py-2">
            {{ sessionTimeoutSaving ? '저장 중...' : '저장' }}
          </button>
          <span v-if="sessionTimeoutSaved" class="text-sm text-green-600 font-semibold">저장되었습니다.</span>
        </div>
        <p class="mt-3 text-xs text-gray-400">현재 설정: <b>{{ ui.sessionTimeoutMinutes }}분</b>
          ({{ ui.sessionTimeoutMinutes >= 60 ? (ui.sessionTimeoutMinutes / 60).toFixed(1) + '시간' : '' }})
          · 세션 만료 2분 전에 연장 여부 확인 메시지가 표시됩니다.</p>
      </div>

      <!-- 알림 설정 -->
      <div class="card">
        <h2 class="text-base font-bold text-gray-800 mb-1">승인 알림 설정</h2>
        <p class="text-sm text-gray-400 mb-5">계정 삭제·ADMIN 승격 요청 시 알림을 수신할 방식과 대상을 설정합니다.</p>

        <div class="mb-5">
          <p class="text-sm font-semibold text-gray-700 mb-2">알림 방식</p>
          <div class="flex gap-2">
            <button v-for="opt in notifyMethods" :key="opt.value"
              @click="notifyCfg.method = opt.value"
              class="flex-1 py-2.5 rounded-xl border-2 text-sm font-semibold transition-all"
              :class="notifyCfg.method === opt.value
                ? 'border-primary-500 bg-primary-50 text-primary-600'
                : 'border-gray-200 bg-white text-gray-500 hover:border-gray-300'">
              {{ opt.label }}
            </button>
          </div>
        </div>

        <div v-if="notifyCfg.method !== 'SLACK' && notifyCfg.method !== 'INBOX'" class="mb-4">
          <label class="block text-sm font-semibold text-gray-700 mb-1">수신 이메일 주소</label>
          <input v-model="notifyCfg.approvalEmail" type="email" class="input w-full text-sm" placeholder="approval@example.com" />
        </div>

        <div v-if="notifyCfg.method !== 'EMAIL' && notifyCfg.method !== 'INBOX'" class="mb-4">
          <p class="text-sm font-semibold text-gray-700 mb-2">Slack 연동 방식</p>
          <div class="flex gap-2 mb-3">
            <button v-for="opt in slackModes" :key="opt.value"
              @click="notifyCfg.slackMode = opt.value"
              class="flex-1 py-2.5 px-3 rounded-xl border-2 text-sm font-semibold transition-all text-left"
              :class="notifyCfg.slackMode === opt.value
                ? 'border-primary-500 bg-primary-50 text-primary-600'
                : 'border-gray-200 bg-white text-gray-500 hover:border-gray-300'">
              {{ opt.label }}
              <span class="block text-[11px] font-normal mt-0.5 opacity-80">{{ opt.hint }}</span>
            </button>
          </div>

          <!-- Webhook 방식 -->
          <div v-if="notifyCfg.slackMode !== 'SOCKET'">
            <label class="block text-sm font-semibold text-gray-700 mb-1">Slack Webhook URL</label>
            <input v-model="notifyCfg.slackWebhookUrl" type="url" class="input w-full text-sm" placeholder="https://hooks.slack.com/services/..." />
            <p class="text-xs text-gray-400 mt-1">Slack 앱 → Incoming Webhooks에서 생성한 URL을 입력하세요.</p>
          </div>

          <!-- 소켓 모드 방식 -->
          <div v-else class="space-y-3">
            <div>
              <label class="block text-sm font-semibold text-gray-700 mb-1">봇 토큰 (Bot User OAuth Token)</label>
              <input v-model="notifyCfg.slackBotToken" type="password" class="input w-full text-sm"
                :placeholder="notifyCfg.slackBotTokenStored ? `저장됨 (${notifyCfg.slackBotTokenMasked}) · 변경 시에만 입력` : 'xoxb-...'"
                autocomplete="new-password" />
              <p class="text-xs text-gray-400 mt-1">
                Slack 앱 → OAuth &amp; Permissions의 <code class="bg-gray-100 px-1 rounded-sm">xoxb-</code> 토큰.
                <code class="bg-gray-100 px-1 rounded-sm">chat:write</code> 권한이 필요합니다.
                <span v-if="notifyCfg.slackBotTokenStored">비워두면 기존 토큰이 유지되며, 삭제하려면 <code class="bg-gray-100 px-1 rounded-sm">-</code>를 입력하세요.</span>
              </p>
            </div>
            <div>
              <label class="block text-sm font-semibold text-gray-700 mb-1">앱 레벨 토큰 (App-Level Token)</label>
              <input v-model="notifyCfg.slackAppToken" type="password" class="input w-full text-sm"
                :placeholder="notifyCfg.slackAppTokenStored ? `저장됨 (${notifyCfg.slackAppTokenMasked}) · 변경 시에만 입력` : 'xapp-... (선택)'"
                autocomplete="new-password" />
              <p class="text-xs text-gray-400 mt-1">
                Socket Mode 활성화 시 발급되는 <code class="bg-gray-100 px-1 rounded-sm">xapp-</code> 토큰
                (<code class="bg-gray-100 px-1 rounded-sm">connections:write</code>). 연결 테스트에 사용합니다.
              </p>
            </div>
            <div>
              <label class="block text-sm font-semibold text-gray-700 mb-1">발송 채널</label>
              <input v-model="notifyCfg.slackChannel" type="text" class="input w-full text-sm" placeholder="#security-alert 또는 C0123ABCDEF" />
              <p class="text-xs text-gray-400 mt-1">봇이 초대된 채널이어야 합니다. 채널명(#) 또는 채널 ID를 입력하세요.</p>
            </div>
            <div class="flex items-start gap-2 p-3 rounded-xl bg-gray-50 border border-gray-200 text-xs text-gray-500">
              <svg class="w-4 h-4 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
              </svg>
              <span>소켓 모드는 외부에서 접근 가능한 URL 없이 Slack 앱을 연동하는 방식입니다.
                알림 <b>발송</b>은 소켓 모드 앱에서도 봇 토큰 기반 Web API(<code class="bg-gray-100 px-1 rounded-sm">chat.postMessage</code>)로 이루어지며,
                앱 레벨 토큰은 소켓 연결 가능 여부 점검에 사용됩니다.</span>
            </div>
          </div>

          <div class="flex items-center gap-3 mt-3">
            <button @click="testSlackConfig" :disabled="slackTesting"
              class="btn-secondary text-sm px-4 py-2 rounded-xl">
              {{ slackTesting ? '테스트 중...' : '연결 테스트' }}
            </button>
            <span class="text-xs text-gray-400">저장된 설정 기준으로 점검합니다. 변경했다면 먼저 저장하세요.</span>
          </div>
          <p v-if="slackTestResult" class="mt-2 text-xs font-medium"
            :class="slackTestOk ? 'text-green-600' : 'text-red-500'">{{ slackTestResult }}</p>
        </div>

        <div v-if="notifyCfg.method === 'INBOX'" class="mb-4 flex items-start gap-2 p-3 rounded-xl bg-primary-50 border border-primary-200 text-sm text-primary-800">
          <svg class="w-4 h-4 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
          승인 요청이 발생하면 이메일·Slack 없이 <b>앱 내 수신함</b>으로만 전달됩니다.
        </div>

        <div class="flex items-center gap-3 mt-2">
          <button @click="saveNotifyConfig" :disabled="notifySaving"
            class="btn-primary px-6 py-2 text-sm rounded-xl">
            {{ notifySaving ? '저장 중...' : '저장' }}
          </button>
          <span v-if="notifySaved" class="text-sm text-green-600 font-semibold">저장되었습니다.</span>
        </div>
      </div>

      <!-- RSS 피드 설정 -->
      <div class="card">
        <h2 class="text-base font-bold text-gray-800 mb-1">RSS 피드 설정</h2>
        <p class="text-sm text-gray-400 mb-5">대시보드 KRCERT 보안공지 위젯에 표시할 피드와 조회 기간을 설정합니다.</p>

        <div class="flex items-center gap-4 mb-5">
          <label class="text-sm font-semibold text-gray-700 whitespace-nowrap">최근 일수</label>
          <div class="flex items-center gap-2">
            <input v-model.number="rssDays" type="number" min="1" max="90"
              class="input w-24 text-center text-sm" />
            <span class="text-sm text-gray-400">일 이내 게시물 표시</span>
          </div>
          <div class="flex gap-1.5">
            <button v-for="d in [3,7,14,30]" :key="d"
              @click="rssDays = d"
              class="px-3 py-1 rounded-lg border text-xs font-semibold transition-all"
              :class="rssDays === d ? 'border-primary-500 bg-primary-50 text-primary-600' : 'border-gray-200 text-gray-500 hover:border-gray-300'">
              {{ d }}일
            </button>
          </div>
        </div>

        <div class="mb-4">
          <div class="flex items-center justify-between mb-2">
            <label class="text-sm font-semibold text-gray-700">RSS 피드 목록</label>
            <button @click="rssAddFeed"
              class="flex items-center gap-1 text-xs text-primary-600 hover:text-primary-700 font-medium px-3 py-1.5 rounded-lg border border-primary-200 hover:bg-primary-50 transition-colors">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/>
              </svg>
              피드 추가
            </button>
          </div>
          <div class="space-y-2">
            <div v-for="(feed, idx) in rssFeeds" :key="idx"
              class="flex items-center gap-2 p-3 rounded-xl bg-gray-50 border border-gray-100">
              <div class="flex-1 grid grid-cols-1 sm:grid-cols-3 gap-2">
                <div>
                  <label class="block text-[11px] text-gray-400 mb-0.5">피드 URL</label>
                  <input v-model="feed.url" type="url" placeholder="https://..."
                    class="input text-xs py-1.5 w-full" />
                </div>
                <div>
                  <label class="block text-[11px] text-gray-400 mb-0.5">카테고리 키</label>
                  <input v-model="feed.category" type="text" placeholder="vuln / notice / ..."
                    class="input text-xs py-1.5 w-full" />
                </div>
                <div>
                  <label class="block text-[11px] text-gray-400 mb-0.5">탭 이름</label>
                  <input v-model="feed.label" type="text" placeholder="취약점 정보"
                    class="input text-xs py-1.5 w-full" />
                </div>
              </div>
              <button @click="rssRemoveFeed(idx)"
                class="shrink-0 p-1.5 text-gray-400 hover:text-red-500 rounded-lg hover:bg-red-50 transition-colors mt-3.5">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                    d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/>
                </svg>
              </button>
            </div>
            <div v-if="rssFeeds.length === 0" class="py-4 text-center text-xs text-gray-400 border border-dashed border-gray-200 rounded-xl">
              피드가 없습니다. "피드 추가"를 클릭하여 추가하세요.
            </div>
          </div>
        </div>

        <div class="flex items-center gap-3">
          <button @click="saveRssConfig" :disabled="rssSaving"
            class="btn-primary text-sm px-6 py-2">
            {{ rssSaving ? '저장 중...' : '저장' }}
          </button>
          <button @click="resetRssDefaults" class="text-sm text-gray-500 hover:text-gray-700 px-3 py-2 rounded-lg hover:bg-gray-100 transition-colors">
            기본값으로 복원
          </button>
          <span v-if="rssSaved" class="text-sm text-green-600 font-semibold">저장되었습니다.</span>
        </div>
      </div>

      <!-- 발송 메일서버(SMTP) 설정 -->
      <div class="card lg:col-span-2">
        <div class="flex items-center justify-between mb-1">
          <h2 class="text-base font-bold text-gray-800">발송 메일서버(SMTP) 설정</h2>
          <label class="flex items-center gap-2 text-sm font-medium text-gray-600 cursor-pointer">
            <input type="checkbox" v-model="mailCfg.enabled" class="w-4 h-4 text-primary-600 rounded-sm" />
            이 설정 사용
          </label>
        </div>
        <p class="text-sm text-gray-400 mb-5">
          승인 알림·모의훈련 메일 발송에 사용할 SMTP 서버를 설정합니다.
          <b>"이 설정 사용"</b>을 끄면 서버 기본 설정(환경변수)으로 발송합니다.
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1">SMTP 호스트</label>
            <input v-model="mailCfg.host" type="text" class="input w-full text-sm" placeholder="smtp.gmail.com" />
          </div>
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1">포트</label>
            <input v-model.number="mailCfg.port" type="number" class="input w-full text-sm" placeholder="587" />
          </div>
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1">계정(사용자명)</label>
            <input v-model="mailCfg.username" type="text" class="input w-full text-sm" placeholder="noreply@example.com" autocomplete="off" />
          </div>
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1">비밀번호</label>
            <input v-model="mailCfg.password" type="password" class="input w-full text-sm"
              :placeholder="mailCfg.passwordStored ? `저장됨 (${mailCfg.passwordMasked}) · 변경 시에만 입력` : '비밀번호 입력'"
              autocomplete="new-password" />
            <p v-if="mailCfg.passwordStored" class="text-[11px] text-gray-400 mt-1">비워두면 기존 비밀번호가 유지됩니다. 삭제하려면 <code class="bg-gray-100 px-1 rounded-sm">-</code> 입력.</p>
          </div>
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1">발신자 주소(From)</label>
            <input v-model="mailCfg.fromAddress" type="email" class="input w-full text-sm" placeholder="noreply@example.com" />
          </div>
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1">발신자 표시 이름</label>
            <input v-model="mailCfg.fromName" type="text" class="input w-full text-sm" placeholder="KSecPortal 보안팀 (선택)" />
          </div>
        </div>

        <div class="flex items-center gap-5 mt-4">
          <label class="flex items-center gap-2 text-sm text-gray-600 cursor-pointer">
            <input type="checkbox" v-model="mailCfg.useAuth" class="w-4 h-4 text-primary-600 rounded-sm" />
            SMTP 인증 사용
          </label>
          <label class="flex items-center gap-2 text-sm text-gray-600 cursor-pointer">
            <input type="checkbox" v-model="mailCfg.useStartTls" class="w-4 h-4 text-primary-600 rounded-sm" />
            STARTTLS 사용
          </label>
        </div>

        <div class="mt-5 pt-4 border-t border-gray-100 flex flex-wrap items-center gap-3">
          <button @click="saveMailConfig" :disabled="mailSaving" class="btn-primary text-sm px-6 py-2">
            {{ mailSaving ? '저장 중...' : '저장' }}
          </button>
          <span v-if="mailSaved" class="text-sm text-green-600 font-semibold">저장되었습니다.</span>

          <div class="flex items-center gap-2 ml-auto">
            <input v-model="mailTestTo" type="email" class="input text-sm w-56" placeholder="테스트 수신 이메일" />
            <button @click="testMailConfig" :disabled="mailTesting" class="btn-secondary text-sm px-4 py-2">
              {{ mailTesting ? '발송 중...' : '테스트 메일 발송' }}
            </button>
          </div>
        </div>
        <p v-if="mailTestResult"
          :class="mailTestOk ? 'text-green-600' : 'text-red-500'"
          class="text-sm font-medium mt-2">{{ mailTestResult }}</p>
      </div>

      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'
import { useUiSettingsStore } from '@/stores/uiSettings'
import { notificationConfigApi, appSettingApi, mailConfigApi } from '@/api/index.js'

const ui = useUiSettingsStore()

const logoSaving = ref(false)
const logoSaved = ref(false)
const logoTextSaving = ref(false)

const sessionTimeoutInput = ref(ui.sessionTimeoutMinutes)
watch(() => ui.sessionTimeoutMinutes, (v) => { sessionTimeoutInput.value = v })
const sessionTimeoutSaving = ref(false)
const sessionTimeoutSaved = ref(false)

const notifyMethods = [
  { value: 'EMAIL', label: '이메일' },
  { value: 'SLACK', label: 'Slack' },
  { value: 'BOTH',  label: '이메일 + Slack' },
  { value: 'INBOX', label: '수신함' }
]
const slackModes = [
  { value: 'WEBHOOK', label: 'Webhook', hint: 'Incoming Webhook URL' },
  { value: 'SOCKET',  label: '소켓 모드', hint: '봇 토큰 + 앱 레벨 토큰' }
]
const notifyCfg = ref({
  method: 'EMAIL', approvalEmail: '', slackWebhookUrl: '',
  slackMode: 'WEBHOOK', slackChannel: '',
  slackBotToken: '', slackBotTokenStored: false, slackBotTokenMasked: '',
  slackAppToken: '', slackAppTokenStored: false, slackAppTokenMasked: ''
})
const notifySaving = ref(false)
const notifySaved = ref(false)
const slackTesting = ref(false)
const slackTestResult = ref('')
const slackTestOk = ref(false)

const DEFAULT_RSS_FEEDS = [
  { url: 'https://knvd.krcert.or.kr/rss/security/info',   category: 'vuln',   label: '취약점 정보' },
  { url: 'https://knvd.krcert.or.kr/rss/security/notice', category: 'notice', label: '보안공지' }
]
const rssDays  = ref(7)
const rssFeeds = ref(DEFAULT_RSS_FEEDS.map(f => ({ ...f })))
const rssSaving = ref(false)
const rssSaved  = ref(false)

function onLogoUpload(e) {
  const file = e.target.files?.[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = (ev) => ui.setLogoUrl(ev.target.result)
  reader.readAsDataURL(file)
  e.target.value = ''
}

async function onSaveLogoToServer() {
  const url = ui.effectiveLogoUrl()
  if (!url) return
  logoSaving.value = true
  logoSaved.value = false
  try {
    await ui.saveLogoToServer(url)
    logoSaved.value = true
    setTimeout(() => { logoSaved.value = false }, 3000)
  } catch {
    alert('서버 저장에 실패했습니다.')
  } finally {
    logoSaving.value = false
  }
}

async function onSaveLogoTextToServer() {
  const text = ui.logoText || ui.dbLogoText
  if (!text) return
  logoTextSaving.value = true
  try {
    await ui.saveLogoTextToServer(text)
  } catch {
    alert('서버 저장에 실패했습니다.')
  } finally {
    logoTextSaving.value = false
  }
}

async function onSaveSessionTimeout() {
  const m = Math.min(1440, Math.max(5, sessionTimeoutInput.value || 60))
  sessionTimeoutInput.value = m
  sessionTimeoutSaving.value = true
  sessionTimeoutSaved.value = false
  try {
    await ui.saveSessionTimeoutToServer(m)
    sessionTimeoutSaved.value = true
    setTimeout(() => { sessionTimeoutSaved.value = false }, 3000)
  } catch {
    alert('저장에 실패했습니다.')
  } finally {
    sessionTimeoutSaving.value = false
  }
}

function applyNotifyConfig(data) {
  notifyCfg.value = {
    ...notifyCfg.value,
    ...data,
    // 토큰은 서버에서 마스킹만 내려오므로 입력값은 항상 비운다
    slackBotToken: '',
    slackAppToken: '',
    slackBotTokenStored: !!data.slackBotTokenStored,
    slackBotTokenMasked: data.slackBotTokenMasked ?? '',
    slackAppTokenStored: !!data.slackAppTokenStored,
    slackAppTokenMasked: data.slackAppTokenMasked ?? ''
  }
}

async function saveNotifyConfig() {
  notifySaving.value = true
  notifySaved.value = false
  slackTestResult.value = ''
  try {
    const data = await notificationConfigApi.update({
      method: notifyCfg.value.method,
      approvalEmail: notifyCfg.value.approvalEmail,
      slackWebhookUrl: notifyCfg.value.slackWebhookUrl,
      slackMode: notifyCfg.value.slackMode,
      slackChannel: notifyCfg.value.slackChannel,
      slackBotToken: notifyCfg.value.slackBotToken,   // 빈 값이면 기존 유지, '-'면 삭제
      slackAppToken: notifyCfg.value.slackAppToken
    })
    applyNotifyConfig(data)
    notifySaved.value = true
    setTimeout(() => { notifySaved.value = false }, 3000)
  } finally {
    notifySaving.value = false
  }
}

async function testSlackConfig() {
  slackTesting.value = true
  slackTestResult.value = ''
  try {
    const res = await notificationConfigApi.testSlack()
    slackTestOk.value = !!res.success
    slackTestResult.value = res.message || (res.success ? '연동 정상' : '연동 실패')
  } catch (e) {
    slackTestOk.value = false
    slackTestResult.value = typeof e === 'string' ? e : '연결 테스트에 실패했습니다.'
  } finally {
    slackTesting.value = false
  }
}

// ── 발송 메일서버(SMTP) 설정 ──────────────────────────────────────────────
const mailCfg = ref({
  host: '', port: 587, username: '', password: '',
  passwordStored: false, passwordMasked: '',
  fromAddress: '', fromName: '', useAuth: true, useStartTls: true, enabled: false
})
const mailSaving = ref(false)
const mailSaved  = ref(false)
const mailTestTo = ref('')
const mailTesting = ref(false)
const mailTestResult = ref('')
const mailTestOk = ref(false)

async function loadMailConfig() {
  try {
    const res = await mailConfigApi.get()
    const data = res.data ?? {}
    mailCfg.value = {
      host: data.host ?? '',
      port: data.port ?? 587,
      username: data.username ?? '',
      password: '',
      passwordStored: !!data.passwordStored,
      passwordMasked: data.passwordMasked ?? '',
      fromAddress: data.fromAddress ?? '',
      fromName: data.fromName ?? '',
      useAuth: data.useAuth !== false,
      useStartTls: data.useStartTls !== false,
      enabled: !!data.enabled
    }
  } catch {}
}

async function saveMailConfig() {
  mailSaving.value = true
  mailSaved.value = false
  try {
    const res = await mailConfigApi.save({
      host: mailCfg.value.host,
      port: mailCfg.value.port,
      username: mailCfg.value.username,
      password: mailCfg.value.password,   // 빈 값이면 기존 유지, '-'면 삭제
      fromAddress: mailCfg.value.fromAddress,
      fromName: mailCfg.value.fromName,
      useAuth: mailCfg.value.useAuth,
      useStartTls: mailCfg.value.useStartTls,
      enabled: mailCfg.value.enabled
    })
    const data = res.data ?? {}
    // 저장 후 마스킹 상태 갱신, 입력한 평문 비밀번호는 폼에서 비움
    mailCfg.value.password = ''
    mailCfg.value.passwordStored = !!data.passwordStored
    mailCfg.value.passwordMasked = data.passwordMasked ?? ''
    mailSaved.value = true
    setTimeout(() => { mailSaved.value = false }, 3000)
  } catch (e) {
    alert(typeof e === 'string' ? e : '메일서버 설정 저장에 실패했습니다.')
  } finally {
    mailSaving.value = false
  }
}

async function testMailConfig() {
  mailTesting.value = true
  mailTestResult.value = ''
  try {
    const res = await mailConfigApi.test({ to: mailTestTo.value })
    const r = res.data ?? {}
    mailTestOk.value = !!r.success
    mailTestResult.value = r.message || (r.success ? '테스트 메일을 발송했습니다.' : '발송에 실패했습니다.')
  } catch (e) {
    mailTestOk.value = false
    mailTestResult.value = typeof e === 'string' ? e : '테스트 메일 발송에 실패했습니다.'
  } finally {
    mailTesting.value = false
  }
}

function rssAddFeed() {
  rssFeeds.value.push({ url: '', category: '', label: '' })
}
function rssRemoveFeed(idx) {
  rssFeeds.value.splice(idx, 1)
}
function resetRssDefaults() {
  rssDays.value = 7
  rssFeeds.value = DEFAULT_RSS_FEEDS.map(f => ({ ...f }))
}
async function saveRssConfig() {
  rssSaving.value = true
  rssSaved.value = false
  try {
    await appSettingApi.update('rss.days', String(rssDays.value))
    await appSettingApi.update('rss.feeds', JSON.stringify(rssFeeds.value))
    rssSaved.value = true
    setTimeout(() => { rssSaved.value = false }, 3000)
  } catch {
    alert('RSS 설정 저장에 실패했습니다.')
  } finally {
    rssSaving.value = false
  }
}

async function loadRssConfig() {
  try {
    const res = await appSettingApi.getAllAuth()
    const settings = res.data || {}
    if (settings['rss.days']) rssDays.value = parseInt(settings['rss.days']) || 7
    if (settings['rss.feeds']) {
      const feeds = JSON.parse(settings['rss.feeds'])
      if (Array.isArray(feeds) && feeds.length > 0) rssFeeds.value = feeds
    }
  } catch {}
}

onMounted(async () => {
  try {
    const data = await notificationConfigApi.get()
    applyNotifyConfig(data)
  } catch {}
  loadRssConfig()
  loadMailConfig()
})
</script>
