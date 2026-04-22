<template>
    <el-dialog
        :title="isEdit ? '编辑文章' : '新增文章'"
        v-model="dialogVisible"
        width="50%"
        @close="handleClose"
    >
        <el-form :model="formData" :rules="rules" ref="formRef" label-width="120px">
            <el-form-item label="文章标题" prop="title">
                <el-input v-model="formData.title" placeholder="请输入文章标题" maxlength="200" show-word-limit clearable />
            </el-form-item>
            <el-form-item label="所属分类" prop="categoryId">
                <el-select v-model="formData.categoryId" placeholder="请选择分类">
                    <el-option v-for="item in categories" :key="item.value" :label="item.label" :value="item.value" />
                </el-select>
            </el-form-item>
            <el-form-item label="文章摘要" prop="summary">
                <el-input type="textarea" v-model="formData.summary" placeholder="请输入文章摘要(可选)" maxlength="2000" show-word-limit :rows="4" />
            </el-form-item>
            <el-form-item label="标签" prop="tags">
                <el-select v-model="formData.tagArray" placeholder="请输入标签(可选)" multiple filterable allow-create width="100%" >
                    <el-option v-for="item in commonTags" :key="item" :label="item" :value="item" />
                </el-select>
            </el-form-item>
            <el-form-item label="封面图片">
                <div class="cover-upload">
                    <el-upload
                        class="avatar-uploader"
                        action="#"
                        :before-upload="beforeUpload"
                        :http-request="handleUploadRequest"
                        accept="image/*"
                        :show-file-list="false"
                    >
                        <div v-if="!imageUrl" class="cover-palceholder">
                            <p>点击上传封面图片</p>
                        </div>
                        <img v-else :src="imageUrl" alt="封面图片" class="cover-image" />
                    </el-upload>
                    <div v-if="imageUrl" class="cover-remove">
                        <el-button type="danger" size="mini" @click="removeCover">删除封面</el-button>
                    </div>
                </div>
            </el-form-item>
            <el-form-item label="文章内容" prop="content">
                <RichTextEditor 
                    v-model="formData.content" 
                    placeholder="请输入文章内容"
                    :maxCharCount="5000"
                    @change="handleContentChange"
                    @created="handleEditorCreated"
                    min-height="400px"
                    />
            </el-form-item>
        </el-form>
        <div v-if="btnPreview">
            <h3>内容预览</h3>
            <div v-html="formData.content"></div>
        </div>
        <template #footer>
            <el-button @click="btnPreview = !btnPreview">{{ btnPreview ? '隐藏效果' : '预览效果' }}</el-button>
            <el-button type="danger" @click="handleClose">取消</el-button>
            <el-button type="primary" @click="handleSubmit" :loading="loading">{{isEdit ? '更新文章' : '创建文章'}}</el-button>
        </template>
    </el-dialog>
</template>

<script setup>
import { ref,reactive,computed,nextTick,watch } from 'vue'
import { ElMessage } from 'element-plus'
import { uploadFile,createArticle,updateArticle } from '@/api/admin'
import { fileBaseUrl } from '@/config/index.js'
import RichTextEditor from '@/components/RichTextEditor.vue'

const props = defineProps({
    dialogVisible: {
        type: Boolean,
        default: false
    },
    categories: {
        type: Array,
        default: () => []
    },
    article: {
        type: Object,
        default: null
    }
})
// 定义事件
const emit = defineEmits(['update:dialogVisible','success'])
// 弹窗显示状态
const dialogVisible = computed({
    get: () => props.dialogVisible,
    set: (val) => emit('update:dialogVisible', val) 
})

// 是否编辑
const isEdit = computed(() => !!props.article?.id)

// 监听文章详情变化
watch(() => props.article, (newVal) => {
    if (newVal) {
        nextTick(() => {
            Object.assign(formData, newVal)
            //使用现有id
            businessId.value = newVal.id
            //封面URL
            imageUrl.value = fileBaseUrl + newVal.coverImag
        })
    }
})



// 弹窗关闭事件 回调
const handleClose = () => {
    //重置表单
    formRef.value.resetFields()
    //重置id
    businessId.value = null
    //重置标签
    formData.tagArray = []
    //重置封面图片和数据
    handleRemove()
    emit('update:dialogVisible', false)
}

// 文章详情表单数据
const formData = reactive({
    "title": "",
    "content": "",
    "coverImage": "",
    "categoryId": null,
    "summary": "",
    "tags": "",
    "id": ""
})

// 文章详情表单验证规则
const rules = reactive({
    title: [
        { required: true, message: '请输入文章标题', trigger: 'blur' }
        ,{ min: 2, max: 20, message: '文章标题长度必须在2到20个字符之间', trigger: 'blur' }
    ],
    categoryId: [
        { required: true, message: '请选择分类', trigger: 'change' }
    ],
    content: [
        { required: true, message: '请输入文章内容', trigger: 'change' }
        ,{ min: 2, max: 5000, message: '文章内容长度必须在2到5000个字符之间', trigger: 'change' }
    ],
})

const commonTags = [
  '情绪管理', '焦虑', '抑郁', '压力', '睡眠', 
  '冥想', '正念', '放松', '心理健康', '自我成长',
  '人际关系', '工作压力', '学习方法', '生活技巧'
]

//上传封面图片
const imageUrl = ref('')

const beforeUpload = (rawFile) => {
    //对上传文件进行校验
    const isImage = rawFile.type.startsWith('image/')
    const isLt2MB = rawFile.size / 1024 / 1024 < 2
    if (!isImage) {
        ElMessage.error('请上传图片文件')
        return false
    }
    if (!isLt2MB) {
        ElMessage.error('上传图片大小不能超过2MB')
        return false
    }
    return true
}

const businessId = ref(null)
// 上传封面图片请求
const handleUploadRequest = async ({ file }) => {
    //UUID生成
    businessId.value = crypto.randomUUID()

    const fileRes = await uploadFile(file, {
        businessId: businessId.value
    })
    //拼接完整的图片地址
    imageUrl.value = fileBaseUrl + fileRes.filePath
    formData.coverImage = fileRes.filePath
}
  // 删除封面图片
const handleRemove = () => {
    imageUrl.value = ''
    formData.coverImage = ''
}
//富文本
const handleContentChange = (data) => {
    formData.content = data.html
}

const editorInstance = ref()
//富文本创建事件
const handleEditorCreated = (editor) => {
    editorInstance.value = editor
    //编辑
    if (formData.content && editor) {
        nextTick(() => {
            editor.setHtml(formData.content)
        })
    }
}


const btnPreview = ref(false)

// 提交表单
const formRef = ref()
const loading = ref(false)
const handleSubmit = () => {
    formRef.value.validate((valid, fields) => {
        if(valid) {
            loading.value = true
        }
        console.log(formData, "formData")
        const submitData = {
            ...formData,
            tags: formData.tagArray.join(',')
        }
        delete submitData.tagArray

        if (!isEdit.value) {
            submitData.id = businessId.value
            createArticle(submitData).then(res => {
                loading.value = false
                emit('success')
            })
        } else {
            updateArticle(props.article.id, submitData).then(res => {
                loading.value = false
                emit('success')
            })
        }
        
    })
}
</script>

<style lang="scss" scoped>
.cover-upload {
    display: flex;
    align-items: center;
}
.cover-palceholder {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 200px;
    height: 120px;
    border-radius: 4px;
    color: #8b949e;
    background: #f6f8fa;
}
.cover-image {
    width: 200px;
    height: 120px;
    display: block;
}
</style>
