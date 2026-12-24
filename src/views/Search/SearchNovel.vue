<template>
  <div class="search">
    <div class="search-bar-wrap" :class="{ dropdown: focus }">
      <van-search
        v-model="keywords"
        class="search-bar"
        shape="round"
        :placeholder="$t('search.placeholder')"
        maxlength="50"
        :clearable="false"
        @input="onSearchInput"
        @focus="onFocus"
        @search="onSearch"
      />
      <div v-show="!focus" ref="words" class="search-bar-word" @click="handleWordsClick($event)">
        <span v-if="keywordsList.length === 0 && !lastWord" class="placeholder">{{ $t('search.placeholder') }}</span>
        <div v-for="(word, index) in keywordsList" :key="index" class="word">
          <span class="text">{{ word }}</span>
          <span class="close" :data-index="index"></span>
        </div>
        <div v-if="lastWord && keywords.trim()" class="word">
          <span class="text no-line">{{ lastWord }}</span>
        </div>
      </div>
      <div
        v-if="keywords.trim() && artList.length && !isSeriesMode"
        class="show_pop_icon"
        @click="(showPopPreview = !showPopPreview)"
      >
        <Icon class="icon" name="popular" />
      </div>
    </div>
    <div v-if="focus" class="search-dropdown">
      <div v-if="keywords.trim()" class="pid-n-uid">
        <div class="keyword" @click="onSearch">{{ $t('search.seach_tag') }} {{ keywords.trim() }} </div>
        <div v-if="synAmbiguous.length" class="keyword syn-hint" @click="openAmbiguousHint">
          【同名角色】选择「{{ keywords.trim() }}」
        </div>
        <template v-if="showR18OrSafeQuickTag">
          <div class="keyword" @click="onSearch('R18')">{{ $t('pL1gF_vTo1c_iF5GpBIDA') }} {{ keywords.trim() }} </div>
          <div class="keyword" @click="onSearch('safe')">{{ $t('IxG-Y2odr_0OKUJbaqV0-') }} {{ keywords.trim() }} </div>
        </template>
        <template v-for="n in pidOrUidList">
          <div :key="'n_' + n" class="keyword" @click="toArtwork(n)">→ {{ $t('common.novel') }} ID: {{ n }} </div>
        </template>
      </div>
      <div v-if="synHint.length" class="syn-inline">
        <div class="syn-inline-title">
          同义词
          <span class="syn-inline-tip">勾选要一起搜的写法</span>
        </div>
        <div class="syn-inline-list">
          <van-checkbox v-for="t in synTagList" :key="t" v-model="synChecked[t]" shape="square" class="syn-inline-item">{{ t }}</van-checkbox>
        </div>
        <div class="syn-inline-actions">
          <van-button size="small" type="primary" :disabled="!synSelectedCount" @click="applySynSearch">
            用勾选的词搜索（{{ synSelectedCount }}）
          </van-button>
        </div>
      </div>
      <div v-if="keywords.trim() && autoCompleteTagList.length" class="search-history">
        <div class="title-bar">{{ $t('search.autocomplete') }}</div>
        <div v-for="tag in autoCompleteTagList" :key="tag" class="keyword" @click="searchTag(tag)">
          {{ tag }}
        </div>
      </div>
      <div v-if="!keywords.trim() && searchHistory.length > 0" class="search-history">
        <div class="title-bar">
          {{ $t('search.history') }}
          <div @click="clearHistory">
            <Icon name="del" scale="2" />
          </div>
        </div>
        <div
          v-for="word in searchHistory"
          :key="word"
          v-longpress="onHistoryLongpress"
          :data-word="word"
          class="keyword"
          @click="searchTag(word)"
        >
          {{ word }}
        </div>
      </div>
    </div>
    <div v-show="!keywords.trim()" class="com_sel_tabs" :style="focus?'opacity:0;pointer-events:none':''">
      <div class="com_sel_tab" @click="$router.replace('/search')">{{ $t('common.illust_manga') }}</div>
      <div class="com_sel_tab cur">{{ $t('common.novel') }}</div>
      <div class="com_sel_tab" @click="$router.replace('/search_user')">{{ $t('common.user') }}</div>
      <div class="com_sel_tab" @click="$router.replace('/collection')">{{ $t('dZ93cWZJ03hu5emsVwgjA') }}</div>
    </div>
    <div class="list-wrap" :class="{ focus: focus }" :style="{ paddingTop: keywords.trim() ? '1.6rem' : '2.6rem' }">
      <div v-show="keywords.trim()" class="search_params">
        <van-dropdown-menu class="search_param_sel" active-color="#f2c358">
          <template v-if="!showPopPreview">
            <van-dropdown-item v-model="searchParams.mode" :options="availableSearchModes" />
            <van-dropdown-item v-model="searchParams.series" :options="seriesOptions" />
            <van-dropdown-item v-model="searchParams.sort" :options="searchOrders" />
            <van-dropdown-item v-model="usersIriTag" :options="usersIriTags" />
          </template>
          <van-dropdown-item
            ref="s_date"
            :disabled="isWebLangMode"
            :title="searchParams.start_date? searchParams.start_date + '~' + searchParams.end_date : $t('common.date')"
            :lazy-render="false"
            @open="onSelDateOpen"
          >
            <van-calendar
              ref="selDate"
              color="#f2c358"
              class="sel_search_date"
              type="range"
              :confirm-text="$t('common.confirm')"
              :confirm-disabled-text="$t('common.confirm')"
              :default-date="searchDateVals"
              :poppable="false"
              :show-title="false"
              :min-date="minDate"
              :max-date="maxDate"
              :max-range="365"
              @confirm="v => { searchDateVals = v; $refs.s_date.toggle() }"
            />
            <div style="width: 9.4rem;margin: 5px auto 10px">
              <van-button
                style="height: 36px;"
                block
                round
                @click="() => { searchDateVals = [null, null]; $refs.s_date.toggle() }"
              >
                {{ $t('common.reset') }}
              </van-button>
            </div>
          </van-dropdown-item>
          <template v-if="!showPopPreview">
            <van-dropdown-item v-model="searchParams.duration" :disabled="isWebLangMode || isSeriesMode" :options="searchDuration" />
            <van-dropdown-item v-model="searchParams.search_ai_type" :disabled="!isAIOn || isWebLangMode || isSeriesMode" :options="searchAIOptions" />
            <van-dropdown-item v-model="searchParams.searchR18Type" :disabled="!isR18On" :options="searchR18Options" />
            <van-dropdown-item v-model="searchParams.lang" :title="searchLangLabel" :options="searchLangOptions" />
            <van-dropdown-item v-model="searchParams.searchTextLength" :disabled="!!searchParams.searchReadingTime || isWebLangMode" :options="searchTextLengthOptions" />
            <van-dropdown-item v-model="searchParams.searchReadingTime" :disabled="!!searchParams.searchTextLength || isWebLangMode || isSeriesMode" :options="searchReadingTimeOptions" />
            <van-dropdown-item v-model="searchParams.genre" :disabled="isWebLangMode || isSeriesMode" :title="searchGeneLabel" :options="searchGeneOptions" />
            <van-dropdown-item v-model="searchParams.include_potential_violation_works" :disabled="isWebLangMode || isSeriesMode" :options="searchPotentialViolations" />
          </template>
        </van-dropdown-menu>
      </div>
      <PopularPreviewNovel v-if="showPopPreview && keywords.trim()" ref="popPreview" :word="keywords" :params="searchParams" />
      <van-list
        v-else-if="keywords.trim()"
        v-model="loading"
        class="result-list"
        :loading-text="$t('tips.loading')"
        :finished="finished"
        :error.sync="error"
        :immediate-check="false"
        :offset="800"
        :finished-text="$t('tips.no_more')"
        :error-text="$t('tips.net_err')"
        @load="doSearch"
      >
        <masonry v-bind="$store.getters.novelMyProps">
          <NovelCard v-for="art in artList" :key="art.id" :artwork="art" @click-card="toArtwork($event)" />
        </masonry>
      </van-list>
      <TagsNovel v-if="!keywords.trim()" @search="searchTag" />
      <van-loading v-show="keywords.trim() && artList.length == 0 && !finished" class="loading" :size="'50px'" />
      <div class="mask" @click="focus = false"></div>
    </div>
    <TagSynonymDialog ref="synonym" />
    <AmbiguousPicker ref="ambiguous" />
  </div>
</template>

<script>
import dayjs from 'dayjs'
import { Dialog } from '@/lib/vant-apis'
import { mapState, mapActions } from 'vuex'
import _ from '@/lib/lodash'
import api from '@/api'
import store from '@/store'
import { mintVerify, BLOCK_SEARCH_WORD_RE, BLOCK_INPUT_WORDS, BLOCK_LAST_WORD_RE } from '@/utils/filter'
import { i18n } from '@/i18n'
import { sleep } from '@/utils'
import { searchOtherOptions } from './searchOptions'
import NovelCard from '@/components/NovelCard.vue'
import TagsNovel from './components/TagsNovel'
import PopularPreviewNovel from './components/PopularPreviewNovel.vue'
import TagSynonymDialog from './components/TagSynonymDialog.vue'
import AmbiguousPicker from './components/AmbiguousPicker.vue'

export default {
  name: 'Search',
  components: {
    TagsNovel,
    NovelCard,
    PopularPreviewNovel,
    TagSynonymDialog,
    AmbiguousPicker,
  },
  data() {
    return {
      keywords__: '',
      keywords: '', // 关键词搜索框真实搜索内容
      keywordsList: [], // 关键词搜索框分词列表（空格分割）
      lastWord: '', // 正在输入的关键词
      focus: false, // 编辑框是否获取焦点
      synHint: [], // 当前关键词命中的同义词组
      synAmbiguous: [], // 当前关键词是同名角色时的可选作品
      synChecked: {}, // 同义词内联面板里各标签的勾选状态
      skipSynonymOnce: false, // 从同义词面板直接发起搜索时，跳过一次自动弹窗
      curPage: 1,
      artList: [], // 作品列表
      error: false,
      loading: false,
      finished: false,
      // 按作品语言搜索时走网页版接口；cursor 是续搜到更早日期区间的游标
      cursor: '',
      autoCompleteTagList: [],
      showPopPreview: false,
      usersIriTag: '',
      usersIriTags: [
        { text: this.$t('7PnT90lP_mZTPfL3Uwlhl'), value: '' },
        ...[30000, 20000, 10000, 7500, 5000, 1000, 500, 250, 100].map(e => {
          return { text: i18n.t('8SuotxAmYS7l1QCfLz0Yv', [e]), value: `${e}users入り` }
        }),
      ],
      minDate: new Date('2007/09/13'),
      maxDate: new Date(),
      searchParams: {
        mode: 'partial_match_for_tags',
        series: '',
        sort: 'date_desc',
        duration: '',
        start_date: '',
        end_date: '',
        search_ai_type: '',
        searchR18Type: '',
        searchReadingTime: '',
        searchTextLength: '',
        genre: '',
        lang: '',
        include_potential_violation_works: 'false',
      },
      searchDateVals: [null, null],
      searchModes: [
        { text: this.$t('search.mode.partial'), value: 'partial_match_for_tags' },
        { text: this.$t('search.mode.exact'), value: 'exact_match_for_tags' },
        { text: this.$t('-cm0i-Kb6i1rhmSk3FXnf'), value: 'text' },
        { text: this.$t('dMmUqu2l6ysykwKgWNf2g'), value: 'keyword' },
      ],
      seriesOptions: [
        { text: '单篇', value: '' },
        { text: '按系列显示', value: '1' },
      ],
      searchOrders: [
        { text: this.$t('search.date.desc'), value: 'date_desc' },
        { text: this.$t('search.date.asc'), value: 'date_asc' },
      ],
      searchDuration: [
        { text: this.$t('search.dura.ph'), value: '' },
        { text: this.$t('search.dura.day'), value: 'within_last_day' },
        { text: this.$t('search.dura.week'), value: 'within_last_week' },
        { text: this.$t('search.dura.month'), value: 'within_last_month' },
      ],
      searchR18Options: [
        { text: this.$t('ZrjYwXfoy-1VsGd5GPUaG'), value: '' },
        { text: this.$t('KaQ9vCtHFcDpPCx80CpoW'), value: 'R' },
        { text: this.$t('q3dZB--IevljTdxWdrQMC'), value: 'S' },
      ],
      searchAIOptions: [
        { text: this.$t('D3kINSMv_LLXKunaXRBkY'), value: '' },
        { text: this.$t('VTewlLtKnSV8muyw35y8P'), value: '1' },
      ],
      searchTextLengthOptions: [
        { text: this.$t('b4Z0tyOi4KgPITHgVZHgR'), value: '' },
        { text: this.$t('MOL7mtE_cwD7UrrWKA_KY'), value: '{"text_length_max":4999}' },
        { text: this.$t('aGi6-G43d6bBRplncagM6'), value: '{"text_length_min":5000,"text_length_max":19999}' },
        { text: this.$t('t8HeCQrkT3qqQrkA7DBKf'), value: '{"text_length_min":20000,"text_length_max":79999}' },
        { text: this.$t('NXJTd9URNAGtiKInqNbea'), value: '{"text_length_min":80000}' },
      ],
      searchReadingTimeOptions: [
        { text: this.$t('ipc0irpOaiPg6Nmax2GHe'), value: '' },
        { text: this.$t('PeBLdM6XIt1DHgMsYu-pp'), value: '{"reading_time_max":9}' },
        { text: this.$t('bOu37IsJxDx-rIht66jrg'), value: '{"reading_time_min":10,"reading_time_max":59}' },
        { text: this.$t('IWPUGTpHanYkZF2MbYARR'), value: '{"reading_time_min":60,"reading_time_max":179}' },
        { text: this.$t('gzf8-BPK-2znvFR8qe6jz'), value: '{"reading_time_min":180}' },
      ],
      searchPotentialViolations: [
        { text: this.$t('bsUkOJL1hGMF910TAuAs7'), value: 'true' },
        { text: this.$t('B6_a-r-LnCBiHNTtnmv_-'), value: 'false' },
      ],
      searchLangOptions: searchOtherOptions.novel.lang,
      searchGeneOptions: searchOtherOptions.novel.genre,
    }
  },
  head() {
    return {
      title: this.$t('search.search'),
    }
  },
  computed: {
    ...mapState(['searchHistory']),
    synHintText() {
      const g = this.synHint[0]
      if (!g) return ''
      const tags = (g.tags || []).slice(0, 4)
      return tags.join(' / ') + (g.tags.length > 4 ? ' …' : '')
    },
    synTagList() {
      const seen = new Set()
      const out = []
      ;(this.synHint || []).forEach(g => {
        ;(g.tags || []).forEach(t => {
          if (!seen.has(t)) {
            seen.add(t)
            out.push(t)
          }
        })
      })
      return out
    },
    synSelectedCount() {
      return this.synTagList.filter(t => this.synChecked[t]).length
    },
    // 选了「作品语言」就走网页版接口，下面这些 app 接口专属的筛选不生效
    isWebLangMode() {
      return !!this.searchParams.lang
    },
    // 「按系列显示」同样走网页版接口（gs=1），只支持标签检索
    isSeriesMode() {
      return !!this.searchParams.series
    },
    availableSearchModes() {
      if (this.isSeriesMode) {
        return this.searchModes.filter(e => ['partial_match_for_tags', 'exact_match_for_tags'].includes(e.value))
      }
      return this.searchModes
    },
    isLoggedIn() {
      return store.getters.isLoggedIn
    },
    isR18On() {
      return store.getters.isR18On
    },
    isAIOn() {
      return store.state.contentSetting.ai
    },
    pidOrUidList() {
      return this.keywords.match(/(\d+)/g) || []
    },
    showR18OrSafeQuickTag() {
      return store.getters.isR18On &&
        !this.pidOrUidList.length &&
        !this.keywords.includes('R-18')
    },
    searchLangLabel() {
      const text = this.searchLangOptions.find(e => e.value == this.searchParams.lang)?.text
      return text && text != 'All' ? text : this.$t('w_o-jyGfUrVwuq-c1ktF_')
    },
    searchGeneLabel() {
      const text = this.searchGeneOptions.find(e => e.value == this.searchParams.genre)?.text
      return text && text != 'All' ? text : this.$t('TVYNquFy9f2ysUtkiyrVd')
    },
  },
  watch: {
    synHint(val) {
      this.initSynChecked(val)
    },
    usersIriTag(val) {
      // window.umami?.track('search_novel_usersIriTag', { val })
      this.reset()
      this.doSearch(this.keywords)
    },
    searchParams: {
      deep: true,
      handler(val) {
        console.log('val: ', val)
        // 按系列显示只支持标签检索；切过去时把不支持的筛选清掉让下拉状态保持一致
        if (val.series) {
          if (val.mode !== 'partial_match_for_tags' && val.mode !== 'exact_match_for_tags') {
            this.searchParams.mode = 'partial_match_for_tags'
            return
          }
          if (val.duration) {
            this.searchParams.duration = ''
            return
          }
          if (val.searchReadingTime) {
            this.searchParams.searchReadingTime = ''
            return
          }
          if (val.genre) {
            this.searchParams.genre = ''
            return
          }
          if (val.search_ai_type) {
            this.searchParams.search_ai_type = ''
            return
          }
        }
        // window.umami?.track('search_novel_params', { val })
        if (this.showPopPreview) {
          this.$refs.popPreview.getList()
        } else {
          this.reset()
          this.doSearch(this.keywords)
        }
      },
    },
    searchDateVals(vals) {
      console.log('vals: ', vals)
      Object.assign(this.searchParams, {
        start_date: vals[0] && dayjs(vals[0]).format('YYYY-MM-DD'),
        end_date: vals[1] && dayjs(vals[1]).format('YYYY-MM-DD'),
      })
    },
    searchTextLength(val) {
      if (val) {
        this.searchParams.searchReadingTime = ''
      }
    },
    searchReadingTime(val) {
      if (val) {
        this.searchParams.searchTextLength = ''
      }
    },
    $route() {
      if (!['SearchNovel', 'SearchNovelKeyword'].includes(this.$route.name)) {
        return
      }
      const keyword = this.$route.params.keyword || ''

      if (this.keywords.trim() != keyword.trim()) {
        this.showPopPreview = false
        this.keywords = keyword + ' '
        this.reset()
        this.doSearch(this.keywords)
      }

      if (keyword == '') {
        this.showPopPreview = false
      }
    },
    keywords() {
      this.refreshSynonymHint()
      console.log('watch keywords: ', this.keywords)
      // 当关键词内容发生变化
      const keywordsList = this.keywords
        .replace(/\s\s+/g, ' ') // 去除多余空格（'abc   ' => 'abc '）
        .trimStart() // 去除开头空白字符
        .split(' ') // 按空格分割

      if (keywordsList.length === 1 && keywordsList[0] === '') {
        // 只输入空格的情况清空关键词列表并返回
        this.keywordsList = []
        this.reset()
        return
      }

      this.lastWord = keywordsList.pop() // 最顶部的元素即为正在输入的关键词

      this.keywordsList = keywordsList // 设置关键词组

      this.$nextTick(() => {
        // 保持滚动条在尾部，使用nextTick确保及时更新
        this.$refs.words.scrollLeft = this.$refs.words.clientWidth
        const listWrap = document.querySelector('.list-wrap')
        listWrap && listWrap.scrollTo({ top: 0 })
      })
    },
  },
  mounted() {
    console.log('mounted: search')

    const input = document.querySelector('input[type="search"]')
    document.addEventListener('selectionchange', () => {
      if (this.focus) { input.setSelectionRange(input.value.length, input.value.length) }
    })

    const keyword = this.$route.params.keyword
    if (['SearchNovel', 'SearchNovelKeyword'].includes(this.$route.name) && keyword) {
      this.keywords = keyword + ' '
      this.reset()
      this.doSearch(this.keywords)
    }
  },
  methods: {
    // 输入停顿后查一次同义词，用于在搜索建议里显示入口
    refreshSynonymHint: _.debounce(async function () {
      const kw = this.keywords.trim()
      if (!kw) {
        this.synHint = []
        this.synAmbiguous = []
        return
      }
      const res = await api.getTagSynonyms(kw)
      if (this.keywords.trim() !== kw) return
      this.synHint = res.groups || []
      this.synAmbiguous = res.ambiguous || []
    }, 350),
    // 同义词内联面板：按默认规则初始化勾选（角色/作品组全选；题材组或命中多组时只勾用户输入的词）
    initSynChecked(groups) {
      const list = groups || []
      const checked = {}
      const multi = list.length > 1
      const kw = this.keywords.trim().toLowerCase()
      list.forEach(g => {
        ;(g.tags || []).forEach(t => {
          checked[t] = g.defaultAll && !multi ? true : String(t).toLowerCase() === kw
        })
      })
      if (!Object.values(checked).some(Boolean)) {
        const first = this.synTagList[0]
        if (first) checked[first] = true
      }
      this.synChecked = checked
    },
    // 内联面板：「用勾选的词搜索」→ 拼 A OR B OR C 搜索
    applySynSearch() {
      const picked = this.synTagList.filter(t => this.synChecked[t])
      if (!picked.length) return
      const q = picked.length > 1 ? picked.join(' OR ') : picked[0]
      this.focus = false
      this.synHint = []
      this.skipSynonymOnce = true
      this.search(q)
    },
    // 点搜索建议里的「同义词」，先勾选再搜索
    async openSynonymHint() {
      const kw = this.keywords.trim()
      const groups = this.synHint
      if (!groups.length) return
      const ref = this.$refs.synonym
      const picked = ref ? await ref.open(kw, groups) : []
      this.synHint = []
      if (!picked || picked.length <= 1) return
      this.skipSynonymOnce = true
      this.search(picked.join(' OR '))
    },
    // 点「同名角色」，先选作品再搜索
    async openAmbiguousHint() {
      const entry = this.synAmbiguous[0]
      if (!entry) return
      const picker = this.$refs.ambiguous
      const chosen = picker ? await picker.open(entry) : null
      this.synAmbiguous = []
      if (!chosen) return
      this.skipSynonymOnce = true
      this.search(chosen)
    },
    // 同名角色先问「哪个作品」；命中同义词组时弹勾选窗
    async applySynonyms(keywords) {
      if (this.skipSynonymOnce) {
        this.skipSynonymOnce = false
        return keywords
      }
      let res = { groups: [], ambiguous: [] }
      try {
        res = await api.getTagSynonyms(keywords)
      } catch (e) {}
      const ambiguous = res.ambiguous || []
      if (ambiguous.length) {
        const picker = this.$refs.ambiguous
        const chosen = picker ? await picker.open(ambiguous[0]) : null
        return chosen || keywords
      }
      const groups = res.groups || []
      if (!groups.length) return keywords
      const ref = this.$refs.synonym
      const picked = ref ? await ref.open(keywords, groups) : []
      if (picked && picked.length > 1) return picked.join(' OR ')
      return keywords
    },
    reset() {
      this.curPage = 1
      this.artList = []
      this.loading = false
      this.finished = false
      this.cursor = ''
    },
    handleWordsClick(e) {
      // 处理点击事件
      const target = e.target
      if (target.className !== 'close') {
        // 点击对象不为关闭按钮则输入框获取焦点
        document.querySelector('input[type="search"]').focus()
      } else {
        const keywordsList = this.keywords.trim().split(' ') // 关键词按空格分割
        keywordsList.splice(target.dataset.index, 1) // 移除点击对象对应索引的关键词
        const keywords = keywordsList.join(' ') + ' ' // 赋值回去
        this.reset()
        this.search(keywords)
      }
    },
    onSelDateOpen() {
      this.$refs.selDate.scrollToDate(this.searchDateVals[0] || this.maxDate)
    },
    async search(keywords) {
      keywords = keywords.trim()
      keywords = await this.applySynonyms(keywords)
      console.log('search keywords: ', keywords)

      const param = this.$route.params.keyword?.trim() || ''
      if (param == keywords) {
        return
      }
      if (keywords == '') {
        this.$router.push('/search_novel')
        // document.querySelector('.app-main')?.scrollTo(0, 0)
        return
      }
      this.$router.push(`/search_novel/${encodeURIComponent(keywords)}`)
      this.showPopPreview = false
    },
    doSearch: async function (val) {
      val = val || this.keywords
      this.keywords__ = val
      val = val.trim()
      if (val === '') {
        this.keywords = ''
        this.reset()
        return
      }
      console.log(`doSearch: ${val}`)

      if (BLOCK_SEARCH_WORD_RE.test(val) || !(await mintVerify(val))) {
        this.artList = []
        this.finished = true
        this.curPage = 1
        return
      }

      this.setSearchHistory(val)

      if (!this.isR18On) {
        if (BLOCK_INPUT_WORDS.some(e => e.test(val))) {
          this.artList = []
          this.finished = true
          this.curPage = 1
          return
        }
        val += ' -R-18 -R18 -18+'
      } else if (this.searchParams.mode == 'text') {
        val = val.replace(/ -?R-18/g, '')
      }
      if (this.usersIriTag) val += ' ' + this.usersIriTag
      const params = _.pickBy(this.searchParams, Boolean)
      if (params.searchTextLength) {
        Object.assign(params, JSON.parse(params.searchTextLength))
        delete params.searchTextLength
      }
      if (params.searchReadingTime) {
        Object.assign(params, JSON.parse(params.searchReadingTime))
        delete params.searchReadingTime
      }
      if (params.genre) {
        params.is_original_only = 'true'
      } else {
        delete params.is_original_only
      }
      delete params.searchR18Type
      if (!this.isAIOn || val.includes(' -AI')) {
        params.search_ai_type = 1 // 不显示AI作品
      }
      // app-api 不支持按「作品语言」搜索，改走网页版接口的 work_lang
      if (params.lang) {
        params.work_lang = params.lang
        delete params.lang
      }

      // 按作品语言搜索走网页版接口：翻完 10 页（300 条）后用日期游标接着往更早的区间翻
      const isSeriesMode = !!params.series
      const isLangMode = !!params.work_lang && !isSeriesMode
      if (isLangMode) {
        // 网页版接口用不到这些筛选，清掉免得进了缓存 key 又不起作用
        ;['duration', 'search_ai_type', 'searchTextLength', 'searchReadingTime',
          'genre', 'is_original_only', 'include_potential_violation_works',
          'start_date', 'end_date'].forEach(k => delete params[k])
        if (this.cursor) params.cursor = this.cursor
      }

      this.loading = true
      const res = isSeriesMode
        ? await api.searchNovelSeries(val, this.curPage, params)
        : await api.searchNovel(val, isLangMode ? 1 : this.curPage, params)
      if (res.status === 0) {
        if (res.rawLen) {
          let artList = res.data

          if (this.usersIriTag) {
            const match = this.usersIriTag.match(/(\d+)/)
            artList = artList.filter(e => e.like > Number(match && match[0]))
          }

          if (this.searchParams.searchR18Type == 'R' || this.keywords__.includes(' R-18')) {
            artList = artList.filter(e => e.x_restrict > 0)
          }

          if (this.searchParams.searchR18Type == 'S' || this.keywords__.includes(' -R-18')) {
            artList = artList.filter(e => e.x_restrict == 0)
          }

          if (artList.length < 10) {
            console.log('------------- sleep')
            await sleep(800)
          }

          this.artList = _.uniqBy([
            ...this.artList,
            ...artList,
          ], 'id')
        }
        this.loading = false
        if (res.hasNext === false) {
          if (isLangMode && res.nextCursor) {
            // 这一段（最多 10 页 / 300 条）翻完了，换更早的日期区间，从第 1 页继续
            this.cursor = res.nextCursor
            this.curPage = 1
          } else {
            this.finished = true
          }
        } else {
          this.curPage++
          // 未登录时上游会限制翻页深度；我们走自建代理，服务端已经带鉴权，
          // 这个限制没必要，放宽到 50 页（1500 条）
          if (!isLangMode && !this.isLoggedIn && this.curPage > 50) this.finished = true
        }
      } else {
        this.$toast({
          message: res.msg,
        })
        this.loading = false
        this.error = true
      }
    },
    toArtwork(id) {
      const art = this.artList.find(e => e.id == id)
      if (art && art.is_series_entry) {
        this.$router.push({
          name: 'NovelSeries',
          params: { id },
        })
        return
      }
      this.$router.push({
        name: 'NovelDetail',
        params: { id },
      })
    },
    onSearchInput: _.debounce(async function () {
      if (!this.lastWord || !this.keywords.trim()) {
        this.autoCompleteTagList = []
        return
      }
      if (BLOCK_LAST_WORD_RE.test(this.lastWord)) {
        return
      }
      const res = await api.getTagsAutocomplete(this.lastWord)
      if (res.status == 0) {
        this.autoCompleteTagList = res.data
      }
    }, 500),
    onFocus() {
      this.focus = true // 获取焦点
    },
    onSearch(searchType) {
      console.log('onSearch: ', this.keywords)
      this.focus = false
      let words = this.keywords
      if (searchType == 'R18') words = words.trim() + ' R-18'
      if (searchType == 'safe') words = words.trim() + ' -R-18'
      this.keywords = words + ' '
      this.$router.push(`/search_novel/${encodeURIComponent(this.keywords.trim())}`)
      this.reset()
      this.doSearch(this.keywords)
    },
    searchTag(keywords) {
      console.log('------- searchTag: ', keywords)
      this.focus = false
      // document.querySelector('.app-main')?.scrollTo(0, 0)
      if (this.$route.params.keyword?.trim() != keywords.trim()) {
        this.reset()
        this.search(keywords + ' ')
      }
    },
    clearHistory() {
      this.setSearchHistory(null)
    },
    // 长按单条搜索记录可删除：从 DOM 现取词，避免闭包拿到旧值
    onHistoryLongpress(e) {
      const el = (e.currentTarget && e.currentTarget.dataset && e.currentTarget.dataset.word !== undefined)
        ? e.currentTarget
        : (e.target && e.target.closest('[data-word]'))
      const word = el && el.dataset ? el.dataset.word : ''
      if (!word) return
      Dialog.confirm({
        title: word,
        message: '删除这条搜索记录？',
        cancelButtonText: this.$t('common.cancel'),
        confirmButtonText: this.$t('common.confirm'),
      })
        .then(() => {
          this.$store.commit('removeSearchHistoryItem', word)
        })
        .catch(() => {})
    },
    ...mapActions(['setSearchHistory']),
  },
}
</script>

<style lang="stylus" scoped>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.25s;
}

.fade-enter, .fade-leave-to {
  opacity: 0;
}

.search {
  position: relative;

  .search-bar-wrap {
    position: fixed;
    top: var(--status-bar-height);
    left 0
    width: 100%;
    z-index: 3;
    transition: all 0.2s;

    // &.dropdown {
    //   height: 500px;
    // }

    ::v-deep {
      .van-icon-search {
        margin-top: 2px;
        margin-left: 4px;
        font-size: 0.4rem;
      }

      .van-icon-clear {
        margin-top: 2px;
        margin-right: -2px;
        font-size: 0.4rem;
      }

      .van-search__content {
        background #f5f5f5
      }
    }

    .search-bar {
      width: 100vw;
      height: 120px;
      padding-top 0.133rem
      padding-bottom 0
      // backdrop-filter: saturate(200%) blur(10PX);
      // background: rgba(255, 255, 255, 0.8);
      background: rgba(255, 255, 255, 1)

      ::v-deep .van-cell {
        line-height: 0.6rem;

        input {
          display: inline-block;
          opacity: 0;
        }
      }
    }

    .search-bar-word {
      position: absolute;
      left: 1.5rem;
      top 50%
      margin-top -0.21334rem
      font-size: 0;
      width: 100%;
      max-width: 580px;
      height: 52px;
      border-radius: 8px;
      // overflow-x: scroll;
      white-space: nowrap;

      .placeholder {
        font-size: 0.3rem;
        line-height: 0.6rem;
        color: #adadad;
      }

      // box-sizing: border-box;
      ::v-deep .word {
        display: inline-block;
        color: #fff;
        background: #7bb7e7;
        padding: 10px 8px;
        margin: -3px 8px 0;
        border-radius: 8px;
        font-size: 24px;
        overflow: hidden;

        .text {
          border-right: 1px solid #acd9fd;
          padding-right: 8px;

          &.no-line {
            border-color: rgba(#fff, 0);
          }
        }

        .close {
          display: inline-block;
          width: 24px;
          height: 24px;
          background: url('~@/icons/close.svg');
          background-size: 100%;
        }
      }
    }

    .image-search-mask {
      position: fixed;
      // top: 128px;
      top: calc(1.72rem + var(--status-bar-height));
      width: 100%;
      // max-width: 10rem;
      // height: calc(100% - 128px);
      // height: calc(100% - env(safe-area-inset-top));
      height: 100%;
      box-sizing: border-box;
      // pointer-events: none;
      background: rgba(0, 0, 0, 0.6);
      transition: all 0.2s;
    }
  }

  .search-history {
    // position: absolute;
    // margin-top: 150px;
    margin-bottom: 20px;
    width: 100%;
    padding: 0 6px;
    box-sizing: border-box;
    overflow: hidden;
    .title-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 40px;
      font-size: 26px;
      margin: 8px 20px;
    }
  }

  .keyword {
    float: left;
    font-size: 24px;
    padding: 12px 20px;
    background: #eaeaea;
    border-radius: 26px;
    margin: 12px 12px;
    user-select: none;
    white-space: nowrap;
    max-width: 50%;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .image-search {
    position: fixed;
    top: calc(48px + var(--status-bar-height));
    right 50px
    z-index: 5;
  }

  .com_sel_tabs {
    position fixed
    z-index 3
    left 50%
    width 100%
    transform translateX(-50%)
    top calc(120px + var(--status-bar-height))
    margin-bottom 0
    padding 0px 0px 20px
    // backdrop-filter: saturate(200%) blur(10PX);
    // background: rgba(255, 255, 255, 0.8);
    background: rgba(255, 255, 255, 1)
  }

  .list-wrap {
    position: relative;
    z-index 1
    min-height: 100vh;
    padding-bottom: 120px;
    box-sizing: border-box;

    >.mask {
      display: none;
    }

    &.focus {
      >.mask {
        display: block;
        position: fixed;
        top: calc(122px + var(--status-bar-height));
        z-index 2
        width: 100%;
        // max-width: 10rem;
        height: calc(100% - 122px);
        box-sizing: border-box;
        // pointer-events: none;
        background: rgba(0, 0, 0, 0.6);
        transition: all 0.2s;
      }
    }
  }
}

.loading {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.next-seg {
  display: flex;
  justify-content: center;
  padding: 12px 0 24px;

  .van-button {
    border-radius: 18px;
    padding: 0 22px;
  }
}

.result-list {
  margin: 10px;

  .card-box {
    display: flex;
    flex-direction: row;

    .column {
      width: 50%;

      .image-card {
        max-height: 360px;
        margin: 4px 2px;
      }
    }
  }
}

.show_pop_icon
  position absolute
  top: 22px;
  right: 40px;
  font-size 36px
  padding 20px

.search_params
  position relative
  top -24px
  @media screen and (max-width: 1120PX)
    &::after
      content: "→"
      position: absolute;
      right: 0.25rem;
      bottom: 0;
      font-size 0.6rem
      line-height 1
      color var(--accent-color, #f2c358)
      transform: translateX(0);
      opacity: 0.6;
      animation: fade 1.5s infinite;
      pointer-events none
    .search_param_sel
      width 100%
    ::v-deep .van-dropdown-menu
      padding-bottom 0.3rem
    ::v-deep .van-dropdown-menu__bar
      width 100%
      overflow-x auto
      &::-webkit-scrollbar
        display none

@keyframes fade {
  0% { opacity: 0.2; transform: translateX(0); }
  50% { opacity: 0.8; transform: translateX(5px); }
  100% { opacity: 0.2; transform: translateX(0); }
}

.search_param_sel
  height 70px
  ::v-deep .van-dropdown-menu__title
    font-size 0.24rem
  ::v-deep .van-dropdown-menu__bar
    background none
    height 100% !important
    @media screen and (max-width: 1120PX)
      .van-dropdown-menu__item
        min-width: max-content;
        padding: 0 0.2rem;

.sel_search_date
  width 750px !important
  height 455PX
  margin: 0 auto;

.users-iri-sel
  position absolute
  top 30px
  left 82px
  height 70px
  background none

  ::v-deep .van-dropdown-menu__title
    font-size 0.24rem
  ::v-deep .van-dropdown-menu__bar
    height 100% !important
    background-color transparent
    box-shadow none

.dropdown
  &.search-bar-wrap .search-bar
    background #fff
    ::v-deep .van-cell input
      opacity: 1
      color: #333
      caret-color: #000
      &::placeholder
        color: transparent

.search-dropdown
  position: fixed;
  top: calc(120px + var(--status-bar-height));
  left 0
  z-index: 14;
  width 100%
  max-height: calc(100vh - 120px - var(--status-bar-height));
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  background: #fff
  .syn-inline
    margin 0 20px 10px
    padding 10px 12px
    border-radius 12px
    background #f7f8fa
  .syn-inline-title
    display flex
    align-items center
    gap 8px
    margin-bottom 8px
    font-size 0.3rem
    font-weight 600
    color #333
  .syn-inline-tip
    font-size 0.24rem
    font-weight 400
    color #969799
  .syn-inline-list
    display flex
    flex-wrap wrap
    gap 4px 12px
  .syn-inline-item
    font-size 0.28rem
  .syn-inline-actions
    display flex
    justify-content flex-end
    margin-top 8px
  .pid-n-uid
    display flex
    flex-wrap wrap
    margin 0 20px 10px
    .keyword
      float none !important
      width fit-content
      margin: 0px 12px 12px 0
    .keyword.syn-hint
      font-weight 600
      text-decoration underline

</style>
