<template>
  <header>
    <div id="header">
      <div id="site_ttl">
        <h1>BIOHAZARD Game Checklist</h1>
      </div>
      <div id="howto"><button @click="togglePopup" class="btn_howto"><img src="../assets/images/icon_howto.svg"
            alt="使い方"></button></div>
    </div>

    <transition name="fade-slide">
      <!-- モーダル背景 -->
      <div id="howto_wrap" v-if="isOpen" @click="closePopup">
        <!-- モーダル本体 -->
        <div id="howto_box" @click.stop>
          <p class="ttl_howto">本サイトの使い方</p>
          <!-- スクロールバー用 -->
          <div class="howto_content">
            <p class="lead_howto">
              本サイトはサバイバルホラーゲーム「BIOHAZARD」をプレイ中にやりたいことを整理するためのTodoリストです。
            </p>
            <button class="btn_close" @click="closePopup">
              <span></span>
              <span></span>
            </button>
            <dl>
              <dt>「BIOHAZARD Game Checklist」を作った理由</dt>
              <dd>「BIOHAZARD」は製薬会社が開発した生物兵器によるバイオテロに、主人公たちが立ち向かうサバイバルホラーゲームです。<br><br>
                ゾンビや生物兵器を相手に生き残る緊張感が魅力ですが、制作者が特に好きなのは、”リソース管理”の要素です。<br>
                所持できるアイテム数が限られているため、1週目は手探りで判断をしますが、2週目以降は「いかに効率よく進めるか」を戦略的に考えながら進めることができます。<br>（制作者は1週目も2週目以降も好きです！）<br><br>
                このTodoリストが2週目以降の進行管理や実績解除※に役立ちましたら嬉しいです。<br><br>
                ※実績例：「歩数○歩以内でクリア」「アイテムボックスを一度も開かずにクリア」等
              </dd>
              <dt>Todo登録方法</dt>
              <dd>下部の「To
                add」をクリックすると、Todoを登録できるウィンドウがボタンの下に開きます。Area、Spot、Missionを入力後、「To add」をクリックするとリストに追加されます。ウィンドウを閉じる場合は「Cancel」をクリックしてください。<br><br>
                ※一度登録したTodoは編集できません。修正したい場合は削除→新規登録をお願いします。（編集機能は後ほど実装予定）<br>
                ※Todoの並び替えはできません。（並び替え機能は後ほど実装予定）
              </dd>
              <dt>Todo削除方法</dt>
              <dd>下部の「Delete Mode」をクリックすると、Todoを削除できるモードになります。削除したいTodoをチェック後、「Delete」をクリックするとリストから削除することができます。ウィンドウを閉じる場合は「Cancel」をクリックしてください。
              </dd>
              <dt>Todoのステータスについて</dt>
              <dd>Todoの左にあるステータスアイコンで、Todoの進捗状況を管理することができます。登録時は「Todo（未完了）」で登録され、クリックするごとに「Todo（未完了）」→「Done（完了済）」→「保留（Pending）」と変更することができます。<br><br>
                ※ステータスはMissionのみについています。Area、Spotのステータスアイコンは後ほど実装予定です。
              </dd>
              <dt>更新情報</dt>
              <dd>2026/02/22 最新</dd>
            </dl>
          </div>
        </div>
      </div>
    </transition>
  </header>
</template>

<script setup>
import { ref } from 'vue'

// 使い方ポップアップ開閉
const isOpen = ref(false)
const togglePopup = () => {
  isOpen.value = !isOpen.value;
};

// 使い方ポップアップ閉じる
const closePopup = () => {
  isOpen.value = false
}
</script>

<style scoped>
#header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 30px;
}

#site_ttl h1 {
  font-size: 32px;
  font-weight: var(--txt_bold);
  letter-spacing: -0.02em;
  text-shadow: 5px 5px 20px #fff;
}

#howto {
  width: 39px;
  height: 39px;
}

.btn_howto {
  cursor: pointer;
}

#howto_wrap {
  position: fixed;
  top: 0;
  left: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.5);
  z-index: 10;
}

#howto_wrap #howto_box {
  position: relative;
  width: 90vw;
  min-width: var(--w_con_min_pc);
  max-width: var(--w_popup_max_pc);
  max-height: 80vh;
  background-color: #fff;
  padding: 5vw 3vw;
  border-radius: var(--form_radius_pc);
  overflow: hidden;
  box-sizing: border-box;
}

#howto_wrap #howto_box .howto_content {
  max-height: 64vh;
  overflow-y: auto;
  overflow-x: hidden;
  padding-right: 3vw;
}

.howto_content::-webkit-scrollbar {
  width: 10px;
}

.howto_content::-webkit-scrollbar-track {
  background-color: var(--lightgray);
  border-radius: 4px;
}

.howto_content::-webkit-scrollbar-thumb {
  background-color: var(--navy);
  border-radius: 4px;
}

#howto_box .ttl_howto {
  position: relative;
  font-size: var(--txt_ttl_pc);
  font-weight: var(--txt_bold);
  color: var(--navy);
}

#howto_box .lead_howto {
  font-size: var(--txt_medium_pc);
  color: var(--navy);
  line-height: var(--txt_lineheight);
  margin-top: var(--txt_m_top);
}

#howto_box .btn_close {
  position: absolute;
  top: 3vw;
  right: 3vw;
  width: 30px;
  height: 30px;
  background-color: #fff;
  border-radius: 50%;
  border: 1px solid var(--gray);
  cursor: pointer;
}

#howto_box .btn_close span {
  display: block;
  position: absolute;
  left: 3px;
  width: 80%;
  height: 2px;
  background-color: var(--gray);
  transform: rotate(45deg);
}

#howto_box .btn_close span:last-child {
  transform: rotate(-45deg);
}

#howto_box dt {
  font-size: var(--txt_subttl_pc);
  font-weight: var(--txt_bold);
  color: var(--navy);
  line-height: var(--txt_lineheight);
  margin-top: var(--txt_m_top);
}

#howto_box dd {
  font-size: var(--txt_medium_pc);
  font-weight: var(--txt_normal);
  color: var(--navy);
  line-height: var(--txt_lineheight);
  margin-top: var(--txt_m_top);
}

/* SP版 */
@media (max-width: 428px) {
  #header {
  margin-top: 4vw;
}

#site_ttl h1 {
  font-size: 1.3rem;
  letter-spacing: 0;
}

#howto {
  width: 30px;
  height: 30px;
}

#howto_wrap #howto_box {
  min-width: auto;
  max-width: none;
  max-height: 70vh;
  padding: 5vw 3vw;
  border-radius: var(--form_radius_sp);
}

#howto_wrap #howto_box .howto_content {
  max-height: 60vh;
  padding-right: 3vw;
}

#howto_box .ttl_howto {
  font-size: var(--txt_ttl_sp);
}

#howto_box .lead_howto {
  font-size: var(--txt_medium_sp);
  margin-top: var(--txt_m_top_sp);
}

#howto_box .btn_close {
  width: 25px;
  height: 25px;
}

#howto_box .btn_close span {
  left: 2.5px;
}

#howto_box dt {
  font-size: var(--txt_subttl_sp);
  margin-top: var(--txt_m_top_sp);
}

#howto_box dd {
  font-size: var(--txt_medium_sp);
  margin-top: var(--txt_m_top_sp);
}
}

/* フェード用のCSS */
.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: all 0.4s ease;
}

.fade-slide-enter-from,
.fade-slide-leave-to {
  opacity: 0;
  transform: translateY(5vw);
}

.fade-slide-enter-to,
.fade-slide-leave-from {
  opacity: 1;
  transform: translateY(0);
}
</style>