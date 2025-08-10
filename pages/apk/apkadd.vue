<template>
	<view class="apkadd">
		<custom-head-top>
			<template #left>
				新增软件
			</template>
		</custom-head-top>
		
		<view class="main">
			<view class="grid">
				<view class="itembox pic" v-for="item in 7">
					<view class="left">左图</view>
					<view class="right">右字</view>
				</view>
			</view>
			
			<view class="classify add">
				<view class="icon">+</view>
				<view class="text">点击选择图片</view>
			</view>
			
		</view>
	</view>
</template>

<script setup>
	
</script>

<style lang="scss" scoped>
.main{
	padding: 20rpx;
	.grid{
		display: grid;
		grid-template-columns: repeat(auto-fill,minmax(400px, 1fr));
		gap: 20px;
		.itembox{
			background: #f8f8f8;
			width: 100%;
			min-height: 300px;
			border: 1px solid pink;
			display: flex;
			align-items: start;
			padding: 20px;
			.left{
				width: 300px;
				border: 1px solid red;
			}
			.right{
				flex: 1;
				border: 1px solid red;
				margin-left: 20px;
			}
		}
	}
}
</style>