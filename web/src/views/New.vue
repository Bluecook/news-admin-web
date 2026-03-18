<!---->
<template>
    <el-row>
        <el-col :span="17" :offset="1">
            <h2>{{ currentNews.title }}</h2>
            <div class="time">{{ formatTime.getTime(currentNews.editTime) }}</div>
            <el-divider border-style="dashed" />
            <div v-html="currentNews.content"></div>
            
            <!-- 评论区 -->
            <el-divider border-style="dashed" />
            <div class="comment-section">
                <h3>评论区</h3>
                
                <!-- 评论表单 -->
                <el-card class="comment-form">
                    <el-form :model="commentForm" @submit.prevent="submitComment">
                        <el-form-item label="昵称">
                            <el-input v-model="commentForm.name" placeholder="请输入您的昵称" required></el-input>
                        </el-form-item>
                        <el-form-item label="评论内容">
                            <el-input type="textarea" v-model="commentForm.content" placeholder="请输入您的评论" rows="3" required></el-input>
                        </el-form-item>
                        <el-form-item>
                            <el-button type="primary" native-type="submit">提交评论</el-button>
                        </el-form-item>
                    </el-form>
                </el-card>
                
                <!-- 评论列表 -->
                <div class="comment-list">
                    <h4>评论列表</h4>
                    <el-empty v-if="comments.length === 0" description="暂无评论" />
                    <el-card v-for="comment in comments" :key="comment._id" class="comment-item">
                        <div class="comment-header">
                            <span class="comment-author">{{ comment.name }}</span>
                            <span class="comment-time">{{ formatTime.getTime(comment.createTime) }}</span>
                        </div>
                        <div class="comment-content">{{ comment.content }}</div>
                    </el-card>
                </div>
            </div>
        </el-col>
        <el-col :span="4" :push="1">
            <el-card class="box-card">
                <template #header>
                    <div class="card-header">
                        <span>最近新闻</span>
                    </div>
                </template>
                <div v-for="item in topNews" :key="item._id" class="text item" style="padding: 5px;"
                    @click="handleChange(item._id)">
                    <span>{{ item.title }}</span>
                    <div class="bottom">
                        <time class="time">{{ formatTime.getTime(item.editTime) }}</time>
                    </div>
                </div>
            </el-card>
        </el-col>
    </el-row>
</template>

<script setup>
import { reactive, ref, toRefs, watchEffect, onMounted, onBeforeUnmount } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import axios from 'axios'
import formatTime from '../util/formatTime'
import { round } from 'lodash';

const route = useRoute()
const router = useRouter()
const currentNews = ref({})
const topNews = ref([])
const comments = ref([])
const commentForm = reactive({
    name: '',
    content: ''
})

const stop = watchEffect(async () => {
    // 函数体
    if (!route.params.id) return
    const res = await axios.get(`/webapi/news/list/${route.params.id}`)
    const resulet = await axios.get(`/webapi/news/toplist?limit=4`)
    // console.log(res.data.data);
    if (res.data.data.length === 0) return router.push('/home')
    currentNews.value = res.data.data[0]
    topNews.value = resulet.data.data
    // 获取评论列表
    await fetchComments()
})
onBeforeUnmount(() => {
    // 函数体
    stop()
})

const handleChange = (id) => {
    // 函数体
    router.push(`/new/${id}`)
}

// 获取评论列表
const fetchComments = async () => {
    if (!route.params.id) return
    try {
        const res = await axios.get(`/webapi/news/commentList`, {
            params: { newsId: route.params.id }
        })
        comments.value = res.data.data || []
    } catch (error) {
        console.error('获取评论失败:', error)
    }
}

// 提交评论
const submitComment = async () => {
    if (!route.params.id) return
    try {
        const res = await axios.post(`/webapi/news/commentSubmit`, {
            newsId: route.params.id,
            name: commentForm.name,
            content: commentForm.content
        })
        if (res.data.success) {
            // 提交成功后清空表单并重新获取评论
            commentForm.name = ''
            commentForm.content = ''
            await fetchComments()
        }
    } catch (error) {
        console.error('提交评论失败:', error)
    }
}
</script>

<style lang='scss' scoped>
.el-row {
    margin-top: 20px;
}

.comment-section {
    margin-top: 30px;
}

.comment-form {
    margin-bottom: 30px;
}

.comment-list {
    margin-top: 20px;
}

.comment-item {
    margin-bottom: 15px;
}

.comment-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 10px;
}

.comment-author {
    font-weight: bold;
}

.comment-time {
    font-size: 12px;
    color: #999;
}

.comment-content {
    line-height: 1.5;
}
</style>