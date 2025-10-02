<template>
  <div id="filterTab">
    <label v-for="tab in tabs" :key="tab" class="filter_option" :class="{ active: currentFilter.includes(tab) }">
      <input type="checkbox" :value="tab" v-model="currentFilter">
      <span class="label_inner">
        <img :src="getIconPath(tab)" :alt="`${tab}アイコン`" class="icon">
        {{ tab }}
      </span>
    </label>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

// 親へ出力
const emit = defineEmits(['update-filter'])

// タブの選択肢
const tabs = ['Todo', 'Done', 'Pending']

// 現在選択されているタブ(初期は全てON)
const currentFilter = ref([...tabs])

// タブクリックで親に通知
watch(currentFilter, (newVal) => {
  emit('update-filter', [...newVal])
})

// フィルターアイコンON/OFF
const getIconPath = (tab) => {
  const isActive = currentFilter.value.includes(tab)
  const fileName = `${tab.toLowerCase()}${isActive ? '_on' : '_off'}.svg`
  return new URL(`../assets/images/${fileName}`, import.meta.url).href
}
</script>

<style scoped>
#filterTab {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-top: 48px;
}

label.filter_option {
  width: 160px;
  height: 40px;
  font-size: 1.2rem;
  font-weight: var(--txt_bold);
  color: #fff;
  line-height: 40px;
  border: 1px solid #fff;
  border-radius: var(--btn_radius_pc);
  cursor: pointer;
}

label.filter_option input {
  display: none;
}

.label_inner {
  display: flex;
  align-items: center;
  padding: 0 8px;
}

.label_inner .icon {
  width: 18px;
  height: 18px;
  margin-right: 8px;
}

/* チェック時のボタン */
label.filter_option.active {
  color: var(--navy);
  background-color: var(--lightgray);
}

/* SP版 */
@media (max-width: 428px) {
  #filterTab {
    justify-content: space-between;
    gap: 5vw;
    margin-top: 8vw;
  }

  label.filter_option {
    width: calc((100% - 6vw) / 3);
    height: 10vw;
    font-size: 1rem;
    line-height: 10vw;
    border-radius: var(--btn_radius_pc);
  }

  .label_inner {
    padding: 0 6px;
  }

  .label_inner .icon {
    width: 15px;
    height: 15px;
    margin-right: 6px;
  }
}
</style>