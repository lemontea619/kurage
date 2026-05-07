<template>
  <div class="root">
    <!-- ===== 深海画面（初期 & 結果） ===== -->
    <div
      class="bubble-container"
      :class="{
        'fade-out':
          phase === 'flash' || phase === 'quiz' || phase === 'returning',
      }"
    >
      <div class="counter">残り {{ bubbleCount }} 個</div>

      <div class="title" v-if="phase !== 'sea_result'">
        <span
          v-for="(char, i) in 'kurage'"
          :key="i"
          class="title-char"
          :style="{ animationDelay: `${i * 0.18}s` }"
          >{{ char }}</span
        >
      </div>

      <!-- 気泡 -->
      <div
        v-for="(bubble, index) in bubbles"
        :key="index"
        class="bubble"
        :style="bubble.style"
      ></div>

      <!-- クラゲ（ボタンとは別に一周アニメーション） -->
      <div
        v-if="phase === 'sea'"
        class="cta-jelly"
        :class="{ 'fly-away': flying }"
      >
        <div class="jelly-css jelly-preview">
          <div class="jelly-dome"></div>
          <div class="jelly-inner"></div>
          <div class="jelly-tentacles">
            <div
              v-for="n in 6"
              :key="n"
              class="tentacle"
              :style="{ animationDelay: n * 0.15 + 's' }"
            ></div>
          </div>
        </div>
      </div>

      <!-- CTAボタン（クラゲ飛び立ち後にフェードアウト） -->
      <div
        v-if="phase === 'sea'"
        class="cta-area"
        :class="{ 'fade-out-btn': flying }"
      >
        <button class="cta-btn" @click="startFly">あなたのクラゲを選ぶ</button>
      </div>

      <!-- 自分のクラゲ（結果） -->
      <div
        v-if="phase === 'sea_result'"
        class="my-jelly-wrap"
        :class="{ 'swim-in': jellyVisible }"
      >
        <div class="jelly-css my-jelly" :style="myJellyStyle">
          <div class="jelly-dome" :style="myJellyDomeStyle"></div>
          <div class="jelly-inner" :style="myJellyInnerStyle"></div>
          <div class="jelly-tentacles">
            <div
              v-for="(t, ti) in myJellyTentacles"
              :key="ti"
              class="tentacle"
              :style="t"
            ></div>
          </div>
        </div>
        <!-- 名前ラベル -->
        <div class="jelly-label" :class="{ show: jellyVisible }">
          <span class="jelly-label-name">{{ myJellyData.name }}</span>
          <span class="jelly-label-desc">{{ myJellyData.desc }}</span>
          <div class="result-btns">
            <button class="retry-btn" @click="reset">もう一度</button>
            <button class="catalog-btn" @click="showCatalog = true">
              クラゲ一覧を見る
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- ===== アンケート画面 ===== -->
    <div class="quiz-screen" v-if="phase === 'quiz'">
      <transition name="slide" mode="out-in">
        <div class="quiz-card" :key="currentQ">
          <div class="quiz-progress">
            <div
              class="quiz-progress-bar"
              :style="{
                width: (currentQ / activeQuestions.length) * 100 + '%',
              }"
            ></div>
          </div>
          <p class="quiz-num">
            {{ currentQ + 1 }} / {{ activeQuestions.length }}
          </p>
          <p class="quiz-text">{{ activeQuestions[currentQ].text }}</p>
          <div class="quiz-options">
            <button
              v-for="(opt, oi) in activeQuestions[currentQ].options"
              :key="oi"
              class="quiz-opt"
              @click="answer(oi)"
            >
              {{ opt.label }}
            </button>
          </div>
        </div>
      </transition>
    </div>

    <!-- ===== クラゲ一覧モーダル ===== -->
    <transition name="modal-fade">
      <div
        class="catalog-overlay"
        v-if="showCatalog"
        @click.self="showCatalog = false"
      >
        <div class="catalog-panel">
          <button class="catalog-close" @click="showCatalog = false">✕</button>
          <h2 class="catalog-title">クラゲ図鑑</h2>
          <p class="catalog-sub">全25種のクラゲ</p>
          <div class="catalog-grid">
            <div
              v-for="j in catalogJellies"
              :key="j.key"
              class="catalog-card"
              :class="{
                'is-yours':
                  j.key === myJellyData.first + '_' + myJellyData.second,
              }"
            >
              <div
                class="catalog-jelly"
                :style="{ filter: `drop-shadow(0 0 8px ${j.glowColor})` }"
              >
                <div
                  class="catalog-dome"
                  :style="{
                    background: `radial-gradient(ellipse at 38% 32%, ${j.lightColor}, ${j.mainColor})`,
                  }"
                ></div>
                <div class="catalog-tentacles">
                  <div
                    v-for="n in j.tentacleCount"
                    :key="n"
                    class="catalog-tentacle"
                    :style="{
                      background: `linear-gradient(to bottom, ${j.tentacleColor}, transparent)`,
                      animationDelay: n * 0.12 + 's',
                    }"
                  ></div>
                </div>
              </div>
              <p class="catalog-name">{{ j.name }}</p>
              <p class="catalog-axes">{{ j.axisLabel }}</p>
              <span
                class="catalog-yours"
                v-if="j.key === myJellyData.first + '_' + myJellyData.second"
                >あなた</span
              >
            </div>
          </div>
        </div>
      </div>
    </transition>
  </div>
</template>

<script>
export default {
  data() {
    return {
      bubbleCount: 180,
      timer: null,
      phase: "sea", // sea | flash | quiz | returning | sea_result
      flying: false,
      jellyVisible: false,
      showCatalog: false,
      currentQ: 0,
      activeQuestions: [],
      scores: { fire: 0, ice: 0, light: 0, shadow: 0, nature: 0 },

      allQuestions: [
        {
          text: "エネルギーが高まるのはどんなとき？",
          options: [
            { label: "体を動かしているとき", axis: "fire" },
            { label: "静かに考えを深めているとき", axis: "ice" },
          ],
        },
        {
          text: "人との関わり方は？",
          options: [
            { label: "みんなと一緒にいると元気になる", axis: "light" },
            { label: "一人の時間が自分を充電する", axis: "shadow" },
          ],
        },
        {
          text: "好きな景色は？",
          options: [
            { label: "燃えるような夕焼け", axis: "fire" },
            { label: "霧に包まれた森", axis: "nature" },
          ],
        },
        {
          text: "悩みがあるとき、どうする？",
          options: [
            { label: "誰かに話して気持ちを整理する", axis: "light" },
            { label: "じっくり一人で向き合う", axis: "shadow" },
          ],
        },
        {
          text: "旅行するなら？",
          options: [
            { label: "南国のビーチでリゾート", axis: "fire" },
            { label: "雪景色の北欧や山岳地帯", axis: "ice" },
          ],
        },
        {
          text: "自分の強みは？",
          options: [
            { label: "行動力とスピード感", axis: "fire" },
            { label: "共感力と人への優しさ", axis: "light" },
          ],
        },
        {
          text: "好きな時間帯は？",
          options: [
            { label: "夜明けと朝の静けさ", axis: "nature" },
            { label: "深夜の孤独な時間", axis: "shadow" },
          ],
        },
        {
          text: "自然の中で惹かれるものは？",
          options: [
            { label: "炎や火山など熱いもの", axis: "fire" },
            { label: "苔や深い森など静かなもの", axis: "nature" },
          ],
        },
        {
          text: "感情はどう動く？",
          options: [
            { label: "すぐ表に出る、喜怒哀楽が豊か", axis: "light" },
            { label: "じわじわ内側で深まっていく", axis: "ice" },
          ],
        },
        {
          text: "理想の自分は？",
          options: [
            { label: "人と繋がりながら成長する自分", axis: "light" },
            { label: "自分だけの世界を持つ神秘的な自分", axis: "shadow" },
          ],
        },
        // ── 追加20問 ──────────────────────────────────────
        {
          text: "週末の朝、目が覚めたらまず何をする？",
          options: [
            { label: "すぐ外に出て体を動かす", axis: "fire" },
            { label: "ゆっくりお茶を飲んで読書", axis: "ice" },
          ],
        },
        {
          text: "好きな音楽のジャンルは？",
          options: [
            { label: "アップテンポでエネルギッシュな曲", axis: "fire" },
            { label: "静かで落ち着いたアンビエントや器楽", axis: "nature" },
          ],
        },
        {
          text: "新しい友達を作るとき？",
          options: [
            { label: "自分から積極的に話しかける", axis: "light" },
            { label: "向こうから来てくれるのを待つ", axis: "shadow" },
          ],
        },
        {
          text: "失敗したとき、まず何を思う？",
          options: [
            { label: "すぐ次の行動を考える", axis: "fire" },
            { label: "原因をじっくり分析する", axis: "ice" },
          ],
        },
        {
          text: "雨の日の過ごし方は？",
          options: [
            { label: "友達を呼んでにぎやかに過ごす", axis: "light" },
            { label: "一人で映画や本に没頭する", axis: "shadow" },
          ],
        },
        {
          text: "ペットを飼うなら？",
          options: [
            { label: "一緒に走り回れる犬", axis: "fire" },
            { label: "静かにそばにいる猫", axis: "nature" },
          ],
        },
        {
          text: "好きな季節は？",
          options: [
            { label: "夏の太陽と熱気", axis: "fire" },
            { label: "冬の静寂と冷たい空気", axis: "ice" },
          ],
        },
        {
          text: "誰かと議論するとき？",
          options: [
            { label: "自分の意見をはっきり主張する", axis: "fire" },
            { label: "相手の立場も理解しながら丁寧に話す", axis: "light" },
          ],
        },
        {
          text: "理想の住まいは？",
          options: [
            { label: "都心の便利なマンション", axis: "light" },
            { label: "自然に囲まれた静かな一軒家", axis: "nature" },
          ],
        },
        {
          text: "買い物をするとき？",
          options: [
            { label: "直感でパッと決める", axis: "fire" },
            { label: "じっくり比較してから決める", axis: "ice" },
          ],
        },
        {
          text: "好きな空の状態は？",
          options: [
            { label: "晴れ渡る青空と強い日差し", axis: "fire" },
            { label: "曇り空や霧がかった幻想的な空", axis: "shadow" },
          ],
        },
        {
          text: "グループワークでの役割は？",
          options: [
            { label: "まとめ役・発表役になりがち", axis: "light" },
            { label: "アイデアを出す裏方が好き", axis: "shadow" },
          ],
        },
        {
          text: "旅の計画は？",
          options: [
            { label: "ガイドブックで綿密に計画", axis: "ice" },
            { label: "ほぼ行き当たりばったり", axis: "fire" },
          ],
        },
        {
          text: "落ち込んだとき回復するのは？",
          options: [
            { label: "好きな人と話して笑う", axis: "light" },
            { label: "自然の中をひとりで歩く", axis: "nature" },
          ],
        },
        {
          text: "好きな食事のスタイルは？",
          options: [
            { label: "みんなでわいわい鍋や焼肉", axis: "light" },
            { label: "一人でじっくり好きなものを味わう", axis: "shadow" },
          ],
        },
        {
          text: "映画を選ぶとき？",
          options: [
            { label: "アクションやスリラーで興奮したい", axis: "fire" },
            { label: "ドキュメンタリーや静かな文芸作品が好き", axis: "ice" },
          ],
        },
        {
          text: "大切にしている価値観は？",
          options: [
            { label: "自由と挑戦", axis: "fire" },
            { label: "調和と安らぎ", axis: "nature" },
          ],
        },
        {
          text: "夢を見るとしたら？",
          options: [
            { label: "大勢の人が集まる楽しい夢", axis: "light" },
            { label: "誰もいない深海や宇宙の夢", axis: "shadow" },
          ],
        },
        {
          text: "集中できる環境は？",
          options: [
            { label: "カフェや図書館など人の気配がある場所", axis: "light" },
            { label: "完全に静かな場所", axis: "ice" },
          ],
        },
        {
          text: "自分にとっての癒しは？",
          options: [
            { label: "温泉や焚き火など温かいもの", axis: "fire" },
            { label: "森の中や川のそばで過ごすこと", axis: "nature" },
          ],
        },
      ],
    };
  },

  computed: {
    bubbles() {
      return Array.from({ length: this.bubbleCount }).map(() => {
        const size = Math.random() * 8 + 4;
        const left = Math.random() * 100;
        const riseDuration = Math.random() * 4 + 6;
        const delay = Math.random() * -15;
        return {
          style: {
            width: size + "px",
            height: size + "px",
            left: left + "%",
            animationDuration: `${riseDuration}s`,
            animationDelay: `${delay}s`,
          },
        };
      });
    },

    myJellyData() {
      const s = this.scores;

      // 5軸のスコアをランク順に並べ、1位と2位を取得
      const ranked = ["fire", "ice", "light", "shadow", "nature"]
        .map((k) => ({ k, v: s[k] }))
        .sort((a, b) => b.v - a.v);

      const first = ranked[0].k;
      const second = ranked[1].k;

      // 1位と2位が同点なら辞書順で決定的に選ぶ
      const key =
        ranked[0].v === ranked[1].v
          ? [first, second].sort().join("_")
          : first + "_" + second;

      const types = {
        // ── fire 1位 ──────────────────────────────────────
        fire_ice: {
          name: "マグマクラゲ",
          desc: "熱さと冷静さが共存する。内なる炎を理性でコントロールする強者。",
          mainColor: "rgba(220,55,30,0.75)",
          lightColor: "rgba(255,140,90,0.92)",
          glowColor: "rgba(220,70,30,0.55)",
          tentacleColor: "rgba(200,60,40,0.8)",
        },
        fire_light: {
          name: "フレアクラゲ",
          desc: "情熱と明るさが爆発する太陽のような存在。場を一瞬で熱くする。",
          mainColor: "rgba(255,100,20,0.75)",
          lightColor: "rgba(255,190,100,0.92)",
          glowColor: "rgba(255,120,30,0.55)",
          tentacleColor: "rgba(255,120,40,0.8)",
        },
        fire_shadow: {
          name: "エンバークラゲ",
          desc: "外は燃えていても内側は静かな炭火。誰も知らない深い熱を持つ。",
          mainColor: "rgba(190,60,20,0.75)",
          lightColor: "rgba(250,140,80,0.9)",
          glowColor: "rgba(200,70,25,0.55)",
          tentacleColor: "rgba(180,60,30,0.8)",
        },
        fire_nature: {
          name: "ボルケーノクラゲ",
          desc: "大地のエネルギーを体内に宿す。自然と情熱が一体となった野性の化身。",
          mainColor: "rgba(200,80,10,0.75)",
          lightColor: "rgba(255,160,80,0.9)",
          glowColor: "rgba(210,90,20,0.5)",
          tentacleColor: "rgba(190,80,20,0.8)",
        },
        // ── ice 1位 ──────────────────────────────────────
        ice_fire: {
          name: "ブリザードクラゲ",
          desc: "冷静な外見の裏に激しい意志を持つ。嵐のような静けさを纏う。",
          mainColor: "rgba(100,170,230,0.75)",
          lightColor: "rgba(200,235,255,0.92)",
          glowColor: "rgba(110,180,240,0.5)",
          tentacleColor: "rgba(120,185,235,0.8)",
        },
        ice_light: {
          name: "クリスタルクラゲ",
          desc: "透明で純粋、光を屈折させて虹を生む。知性と温かさが溶け合う存在。",
          mainColor: "rgba(160,215,240,0.72)",
          lightColor: "rgba(225,248,255,0.95)",
          glowColor: "rgba(170,225,245,0.5)",
          tentacleColor: "rgba(170,220,245,0.8)",
        },
        ice_shadow: {
          name: "グレイシャークラゲ",
          desc: "氷河のように深く緩やかに進む。その静けさは孤高の哲学を宿す。",
          mainColor: "rgba(80,130,190,0.75)",
          lightColor: "rgba(170,210,245,0.92)",
          glowColor: "rgba(90,140,200,0.5)",
          tentacleColor: "rgba(90,145,200,0.8)",
        },
        ice_nature: {
          name: "フロストクラゲ",
          desc: "冬の森に降りる霜のような繊細さ。自然の静けさと知性が結晶する。",
          mainColor: "rgba(130,190,210,0.72)",
          lightColor: "rgba(210,240,250,0.92)",
          glowColor: "rgba(140,200,220,0.5)",
          tentacleColor: "rgba(140,200,220,0.8)",
        },
        // ── light 1位 ──────────────────────────────────────
        light_fire: {
          name: "サンライズクラゲ",
          desc: "朝日のように人を元気にする。明るさと行動力で周囲を引っ張る。",
          mainColor: "rgba(255,190,60,0.75)",
          lightColor: "rgba(255,240,180,0.95)",
          glowColor: "rgba(255,200,70,0.55)",
          tentacleColor: "rgba(255,200,80,0.8)",
        },
        light_ice: {
          name: "ムーンクラゲ",
          desc: "月明かりのような穏やかな存在感。深い思慮と優しさで場を包む。",
          mainColor: "rgba(190,210,240,0.72)",
          lightColor: "rgba(235,245,255,0.95)",
          glowColor: "rgba(200,220,245,0.5)",
          tentacleColor: "rgba(200,218,245,0.8)",
        },
        light_shadow: {
          name: "オーロラクラゲ",
          desc: "光と影が交差する神秘的な輝き。明るさの中に深みを宿す複雑な美。",
          mainColor: "rgba(120,200,180,0.72)",
          lightColor: "rgba(200,245,235,0.92)",
          glowColor: "rgba(130,210,190,0.5)",
          tentacleColor: "rgba(130,205,185,0.8)",
        },
        light_nature: {
          name: "サンシャインクラゲ",
          desc: "自然の恵みと人の温かさが融合。植物が光を向くように人が集まる。",
          mainColor: "rgba(220,200,60,0.72)",
          lightColor: "rgba(255,245,170,0.95)",
          glowColor: "rgba(230,210,70,0.5)",
          tentacleColor: "rgba(230,210,70,0.8)",
        },
        // ── shadow 1位 ──────────────────────────────────────
        shadow_fire: {
          name: "ダークフレームクラゲ",
          desc: "闇の中で静かに燃える炎。見えないところで情熱を蓄え続ける。",
          mainColor: "rgba(140,40,80,0.75)",
          lightColor: "rgba(230,120,150,0.9)",
          glowColor: "rgba(160,50,90,0.55)",
          tentacleColor: "rgba(150,50,85,0.8)",
        },
        shadow_ice: {
          name: "アビスクラゲ",
          desc: "深海の底で輝く神秘。深い孤独と静かな知性を兼ね備えた究極の存在。",
          mainColor: "rgba(30,45,160,0.75)",
          lightColor: "rgba(110,135,235,0.9)",
          glowColor: "rgba(45,65,180,0.55)",
          tentacleColor: "rgba(60,85,200,0.8)",
        },
        shadow_light: {
          name: "トワイライトクラゲ",
          desc: "黄昏時のような曖昧な美しさ。影の中から人の心に光を当てる。",
          mainColor: "rgba(130,80,180,0.72)",
          lightColor: "rgba(220,180,255,0.92)",
          glowColor: "rgba(150,90,200,0.5)",
          tentacleColor: "rgba(150,95,200,0.8)",
        },
        shadow_nature: {
          name: "インククラゲ",
          desc: "深い森の夜のような静けさ。自然の神秘と孤独な内省が交わる場所にいる。",
          mainColor: "rgba(50,70,60,0.78)",
          lightColor: "rgba(120,160,130,0.9)",
          glowColor: "rgba(60,90,70,0.55)",
          tentacleColor: "rgba(70,100,80,0.8)",
        },
        // ── nature 1位 ──────────────────────────────────────
        nature_fire: {
          name: "ワイルドクラゲ",
          desc: "野生の炎と大地のエネルギーが共鳴する。原初の生命力を持つ者。",
          mainColor: "rgba(150,110,40,0.75)",
          lightColor: "rgba(230,200,120,0.9)",
          glowColor: "rgba(160,120,45,0.55)",
          tentacleColor: "rgba(160,120,50,0.8)",
        },
        nature_ice: {
          name: "モスクラゲ",
          desc: "苔と氷が共存する高山のような静寂。知性と自然が静かに融合する。",
          mainColor: "rgba(80,140,100,0.72)",
          lightColor: "rgba(175,225,185,0.92)",
          glowColor: "rgba(90,150,110,0.5)",
          tentacleColor: "rgba(90,150,110,0.8)",
        },
        nature_light: {
          name: "ブルームクラゲ",
          desc: "花が咲き乱れるような明るい生命感。自然と繋がりの中で輝く存在。",
          mainColor: "rgba(120,185,90,0.72)",
          lightColor: "rgba(210,245,180,0.92)",
          glowColor: "rgba(130,195,100,0.5)",
          tentacleColor: "rgba(130,195,100,0.8)",
        },
        nature_shadow: {
          name: "ディープフォレストクラゲ",
          desc: "誰も踏み込んだことのない深い森の奥に宿る。孤独と自然が溶け合う。",
          mainColor: "rgba(40,90,55,0.78)",
          lightColor: "rgba(110,175,120,0.9)",
          glowColor: "rgba(50,100,65,0.55)",
          tentacleColor: "rgba(55,105,70,0.8)",
        },
        // ── 同点・全方位（辞書順キー）──────────────────────────
        fire_ice_tie: {
          // fire_ice（同点）はすでにfire_iceが存在するので辞書順で同じ
          name: "マグマクラゲ",
          desc: "熱さと冷静さが共存する。",
          mainColor: "rgba(220,55,30,0.75)",
          lightColor: "rgba(255,140,90,0.92)",
          glowColor: "rgba(220,70,30,0.55)",
          tentacleColor: "rgba(200,60,40,0.8)",
        },
        // 全スコア0またはすべて同点
        default: {
          name: "パールクラゲ",
          desc: "すべての属性がバランスよく輝く。可能性に満ちた真珠のような存在。",
          mainColor: "rgba(210,205,200,0.72)",
          lightColor: "rgba(255,252,248,0.95)",
          glowColor: "rgba(215,208,200,0.5)",
          tentacleColor: "rgba(205,198,192,0.8)",
        },
      };

      const data =
        types[key] ?? types[second + "_" + first] ?? types["default"];
      return { ...data, first, second, ...s };
    },

    myJellyStyle() {
      const { glowColor } = this.myJellyData;
      return {
        filter: `drop-shadow(0 0 18px ${glowColor})`,
      };
    },

    myJellyDomeStyle() {
      const { fire, ice } = this.scores;
      const { mainColor, lightColor } = this.myJellyData;
      const w = Math.max(80, Math.min(140, 110 + (fire - ice) * 6));
      const h = Math.max(55, Math.min(100, 72 + (ice - fire) * 5));
      return {
        width: w + "px",
        height: h + "px",
        background: `radial-gradient(ellipse at 38% 32%, ${lightColor}, ${mainColor})`,
      };
    },

    myJellyInnerStyle() {
      const { fire, ice } = this.scores;
      const w = Math.max(50, Math.min(90, 68 + (fire - ice) * 3));
      const h = Math.max(30, Math.min(58, 42 + (ice - fire) * 3));
      return {
        width: w + "px",
        height: h + "px",
        background: `radial-gradient(ellipse, rgba(255,255,255,0.18), transparent 70%)`,
        borderTop: `1px solid rgba(255,255,255,0.25)`,
      };
    },

    myJellyTentacles() {
      const { light, nature } = this.scores;
      const { tentacleColor } = this.myJellyData;
      const count = Math.min(11, 4 + light + nature);
      return Array.from({ length: count }, (_, i) => {
        const len = 45 + light * 6;
        const delay = i * 0.16;
        const width = 1.4 + nature * 0.15;
        return {
          height: len + "px",
          width: width + "px",
          background: `linear-gradient(to bottom, ${tentacleColor}, transparent)`,
          animationDelay: delay + "s",
          animationDuration: 2.8 - nature * 0.1 + "s",
        };
      });
    },

    catalogJellies() {
      const axisLabel = {
        fire: "🔥炎",
        ice: "❄️氷",
        light: "☀️光",
        shadow: "🌑影",
        nature: "🌿自然",
      };
      const allTypes = [
        {
          key: "fire_ice",
          name: "マグマクラゲ",
          first: "fire",
          second: "ice",
          mainColor: "rgba(220,55,30,0.75)",
          lightColor: "rgba(255,140,90,0.92)",
          glowColor: "rgba(220,70,30,0.55)",
          tentacleColor: "rgba(200,60,40,0.8)",
          tentacleCount: 7,
        },
        {
          key: "fire_light",
          name: "フレアクラゲ",
          first: "fire",
          second: "light",
          mainColor: "rgba(255,100,20,0.75)",
          lightColor: "rgba(255,190,100,0.92)",
          glowColor: "rgba(255,120,30,0.55)",
          tentacleColor: "rgba(255,120,40,0.8)",
          tentacleCount: 8,
        },
        {
          key: "fire_shadow",
          name: "エンバークラゲ",
          first: "fire",
          second: "shadow",
          mainColor: "rgba(190,60,20,0.75)",
          lightColor: "rgba(250,140,80,0.9)",
          glowColor: "rgba(200,70,25,0.55)",
          tentacleColor: "rgba(180,60,30,0.8)",
          tentacleCount: 6,
        },
        {
          key: "fire_nature",
          name: "ボルケーノクラゲ",
          first: "fire",
          second: "nature",
          mainColor: "rgba(200,80,10,0.75)",
          lightColor: "rgba(255,160,80,0.9)",
          glowColor: "rgba(210,90,20,0.5)",
          tentacleColor: "rgba(190,80,20,0.8)",
          tentacleCount: 8,
        },
        {
          key: "ice_fire",
          name: "ブリザードクラゲ",
          first: "ice",
          second: "fire",
          mainColor: "rgba(100,170,230,0.75)",
          lightColor: "rgba(200,235,255,0.92)",
          glowColor: "rgba(110,180,240,0.5)",
          tentacleColor: "rgba(120,185,235,0.8)",
          tentacleCount: 7,
        },
        {
          key: "ice_light",
          name: "クリスタルクラゲ",
          first: "ice",
          second: "light",
          mainColor: "rgba(160,215,240,0.72)",
          lightColor: "rgba(225,248,255,0.95)",
          glowColor: "rgba(170,225,245,0.5)",
          tentacleColor: "rgba(170,220,245,0.8)",
          tentacleCount: 9,
        },
        {
          key: "ice_shadow",
          name: "グレイシャークラゲ",
          first: "ice",
          second: "shadow",
          mainColor: "rgba(80,130,190,0.75)",
          lightColor: "rgba(170,210,245,0.92)",
          glowColor: "rgba(90,140,200,0.5)",
          tentacleColor: "rgba(90,145,200,0.8)",
          tentacleCount: 6,
        },
        {
          key: "ice_nature",
          name: "フロストクラゲ",
          first: "ice",
          second: "nature",
          mainColor: "rgba(130,190,210,0.72)",
          lightColor: "rgba(210,240,250,0.92)",
          glowColor: "rgba(140,200,220,0.5)",
          tentacleColor: "rgba(140,200,220,0.8)",
          tentacleCount: 8,
        },
        {
          key: "light_fire",
          name: "サンライズクラゲ",
          first: "light",
          second: "fire",
          mainColor: "rgba(255,190,60,0.75)",
          lightColor: "rgba(255,240,180,0.95)",
          glowColor: "rgba(255,200,70,0.55)",
          tentacleColor: "rgba(255,200,80,0.8)",
          tentacleCount: 9,
        },
        {
          key: "light_ice",
          name: "ムーンクラゲ",
          first: "light",
          second: "ice",
          mainColor: "rgba(190,210,240,0.72)",
          lightColor: "rgba(235,245,255,0.95)",
          glowColor: "rgba(200,220,245,0.5)",
          tentacleColor: "rgba(200,218,245,0.8)",
          tentacleCount: 8,
        },
        {
          key: "light_shadow",
          name: "オーロラクラゲ",
          first: "light",
          second: "shadow",
          mainColor: "rgba(120,200,180,0.72)",
          lightColor: "rgba(200,245,235,0.92)",
          glowColor: "rgba(130,210,190,0.5)",
          tentacleColor: "rgba(130,205,185,0.8)",
          tentacleCount: 8,
        },
        {
          key: "light_nature",
          name: "サンシャインクラゲ",
          first: "light",
          second: "nature",
          mainColor: "rgba(220,200,60,0.72)",
          lightColor: "rgba(255,245,170,0.95)",
          glowColor: "rgba(230,210,70,0.5)",
          tentacleColor: "rgba(230,210,70,0.8)",
          tentacleCount: 9,
        },
        {
          key: "shadow_fire",
          name: "ダークフレームクラゲ",
          first: "shadow",
          second: "fire",
          mainColor: "rgba(140,40,80,0.75)",
          lightColor: "rgba(230,120,150,0.9)",
          glowColor: "rgba(160,50,90,0.55)",
          tentacleColor: "rgba(150,50,85,0.8)",
          tentacleCount: 6,
        },
        {
          key: "shadow_ice",
          name: "アビスクラゲ",
          first: "shadow",
          second: "ice",
          mainColor: "rgba(30,45,160,0.75)",
          lightColor: "rgba(110,135,235,0.9)",
          glowColor: "rgba(45,65,180,0.55)",
          tentacleColor: "rgba(60,85,200,0.8)",
          tentacleCount: 6,
        },
        {
          key: "shadow_light",
          name: "トワイライトクラゲ",
          first: "shadow",
          second: "light",
          mainColor: "rgba(130,80,180,0.72)",
          lightColor: "rgba(220,180,255,0.92)",
          glowColor: "rgba(150,90,200,0.5)",
          tentacleColor: "rgba(150,95,200,0.8)",
          tentacleCount: 8,
        },
        {
          key: "shadow_nature",
          name: "インククラゲ",
          first: "shadow",
          second: "nature",
          mainColor: "rgba(50,70,60,0.78)",
          lightColor: "rgba(120,160,130,0.9)",
          glowColor: "rgba(60,90,70,0.55)",
          tentacleColor: "rgba(70,100,80,0.8)",
          tentacleCount: 7,
        },
        {
          key: "nature_fire",
          name: "ワイルドクラゲ",
          first: "nature",
          second: "fire",
          mainColor: "rgba(150,110,40,0.75)",
          lightColor: "rgba(230,200,120,0.9)",
          glowColor: "rgba(160,120,45,0.55)",
          tentacleColor: "rgba(160,120,50,0.8)",
          tentacleCount: 8,
        },
        {
          key: "nature_ice",
          name: "モスクラゲ",
          first: "nature",
          second: "ice",
          mainColor: "rgba(80,140,100,0.72)",
          lightColor: "rgba(175,225,185,0.92)",
          glowColor: "rgba(90,150,110,0.5)",
          tentacleColor: "rgba(90,150,110,0.8)",
          tentacleCount: 7,
        },
        {
          key: "nature_light",
          name: "ブルームクラゲ",
          first: "nature",
          second: "light",
          mainColor: "rgba(120,185,90,0.72)",
          lightColor: "rgba(210,245,180,0.92)",
          glowColor: "rgba(130,195,100,0.5)",
          tentacleColor: "rgba(130,195,100,0.8)",
          tentacleCount: 9,
        },
        {
          key: "nature_shadow",
          name: "ディープフォレストクラゲ",
          first: "nature",
          second: "shadow",
          mainColor: "rgba(40,90,55,0.78)",
          lightColor: "rgba(110,175,120,0.9)",
          glowColor: "rgba(50,100,65,0.55)",
          tentacleColor: "rgba(55,105,70,0.8)",
          tentacleCount: 7,
        },
        {
          key: "default",
          name: "パールクラゲ",
          first: "",
          second: "",
          mainColor: "rgba(210,205,200,0.72)",
          lightColor: "rgba(255,252,248,0.95)",
          glowColor: "rgba(215,208,200,0.5)",
          tentacleColor: "rgba(205,198,192,0.8)",
          tentacleCount: 7,
        },
      ];
      return allTypes
        .filter((j) => j.key !== "default")
        .map((j) => ({
          ...j,
          axisLabel: axisLabel[j.first] + " × " + axisLabel[j.second],
        }));
    },
  },

  methods: {
    startFly() {
      // 30問からランダムに10問抽出
      const shuffled = [...this.allQuestions].sort(() => Math.random() - 0.5);
      this.activeQuestions = shuffled.slice(0, 10);

      this.flying = true;
      setTimeout(() => {
        this.phase = "flash";
        setTimeout(() => {
          this.phase = "quiz";
        }, 500);
      }, 900);
    },

    answer(optIndex) {
      const opt = this.activeQuestions[this.currentQ].options[optIndex];
      this.scores[opt.axis]++;

      if (this.currentQ < this.activeQuestions.length - 1) {
        this.currentQ++;
      } else {
        this.finishQuiz();
      }
    },

    finishQuiz() {
      // ホワイトフラッシュして深海へ戻る
      this.phase = "returning";
      setTimeout(() => {
        this.phase = "sea_result";
        setTimeout(() => {
          this.jellyVisible = true;
        }, 300);
      }, 800);
    },

    reset() {
      this.jellyVisible = false;
      this.showCatalog = false;
      this.phase = "sea";
      this.flying = false;
      this.currentQ = 0;
      this.activeQuestions = [];
      this.scores = { fire: 0, ice: 0, light: 0, shadow: 0, nature: 0 };
    },
  },

  mounted() {
    this.timer = setInterval(() => {
      if (this.bubbleCount > 0) this.bubbleCount--;
      else clearInterval(this.timer);
    }, 86400000);
  },

  beforeUnmount() {
    clearInterval(this.timer);
  },
};
</script>

<style scoped>
.root {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}

/* ===== 深海背景 ===== */
.bubble-container {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, #001a2a, #000d1a);
  transition: opacity 0.6s ease;
}
.bubble-container.fade-out {
  opacity: 0;
  pointer-events: none;
}

.counter {
  position: absolute;
  top: 16px;
  right: 20px;
  color: rgba(255, 255, 255, 0.45);
  font-size: 13px;
  z-index: 10;
  font-family: sans-serif;
}

/* ===== タイトル ===== */
.title {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  display: flex;
  gap: 4px;
  z-index: 10;
  pointer-events: none;
}

.title-char {
  font-size: 96px;
  font-weight: 700;
  font-family: serif;
  color: rgba(255, 255, 255, 0.15);
  text-shadow: 0 0 30px rgba(100, 200, 255, 0.4),
    0 0 60px rgba(100, 200, 255, 0.15);
  letter-spacing: 0.05em;
  animation: float-char ease-in-out infinite 3s;
  will-change: transform;
}

@keyframes float-char {
  0% {
    transform: translateY(0px) rotate(-1deg);
  }
  30% {
    transform: translateY(-12px) rotate(1deg);
  }
  60% {
    transform: translateY(-6px) rotate(-0.5deg);
  }
  100% {
    transform: translateY(0px) rotate(-1deg);
  }
}

/* ===== 気泡 ===== */
.bubble {
  position: absolute;
  top: 110vh;
  border-radius: 50%;
  background: radial-gradient(
    circle at 35% 35%,
    rgba(255, 255, 255, 0.85),
    rgba(180, 220, 255, 0.3) 50%,
    rgba(100, 180, 255, 0.05)
  );
  box-shadow: inset -2px -2px 4px rgba(255, 255, 255, 0.4),
    0 0 8px rgba(100, 200, 255, 0.3);
  will-change: transform, opacity;
  animation: rise-drift linear infinite;
}

@keyframes rise-drift {
  0% {
    transform: translateY(0) translateX(0) scale(1);
    opacity: 0;
  }
  5% {
    opacity: 0.8;
  }
  50% {
    transform: translateY(-55vh) translateX(12px) scale(0.75);
  }
  90% {
    opacity: 0.5;
  }
  100% {
    transform: translateY(-120vh) translateX(0) scale(0.4);
    opacity: 0;
  }
}

/* ===== CTA クラゲ（一周アニメーション） ===== */
.cta-jelly {
  position: absolute;
  bottom: 160px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 20;
  animation: float-jelly ease-in-out infinite 2.8s;
}
.cta-jelly.fly-away {
  animation: jelly-fly-up 0.9s ease-in forwards;
}

@keyframes jelly-fly-up {
  0% {
    transform: translateX(-50%) translateY(0) scale(1);
    opacity: 1;
  }
  60% {
    transform: translateX(-50%) translateY(-60vh) scale(0.8);
    opacity: 0.9;
  }
  100% {
    transform: translateX(-50%) translateY(-130vh) scale(0.5);
    opacity: 0;
  }
}

/* ===== CTA ボタン ===== */
.cta-area {
  position: absolute;
  bottom: 60px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 20;
  transition: opacity 0.4s ease 0.3s;
}
.cta-area.fade-out-btn {
  opacity: 0;
  pointer-events: none;
}

.cta-btn {
  padding: 12px 28px;
  border: 1.5px solid rgba(150, 220, 255, 0.6);
  background: rgba(100, 180, 255, 0.1);
  color: rgba(200, 240, 255, 0.9);
  font-size: 15px;
  font-family: sans-serif;
  border-radius: 40px;
  cursor: pointer;
  letter-spacing: 0.08em;
  transition: background 0.2s, transform 0.15s;
}
.cta-btn:hover {
  background: rgba(100, 180, 255, 0.22);
  transform: scale(1.04);
}
.cta-btn:active {
  transform: scale(0.97);
}

/* ===== CSS クラゲ共通 ===== */
.jelly-css {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
}

/* プレビュー用（CTAエリアの小さいクラゲ） */
.jelly-preview .jelly-dome {
  width: 72px;
  height: 48px;
  border-radius: 50% 50% 30% 30% / 60% 60% 40% 40%;
  background: radial-gradient(
    ellipse at 38% 32%,
    rgba(180, 230, 255, 0.88),
    rgba(80, 160, 220, 0.5)
  );
  box-shadow: inset 0 -3px 8px rgba(255, 255, 255, 0.2);
}
.jelly-preview .jelly-inner {
  width: 44px;
  height: 26px;
  border-radius: 50%;
  background: radial-gradient(
    ellipse,
    rgba(255, 255, 255, 0.2),
    transparent 70%
  );
  margin-top: -20px;
  border-top: 1px solid rgba(255, 255, 255, 0.3);
}
.jelly-preview .jelly-tentacles {
  display: flex;
  gap: 5px;
  margin-top: 2px;
}
.jelly-preview .tentacle {
  width: 1.5px;
  height: 28px;
  background: linear-gradient(to bottom, rgba(150, 210, 255, 0.7), transparent);
  border-radius: 2px;
  animation: tentacle-wave ease-in-out infinite;
  animation-duration: 2.6s;
}

/* ===== 自分のクラゲ（泳ぐ） ===== */
.my-jelly-wrap {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) scale(0.3);
  opacity: 0;
  transition: transform 1.2s cubic-bezier(0.2, 0.8, 0.3, 1), opacity 1s ease;
  z-index: 20;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
  animation: swim-idle ease-in-out infinite 4s;
  animation-play-state: paused;
}
.my-jelly-wrap.swim-in {
  transform: translate(-50%, -50%) scale(1);
  opacity: 1;
  animation-play-state: running;
}

@keyframes swim-idle {
  0% {
    margin-top: 0px;
  }
  40% {
    margin-top: -20px;
  }
  70% {
    margin-top: -10px;
  }
  100% {
    margin-top: 0px;
  }
}

.my-jelly {
  animation: jelly-pulse ease-in-out infinite 3s;
}

@keyframes jelly-pulse {
  0% {
    transform: scaleX(1) scaleY(1);
  }
  40% {
    transform: scaleX(1.06) scaleY(0.94);
  }
  70% {
    transform: scaleX(0.97) scaleY(1.04);
  }
  100% {
    transform: scaleX(1) scaleY(1);
  }
}

.jelly-dome {
  border-radius: 50% 50% 30% 30% / 60% 60% 40% 40%;
  box-shadow: inset 0 -4px 12px rgba(255, 255, 255, 0.15);
}

.jelly-inner {
  border-radius: 50%;
  pointer-events: none;
}

.jelly-tentacles {
  display: flex;
  gap: 7px;
  margin-top: 3px;
}

.tentacle {
  border-radius: 2px;
  animation: tentacle-wave ease-in-out infinite;
}

@keyframes tentacle-wave {
  0% {
    transform: rotate(-6deg) scaleY(1);
  }
  50% {
    transform: rotate(6deg) scaleY(1.05);
  }
  100% {
    transform: rotate(-6deg) scaleY(1);
  }
}

/* ラベル */
.jelly-label {
  text-align: center;
  font-family: sans-serif;
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 0.8s ease 0.6s, transform 0.8s ease 0.6s;
}
.jelly-label.show {
  opacity: 1;
  transform: translateY(0);
}
.jelly-label-name {
  display: block;
  font-size: 28px;
  font-weight: 700;
  color: rgba(255, 255, 255, 0.85);
  letter-spacing: 0.04em;
  margin-bottom: 8px;
  text-shadow: 0 0 20px rgba(150, 220, 255, 0.6);
}
.jelly-label-desc {
  display: block;
  font-size: 14px;
  color: rgba(180, 220, 255, 0.65);
  line-height: 1.7;
  margin-bottom: 20px;
}
.retry-btn {
  padding: 10px 28px;
  border: 1px solid rgba(150, 220, 255, 0.45);
  background: rgba(100, 180, 255, 0.08);
  color: rgba(200, 240, 255, 0.8);
  border-radius: 40px;
  font-size: 13px;
  font-family: sans-serif;
  cursor: pointer;
  letter-spacing: 0.06em;
  transition: background 0.2s, transform 0.15s;
}
.retry-btn:hover {
  background: rgba(100, 180, 255, 0.2);
  transform: scale(1.04);
}

/* ===== クイズ画面 ===== */
.quiz-screen {
  position: absolute;
  animation: fade-in 0.5s ease forwards;
  inset: 0;
  background: #f7f8fc;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 40;
  font-family: sans-serif;
  opacity: 0;
}

@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.quiz-card {
  width: min(480px, 90vw);
  background: #fff;
  border-radius: 20px;
  padding: 36px 32px;
  box-shadow: 0 8px 40px rgba(0, 0, 0, 0.08);
}

.quiz-progress {
  height: 4px;
  background: #e8eaf0;
  border-radius: 4px;
  margin-bottom: 20px;
  overflow: hidden;
}
.quiz-progress-bar {
  height: 100%;
  background: linear-gradient(to right, #60b0f0, #a080e0);
  border-radius: 4px;
  transition: width 0.4s ease;
}

.quiz-num {
  font-size: 13px;
  color: #aaa;
  margin: 0 0 12px;
}
.quiz-text {
  font-size: 20px;
  color: #222;
  font-weight: 500;
  margin: 0 0 28px;
  line-height: 1.6;
}

.quiz-options {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.quiz-opt {
  padding: 14px 20px;
  border: 1.5px solid #dde0ea;
  background: #fff;
  border-radius: 12px;
  font-size: 15px;
  color: #333;
  cursor: pointer;
  text-align: left;
  transition: border-color 0.15s, background 0.15s, transform 0.1s;
}
.quiz-opt:hover {
  border-color: #80b8f0;
  background: #f0f6ff;
  transform: translateX(4px);
}
.quiz-opt:active {
  transform: scale(0.98);
}

.slide-enter-active,
.slide-leave-active {
  transition: all 0.28s ease;
}
.slide-enter-from {
  opacity: 0;
  transform: translateX(36px);
}
.slide-leave-to {
  opacity: 0;
  transform: translateX(-36px);
}

/* ===== 結果ボタン群 ===== */
.result-btns {
  display: flex;
  gap: 12px;
  justify-content: center;
  flex-wrap: wrap;
}
.catalog-btn {
  padding: 10px 22px;
  border: 1px solid rgba(150, 220, 255, 0.5);
  background: rgba(100, 180, 255, 0.12);
  color: rgba(200, 240, 255, 0.85);
  border-radius: 40px;
  font-size: 13px;
  font-family: sans-serif;
  cursor: pointer;
  letter-spacing: 0.06em;
  transition: background 0.2s, transform 0.15s;
}
.catalog-btn:hover {
  background: rgba(100, 180, 255, 0.25);
  transform: scale(1.04);
}

/* ===== カタログモーダル ===== */
.catalog-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 10, 20, 0.85);
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
  backdrop-filter: blur(6px);
}
.catalog-panel {
  width: min(900px, 96vw);
  max-height: 88vh;
  background: #020f1c;
  border: 1px solid rgba(100, 180, 255, 0.2);
  border-radius: 20px;
  padding: 28px 24px 32px;
  overflow-y: auto;
  position: relative;
  font-family: sans-serif;
}
.catalog-close {
  position: absolute;
  top: 16px;
  right: 18px;
  background: none;
  border: none;
  color: rgba(200, 230, 255, 0.6);
  font-size: 18px;
  cursor: pointer;
  transition: color 0.15s;
}
.catalog-close:hover {
  color: rgba(200, 230, 255, 0.95);
}
.catalog-title {
  font-size: 22px;
  font-weight: 600;
  color: rgba(220, 245, 255, 0.9);
  margin: 0 0 4px;
  text-align: center;
}
.catalog-sub {
  font-size: 13px;
  color: rgba(150, 200, 240, 0.55);
  text-align: center;
  margin: 0 0 24px;
}
.catalog-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
  gap: 16px;
}
.catalog-card {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(100, 180, 255, 0.12);
  border-radius: 14px;
  padding: 14px 10px 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  position: relative;
  transition: background 0.2s, border-color 0.2s;
}
.catalog-card:hover {
  background: rgba(100, 180, 255, 0.08);
  border-color: rgba(100, 180, 255, 0.3);
}
.catalog-card.is-yours {
  border-color: rgba(150, 220, 255, 0.6);
  background: rgba(100, 180, 255, 0.1);
}
.catalog-jelly {
  display: flex;
  flex-direction: column;
  align-items: center;
}
.catalog-dome {
  width: 56px;
  height: 38px;
  border-radius: 50% 50% 30% 30% / 60% 60% 40% 40%;
}
.catalog-tentacles {
  display: flex;
  gap: 4px;
  margin-top: 2px;
}
.catalog-tentacle {
  width: 1.5px;
  height: 22px;
  border-radius: 2px;
  animation: tentacle-wave ease-in-out infinite 2.6s;
}
.catalog-name {
  font-size: 11px;
  font-weight: 600;
  color: rgba(220, 240, 255, 0.9);
  text-align: center;
  margin: 0;
  line-height: 1.4;
}
.catalog-axes {
  font-size: 10px;
  color: rgba(150, 200, 240, 0.55);
  text-align: center;
  margin: 0;
}
.catalog-yours {
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(100, 200, 255, 0.85);
  color: #001a2a;
  font-size: 10px;
  font-weight: 700;
  padding: 2px 8px;
  border-radius: 20px;
  white-space: nowrap;
}

.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.3s ease;
}
.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
}
</style>
