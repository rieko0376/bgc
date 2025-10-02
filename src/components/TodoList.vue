<template>
  <div id="todo_list">

    <!-- 削除モード時タイトル -->
    <div v-if="isDeleteMode" class="delete_txt">
      <h2>Delete　Mode</h2>
      <p class="delete_lead">※削除したい内容を選択し、最下部の「Delete」ボタンをクリックしてください。<br />「Delete」ボタンクリック後は完全に削除されますのでご注意ください。</p>
    </div>

    <!-- Todo一覧 -->
    <div v-for="(spots, area) in groupedTodos" :key="area" class="area_group">

      <!-- エリア見出し -->
      <h3 @click="toggleArea(area)">
        {{ area }}
        <img src="../assets/images/arrow.svg" alt="開閉アイコン" :class="{ open: openAreas.includes(area) }"
          class="icon_arrow">
      </h3>

      <transition name="accordion">
        <div v-if="openAreas.includes(area)" class="spots_group">
          <div v-for="(todos, spot) in spots" :key="spot" class="spot_group">
            <!-- スポット見出し -->
            <h4 @click="toggleSpot(area, spot)">
              {{ spot }}
              <img src="../assets/images/arrow.svg" alt="開閉アイコン" :class="{ open: openSpots[area]?.includes(spot) }"
                class="icon_arrow"></img>
            </h4>

            <transition name="accordion">
              <div v-if="isSpotOpen(area, spot)">
                <TodoItem v-for="todo in spots[spot]" :key="todo.id" :todo="todo" :delete-mode="isDeleteMode"
                  :selected-ids="selectedIds" @update-status="$emit('update-status', todo.id)"
                  @toggle-select="toggleSelect" />
              </div>
            </transition>
          </div>
        </div>
      </transition>
    </div>

    <!-- 追加・削除ボタン -->
    <div class="edit_mode" v-if="!isDeleteMode">
      <button @click="showForm = true">To add</button>
      <button @click="toggleDeleteMode">Delete Mode</button>
    </div>

    <!-- フォームを表示 -->
    <TodoForm v-if="showForm" @add-todo="handleAddTodo" @cancel="showForm = false" />

    <!-- 削除モード時ボタン -->
    <div v-if="isDeleteMode" class="delete_btn">
      <button @click="deleteSelected">Delete</button>
      <button @click="toggleDeleteMode">Cancel</button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, nextTick, watch } from 'vue'
import TodoItem from './TodoItem.vue'
import TodoForm from './TodoForm.vue'

//受け取るデータの定義
const props = defineProps({
  todos: {
    type: Array,//配列の型
    required: true,//必須
    // default: () => [] //デフォは空の配列
  },
  filter: {
    type: Array,
    default: ['Todo', 'Done', 'Pending']
  },
})

// App.vueに出力
const emit = defineEmits(['update-status', 'add-todo', 'delete-todos'])

//削除モード管理
const isDeleteMode = ref(false)
const selectedIds = ref([])

const toggleDeleteMode = () => {
  isDeleteMode.value = !isDeleteMode.value
  if (!isDeleteMode.value) selectedIds.value = []
}

// 削除モードのチェック切替(filterで残る配列から除外)
const toggleSelect = (id) => {
  if (selectedIds.value.includes(id)) {
    selectedIds.value = selectedIds.value.filter(sid => sid !== id)
  } else {
    selectedIds.value = [...selectedIds.value, id]
  }
}

// 削除処理（App.vueに通知）
const deleteSelected = () => {
  emit('delete-todos', selectedIds.value)
  nextTick(() => {
    selectedIds.value = []
    isDeleteMode.value = false
  })
}

// 入力フォーム表示（TodoForm→App.vue）
const showForm = ref(false)
const handleAddTodo = (newTodo) => {
  emit('add-todo', newTodo)
  showForm.value = false
}

// アコーディオン表示用にデータを整形
const groupedTodos = computed(() => {
  const result = {}
  props.todos.forEach(todo => {
    //対象外のフィルターはスキップ
    if (!props.filter.includes(todo.status)) return
    // まだ存在しないtodo.areaであれば｛｝を作成
    if (!result[todo.area]) result[todo.area] = {}
    // まだ存在しないspotなら[]を作成。
    if (!result[todo.area][todo.spot]) result[todo.area][todo.spot] = []
    // 上で作った配列にtodoを追加
    result[todo.area][todo.spot].push(todo)
  })
  return result
})

/*
 Todoリスト初期表示：開いた状態
*/
// todoからエリア名の一覧を作成。todosが変わったら初期化し直す。
const openAreas = ref([])
const openSpots = ref({})
const initOpenState = () =>{
  openAreas.value = [...new Set(props.todos.map(todo => todo.area))]
  openSpots.value = {}
  props.todos.forEach(todo => {
  //そのtodo.areaに対応する配列がなければ作成
  if (!openSpots.value[todo.area]) openSpots.value[todo.area] = []
  //そのエリアに同じスポットがなければそのスポットを追加
  if (!openSpots.value[todo.area].includes(todo.spot)) {
    openSpots.value[todo.area].push(todo.spot)
  }
})
}

// 初回＆props.todosが変わったときに呼ぶ
watch( () => props.todos, initOpenState, { immediate: true})

//エリア開閉
const toggleArea = (area) => {
  if (openAreas.value.includes(area)) {
    openAreas.value = openAreas.value.filter(a => a !== area)
  } else {
    openAreas.value.push(area)
  }
}

//スポット開閉
const toggleSpot = (area, spot) => {
  if (!openSpots.value[area]) openSpots.value[area] = []
  const spots = openSpots.value[area]
  if (spots.includes(spot)) {
    openSpots.value[area] = spots.filter(s => s !== spot)
  } else {
    openSpots.value[area].push(spot)
  }
}

const isSpotOpen = (area, spot) => {
  return openSpots.value[area]?.includes(spot)
}

</script>

<style scoped>
#todo_list {
  display: inline-block;
  /* マージン折り畳み防止 */
  width: 100%;
  margin-bottom: 64px;
}

/* アコーディオン動き */
.accordion-enter-active,
.accordion-leave-active {
  transition: max-height 0.5s ease;
  overflow: hidden;
}

.accordion-enter-from,
.accordion-leave-to {
  max-height: 0;
}

.accordion-enter-to,
.accordion-leave-from {
  max-height: 480px;
}

/* 通常モードのリスト */
.area_group {
  margin: 32px auto 0;
}

h3 {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: var(--txt_list_pc);
  line-height: var(--txt_lineheight);
  border: 1px solid #fff;
  padding: 0.3em 0.5em;
  cursor: pointer;
}

.icon_arrow {
  width: 12px;
  transition: transform 0.3s ease;
  transform: rotate(180deg);
}

.icon_arrow.open {
  transform: rotate(0deg);
}

.spot_group {
  width: 95%;
  margin: 24px 0 0 auto;
}

.spot_group.open {
  max-height: 420px;
}

h4 {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #fff;
  font-size: var(--txt_list_pc);
  line-height: var(--txt_lineheight);
  padding: 0.3em 0.5em;
  margin-right: 0;
  cursor: pointer;
  position: relative;
}

h4::after {
  content: "";
  width: 100%;
  height: 1px;
  background-color: #fff;
  position: absolute;
  bottom: -5px;
  left: 0;
}

/* 追加・削除ボタン */
.edit_mode {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 30px;
  margin-top: 32px;
}

.edit_mode button {
  width: 320px;
  height: 56px;
  background-color: rgba(121, 9, 4, 0.7);
  font-size: var(--txt_list_pc);
  font-weight: var(--txt_bold);
  color: #fff;
  line-height: 56px;
  text-align: center;
  border: 1px solid #fff;
  border-radius: var(--btn_radius_pc);
  cursor: pointer;
}

.edit_mode button:last-child {
  background-color: rgba(41, 98, 138, 0.7);
}

/* 削除モード　*/
.delete_txt {
  margin: 32px auto 0;
}

.delete_txt h2 {
  font-size: var(--txt_subttl_pc);
  background-color: var(--blue);
  padding: 0.3em 0.5em;
  border: 1px solid #fff;
}

.delete_txt .delete_lead {
  font-size: var(--txt_medium_pc);
  line-height: var(--txt_lineheight);
  margin-top: 24px;
}

.delete_btn {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 30px;
  margin-top: 32px;
}

.delete_btn button {
  width: 320px;
  height: 56px;
  background-color: rgba(41, 98, 138, 0.7);
  font-size: var(--txt_list_pc);
  font-weight: var(--txt_bold);
  color: #fff;
  line-height: 56px;
  text-align: center;
  border: 1px solid #fff;
  border-radius: var(--btn_radius_pc);
  cursor: pointer;
}

.delete_btn button:last-child {
  background-color: var(--gray);
}

/* SP版 */
@media (max-width: 428px) {
  #todo_list {
    margin-bottom: 30vw;
  }

  /* 通常モードのリスト */
  .area_group {
    margin: 10vw auto 0;
  }

  h3 {
    font-size: var(--txt_list_sp);
  }

  .spot_group {
    margin: 5vw 0 0 auto;
  }

  h4 {
    font-size: var(--txt_list_sp);
  }

  /* 追加・削除ボタン */
  .edit_mode {
    justify-content: space-between;
    gap: 15px;
    margin-top: 10vw;
  }

  .edit_mode button {
    width: calc((100% - 15px) / 2);
    font-size: var(--txt_list_sp);
    border-radius: var(--btn_radius_sp);
  }

  /* 削除モード　*/
  .delete_txt {
    margin: 10vw auto 0;
  }

  .delete_txt h2 {
    font-size: var(--txt_subttl_sp);
  }

  .delete_txt .delete_lead {
    font-size: var(--txt_medium_sp);
    margin-top: 5vw;
  }

  .delete_btn {
    gap: 15px;
    margin-top: 10vw;
  }

  .delete_btn button {
    width: calc((100% - 15px) / 2);
    font-size: var(--txt_list_sp);
    border-radius: var(--btn_radius_sp);
  }

}
</style>