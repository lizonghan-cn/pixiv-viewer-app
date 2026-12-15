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
    </div>
    <div v-if="focus" class="search-dropdown">
      <div v-if="keywords.trim()" class="pid-n-uid">
        <div class="keyword" @click="onSearch">{{ $t('search.seach_tag') }} {{ keywords }} </div>
        <div v-if="synAmbiguous.length" class="keyword syn-hint" @click="openAmbiguousHint">
          【同名角色】选择「{{ keywords.trim() }}」
        </div>
        <template v-if="isR18On && !pidOrUidList.length">
          <div class="keyword" @click="onSearch('R18')">{{ $t('pL1gF_vTo1c_iF5GpBIDA') }} {{ keywords }} </div>
          <div class="keyword" @click="onSearch('safe')">{{ $t('IxG-Y2odr_0OKUJbaqV0-') }} {{ keywords }} </div>
        </template>
        <div class="keyword" @click="searchNovelTag">
          {{ $t('0JnI5_DBdR8YNUHsS-mJr') }} {{ keywords }}
        </div>
        <div class="keyword" @click="searchUser">
          {{ $t('search.search_user') }} {{ keywords }}
        </div>
        <div class="keyword" @click="searchCollectionTag">
          {{ $t('9y6HjIgJZ9CzHOEy8UKr1') }} {{ keywords }}
        </div>
      </div>
      <div v-if="pidOrUidList.length" class="pid-n-uid">
        <template v-for="n in pidOrUidList">
          <div :key="'p_' + n" class="keyword" @click="toPidPage(n)">→ {{ $t('common.illust_manga') }} ID: {{ n }} </div>
          <div :key="'u_' + n" class="keyword" @click="toUidPage(n)">→ {{ $t('common.user') }} ID: {{ n }} </div>
          <div :key="'n_' + n" class="keyword" @click="toNovelPage(n)">→ {{ $t('common.novel') }} ID: {{ n }} </div>
          <div v-if="n.length<6" :key="'s_' + n" class="keyword" @click="toSpotlightPage(n)">→ {{ $t('sp.title') }} ID: {{ n }} </div>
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
        <div v-for="(tag, i) in autoCompleteTagList" :key="tag+i" class="keyword" @click="searchTag(tag)">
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
    <ImageSearch v-show="!focus && !keywords.trim()" />
    <div class="com_sel_tabs" :style="focus?'opacity:0;pointer-events:none':''">
      <div class="com_sel_tab cur">{{ $t('common.illust_manga') }}</div>
      <div class="com_sel_tab" @click="$router.replace('/search_novel')">{{ $t('common.novel') }}</div>
      <div class="com_sel_tab" @click="$router.replace('/search_user')">{{ $t('common.user') }}</div>
      <div class="com_sel_tab" @click="$router.replace('/collection')">{{ $t('dZ93cWZJ03hu5emsVwgjA') }}</div>
    </div>
    <div class="list-wrap" :class="{ focus: focus }" :style="{ paddingTop: '2.6rem' }">
      <Tags @search="tag => searchTag(tag, true)" />
      <div class="mask" @click="focus = false"></div>
    </div>
    <van-dialog
      v-model="showNumberDialog"
      :title="$t('search.jump.title')"
      :show-confirm-button="false"
      close-on-click-overlay
    >
      <div style="padding: 10px 20px 20px;">
        <van-cell
          v-for="item in numberDialogActions"
          :key="item.value"
          :title="item.name"
          is-link
          @click="onNumberChoice(item.value)"
        />
      </div>
    </van-dialog>
    <TagSynonymDialog ref="synonym" />
    <AmbiguousPicker ref="ambiguous" />
  </div>
</template>

<script>
import _ from '@/lib/lodash'
import { Dialog } from '@/lib/vant-apis'
import { mapState, mapActions } from 'vuex'
import { BLOCK_LAST_WORD_RE } from '@/utils/filter'
import api from '@/api'

import store from '@/store'
import Tags from './components/Tags'
import ImageSearch from './components/ImageSearch'
import TagSynonymDialog from './components/TagSynonymDialog.vue'
import AmbiguousPicker from './components/AmbiguousPicker.vue'

export default {
  name: 'Search',
  components: {
    Tags,
    ImageSearch,
    TagSynonymDialog,
    AmbiguousPicker,
  },
  data() {
    return {
      keywords: '', // 关键词搜索框真实搜索内容
      keywordsList: [], // 关键词搜索框分词列表（空格分割）
      lastWord: '', // 正在输入的关键词
      focus: false, // 编辑框是否获取焦点
      synHint: [], // 当前关键词命中的同义词组
      synAmbiguous: [], // 当前关键词是同名角色时的可选作品
      synChecked: {}, // 同义词内联面板里各标签的勾选状态
      skipSynonymOnce: false, // 从同义词面板直接发起搜索时，跳过一次自动弹窗
      showNumberDialog: false,
      pendingNumber: '',
      numberDialogActions: [
        { name: this.$t('search.jump.artwork'), value: 'artwork' },
        { name: this.$t('search.jump.novel'), value: 'novel' },
        { name: this.$t('search.jump.user'), value: 'user' },
        { name: this.$t('search.jump.keyword'), value: 'keyword' },
      ],
      autoCompleteTagList: [],
    }
  },
  head() {
    return {
      title: this.$t('search.search'),
    }
  },
  computed: {
    ...mapState(['searchHistory']),
    pidOrUidList() {
      return this.keywords.match(/(\d+)/g) || []
    },
    isR18On() {
      return store.getters.isR18On
    },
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
  },
  watch: {
    synHint(val) {
      this.initSynChecked(val)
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
    reset() {
      this.focus = false
      this.keywords = ''
      this.keywordsList = []
      this.lastWord = ''
    },
    handleWordsClick(e) {
      // 处理点击事件
      const target = e.target
      if (target.className !== 'close') {
        // 点击对象不为关闭按钮则输入框获取焦点
        document.querySelector('.search-bar-wrap input[type="search"]').focus()
      } else {
        const keywordsList = this.keywords.trim().split(' ') // 关键词按空格分割
        keywordsList.splice(target.dataset.index, 1) // 移除点击对象对应索引的关键词
        const keywords = keywordsList.join(' ') + ' ' // 赋值回去
        this.search(keywords)
      }
    },
    search(keywords, isQueryTagStory = false) {
      keywords = keywords.trim()
      this.skipSynonymOnce = false
      this.reset()
      console.log('search keywords: ', keywords)
      this.$router.push({
        path: `/search/${encodeURIComponent(keywords)}`,
        query: isQueryTagStory ? { tss: '1' } : {},
      })
    },
    onSearchInput: _.debounce(async function () {
      if (!this.lastWord || !this.keywords.trim()) {
        this.autoCompleteTagList = []
        return
      }
      const id = this.lastWord.match(/https?:\/\/.+\/artworks\/(\d+)/i)?.[1]
      if (id) {
        this.toPidPage(id)
        return
      }
      const uid = this.lastWord.match(/https?:\/\/.+\/users\/(\d+)/i)?.[1]
      if (uid) {
        this.toUidPage(uid)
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
    async onSearch(searchType) {
      console.log('searchType: ', searchType)
      console.log('onSearch: ', this.keywords)
      const trimmed = this.keywords.trim()

      // Pure number detection
      if (/^\d+$/.test(trimmed)) {
        const defaultType = store.state.appSetting.searchDefaultIdType
        if (defaultType) {
          const routeMap = { artwork: '/artworks/', novel: '/novel/', user: '/users/' }
          this.$router.push(routeMap[defaultType] + trimmed)
          return
        }
        this.pendingNumber = trimmed
        this.showNumberDialog = true
        return
      }

      this.focus = false
      let words = this.keywords
      this.reset()
      if (searchType == 'R18') words = words.trim() + ' R-18'
      if (searchType == 'safe') words = words.trim() + ' -R-18'
      this.$router.push(`/search/${encodeURIComponent(words.trim())}`)
    },
    searchTag(keywords, isQueryTagStory = false) {
      console.log('------- searchTag: ', keywords)
      this.search(keywords + ' ', isQueryTagStory)
    },
    searchUser() {
      this.$router.push(`/search_user/${encodeURIComponent(this.keywords.trim())}`)
    },
    searchNovelTag() {
      this.$router.push(`/search_novel/${encodeURIComponent(this.keywords.trim())}`)
    },
    searchCollectionTag() {
      this.$router.push(`/collections?tags%5B%5D=${encodeURIComponent(this.keywords.trim())}`)
    },
    toPidPage(id) {
      this.reset()
      this.$router.push(`/artworks/${id}`)
    },
    toUidPage(id) {
      this.reset()
      this.$router.push(`/users/${id}`)
    },
    toSpotlightPage(id) {
      this.reset()
      this.$router.push(`/spotlight/${id}`)
    },
    toNovelPage(id) {
      this.reset()
      this.$router.push(`/novel/${id}`)
    },
    clearHistory() {
      this.setSearchHistory(null)
    },
    // 长按单条搜索记录可删除：从 DOM 上现取词，避免闭包拿到旧值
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
    onNumberChoice(value) {
      this.showNumberDialog = false
      if (value === 'keyword') {
        this.$router.push(`/search/${encodeURIComponent(this.pendingNumber)}`)
        return
      }
      const routeMap = { artwork: '/artworks/', novel: '/novel/', user: '/users/' }
      this.$router.push(routeMap[value] + this.pendingNumber)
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

    // Edit mode: show input with cursor
    &.dropdown {
      ::v-deep .van-cell input {
        opacity: 1
        color: #333
        caret-color: #000
        &::placeholder {
          color: transparent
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
    top: calc(35px + var(--status-bar-height));
    right 30px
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
        z-index 2
        top: calc(122px + var(--status-bar-height));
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

.search_param_sel
  height 70px

  ::v-deep .van-dropdown-menu__title
    font-size 0.24rem
  ::v-deep .van-dropdown-menu__bar
    background none
    height 100% !important
    .van-dropdown-menu__item:first-child,
    .van-dropdown-menu__item:nth-child(2)
      flex 1.3

.sel_search_date
  width 750px !important
  height 455PX
  margin: 0 auto;

.dropdown
  &.search-bar-wrap .search-bar
    background #fff

.search-dropdown
  position: fixed;
  top: calc(120px + var(--status-bar-height));
  left 0
  z-index: 4;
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
      font-size: 0.36rem
      @media screen and (max-width: 600px)
        display: flex
        justify-content: center
        align-items: center
        width: 100%;
        max-width: 100%;
        height: 0.65rem;
        margin-right: 0;
        font-size: 0.4rem
    .keyword.syn-hint
      font-weight 600
      text-decoration underline

</style>
