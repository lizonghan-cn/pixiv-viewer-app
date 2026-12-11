<template>
  <van-popup v-model="visible" position="bottom" round>
    <div class="amb">
      <div class="amb-title">你找的是哪一个「{{ name }}」？</div>
      <div class="amb-list">
        <van-button
          v-for="c in choices"
          :key="c.q"
          block
          plain
          class="amb-item"
          @click="pick(c)"
        >
          {{ c.label }}
        </van-button>
      </div>
      <div class="amb-cancel" @click="pick(null)">取消</div>
    </div>
  </van-popup>
</template>

<script>
export default {
  name: 'AmbiguousPicker',
  data() {
    return {
      visible: false,
      name: '',
      choices: [],
      resolver: null,
    }
  },
  methods: {
    /**
     * 打开「选作品」面板。
     * 返回 Promise<string|null>：选中返回要搜的查询串，取消返回 null。
     */
    open(entry) {
      this.name = entry.name
      this.choices = entry.choices || []
      this.visible = true
      return new Promise(resolve => {
        this.resolver = resolve
      })
    },
    pick(choice) {
      this.visible = false
      const r = this.resolver
      this.resolver = null
      if (r) r(choice ? choice.q : null)
    },
  },
}
</script>

<style lang="stylus" scoped>
.amb
  padding 16px 16px 10px

.amb-title
  font-size 15px
  font-weight 600
  text-align center
  margin-bottom 12px

.amb-list
  display flex
  flex-direction column
  gap 8px

.amb-item
  border-radius 8px

.amb-cancel
  margin-top 12px
  padding 10px 0
  text-align center
  color #969799
  font-size 14px
</style>
