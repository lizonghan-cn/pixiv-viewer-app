<template>
  <div class="rank-card">
    <van-cell class="cell" :border="false">
      <template #title>
        <span class="search_popular_icon">
          <Icon class="icon " name="popular" />
        </span>
        <span class="title">{{ $t('search.pop_preview_novel') }}</span>
      </template>
    </van-cell>
    <van-list
      v-model="loading"
      class="result-list"
      :loading-text="$t('tips.loading')"
      :finished="finished"
      :error.sync="error"
      :immediate-check="false"
      :offset="800"
      :finished-text="$t('tips.no_more')"
      :error-text="$t('tips.net_err')"
      @load="getList"
    >
      <masonry v-bind="$store.getters.novelMyProps">
        <NovelCard v-for="art in artList" :key="art.id" :artwork="art" @click-card="toArtwork($event)" />
      </masonry>
    </van-list>
  </div>
</template>

<script>
import _ from '@/lib/lodash'
import api from '@/api'
import NovelCard from '@/components/NovelCard.vue'
export default {
  name: 'PopularPreviewNovel',
  components: {
    NovelCard,
  },
  props: {
    word: String,
    params: Object,
  },
  data() {
    return {
      artList: [],
      loading: false,
      error: false,
      finished: false,
      page: 0,
    }
  },
  created() {
    this.getList()
  },
  methods: {
    // 首页用热门预览，之后接普通搜索翻页，不再被条数卡住
    async getList() {
      if (!this.word || this.loading) return
      this.loading = true
      const params = _.pickBy(this.params, Boolean)
      // 热门预览不支持日期筛选，带日期条件时直接走普通搜索
      const hasDateFilter = !!(params.start_date || params.end_date)
      try {
        if (!hasDateFilter && this.page === 0) {
          const res = await api.getPopularPreviewNovel(this.word, params)
          if (res.status === 0) {
            this.artList = res.data
            this.page = 1
            this.finished = res.data.length === 0
          } else {
            this.error = true
            this.$toast({
              message: res.msg,
              icon: require('@/icons/error.svg'),
            })
          }
        } else {
          const nextPage = this.page === 0 ? 1 : this.page + 1
          const res = await api.searchNovel(this.word, nextPage, params)
          if (res.status === 0) {
            const seen = new Set(this.artList.map(e => e.id))
            const fresh = res.data.filter(e => !seen.has(e.id))
            this.artList = this.artList.concat(fresh)
            this.page = nextPage
            if (!res.data.length || !fresh.length) this.finished = true
          } else {
            this.error = true
          }
        }
      } finally {
        this.loading = false
      }
    },
    toArtwork(id) {
      this.$router.push({
        name: 'NovelDetail',
        params: { id },
      })
    },
  },
}
</script>

<style lang="stylus" scoped>
.result-list {
  margin: 0 2px;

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
.rank-card {
  padding: 0 14px;
  margin-bottom: 40px;

  & > .cell {
    padding-top 0

    .icon {
      font-size 32px
    }
    .title {
      font-size 24px
    }
  }
}
</style>
