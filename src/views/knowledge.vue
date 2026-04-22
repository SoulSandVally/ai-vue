<template>
  <div class="knowledge">
    <page-head title="知识文章">
      <template #buttons>
        <el-button type="primary" @click="handleEdit({})">新增</el-button>
      </template>
    </page-head>
    <!-- 引入搜索框组件 -->
    <TableSearch :formItem="formItem" @search="handleSearch" />
    <el-table :data="tableData" style="width: 100%;margin-top: 25px;">
      <el-table-column prop="title" label="文章标题" width="250px" fixed="left">
        <template #default="scope">
          <div style="display:flex;align-items: center;">
            <el-icon><timer /></el-icon>
            <span>{{ scope.row.title }}</span>
          </div>
        </template>
      </el-table-column>
      <el-table-column label="分类" width="200px">
        <template #default="scope">
          <div style="display:flex;align-items: center;">
            <el-icon><timer /></el-icon>
            <span>{{ categoryMap[scope.row.categoryId] }}</span>
          </div>
        </template>
      </el-table-column>
      <el-table-column prop="authorName" label="作者" width="100px" />
      <el-table-column prop="readCount" label="阅读量" width="200px" />
      <el-table-column prop="updatedAt" label="创建时间" width="200px" />
      <el-table-column label="操作" width="240px" fixed="right">
        <template #default="scope">
          <el-button @click="handleEdit(scope.row)" type="primary">编辑</el-button>
          <el-button @click="handlePublish(scope.row)" v-if="scope.row.status === 0 || scope.row.status === 2" type="success">发布</el-button>
          <el-button @click="handleUnpublish(scope.row)" v-if="scope.row.status === 1" type="warning">下线</el-button>
          <el-button @click="handleDelete(scope.row)" type="danger">删除</el-button>
        </template>
      </el-table-column>
    </el-table>
    <!-- 分页 -->
    <el-pagination 
    style="margin-top: 25px;"
    layout="prev, pager, next" 
    :page-size="pagination.size"
    :total="pagination.total"
    @change="handleChange" 
    />
    <!-- 引入文章新增弹窗组件 -->
    <ArticleDialog v-model:dialogVisible="dialogVisible" :categories="categories" :article="currentArticle" @success="handleSuccess"/>
  </div>
</template>

<script setup>
import { onMounted, ref, reactive } from 'vue'
import PageHead from '@/components/PageHead.vue'
import TableSearch from '@/components/TableSearch.vue'
import { categoryTree, articlePage, getArticleDetail, changeArticleStatus, deleteArticle } from '@/api/admin'
import ArticleDialog from '@/components/ArticleDialog.vue'
import { ElMessageBox, ElMessage } from 'element-plus'

// 搜索框配置
const formItem = [
  { comp: 'input', prop: 'title', label: '文章标题', placeholder: '请输入文章标题' },
  { comp: 'select', prop: 'categoryId', label: '分类', placeholder: '请选择分类' },
  {
    comp: 'select', prop: 'status', label: '状态', placeholder: '请选择状态', options: [{
      label: '全部', value: ''
    }, {
        label: '已发布', value: 1
    }, {
        label: '草稿', value: 0
    }]},
]

// 分页配置
const pagination = reactive({
  currentPage: 1,
  size: 10,
  total: 0
})

// 搜索事件 回调
const handleSearch =async (formData) => {
  const params = {
    ...pagination,
    ...formData
  }
  const { records, total } = await articlePage(params)
  tableData.value = records
  pagination.total = total
}

// 分页事件 回调
const handleChange = (val) => {
  pagination.currentPage = val
  handleSearch({})
}

// 分类映射
const categoryMap = reactive({})
// 分类列表
const categories = ref([])

// 列表数据
const tableData = ref([])

//新增和编辑
const dialogVisible = ref(false)
const currentArticle = ref(null)
const handleSuccess = () => {
  dialogVisible.value = false
  // 刷新列表
  handleSearch()
}

// 编辑
const handleEdit = (row) => {
  if (!row.id) { 
    //新增
    currentArticle.value = null
    dialogVisible.value = true
  } else {
    //编辑
    getArticleDetail(row.id).then(res => {
      console.log(res, "res")
      currentArticle.value = res
      dialogVisible.value = true
    })
  }
}

// 发布
const handlePublish = (row) => {
  // 发布文章
  ElMessageBox.confirm(`确认发布文章${row.title}吗？`, '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'info'
  }).then(() => {
    changeArticleStatus(row.id, { status: 1 }).then(res => {
      ElMessage.success('发布成功')
      handleSearch()
    })
  })
}
// 下线
const handleUnpublish = (row) => {
  // 下线文章
  ElMessageBox.confirm(`确认下线文章${row.title}吗？`, '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    changeArticleStatus(row.id, { status: 0 }).then(res => {
      ElMessage.success('下线成功')
      handleSearch()
    })
  })
}
  
// 删除
const handleDelete = (row) => {
  // 删除文章
  ElMessageBox.confirm(`确认删除文章${row.title}吗？`, '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'danger'
  }).then(() => {
    deleteArticle(row.id).then(res => {
      ElMessage.success('删除成功')
      handleSearch()
    })
  })
}



// 初始化
onMounted(async () => {
  const data = await categoryTree()
  categories.value = data.map(item => {
    categoryMap[item.id] = item.categoryName
    return {
      label: item.categoryName,
      value: item.id
    }
  })
  formItem[1].options = categories.value

  //获取列表
  handleSearch({})
})

</script>