<template>
  <van-popup v-model="visible" position="bottom" round :style="{ height: '78vh' }">
    <div class="dlp">
      <div class="dlp-head">
        <div class="dlp-title">选择要下载的作品</div>
        <div class="dlp-sub">
          {{ authorName }} · 共 {{ items.length }} 个，已选 {{ selectedCount }}
          <span v-if="selectedCount" class="dlp-order-tip">（按打勾顺序下载）</span>
        </div>
        <div class="dlp-actions">
          <van-checkbox v-model="allChecked" shape="square">全选</van-checkbox>
          <van-button size="small" type="primary" :disabled="!selectedCount" @click="confirm">
            下载({{ selectedCount }})
          </van-button>
        </div>
      </div>

      <div class="dlp-list">
        <div v-for="art in items" :key="art.id" class="dlp-item" @click="toggle(art.id)">
          <van-checkbox :value="!!checked[art.id]" shape="square" @click.stop="toggle(art.id)" />
          <div class="dlp-thumb">
            <Pximg :src="(art.images[0] && (art.images[0].m || art.images[0].s)) || ''" :alt="art.title" />
            <div v-if="orderIndex[art.id]" class="dlp-order-badge">{{ orderIndex[art.id] }}</div>
          </div>
          <div class="dlp-info">
            <div class="dlp-name">{{ art.title }}</div>
            <div class="dlp-meta">
              <span v-if="orderIndex[art.id]" class="dlp-order-text">第 {{ orderIndex[art.id] }} 个下载 · </span>
              {{ art.images.length }} 张 · {{ (art.created || '').slice(0, 10) }}
              <span v-if="art.x_restrict" class="dlp-r18">R-18</span>
            </div>
          </div>
        </div>
      </div>

      <div class="dlp-foot">
        <van-button block plain @click="cancel">取消</van-button>
      </div>
    </div>
  </van-popup>
</template>

<script>
export default {
  name: 'AuthorDownloadPicker',
  data() {
    return {
      visible: false,
      items: [],
      authorName: '',
      checked: {},
      order: [], // 勾选顺序（作品 id 数组），也就是下载顺序
      resolver: null,
    }
  },
  computed: {
    selectedCount() {
      return this.order.length
    },
    // id -> 第几个下载（从 1 开始）
    orderIndex() {
      const map = {}
      this.order.forEach((id, i) => {
        map[id] = i + 1
      })
      return map
    },
    allChecked: {
      get() {
        return this.items.length > 0 && this.selectedCount === this.items.length
      },
      set(v) {
        const checked = {}
        this.items.forEach(a => {
          checked[a.id] = !!v
        })
        this.checked = checked
        // 全选时按列表顺序编号；取消全选则清空
        this.order = v ? this.items.map(a => a.id) : []
      },
    },
  },
  methods: {
    /** 打开选择面板，返回 Promise<作品数组|null>（按勾选顺序） */
    open(items, authorName) {
      this.items = items || []
      this.authorName = authorName || ''
      const checked = {}
      this.items.forEach(a => {
        checked[a.id] = true
      })
      this.checked = checked
      this.order = this.items.map(a => a.id)
      this.visible = true
      return new Promise(resolve => {
        this.resolver = resolve
      })
    },
    toggle(id) {
      if (this.checked[id]) {
        this.$set(this.checked, id, false)
        this.order = this.order.filter(x => x !== id)
      } else {
        this.$set(this.checked, id, true)
        if (!this.order.includes(id)) this.order = [...this.order, id]
      }
    },
    confirm() {
      const byId = new Map(this.items.map(a => [a.id, a]))
      const picked = this.order
        .filter(id => this.checked[id])
        .map(id => byId.get(id))
        .filter(Boolean)
      this.close(picked)
    },
    cancel() {
      this.close(null)
    },
    close(value) {
      this.visible = false
      const r = this.resolver
      this.resolver = null
      if (r) r(value)
    },
  },
}
</script>

<style lang="stylus" scoped>
.dlp
  display flex
  flex-direction column
  height 100%

.dlp-head
  padding 14px 16px 10px
  display flex
  flex-direction column
  gap 6px
  position sticky
  top 0
  background #fff
  z-index 2

.dlp-title
  font-size 16px
  font-weight 600

.dlp-sub
  font-size 12px
  color #969799

.dlp-order-tip
  color #ee0a24
  font-weight 600

.dlp-actions
  display flex
  align-items center
  justify-content space-between
  margin-top 4px

.dlp-list
  flex 1
  overflow-y auto
  -webkit-overflow-scrolling touch
  padding 0 16px

.dlp-item
  display flex
  align-items center
  gap 10px
  padding 10px 0
  border-bottom 1px solid rgba(127,127,127,.12)

.dlp-thumb
  position relative
  width 84px
  height 84px
  flex-shrink 0
  border-radius 8px
  overflow hidden
  background rgba(127,127,127,.12)

  img
    width 100%
    height 100%
    object-fit cover

.dlp-order-badge
  position absolute
  top 4px
  left 4px
  min-width 22px
  height 22px
  padding 0 5px
  box-sizing border-box
  border-radius 11px
  background #ee0a24
  color #fff
  font-size 13px
  font-weight 700
  line-height 22px
  text-align center
  box-shadow 0 1px 4px rgba(0,0,0,.35)

.dlp-order-text
  color #ee0a24
  font-weight 600

.dlp-info
  min-width 0
  flex 1

.dlp-name
  font-size 14px
  line-height 1.3
  overflow hidden
  text-overflow ellipsis
  display -webkit-box
  -webkit-line-clamp 2
  -webkit-box-orient vertical

.dlp-meta
  font-size 12px
  color #969799
  margin-top 3px

.dlp-r18
  color #ee0a24
  margin-left 6px

.dlp-foot
  padding 10px 16px calc(10px + env(safe-area-inset-bottom))
  border-top 1px solid rgba(127,127,127,.12)
</style>
