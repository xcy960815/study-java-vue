<template>
  <div class="page-shell">
    <header class="page-header">
      <div>
        <h1 class="page-header__title">数据字典</h1>
        <p class="page-header__desc">维护业务枚举类型与各字典项取值</p>
      </div>
    </header>

    <div v-show="showSearch" class="filter-bar">
      <el-form
        class="search-form"
        :model="dataDictionaryQueryParams"
        ref="dataDictionaryQueryFormRef"
        inline
      >
        <el-form-item label="字典类型" prop="dictType">
          <el-input
            v-model="dataDictionaryQueryParams.dictType"
            placeholder="请输入字典类型"
            clearable
          />
        </el-form-item>
        <el-form-item label="字典名称" prop="dictName">
          <el-input
            v-model="dataDictionaryQueryParams.dictName"
            placeholder="请输入字典名称"
            clearable
          />
        </el-form-item>
        <el-form-item label="状态" prop="status">
          <el-select
            v-model="dataDictionaryQueryParams.status"
            placeholder="请选择状态"
            style="width: 200px"
            clearable
          >
            <el-option label="启用" :value="1" />
            <el-option label="禁用" :value="0" />
          </el-select>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="handleQuery">搜索</el-button>
          <el-button @click="resetQuery">重置</el-button>
        </el-form-item>
      </el-form>
    </div>

    <div class="table-card">
      <Handle-ToolBar v-model:showSearch="showSearch" @queryTableData="handleGetDataDictionaryList">
        <el-button v-hasPermi="['system:data-dict:add']" type="primary" @click="handleAddDictionary">
          新增字典
        </el-button>
      </Handle-ToolBar>
      <el-table
        v-loading="dataDictionaryListInfo.loading"
        :data="dataDictionaryListInfo.tableData"
      >
        <el-table-column align="center" type="index" label="序号" width="55" />
        <el-table-column align="center" prop="dictType" label="字典类型" width="150" />
        <el-table-column align="center" prop="dictCode" label="字典编码" width="150" />
        <el-table-column align="center" prop="dictName" label="字典名称" width="150" />
        <el-table-column align="center" prop="dictValue" label="字典值" width="100" />
        <el-table-column align="center" prop="sortOrder" label="排序号" width="80" />
        <el-table-column align="center" prop="status" label="状态" width="80">
          <template #default="scope">
            <el-tag :type="scope.row.status === 1 ? 'success' : 'danger'">
              {{ scope.row.status === 1 ? '启用' : '禁用' }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column align="center" prop="createdTime" label="创建时间" width="280" />
        <el-table-column
          v-if="showActionColumn"
          align="center"
          label="操作"
          width="180"
          fixed="right"
        >
          <template #default="scope">
            <el-button
              v-hasPermi="['system:data-dict:edit']"
              type="primary"
              link
              @click="handleUpdateDictionary(scope.row)"
            >
              修改
            </el-button>
            <el-button
              v-hasPermi="['system:data-dict:remove']"
              type="danger"
              link
              @click="handleDeleteDictionary(scope.row)"
            >
              删除
            </el-button>
          </template>
        </el-table-column>
      </el-table>

      <el-pagination
        v-model:current-page="dataDictionaryQueryParams.pageNum"
        v-model:page-size="dataDictionaryQueryParams.pageSize"
        :page-sizes="[10, 20, 30, 40]"
        layout="total, sizes, prev, pager, next, jumper"
        :total="dataDictionaryListInfo.total"
        @size-change="handleSizeChange"
        @current-change="handleCurrentChange"
      />
    </div>

    <el-dialog
      :title="dataDictionaryDialogTitle"
      v-model="dataDictionaryDialogVisible"
      width="500px"
      append-to-body
    >
      <el-form
        ref="dataDictionaryFormRef"
        :model="dataDictionaryFormData"
        :rules="dataDictionaryFormRules"
        label-width="100px"
      >
        <el-form-item label="字典类型" prop="dictType">
          <el-input v-model="dataDictionaryFormData.dictType" placeholder="请输入字典类型" />
        </el-form-item>
        <el-form-item label="字典编码" prop="dictCode">
          <el-input v-model="dataDictionaryFormData.dictCode" placeholder="请输入字典编码" />
        </el-form-item>
        <el-form-item label="字典名称" prop="dictName">
          <el-input v-model="dataDictionaryFormData.dictName" placeholder="请输入字典名称" />
        </el-form-item>
        <el-form-item label="字典值" prop="dictValue">
          <el-input v-model="dataDictionaryFormData.dictValue" placeholder="请输入字典值" />
        </el-form-item>
        <el-form-item label="排序号" prop="sortOrder">
          <el-input-number v-model="dataDictionaryFormData.sortOrder" :min="0" :max="999" />
        </el-form-item>
        <el-form-item label="状态" prop="status">
          <el-radio-group v-model="dataDictionaryFormData.status">
            <el-radio :label="1">启用</el-radio>
            <el-radio :label="0">禁用</el-radio>
          </el-radio-group>
        </el-form-item>
        <el-form-item label="备注" prop="remark">
          <el-input
            v-model="dataDictionaryFormData.remark"
            type="textarea"
            placeholder="请输入备注"
          />
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="dataDictionaryDialogVisible = false">取消</el-button>
          <el-button type="primary" @click="handleConfirm">确认</el-button>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, reactive, onMounted, nextTick } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import type { FormInstance, FormRules } from 'element-plus'
import {
  getDataDictList,
  insertDataDict,
  updateDataDict,
  deleteDataDict,
} from '@/apis/system/dataDict'
import HandleToolBar from '@/components/handle-toolbar/index.vue'
import { usePermission } from '@/composables/usePermission'

const { hasAnyPermi } = usePermission()
const showActionColumn = computed(() =>
  hasAnyPermi(['system:data-dict:edit', 'system:data-dict:remove'])
)

interface DataDictionaryListInfo {
  tableData: DataDictionaryVo[]
  loading: boolean
  total: number
}

const dataDictionaryListInfo = reactive<DataDictionaryListInfo>({
  tableData: [],
  loading: false,
  total: 0,
})

const dataDictionaryQueryParams = reactive<Partial<DataDictionaryDto> & BaseListDto>({
  pageNum: 1,
  pageSize: 10,
  dictType: '',
  dictName: '',
  status: 1,
})

const dataDictionaryFormData = reactive<DataDictionaryDto>({
  dictType: '',
  dictCode: '',
  dictName: '',
  dictValue: '',
  sortOrder: 0,
  status: 1,
})

const dataDictionaryFormRules: FormRules<DataDictionaryDto> = {
  dictType: [{ required: true, message: '字典类型不能为空', trigger: 'blur' }],
  dictCode: [{ required: true, message: '字典编码不能为空', trigger: 'blur' }],
  dictName: [{ required: true, message: '字典名称不能为空', trigger: 'blur' }],
  dictValue: [{ required: true, message: '字典值不能为空', trigger: 'blur' }],
  sortOrder: [{ required: true, message: '排序号不能为空', trigger: 'blur' }],
  status: [{ required: true, message: '状态不能为空', trigger: 'change' }],
}

const dataDictionaryQueryFormRef = ref<FormInstance>()

const dataDictionaryFormRef = ref<FormInstance>()

const dataDictionaryDialogTitle = ref('')
const dataDictionaryDialogVisible = ref(false)

const handleGetDataDictionaryList = async () => {
  dataDictionaryListInfo.loading = true
  const res = await getDataDictList(dataDictionaryQueryParams).finally(() => {
    dataDictionaryListInfo.loading = false
  })
  dataDictionaryListInfo.tableData = res.data
  dataDictionaryListInfo.total = res.total
}

const handleQuery = () => {
  dataDictionaryQueryParams.pageNum = 1
  dataDictionaryQueryParams.pageSize = 10
  handleGetDataDictionaryList()
}

const resetQuery = () => {
  dataDictionaryQueryFormRef.value?.resetFields()
  handleQuery()
}

const handleAddDictionary = () => {
  dataDictionaryDialogVisible.value = true
  dataDictionaryDialogTitle.value = '添加字典'
  nextTick(() => {
    dataDictionaryFormRef.value?.resetFields()
  })
}

const handleUpdateDictionary = (row: DataDictionaryVo) => {
  dataDictionaryDialogVisible.value = true
  dataDictionaryDialogTitle.value = '修改字典'
  nextTick(() => {
    dataDictionaryFormRef.value?.resetFields()
    Object.assign(dataDictionaryFormData, row)
  })
}

const handleConfirm = async () => {
  const valid = await dataDictionaryFormRef.value?.validate().catch(() => false)
  if (!valid) return
  if (dataDictionaryFormData?.id) {
    await updateDataDict(dataDictionaryFormData)
  } else {
    await insertDataDict(dataDictionaryFormData)
  }
  ElMessage.success('操作成功')
  dataDictionaryDialogVisible.value = false
  handleGetDataDictionaryList()
}

const handleDeleteDictionary = (row: DataDictionaryVo) => {
  ElMessageBox.confirm('确认要删除该字典吗？', '警告', {
    type: 'warning',
  }).then(async () => {
    const result = await deleteDataDict(row.id)
    if (result) {
      ElMessage.success('删除成功')
      handleGetDataDictionaryList()
    }
  })
}

const handleSizeChange = (val: number) => {
  dataDictionaryQueryParams.pageSize = val
  dataDictionaryQueryParams.pageNum = 1
  handleGetDataDictionaryList()
}

const handleCurrentChange = (val: number) => {
  dataDictionaryQueryParams.pageNum = val
  handleGetDataDictionaryList()
}

const showSearch = ref(true)

onMounted(() => {
  handleGetDataDictionaryList()
})
</script>