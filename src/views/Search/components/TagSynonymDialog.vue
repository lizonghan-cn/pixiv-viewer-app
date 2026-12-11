<template>
  <van-dialog
    v-model="visible"
    title="同义词"
    show-cancel-button
    :confirm-button-text="$t('common.confirm')"
    :cancel-button-text="$t('common.cancel')"
    @confirm="onConfirm"
    @cancel="onCancel"
  >
    <div v-if="hint" class="syn-hint">{{ hint }}</div>
    <div class="syn-body">
      <div v-for="g in groups" :key="g.id" class="syn-group">
        <div class="syn-title">
          {{ g.tags[0] }}
          <span v-if="g.type === 'genre'" class="syn-kind">题材</span>
        </div>
        <van-checkbox
          v-for="t in g.tags"
          :key="t"
          v-model="checked[t]"
          shape="square"
          class="syn-item"
        >
          {{ t }}
        </van-checkbox>
      </div>
    </div>
    <div class="syn-preview">搜索：{{ preview }}</div>
  </van-dialog>
</template>

<script>
export default {
  name: 'TagSynonymDialog',
  data() {
    return {
      visible: false,
      groups: [],
      checked: {},
      keyword: '',
      hint: '',
      resolver: null,
    }
  },
  computed: {
    selected() {
      const out = []
      this.groups.forEach(g => {
        g.tags.forEach(t => {
          if (this.checked[t]) out.push(t)
        })
      })
      return out
    },
    preview() {
      const s = this.selected
      return s.length ? s.join(' OR ') : '（未选择，按原关键词搜索）'
    },
  },
  methods: {
    /**
     * 打开对话框并等用户决定。
     * 返回 Promise<string[]>：确认时返回选中的标签，取消时返回空数组。
     */
    open(keyword, groups) {
      this.keyword = keyword
      this.groups = groups
      const checked = {}
      const multi = groups.length > 1
      groups.forEach(g => {
        g.tags.forEach(t => {
          // 角色/作品组默认全选；题材组或命中多组时只勾用户输入的那个
          checked[t] = g.defaultAll && !multi ? true : t.toLowerCase() === keyword.toLowerCase()
        })
      })
      // 如果用户输入的根本不在任何组里，至少勾上它自己
      if (!Object.values(checked).some(Boolean)) checked[keyword] = true
      this.checked = checked
      this.hint = multi
        ? '这个词对应多组，默认只勾选你输入的那个，按需再勾其他'
        : ''
      this.visible = true
      return new Promise(resolve => {
        this.resolver = resolve
      })
    },
    onConfirm() {
      const r = this.resolver
      this.resolver = null
      this.visible = false
      if (r) r(this.selected)
    },
    onCancel() {
      const r = this.resolver
      this.resolver = null
      this.visible = false
      if (r) r([])
    },
  },
}
</script>

<style lang="stylus" scoped>
.syn-body
  max-height 46vh
  overflow-y auto
  padding 4px 16px 8px
  text-align left

.syn-hint
  padding 0 16px 6px
  color #969799
  font-size 12px
  text-align left

.syn-group
  margin-bottom 10px

.syn-title
  font-weight 600
  font-size 13px
  margin-bottom 4px

.syn-kind
  margin-left 6px
  font-weight 400
  font-size 11px
  color #969799

.syn-item
  display block
  margin 4px 0

.syn-preview
  padding 8px 16px 14px
  color #646566
  font-size 12px
  word-break break-all
  text-align left
</style>
