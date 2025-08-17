<template>
  <div class="app-container">
    <el-row :gutter="20">
      <el-col
        v-for="(video, index) in videoList"
        :key="index"
        :xs="24"
        :sm="12"
        :md="8"
        :lg="6"
      >
        <el-card class="video-card" shadow="hover">
          <div class="thumb-wrapper">
            <video
              class="thumb-video"
              :src="video.url"
              preload="metadata"
              muted
              playsinline
            />
          </div>
          <div class="video-info">
            <div class="video-title">{{ video.name }}</div>
            <div class="video-date">{{ video.date }}</div>
          </div>
          <div class="video-actions">
            <el-button
              type="primary"
              @click="handlePlay(video.url)"
            >播放</el-button>
            <el-button
              @click="handleDownload(video.url)"
            >下载</el-button>
          </div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 视频播放对话框 -->
    <el-dialog
      v-model="dialogVisible"
      :width="dialogWidth"
      :modal="true"
      :custom-style="dialogStyle"
      top="10vh"
      @closed="resetDialogSize"
    >
      <video
        ref="player"
        class="responsive-video"
        controls
        autoplay
        :src="currentVideoUrl"
        @loadedmetadata="onVideoLoaded"
      >
        您的浏览器不支持视频播放
      </video>
    </el-dialog>
  </div>
</template>

<script>
export default {
  data() {
    return {
      videoList: [
        {
          name: '示例视频1',
          date: '2023-01-01',
          url: 'https://dlink.host/1drv/aHR0cHM6Ly8xZHJ2Lm1zL3YvYy9hNzRkYWEzODEyMTFlMzljL0VVRW8ybHlqaGhGR21td050bVpWQmJzQlhyVXQ3XzJRSmt6Ty1wbUtkckVkQWc_ZT15aTRRSno.mp4'
        },
        {
          name: '示例视频2',
          date: '2023-01-02',
          url: 'https://1drv.ms/v/c/a74daa381211e39c/IQT-eCHBM_J7Tpz19NSszkGHAVX_FkFE5cS_Va9s63pN6vU.mp4'
        }
      ],
      dialogVisible: false,
      currentVideoUrl: '',
      dialogWidth: '60vw',
      dialogStyle: {}
    }
  },
  methods: {
    handlePlay(url) {
      this.currentVideoUrl = url
      this.dialogVisible = true
      // 重置对话框宽高
      this.dialogWidth = '60vw'
      this.dialogStyle = {}
    },
    handleDownload(url) {
      window.open(url, '_blank')
    },
    onVideoLoaded(e) {
      const video = e.target
      const vw = window.innerWidth
      const vh = window.innerHeight
      // 期望最大宽高
      const maxW = vw * 0.8
      const maxH = vh * 0.7
      let width = video.videoWidth
      let height = video.videoHeight
      // 缩放到最大宽高内
      const ratio = Math.min(maxW / width, maxH / height, 1)
      width = width * ratio
      height = height * ratio
      this.dialogWidth = width + 'px'
      this.dialogStyle = { minHeight: height + 'px' }
    },
    resetDialogSize() {
      this.dialogWidth = '60vw'
      this.dialogStyle = {}
      // 停止视频播放并释放资源
      const player = this.$refs.player
      if (player) {
        player.pause()
        player.removeAttribute('src')
        player.load()
      }
      this.currentVideoUrl = ''
    }
  }
}
</script>

<style scoped>
.app-container {
  padding: 20px;
}
.video-card {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.thumb-wrapper {
  width: 100%;
  height: 140px;
  background: #000;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  border-radius: 6px;
}
.thumb-video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  pointer-events: none;
}
.video-info {
  margin: 10px 0 0 0;
  width: 100%;
  text-align: left;
}
.video-title {
  font-weight: bold;
  font-size: 16px;
  margin-bottom: 4px;
}
.video-date {
  color: #888;
  font-size: 13px;
}
.video-actions {
  margin-top: 10px;
  width: 100%;
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
.responsive-video {
  display: block;
  width: 100%;
  height: 100%;
  background: #000;
  margin: 0 auto;
  border-radius: 6px;
}
</style>
