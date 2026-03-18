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
            <h3>评论区</h3>
            
            <!-- 评论表单 -->
            <el-form :model="commentForm" label-width="80px" class="comment-form">
                <el-form-item label="昵称">
                    <el-input v-model="commentForm.name" placeholder="请输入昵称" />
                </el-form-item>
                <el-form-item label="评论内容">
                    <el-input v-model="commentForm.content" type="textarea" rows="3" placeholder="请输入评论内容" />
                </el-form-item>
                <el-form-item>
                    <el-button type="primary" @click="submitComment">提交评论</el-button>
                </el-form-item>
            </el-form>
            
            <!-- 评论列表 -->
            <div class="comment-list">
                <div v-for="comment in comments" :key="comment._id" class="comment-item">
                    <div class="comment-header">
                        <span class="comment-name">{{ comment.name }}</span>
                        <span class="comment-time">{{ formatTime.getTime(comment.createTime) }}</span>
                    </div>
                    <div class="comment-content">{{ comment.content }}</div>
                </div>
                <div v-if="comments.length === 0" class="no-comments">暂无评论，快来发表你的看法吧！</div>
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
const commentForm = ref({
    name: '',
    content: ''
})

const stop = watchEffect(async () => {
    // 函数体
    if (!route.params.id) return
    try {
        const res = await axios.get(`/webapi/news/list/${route.params.id}`)
        const resulet = await axios.get(`/webapi/news/toplist?limit=4`)
        // console.log(res.data.data);
        if (res.data.data.length === 0) return router.push('/home')
        currentNews.value = res.data.data[0]
        topNews.value = resulet.data.data
        
        // 尝试获取评论，但即使失败也不影响新闻内容显示
        try {
            const commentRes = await axios.get(`/webapi/news/commentList?newsId=${route.params.id}`)
            comments.value = commentRes.data.data || []
        } catch (commentError) {
            console.error('获取评论失败:', commentError)
            comments.value = []
        }
    } catch (error) {
        console.error('获取新闻数据失败:', error)
    }
})
onBeforeUnmount(() => {
    // 函数体
    stop()
})

const handleChange = (id) => {
    // 函数体
    router.push(`/new/${id}`)
}

const submitComment = async () => {
    if (!commentForm.value.name || !commentForm.value.content) {
        alert('请填写昵称和评论内容')
        return
    }
    
    try {
        const res = await axios.post('/webapi/news/commentSubmit', {
            newsId: route.params.id,
            name: commentForm.value.name,
            content: commentForm.value.content
        })
        
        if (res.data.success) {
            // 重新获取评论列表
            const commentRes = await axios.get(`/webapi/news/commentList?newsId=${route.params.id}`)
            comments.value = commentRes.data.data || []
            // 清空表单
            commentForm.value = {
                name: '',
                content: ''
            }
            alert('评论提交成功')
        } else {
            alert('评论提交失败，请重试')
        }
    } catch (error) {
        console.error('提交评论失败:', error)
        alert('评论提交失败，请重试')
    }
}
</script>

<style lang='scss' scoped>
.el-row {
    margin-top: 20px;
}

.comment-form {
    margin-bottom: 30px;
}

.comment-list {
    margin-top: 20px;
}

.comment-item {
    padding: 15px 0;
    border-bottom: 1px solid #eee;
}

.comment-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 10px;
}

.comment-name {
    font-weight: bold;
}

.comment-time {
    color: #999;
    font-size: 12px;
}

.comment-content {
    line-height: 1.5;
}

.no-comments {
    text-align: center;
    color: #999;
    padding: 30px 0;
}

@media screen and (max-width: 768px) {
    .el-col {
        flex: 100%;
        max-width: 100%;
    }
}
</style>