<template>
  <div class="author-batch-dl">
    <div class="dl_all_btn" :title="btnTitle" @click.stop="downloadAll">
      <van-icon name="down" size="20" />
    </div>
    <AuthorDownloadPicker ref="dlPicker" />
  </div>
</template>

<script>
import api from '@/api'
import store from '@/store'
import { downloadFile } from '@/utils'
import { getArtworkFileName } from '@/store/actions/filename'
import AuthorDownloadPicker from './AuthorDownloadPicker.vue'

export default {
  name: 'AuthorBatchDownload',
  components: {
    AuthorDownloadPicker,
  },
  props: {
    id: {
      type: [Number, String],
      required: true,
    },
    authorName: {
      type: String,
      default: '',
    },
    // illust | manga
    iType: {
      type: String,
      default: 'illust',
    },
  },
  data() {
    return {
      loading: false,
    }
  },
  computed: {
    btnTitle() {
      return this.iType === 'manga' ? '下载该作者的漫画' : '下载该作者的插画'
    },
  },
  methods: {
    // 下载该作者当前分类（插画/漫画）的全部作品：拉完列表后弹出选择面板，勾选要下的作品
    async downloadAll() {
      const id = this.id
      if (!id || this.loading) return
      this.loading = true

      const loading = this.$toast.loading({ message: '正在获取作品列表…', forbidClick: true })
      let list = []
      try {
        for (let p = 1; p <= 40; p++) {
          const r = await api.getMemberArtwork(id, p, this.iType)
          if (r.status !== 0 || !r.data || !r.data.length) break
          list = list.concat(r.data)
          if (!r.hasNext) break
        }
      } catch (e) {
        console.warn('fetch author works failed:', e)
      }
      loading.clear()
      this.loading = false
      if (!list.length) {
        this.$toast('没有取到作品')
        return
      }

      const name = this.authorName || (list[0] && list[0].author && list[0].author.name) || ''
      // 让用户勾选要下哪些
      const picker = this.$refs.dlPicker
      const picked = picker ? await picker.open(list, name) : list
      if (!picked || !picked.length) return

      const subDir = store.state.appSetting.dlSubDirByAuthor ? name : undefined
      let queued = 0
      let skipped = 0
      for (const art of picked) {
        // 动图走的是另一套打包流程，这里先跳过
        if (art.type === 'ugoira') {
          skipped++
          continue
        }
        for (let i = 0; i < art.images.length; i++) {
          const img = art.images[i]
          const src = img.o || img.l || img.m
          if (!src) continue
          const ext = (src.split('.').pop() || 'jpg').split('?')[0]
          const fileName = `${getArtworkFileName(art, i)}.${ext}`
          // serial: 同一时间只下载一个，按列表顺序依次下载
          downloadFile(src, fileName, { subDir, kind: 'illust', artworkId: art.id, serial: true })
          queued++
        }
      }
      this.$toast(
        `已加入下载队列：${queued} 张${skipped ? `，跳过动图 ${skipped} 个` : ''}`
      )
    },
  },
}
</script>

<style lang="stylus" scoped>
.dl_all_btn
  position: fixed;
  top: 0.99rem;
  right: 2.1rem;
  z-index: 99;
  cursor pointer;
  color #fafafa;
  filter: drop-shadow(0.02667rem 0.05333rem 0.05333rem rgba(0, 0, 0, 0.35));
</style>
