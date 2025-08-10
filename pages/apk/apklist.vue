<template>
	<view class="piclist">
		<custom-head-top>
			<template #left>
				软件列表
			</template>
			
			<template #right>				
				<uni-data-select style="width: 200px;" ref="selectRef" @change="classifyChange" collection="xxm-bizhi-classify"
				field="_id as value, name as text,sort"
				:where="`enable == true`"
				orderby="sort asc"
				v-model="selectValue"
				></uni-data-select>
				
				<button type="primary" size="mini" @click="handleAdd">
					<uni-icons type="plusempty" size="14" color="#fff"></uni-icons>
					新增软件
				</button>
				
			</template>
		</custom-head-top>
		
		<view class="main">
			<uni-table class="table"  ref="tableRef" border stripe emptyText="暂无更多数据" >
				<uni-tr>
					<uni-th align="left" >缩略图</uni-th>
					<uni-th align="left" >分类</uni-th>					
					<uni-th align="left" sortable @sortChange="scoreSortChange">评分</uni-th>
					<uni-th align="left" >评分数</uni-th>
					<uni-th align="left" >下载数</uni-th>
					<uni-th align="left" sortable @sortChange="viewSortChange">阅读数</uni-th>
					<uni-th align="left" >是否可见</uni-th>
					<uni-th align="left" >发布人</uni-th>
					<uni-th align="left" >发布时间</uni-th>					
					<uni-th align="right" width="200">操作</uni-th>
				</uni-tr>
				
				<uni-tr v-for="item in picList" :key="item._id">
					<uni-td class="thumb">
						<image @click="previewImg(item.picurl)" :src="getSmallImg(item.picurl)" mode="aspectFill"></image>
					</uni-td>
					<uni-td>{{item.classname[0]}}</uni-td>
					<uni-td class="score">
						<uni-rate class="uni-rate" :disabled="true" disabledColor="#F7E7CE" size="16" :value="item.score" />
						<text class="text">{{item.score}}</text>
					</uni-td>
					<uni-td>{{item.score_count || 0 }} </uni-td>
					<uni-td>{{item.download_count || 0 }}</uni-td>
					<uni-td>{{item.view_count}}</uni-td>
					<uni-td>
						<switch  :disabled="!hasPermission('UPDATE_PERMISSION',item.user_id)" :checked="item.checked" class="switchStyle" @change="checkedChange($event,item._id)"/>
					</uni-td>
					<uni-td>
						{{item.nickname[0]}}
					</uni-td>
					<uni-td>
						{{dayjs(item.createTime).format("YYYY/MM/DD HH:mm:ss")}}
					</uni-td>
					<uni-td>
						<view class="operate-btn-group">
							<button :disabled="!hasPermission('UPDATE_PERMISSION',item.user_id)" size="mini" type="primary" plain 
							@click="update(item._id)">修改</button>
							<button :disabled="!hasPermission('DELETE_PERMISSION',item.user_id)" size="mini" type="warn" plain 
							@click="remove(item._id)">删除</button>
						</view>
					</uni-td>
				</uni-tr>
			</uni-table>
		</view>
		
		
		<view class="paging">
			<uni-pagination :current="params.current" :total="params.total" 
			:page-size="params.size"  :show-icon="true" @change="pageChange" />
		</view>
		
		
		<PiclistPopup ref="picPopRef" v-model:item="picItem" @success="getData()"></PiclistPopup>
	</view>
</template>
<script setup>
import { routerTo } from '../../utils/common';
	
const handleAdd = ()=>{	
	routerTo("/pages/apk/apkadd");
}
	
</script>

<style lang="scss" scoped>
.main{
	padding:20px;
	.table{
		.thumb{			
			image{
				width: 45px;
				height: 100px;
			}			
		}
		.score{
			.uni-rate{ display: inline-block;}			
			.text{padding-left:5px;}
		}
	}
	
}
</style>
