<template>
    <el-dialog :title="isEdit ? '编辑文章' : '新增文章'" v-model="dialogVisible" width="50%" @close="handleClose">

        <el-form :model="formData" ref="formRef" :rules="rules" label-width="120px">
            <el-form-item label="文章标题" prop="title">
                <el-input v-model="formData.title" placeholder="请输入文章标题" maxlength="200" show-word-limit="true"
                    clearable />
            </el-form-item>
            <el-form-item label="分类" prop="categoryId">
                <el-select v-model="formData.categoryId" placeholder="请选择分类">
                    <el-option v-for="item in props.categories" :key="item.value" :label="item.label"
                        :value="item.value" />
                </el-select>
            </el-form-item>
            <el-form-item label="文章摘要" prop="summary">
                <el-input v-model="formData.summary" placeholder="请输入文章摘要(可选)" maxlength="1000" show-word-limit="true"
                    type="textarea" :rows="4" />
            </el-form-item>
            <el-form-item label="标签" prop="tags">
                <el-select v-model="formData.tagArray" placeholder="请输入文章标签(逗号分隔)" multiple filterable allow-create
                    style="width: 100%;">
                    <el-option v-for="item in commonTags" :key="item" :label="item" :value="item" />
                </el-select>
            </el-form-item>
            <el-form-item label="封面图片">
                <div class="cover-upload">
                    <el-upload class="avatar-uploader" action="#" :before-upload="beforeUpload"
                        :http-request="handleUploadRequest" show-file-list="false" accept="image/*">
                        <div v-if="!imgUrl" class="cover-placeholder">
                            <p>点击上传封面</p>
                        </div>
                        <img v-else :src="imgUrl" alt="封面图片" class="cover-image">
                    </el-upload>
                    <div v-if="imgUrl" class="cover-remove">
                        <el-button type="danger" size="mini" @click="handleRemove">移除封面</el-button>
                    </div>
                </div>

            </el-form-item>
            <el-form-item label="文章内容" prop="content">
                <RichTextEditor v-model="formData.content" placeholder="请输入文章内容，支持富文本格式\n\n可以使用加粗、斜体、列表、标题等格式来丰富文章内容"
                    :maxCharCount="5000" :@change="handleContentChange" :@created="handleContentCreated"
                    min-height="400px" />
            </el-form-item>

        </el-form>
        <div v-if="btbPreview">
            <h3>内容预览</h3>
            <div v-html="formData.content"></div>
        </div>
        <template #footer>
            <el-button @click="btbPreview = !btbPreview">{{ btbPreview ? '隐藏预览' : '预览效果' }}</el-button>
            <el-button @click="handleClose">取消</el-button>
            <el-button @click="handleSubmit()" :loading="loading" type="primary">{{ isEdit ? '更新文章' : '创建文章'
                }}</el-button>
        </template>
    </el-dialog>
</template>
<script setup>
import { ref, computed, reactive, nextTick, watch } from 'vue'
import { ElMessage } from 'element-plus'
import { uploadFile, createArticle, updateArticle } from '../api/admin'
import { fileBaseUrl } from '../config/index.js'
import RichTextEditor from '../components/RichTextEditor.vue'


const props = defineProps({
    modelValue: {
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
const emit = defineEmits(['update:modelValue', 'success'])
const dialogVisible = computed({
    get: () => props.modelValue,
    set: (val) => emit('update:modelValue', val)
}
)
const isEdit = computed(() => props.article?.id)

//监听编辑数据
watch(() => props.article, (newVal) => {
    if (newVal && newVal.id) {
        nextTick(() => {
            Object.assign(formData, newVal)
            //使用现有ID
            businessId.value = newVal.id
            //封面Url
            imgUrl.value = newVal.coverImage ? fileBaseUrl + newVal.coverImage : ''
        })
    } else {
        //新增模式，重置表单
       
            formRef.value?.resetFields()
            businessId.value = ''
            imgUrl.value = ''
            formData.tagArray = []
        
    }
})
const handleClose = () => {
    //重置表单
    formRef.value.resetFields()
    //重置ID
    businessId.value = null
    //重置图片和数据
    handleRemove()
    //重置标签
    formData.tagArray = []
    emit('update:modelValue', false)
}

//表单数据
const formData = reactive({
    "title": "",
    "content": "",
    "coverImage": "",
    "categoryId": null,
    "summary": "",
    "tags": "",
    "id": "",
    "tagArray": []
})
const rules = reactive({
    title: [
        { required: true, message: '请输入文章标题', trigger: 'blur' },
        { max: 200, message: '文章标题最多200个字符', trigger: 'blur' }
    ],
    categoryId: [
        { required: true, message: '请选择分类', trigger: 'change' }
    ],
    summary: [
        { max: 1000, message: '文章摘要最多1000个字符', trigger: 'blur' }
    ],
    content: [
        { required: true, message: '请输入文章内容', trigger: 'blur' },
        { max: 5000, message: '文章内容最多5000个字符', trigger: 'blur' }
    ]
})

const commonTags = [
    '情绪管理', '焦虑', '抑郁', '压力', '睡眠',
    '冥想', '正念', '放松', '心理健康', '自我成长',
    '人际关系', '工作压力', '学习方法', '生活技巧'
]

//上传
const imgUrl = ref('')
const beforeUpload = (file) => {
    //针对上传的文件进行校验
    console.log(file)
    const isImage = file.type.startsWith('image/')
    const isLt5M = file.size / 1024 / 1024 < 5
    if (!isImage) {
        ElMessage.error('请上传图片文件')
        return false
    }
    if (!isLt5M) {
        ElMessage.error('图片大小不能超过5MB')
        return false
    }
    return true
}

const businessId = ref('')
const coverRemoved = ref(false)
const handleUploadRequest = async (uploadConfig) => {
    //有新图片上传，重置移除标志
    coverRemoved.value = false
    //UUID的生成
    businessId.value = crypto.randomUUID()
    const fileRes = await uploadFile(uploadConfig.file, {
        businessId: businessId.value
    })
    //console.log(fileRes);

    //拼接完整的图片地址
    imgUrl.value = fileRes.filePath ? fileBaseUrl + fileRes.filePath : ''
    formData.coverImage = fileRes.filePath
}

const handleRemove = () => {
    imgUrl.value = ''
    formData.coverImage = ''
    coverRemoved.value = true
}

//富文本
const handleContentChange = (data) => {
    formData.content = data.html
}
//富文本创建
const editorInstance = ref(null)
const handleContentCreated = (editor) => {
    editorInstance.value = editor
    //编辑
    if (formData.content && editor) {
        nextTick(() => {
            editor.setHtml(formData.content)
        })
    }
}

const btbPreview = ref(false)

//提交
const formRef = ref()
const loading = ref(false)
const handleSubmit = async () => {
    
        await formRef.value.validate()
        loading.value = true
        const submitData = {
            ...formData,
            tags: formData.tagArray.join(',')
        }
        delete submitData.tagArray
        
        if (!isEdit.value) {
            submitData.value = businessId.value
            createArticle(submitData).then(res=>{
                
                loading.value = false
                emit('success')
            })
            
        } else if (props.article?.id) {
             updateArticle(props.article.id, submitData).then(res=>{
                loading.value = false
                emit('success')
             })
        } 
        
       
    }

</script>

<style scoped lang="scss">
.cover-placeholder {
    width: 200px;
    height: 120px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: #8b949e;
    background: #f6f8fa;

}

.cover-image {
    width: 200px;
    height: 120px;
    display: block;
}
</style>