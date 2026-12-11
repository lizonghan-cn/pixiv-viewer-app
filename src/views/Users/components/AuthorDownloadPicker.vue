<template>
  <van-popup v-model="visible" position="bottom" round :style="{ height: '78vh' }">
    <div class="dlp">
      <div class="dlp-head">
        <div class="dlp-title">选择要下载的作品</div>
        <div class="dlp-sub">{{ authorName }} · 共 {{ items.length }} 个，已选 {{ selectedCount }}</div>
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
          </div>
          <div class="dlp-info">
            <div class="dlp-name">{{ art.title }}</div>
            <div class="dlp-meta">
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
      resolver: null,
    }
  },
  computed: {
    selectedCount() {
      return this.items.filter(a => this.checked[a.id]).length
    },
    allChecked: {
      get() {
        return this.items.length > 0 && this.selectedCount === this.items.length
      },
      set(v) {
        const checked = {}
        this.items.forEach(a => {
          checked[a.id] = v
        })
        this.checked = checked
      },
    },
  },
  methods: {
    /** 打开选择面板，返回 Promise<作品数组|null> */
    open(items, authorName) {
      this.items = items || []
      this.authorName = authorName || ''
      const checked = {}
      this.items.forEach(a => {
        checked[a.id] = true
      })
      this.checked = checked
      this.visible = true
      return new Promise(resolve => {
        this.resolver = resolve
      })
    },
    toggle(id) {
      this.$set(this.checked, id, !this.checked[id])
    },
    confirm() {
      const picked = this.items.filter(a => this.checked[a.id])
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
  width 52px
  height 52px
  flex-shrink 0
  border-radius 6px
  overflow hidden
  background rgba(127,127,127,.12)

  img
    width 100%
    height 100%
    object-fit cover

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
