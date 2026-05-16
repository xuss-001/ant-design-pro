# ant-design-pro Bug 场景清单

## 项目信息
- 项目名称: ant-design-pro
- 原始仓库: https://github.com/ant-design/ant-design-pro
- Fork 仓库: https://github.com/xuss-001/ant-design-pro
- 技术栈: React + TypeScript + Ant Design + @ant-design/pro-components
- 本地路径: e:\biaozhu\20260516_1\ant-design-pro

## Bug 清单

### Bug 1: 用户设置-省市联动中 province key/value 属性名错误 + mock 数据格式不一致
- **状态**: ✅ IN PROGRESS
- **文件范围**: 
  - `src/pages/account/settings/components/base.tsx` - 城市下拉依赖中 `province?.key` 应为 `province?.value`
  - `mock/utils.ts` - `defaultUser.geographic` 使用 `key` 而非 `value`，与 labelInValue 格式不一致
- **描述**: 省/市联动中城市下拉框使用了 `province?.key` 但 ProFormSelect 的 labelInValue 实际返回 `{label, value}` 结构，导致城市选择永远为空。同时 mock 中 defaultUser 的 `geographic.province` 使用 `key: '330000'` 与组件期望的 `value` 字段不一致。

### Bug 2: 搜索列表筛选功能无效 - filtersRef 不会触发 useQuery 重新获取
- **状态**: 🔜 AVAILABLE
- **文件范围**: 
  - `src/pages/list/search/articles/index.tsx` - filtersRef.current 作为 queryKey 的一部分但 ref 变更不触发重新渲染
  - `src/utils/format.ts` - 可能存在的格式化工具问题
- **描述**: 搜索文章列表使用 `useQuery` 且 queryKey 包含 `filtersRef.current`，但 ref 变更不会引起 React 重渲染，导致筛选后请求不重新发送。

### Bug 3: 多语言/国际化不一致
- **状态**: 🔜 AVAILABLE
- **文件范围**:
  - 各组件中硬编码的中文文本
  - 部分使用 `intl.formatMessage` 但缺少对应 locale key
- **描述**: 部分组件使用硬编码中文，部分使用国际化 API，切换语言后显示不一致。

### Bug 4: AdvancedForm 错误列表字段名映射不完整
- **状态**: 🔜 AVAILABLE
- **文件范围**:
  - `src/pages/form/advanced-form/index.tsx` - fieldLabels 只映射了一部分字段
  - 表单验证时的错误显示可能找不到对应 label
- **描述**: `fieldLabels` 常量只定义了 `name/url/owner/approver/dateRange/type` 6个字段的映射，但表单中还有 `name2/url2/owner2/approver2/dateRange2/type2` 等字段，验证错误时无法显示正确的字段名。

### Bug 5: Dashboard 分析页 - rangePickerValue 类型不匹配
- **状态**: 🔜 AVAILABLE
- **文件范围**:
  - `src/pages/dashboard/analysis/index.tsx` - handleRangePickerChange 类型不匹配
  - `src/pages/dashboard/analysis/components/SalesCard.tsx`
- **描述**: `handleRangePickerChange` 接受的 `value` 类型为 `RangePickerValue`，但 `getTimeDistance` 返回的数组元素可能出现 `null`，导致 `.isSame()` 调用时抛错。
