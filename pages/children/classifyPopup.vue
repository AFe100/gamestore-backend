<template>
	<uni-popup ref="classifyPopup" type="center" :is-mask-click="false">
		<view class="classifyPopup">
				<uni-forms ref="formRef" :modelValue="formData" :rules="rules" label-align="right" :label-width="100">
					<uni-forms-item label="名称" name="name" required>
						<uni-easyinput type="text" v-model="formData.name" placeholder="请输入分类名称" />
					</uni-forms-item>
					<uni-forms-item label="排序" name="sort">
						<uni-easyinput type="number" v-model.number="formData.sort" placeholder="请输入排序" />
					</uni-forms-item>
					<uni-forms-item label="缩略图">
						<view class="picGroup">							
							<view class="box add" v-if="!formData.tempurl" @click="selectPicurl">
								<uni-icons type="plusempty" size="22" color="#999"></uni-icons>
							</view>
							<view class="box pic" v-else>
								<image :src="formData.tempurl" mode="aspectFit"></image>
								<view class="mask">
									<view class="icon">
										<uni-icons type="compose" size="20" color="#fff"></uni-icons>
									</view>
									<view class="icon" @click="delImg">
										<uni-icons type="trash" size="20" color="#fff"></uni-icons>
									</view>
								</view>
							</view>
							
						</view>
					</uni-forms-item>
					<uni-forms-item label="是否推荐" name="select">
						<switch v-model="formData.select" :checked="formData.select" style="transform:scale(0.6);transform-origin: left center;" @change="selectChange"/>
					</uni-forms-item>
					<uni-forms-item label="是否启用" name="enable">
						<switch v-model="formData.enable" :checked="formData.enable" style="transform:scale(0.6);transform-origin: left center;" @change="enableChange"/>
					</uni-forms-item>
					<uni-forms-item>
						<view class="group">
							<button size="mini" type="primary" @click="submit">{{typename}}</button>
							<button size="mini" type="default" @click="close">取消</button>
						</view>
						
					</uni-forms-item>
				</uni-forms>
		</view>
		</uni-popup>
</template>

<script setup>
	import { computed, ref, watch }  from 'vue';
	import {cloudToHttps} from "@/utils/tools.js"
	import dayjs from 'dayjs'
	import { showToast } from '../../utils/common';
	const emits = defineEmits(["sucess"])
	const props = defineProps(["item","type","maxSort"]);
	const classifyCloudObj = uniCloud.importObject("admin-classify",{customUI:true});
	const classifyPopup = ref(null);
	const formRef = ref(null);
	const typename = computed(()=>props.type=='add'?'新增':'修改')
	const formData = ref({
		name:"",
		sort:0,
		select:false,
		enable:false,
		picurl:"",
		tempurl:""
	})
	
	watch (()=>props.item,(nv)=>{
		formData.value = {
			...nv,
			tempurl:nv.picurl
		}
	})
	
	const rules = ref({
		name:{
			rules:[
				{
					required: true,
					errorMessage: '请填写分类名称',
				},
				{
					minLength: 2,
					maxLength: 8,
					errorMessage: '{label}长度在{minLength}到{maxLength}个字符'
				}
			],
			label: "分类名称",
		}
	})
	
	const submit = async()=>{
		try{
			uni.showLoading({mask:true});
			await formRef.value.validate();
			if(formData.value.tempurl && formData.value.tempurl != formData.value.picurl){
				let file =await uploadFile();
				formData.value.picurl = cloudToHttps(file.fileID);
			}
			let {tempurl,...params} = formData.value;		
			
			let {errCode,errMsg} = 
			props.type=='add' ? 
			await classifyCloudObj.add(params) : 
			await classifyCloudObj.update(params)
			
			
			if(errCode!==0) return showToast({title:errMsg});
			showToast({title:typename.value+"成功"});
			close();
			init();
			emits("success",{msg:typename.value+"成功~~"})
		}catch(err){
			console.log(err);
			showToast({title:err});
		}finally{
			uni.hideLoading()
		}
		
	}
	
	//上传图片到云储存
	const uploadFile = async()=>{
		return await uniCloud.uploadFile({
			filePath:formData.value.tempurl,
			cloudPath:"classify/"+dayjs().format("YYYYMMDD")+"/"+Date.now()+".jpg"
		})
	}
	
	const selectPicurl =()=>{
		uni.chooseImage({
			count: 1,
			success:res=>{
				formData.value.tempurl = res.tempFilePaths[0]
			}
		})
	}
	
	const delImg =()=>{
		formData.value.tempurl = ''
	}
	
	const selectChange = (e)=>{	
		formData.value.select = e.detail.value
	}
	
	//启用切换
	const enableChange = (e)=>{	
		formData.value.enable = e.detail.value
	}
	
	const open = ()=>{
		classifyPopup.value.open()
	}
	
	const close = ()=>{
		classifyPopup.value.close();
	}
	
	const init = ()=>{
		formData.value = {
			name:"",
			sort:0,
			select:false,
			enable:false,
			picurl:"",
			tempurl:""
		}
	}
	
	defineExpose({
		open,
		close
	})
</script>

<style lang="scss" scoped>
.classifyPopup{
	background-color: #fff;
	width: 600px;
	min-height: 200px;
	padding: 50px 50px 50px 0;
	.group{
		display: flex;
		justify-content: start;
		gap: 20px;
		button{
			width: 130px;
			margin: 0;
		}
	}
	
	.picGroup{
		.box{
			width: 200px;
			height: 125px;
			border: 1px solid #e4e4e4;
		}
		.add{
			display: flex;
			justify-content: center;
			align-items: center;
			cursor: pointer;
		}
		.pic{
			position: relative;
			image{
				width: 100%;
				height: 100%;
			}
			.mask{
				position: absolute;
				bottom: 0;
				left: 0;
				width: 100%;
				height: 30px;
				background: rgba(0,0,0,0.4);
				display: flex;
				justify-content: center;
				align-items: center;
				.icon{
					flex: 1;
					height: 100%;
					display: flex;
					justify-content: center;
					align-items: center;
				}
			}
		}
		
	}
}
</style>
