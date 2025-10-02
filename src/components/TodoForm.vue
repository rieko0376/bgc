<template>
  <div id="todo_form">
    <div class="form_wrap">

      <h2>To add</h2>
      <p class="form_lead">※ページを更新するとテキストがリセットされますのでご注意ください。</p>
      <p v-if="errorMessage" class="errorMessage">{{ errorMessage }}</p>

      <form @submit.prevent="handleSubmit" action="">
        <div class="form_item">
          <label for="area">Area</label>
          <input type="text" v-model="newTodo.area" id="area">
          <p class="form_note">例：警察署</p>
        </div>
        <div class="form_item">
          <label for="spot">Spot</label>
          <input type="text" v-model="newTodo.spot" id="spot">
          <p class="form_note">例：西側オフィス</p>
        </div>
        <div class="form_item">
          <label for="mission">Mission</label>
          <input type="text" v-model="newTodo.mission" id="mission">
          <p class="form_note">例：金庫を開ける</p>
        </div>
        <div class="btn_form">
          <button type="submit">To add</button>
          <button type="button" @click="$emit('cancel')">Cancel</button>
        </div>
      </form>

    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

// 入力内容を保持する変数
const newTodo = reactive({
  area: '',
  spot: '',
  mission: '',
});

// エラーメッセージ
const errorMessage = ref('')

// 親にデータを渡すためのemitを定義
const emit = defineEmits(['add-todo', 'cancel'])

// 送信後の処理
const handleSubmit = () => {
  if (!newTodo.area || !newTodo.spot || !newTodo.mission) {
    errorMessage.value = '※すべての項目を入力してください'
    return
  }

  //親へイベント送信(コピーを渡す)
  emit('add-todo', { ...newTodo })
  // 入力リセット
  newTodo.area = ''
  newTodo.spot = ''
  newTodo.mission = ''
  errorMessage.value = ''
}
</script>

<style scoped>
/* カスタム変数 */
#todo_form {
  --w_input_pc: 80%;
}

#todo_form::before {
  content: "";
  display: block;
  position: relative;
  top: 0;
  left: 300px;
  width: 0;
  height: 0;
  border-style: solid;
  border-color: transparent transparent #fff transparent;
  border-width: 0 20px 20px 20px;
  margin-top: 5px;
}

.form_wrap {
  position: relative;
  width: 100%;
  background-color: #fff;
  border-radius: var(--form_radius_pc);
  padding: 32px;
}

.form_wrap h2 {
  font-size: var(--txt_ttl_pc);
  color: var(--red);
}

.form_wrap .form_lead {
  font-size: var(--txt_medium_pc);
  color: var(--gray);
  line-height: var(--txt_lineheight);
  margin-top: 8px;
}

form {
  margin-top: 32px;
}

.form_item {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  margin-top: 20px;
}

.form_item:first-child {
  margin-top: 0;
}

.form_item label {
  font-size: var(--txt_subttl_pc);
  font-weight: var(--txt_bold);
  color: var(--navy);
}

.form_item input {
  width: var(--w_input_pc);
  color: var(--navy);
  border: 1px solid var(--navy);
  padding: 0.3em 0.5em;
}

.form_item .form_note {
  width: var(--w_input_pc);
  font-size: var(--txt_small_pc);
  color: var(--navy);
  margin: 0.5em 0 0 auto;
  /* 右寄せ */
}

.form_wrap .errorMessage {
  font-size: var(--txt_medium_pc);
  color: var(--red);
  line-height: var(--txt_lineheight);
  margin-top: 8px;
}

.form_wrap .btn_form {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 30px;
  margin-top: 32px;
}

.form_wrap .btn_form button {
  width: 240px;
  height: 56px;
  background-color: var(--red);
  font-size: var(--txt_list_pc);
  font-weight: var(--txt_bold);
  color: #fff;
  line-height: 56px;
  text-align: center;
  border-radius: var(--btn_radius_pc);
  cursor: pointer;
}

.form_wrap .btn_form button:last-child{
  background-color: var(--gray);
}

/* SP版 */
@media (max-width: 428px) {
  #todo_form::before {
  left: 15vw;
  border-width: 0 15px 15px 15px;
  margin-top: 2vw;
}

.form_wrap {
  border-radius: var(--form_radius_sp);
  padding: 5vw;
}

.form_wrap h2 {
  font-size: var(--txt_ttl_sp);
}

.form_wrap .form_lead {
  font-size: var(--txt_medium_sp);
  margin-top: 2vw;
}

form {
  margin-top: 8vw;
}

.form_item {
  display: block;
  margin-top: 4vw;
}

.form_item label {
  font-size: var(--txt_subttl_sp);
}

.form_item input {
  width: 100%;
  font-size: var(--txt_medium_sp);
  padding: 0.3em 0.5em;
  margin-top: 0.3em;
}

.form_item .form_note {
  width: 100%;
  font-size: var(--txt_small_sp);
  margin: 0.5em 0 0 0.5em;
}

.form_wrap .errorMessage {
  font-size: var(--txt_medium_sp);
  margin-top: 8px;
}

.form_wrap .btn_form {
  gap: 15px;
  margin-top: 10vw;
}

.form_wrap .btn_form button {
  width: calc((100% - 15px) / 2);
  height: 56px;
  font-size: var(--txt_list_sp);
  line-height: 56px;
  border-radius: var(--btn_radius_sp);
}

}

</style>