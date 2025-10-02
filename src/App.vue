<template>
  <div id="app">
    <Header />
    <FilterTab @update-filter="filter = $event"/>
    <TodoList 
    :todos="todos" 
    :filter="filter" 
    @update-status="toggleTodoStatus" 
    @add-todo="addTodo"
    @delete-todos="handleDeleteTodos"
     />
  </div>
</template>

<script setup>
import { onMounted, ref, watch } from 'vue'
import Header from './components/Header.vue';
import FilterTab from './components/FilterTab.vue';
import TodoList from './components/TodoList.vue';

/* -------------------
  Todoリスト 
 ------------------- */
/*
 @typedef {Object} Todo
 @property {number} id
 @property {string} area
 @property {string} spot
 @property {string} mission
 @property {'Todo' | 'Done' | 'Pending'} status
*/

const todos = ref([])

// 初回のみサンプル挿入
const sampleTodos = [
  { id: 1, area: '警察署', spot: '作戦会議室', mission: '工具を使って電子部品を入手', status: 'Done' },
  { id: 2, area: '警察署', spot: '作戦会議室', mission: '弾と回復のみ回収', status: 'Todo' },
  { id: 3, area: '下水道', spot: '1F', mission: '手榴弾取る', status: 'Pending' },
]

// ページ表示時にlocalStorageから読み込み
onMounted(() => {
  const saved = localStorage.getItem('todos')
  if(saved){
    todos.value = JSON.parse(saved)
  } else {
    todos.value = sampleTodos
    localStorage.setItem('todos',JSON.stringify(sampleTodos))
  }
})

// todosが変化する度に保存
watch(todos,(newTodos) => {
  localStorage.setItem('todos',JSON.stringify(newTodos))
},{ deep: true })

// フィルター(複数選択可能)
const filter = ref(['Todo', 'Done', 'Pending'])

// Todoステータス切替
const toggleTodoStatus = (id) => {
  //一致するidを探す
  const todo = todos.value.find( t => t.id ===id)
  if(!todo) return

  switch (todo.status) {
    case 'Todo': todo.status = 'Done'; break
    case 'Done': todo.status = 'Pending'; break
    case 'Pending': todo.status = 'Todo'; break
    default: todo.status = 'Todo'
  }
}

// TodoFormからemitされたarea/spot/missionを配列に追加。その際idとstatusを追加。
const addTodo = (todo) => {
  todos.value.push({
    ...todo,
    id: Date.now(),
    status: 'Todo'
  })
}

// 削除処理（選ばれていないTodoを残す）
const handleDeleteTodos = (selectedIds) =>{
todos.value = todos.value.filter(todo => !selectedIds.includes(todo.id))
}
</script>

<style scoped>
#app {
  width: 90vw;
  min-width: var(--w_con_min_pc);
  max-width: var(--w_con_max_pc);
  margin: 0 auto;
}

/* SP版 */
@media (max-width: 428px) {
#app {
  min-width: auto;
  max-width: none;
}
}
</style>
