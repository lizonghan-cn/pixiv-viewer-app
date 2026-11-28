<template>
  <div class="rank-card">
    <van-cell class="cell" :border="false">
      <template #title>
        <span class="search_popular_icon">
          <Icon class="icon " name="popular" />
        </span>
        <span class="title">{{ $t('search.pop_preview') }}</span>
      </template>
    </van-cell>
    <ImageList
      list-class="result-list"
      :list="artList"
      :loading="loading"
      :finished="finished"
      :error="error"
      :on-load-more="getList"
    />
  </div>
</template>

<script>
import _ from '@/lib/lodash'
import api from '@/api'
import ImageList from '@/components/ImageList.vue'

export default {
  name: 'PopularPreview',
  components: {
    ImageList,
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
    // 首页用「热门预览」（pixiv 只给 30 条），之后接着用普通搜索翻页，
    // 这样滚动到底还能继续加载，不再被 30 条卡住
    async getList() {
      if (!this.word || this.loading) return
      this.loading = true
      const params = _.pickBy(this.params, Boolean)
      // 热门预览接口不支持日期筛选：带了日期条件就直接走普通搜索，
      // 否则「按日期找」永远只出总榜
      const hasDateFilter = !!(params.start_date || params.end_date)
      try {
        if (!hasDateFilter && this.page === 0) {
          const res = await api.getPopularPreview(this.word, params)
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
          const res = await api.search(this.word, nextPage, params)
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
