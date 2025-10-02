<template>
  <div class="todo_item">
    <!-- 削除モードのチェックボックス -->
    <label class="checkbox_delete" v-if="deleteMode">
      <input type="checkbox" :checked="selectedIds.includes(todo.id)"
        @change="$emit('toggle-select', todo.id)">
      <span class="icon"></span>
    </label>

    <!-- ステータスボタン -->
    <button @click="toggleStatus" :class="statusClass"></button>

    <!-- Mission表示 -->
    <p>{{ todo.mission }}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

//受け取るデータの定義
const props = defineProps({
  todo: {
    type: Object,
    required: true,//必須
  },
  deleteMode: {
    type: Boolean,
  },
  selectedIds: {
    type: Array,
  }
})

//TodoListに出力
const emit = defineEmits(['update-status', 'delete-todo', 'toggle-select'])

// ステータス変更
const toggleStatus = () => {
  emit('update-status', props.todo.id)
}

// ステータスアイコン
// App.vueでtoggleTodoStatusが呼ばれると、todo.statusが更新され、statusClassも切り替わる
const statusClass = computed(() => {
  switch (props.todo.status) {
    case 'Todo':
      return 'status_todo'
    case 'Done':
      return 'status_done'
    case 'Pending':
      return 'status_pending'
    default:
      return ''
  }
})
</script>

<style scoped>

/* Todoの内容表示 */
.todo_item {
  display: flex;
  width: 95%;
  margin: 24px 0 0 auto;
  border-bottom: 1px solid #fff;
}

/* 削除モードのチェックボックス */
.checkbox_delete input {
  display: none;
}

.checkbox_delete .icon{
  display: inline-block;
  width: 34px;
  height: 34px;
  margin-right: 10px;
  background-color: #fff;
}

.checkbox_delete input:checked + .icon{
  background-image: url(../assets/images/icon_check_delete.svg);
}

/* ステータスボタン */
.todo_item button {
  width: 18px;
  height: 18px;
  margin-top: 12px;
  background-size: 100%;
}

.todo_item button.status_todo {
  background-image: url(../assets/images/todo_off.svg );
}

.todo_item button.status_done {
  background-image: url(../assets/images/done_off.svg);
}

.todo_item button.status_pending {
  background-image: url(../assets/images/pending_off.svg);
}

/* Mission表示 */
.todo_item p{
  width: 100%;
  font-size: var(--txt_list_pc);
  line-height: var(--txt_lineheight);
  padding: 0.3em 0.5em;
}

/* SP版 */
@media (max-width: 428px) {
  .todo_item {
  margin: 5vw 0 0 auto;
}

/* 削除モードのチェックボックス */
.checkbox_delete .icon{
  width: 20px;
  height: 20px;
  margin-top: 2vw;
}

.checkbox_delete input:checked + .icon{
  background-image: url(../assets/images/icon_check_delete.svg);
  background-size: cover;
}

/* ステータスボタン */
.todo_item button {
  width: 18px;
  height: 18px;
  margin-top: 2vw;
}

/* Mission表示 */
.todo_item p{
  font-size: var(--txt_list_sp);
  padding: 0.3em 0.5em;
}

}
</style>