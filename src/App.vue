<template>
  <incomingCallBanner />
</template>

<script lang="ts">
import { onLaunch, onShow, onHide } from "@dcloudio/uni-app";
import { StorageUtil } from '@/utils/storage/storageUtil';
import WsManager from '@/ws-manager/ws'
import { useInitStore } from '@/pinia/init/init'
import { useThemeStore } from '@/pinia/theme/theme'
import Logger from '@/utils/logger/logger'
import incomingCallBanner from '@/component/call/incomingCallBanner.vue'

export default {
  components: { incomingCallBanner },
	setup() {
		const logger = new Logger('应用启动');		
		onLaunch( async () => {
			console.log("App Launch");
			
			// 初始化主题
			const themeStore = useThemeStore();
			themeStore.initTheme();
			
			const initStore = useInitStore();
			
			// 无论是否有token，都先测试认证接口是否可用
			
			if (!StorageUtil.getString('token')) {				
				uni.reLaunch({
					url: '/pages/auth/login/login'
				});
				return
			} else {
				await initStore.getAuthentication();

			}
			
			// 有token，初始化应用
			await initStore.initApp()
		});


		onHide(() => {

		});

		return {
		};
	}
};
</script>


<style>

page {
	height: 100vh;
}

#app {
	color: #333;
}

/* 这个高度我们得手动去掉，否则纵向滚动做不了，它会撑开盒子高度导致两个滚动条 */
:deep(.uni-app--showtabbar uni-page-wrapper::after) {
	display: none !important;
	height: 0 !important;
}

/* 隐藏滚动条 */
::-webkit-scrollbar {
	display: none;
	width: 0 !important;
	height: 0 !important;
	-webkit-appearance: none;
	background: transparent;
	color: transparent;
}
</style>