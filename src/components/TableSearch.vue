<template>
    <!-- 搜索表单 -->
    <el-form ref="ruleFormRef" :model="formData">
        <!-- 搜索框容器 -->
        <el-row :gutter="24">
            <!-- 循环渲染搜索框 -->
            <template v-for="item in formItemAttrs" :key="item.prop">
                <el-col v-bind="item.col">
                    <el-form-item :label="item.label" :prop="item.prop">
                    <!-- 渲染输入框或下拉选择框 -->
                    <component v-model="formData[item.prop]" :is="isComp(item.comp)" :placeholder="item.placeholder">
                        <template v-if="item.comp ==='select'">
                            <!-- 下拉选择框默认选项 -->
                            <el-option label="全部" value=""></el-option>
                            <!-- 循环渲染下拉选项 -->
                            <el-option 
                                v-for="opt in item.options" :key="opt.value" 
                                :label="opt.label" 
                                :value="opt.value"></el-option>
                        </template>
                    </component>
                </el-form-item>
                </el-col>
            </template>
        </el-row>
        <el-row>
            <!-- 查询按钮 -->
            <el-button type="primary" @click="handleSearch">查询</el-button>
            <!-- 重置按钮 -->
            <el-button @click="handleReset(ruleFormRef)">重置</el-button>
        </el-row>
    </el-form>
</template>
<script setup>
// 引入响应式数据 用于存储搜索表单数据
import { ref, reactive, computed } from 'vue'

// 定义响应式数据 用于存储搜索表单数据
const formData = reactive({})

// 定义表单引用 用于调用表单方法
const ruleFormRef = ref()

// 定义组件属性 接收父组件传递的搜索框配置
const props = defineProps({
    formItem: {
        type: Array,
        default: () => []
    }
})
// 定义组件事件 用于触发查询事件
const emit = defineEmits(['search'])

// 定义计算属性 用于获取搜索框配置
// 处理搜索框配置 为每个搜索框添加默认列宽 响应式布局
const formItemAttrs = computed(() => {
    const { formItem } = props
    formItem.forEach(item => {
        item.col = { xs: 24, sm: 12, md: 8, lg: 6, xl: 4 }
    })
    return formItem
})

// 组件映射
const isComp = (comp) => {
    return {
        // 输入框
        input: 'el-input',
        // 下拉选择框
        select: 'el-select'
    }[comp]
}

// 定义查询事件 回调
const handleSearch = () => {
    //console.log(formData)
    emit('search', formData)
}

// 定义重置事件 回调
const handleReset = (formEl) => {
    // 重置表单数据
    if (formEl) {
        formEl.resetFields()
        emit('search', formData)
    }
}
</script>