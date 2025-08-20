<template>
	<view apk="apkify">
		<custom-head-top>
			<template #left>
				软件管理
			</template>
			
			<template #right>
				<button type="primary" size="mini" @click="handleAdd">
					<uni-icons type="plusempty" size="14" color="#fff"></uni-icons>
					新增软件
				</button>
				<button type="warn" size="mini" @click="batchRemove" :disabled="!ids.length">
					<uni-icons type="trash" size="14" :color="ids.length?'#fff':'rgba(255,255,255,0.5)'"></uni-icons>
					批量删除
				</button>
			</template>
		</custom-head-top>
		
		<view apk="main">
					<uni-table ref="tableRef" border stripe emptyText="暂无更多数据" type="selection" 
								@selection-change="selectionChange">
				<!-- 表头行 -->
				<uni-tr>
					<uni-th align="left" width="300">缩略图</uni-th>
					<uni-th align="left">软件名称</uni-th>
					<uni-th align="left" width="60">排序</uni-th>
					<uni-th align="left" width="100">是否推荐</uni-th>
					<uni-th align="left" width="80">是否启用</uni-th>
					<uni-th align="right" width="200">操作</uni-th>
				</uni-tr>
				<!-- 表格数据行 -->
				<uni-tr v-for="item in apkData" :key="item._id">
					<uni-td>
						<image apk="thumb" :src="item.picurl" mode="aspectFill"></image>
					</uni-td>
					<uni-td>
						{{item.name}}
					</uni-td>
					<uni-td>
						{{item.sort}}
					</uni-td>
					<uni-td>
						<uni-tag v-if="item.select" text="推荐" :inverted="true" type="error" />
						<uni-tag v-else text="普通" inverted />
					</uni-td>
					<uni-td>
						<switch :checked="item.enable" color="#FFCC33" style="transform:scale(0.6);transform-origin: left center;"/>
					</uni-td>
					<uni-td>
						<view apk="operate-btn-group">
							<button size="mini" type="primary" plain @click="update(item._id)">修改</button>
							<button size="mini" type="warn" plain @click="remove(item._id)">删除</button>
						</view>
					</uni-td>
				</uni-tr>
			
			</uni-table>

		</view>
	</view>
	
	<apkifyPopup ref="apkPopRef" :item="item" :type="type" @success="getapkify()"></apkifyPopup>
</template>

<script setup>
import { ref } from 'vue';
import apkifyPopup from '../children/apklistPopup.vue';
import { showModal,showToast } from '../../utils/common';
const apkifyCloudObj = uniCloud.importObject("admin-apkify",{customUI:true});
const apkPopRef = ref(null);
const apkData = ref([]);
const tableRef = ref(null);
const ids = ref([]);
const item = ref(null);
const type = ref("add");
const handleAdd = ()=>{
	type.value = 'add';
	apkPopRef.value.open();
}

const getapkify = async()=>{
	let {errCode,errMsg,data} = await apkifyCloudObj.list();
	if(errCode!==0) return showToast({title:errMsg});
	apkData.value = data
	console.log(data);
}


//选择器
const selectionChange =(e)=>{
	ids.value = e.detail.index.map(index=>apkData.value[index]._id);
	console.log(ids.value);
}

//批量删除
const batchRemove = async()=>{
	await remove(ids.value);
	
}

//删除一条记录
const remove = async(id)=>{	
	let arrs = Array.isArray(id) ? [...id] : [id];	
	try{
		let feedback = await showModal({content:"是否确实删除？"});
		if(feedback!='confirm') return;
		let {errCode,errMsg} = await apkifyCloudObj.remove(arrs);
		if(errCode!==0) showToast({title:errMsg});
		showToast({title:"删除成功"});
		tableRef.value.clearSelection();
		ids.value = [];
		getapkify();
	}catch(err){
		console.log(err);
	}	
}


//修改一条记录
const update = async(id)=>{
	try{
		let {data,errCode,errMsg} = await apkifyCloudObj.item(id);
		if(errCode!==0) return showModal({content:errMsg,showCancel:false});
		item.value = data;
		type.value = 'update';
		apkPopRef.value.open();
		console.log(data);
	}catch(err){
		console.log(err);
		
	}
	
}


//修改启用状态
const enableChange = async(e,id)=>{	
	try{
		uni.showLoading({mask:true});
		let {errCode,errMsg} = await apkifyCloudObj.update({_id:id,enable:e.detail.value});
		if(errCode!=0) return showToast({title:errMsg});
		getapkify();
	}catch(err){
		console.log(err);
		showToast({title:err.errMsg})
	}finally{
		uni.hideLoading();
	}	
}

getapkify();
	
</script>

<style lang="scss" scoped>
.main{
	padding: 20px;
	.thumb{
		width: 200px;
		height: 125px;
		image{
			width: 100%;
			height: 100%;
		}
	}
}


</style>

