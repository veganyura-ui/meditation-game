<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>15초 감각 집중 게임</title>
  <style>
    /* 전체 화면의 기본 스타일입니다. */
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: "Apple SD Gothic Neo", "Noto Sans KR", system-ui, sans-serif;
      color: #3f352d;
      background:
        radial-gradient(circle at top left, rgba(244, 210, 165, 0.35), transparent 30%),
        linear-gradient(145deg, #fff8ec 0%, #f7ead8 52%, #efe2d0 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    /* 앱 전체를 감싸는 영역입니다. */
    .app {
      width: min(100%, 720px);
      min-height: min(760px, calc(100vh - 40px));
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* 각 화면에 공통으로 적용되는 패널입니다. */
    .screen {
      width: 100%;
      display: none;
      background: rgba(255, 252, 245, 0.82);
      border: 1px solid rgba(142, 112, 80, 0.16);
      border-radius: 28px;
      box-shadow: 0 24px 70px rgba(97, 73, 48, 0.14);
      padding: clamp(28px, 6vw, 56px);
      text-align: center;
    }

    /* active 클래스가 붙은 화면만 보이게 합니다. */
    .screen.active {
      display: block;
      animation: fadeIn 0.45s ease;
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    h1,
    h2 {
      margin: 0;
      line-height: 1.25;
      letter-spacing: 0;
    }

    h1 {
      font-size: clamp(34px, 8vw, 58px);
      color: #4e3d30;
    }

    h2 {
      font-size: clamp(28px, 6vw, 42px);
      color: #544235;
    }

    p {
      margin: 18px auto 0;
      max-width: 560px;
      font-size: clamp(18px, 4.4vw, 23px);
      line-height: 1.65;
      color: #6a594a;
    }

    .small-text {
      font-size: clamp(16px, 4vw, 19px);
      color: #806d5c;
    }

    /* 주요 버튼 스타일입니다. */
    button {
      border: 0;
      font: inherit;
      cursor: pointer;
    }

    .primary-button {
      margin-top: 34px;
      min-width: 190px;
      min-height: 62px;
      padding: 16px 30px;
      border-radius: 999px;
      background: #bf7658;
      color: #fffdf8;
      font-size: clamp(19px, 4.6vw, 23px);
      font-weight: 700;
      box-shadow: 0 14px 24px rgba(148, 83, 57, 0.24);
      transition: transform 0.2s ease, background 0.2s ease, box-shadow 0.2s ease;
    }

    .primary-button:hover {
      background: #ad674d;
      transform: translateY(-2px);
      box-shadow: 0 18px 28px rgba(148, 83, 57, 0.28);
    }

    .primary-button:active {
      transform: translateY(0);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
      margin-top: 30px;
    }

    .choice-button,
    .tag {
      min-height: 58px;
      border-radius: 20px;
      padding: 14px 16px;
      background: #fff7ea;
      border: 1px solid rgba(128, 99, 69, 0.18);
      color: #5c493b;
      font-size: clamp(17px, 4vw, 21px);
      font-weight: 700;
      transition: transform 0.18s ease, background 0.18s ease, border-color 0.18s ease;
    }

    .choice-button:hover,
    .tag:hover {
      background: #f8e6cf;
      border-color: rgba(170, 111, 72, 0.45);
      transform: translateY(-2px);
    }

    .tag-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
      margin-top: 28px;
    }

    .tag {
      cursor: default;
    }

    .count-number {
      margin: 34px auto 18px;
      width: clamp(160px, 45vw, 230px);
      height: clamp(160px, 45vw, 230px);
      border-radius: 50%;
      background: linear-gradient(145deg, #fff2de, #f1c9a7);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #7d4934;
      font-size: clamp(78px, 22vw, 130px);
      font-weight: 800;
      box-shadow: inset 0 0 28px rgba(255, 255, 255, 0.65), 0 22px 42px rgba(125, 83, 52, 0.18);
    }

    .selected-part {
      display: inline-block;
      margin-top: 18px;
      padding: 9px 18px;
      border-radius: 999px;
      background: #ead8bf;
      color: #5c493b;
      font-size: 18px;
      font-weight: 700;
    }

    .checkbox-list {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      margin-top: 28px;
      text-align: left;
    }

    .checkbox-item {
      display: flex;
      align-items: center;
      gap: 10px;
      min-height: 56px;
      padding: 14px;
      border-radius: 18px;
      background: #fff7ea;
      border: 1px solid rgba(128, 99, 69, 0.16);
      font-size: clamp(16px, 3.9vw, 20px);
      color: #59483b;
    }

    .checkbox-item input {
      width: 22px;
      height: 22px;
      accent-color: #bf7658;
      flex: 0 0 auto;
    }

    textarea {
      width: 100%;
      min-height: 90px;
      margin-top: 20px;
      padding: 18px;
      border: 1px solid rgba(128, 99, 69, 0.22);
      border-radius: 18px;
      resize: vertical;
      background: #fffdf8;
      color: #4c3f35;
      font: inherit;
      font-size: clamp(17px, 4vw, 20px);
      line-height: 1.45;
      outline: none;
    }

    textarea:focus {
      border-color: rgba(191, 118, 88, 0.75);
      box-shadow: 0 0 0 4px rgba(191, 118, 88, 0.12);
    }

    .result-box {
      margin-top: 28px;
      padding: 22px;
      border-radius: 22px;
      background: #fff7ea;
      border: 1px solid rgba(128, 99, 69, 0.16);
      text-align: left;
    }

    .result-box strong {
      color: #7d4934;
    }

    .result-box p {
      margin: 10px 0 0;
      max-width: none;
      font-size: clamp(17px, 4vw, 20px);
    }

    .feedback-list {
      margin: 26px 0 0;
      padding: 0;
      list-style: none;
    }

    .feedback-list li {
      margin-top: 12px;
      padding: 16px;
      border-radius: 18px;
      background: rgba(232, 207, 177, 0.55);
      color: #574638;
      font-size: clamp(17px, 4vw, 20px);
      line-height: 1.55;
    }

    @media (max-width: 620px) {
      body {
        padding: 12px;
      }

      .app {
        min-height: calc(100vh - 24px);
      }

      .screen {
        border-radius: 22px;
      }

      .grid,
      .checkbox-list {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <main class="app">
    <!-- 1. 첫 화면 -->
    <section id="start-screen" class="screen active">
      <h1>15초 감각 집중 게임</h1>
      <p>숫자를 세며 몸의 느낌을 조용히 알아차려 보세요.</p>
      <button class="primary-button" id="start-button">시작하기</button>
    </section>

    <!-- 2. 신체 부위 선택 화면 -->
    <section id="part-screen" class="screen">
      <h2>오늘 느껴볼 부위를 골라보세요</h2>
      <p class="small-text">가장 먼저 떠오르는 곳을 편하게 선택하면 됩니다.</p>
      <div class="grid" id="body-part-list"></div>
    </section>

    <!-- 3. 감각 예시 안내 화면 -->
    <section id="example-screen" class="screen">
      <h2>이런 감각을 느낄 수 있어요</h2>
      <span class="selected-part" id="example-selected-part"></span>
      <div class="tag-list" id="example-list"></div>
      <p>느낌이 선명하지 않아도 괜찮아요. 아무 느낌 없음도 중요한 감각입니다.</p>
      <button class="primary-button" id="begin-training-button">15초 시작</button>
    </section>

    <!-- 4. 15초 훈련 화면 -->
    <section id="training-screen" class="screen">
      <h2>천천히 느껴보세요</h2>
      <p>눈을 감고 숫자를 마음속으로 세며 선택한 부위를 느껴보세요.</p>
      <span class="selected-part" id="training-selected-part"></span>
      <div class="count-number" id="count-number">1</div>
      <p class="small-text">알림음이 들리면 눈을 천천히 떠도 좋아요.</p>
    </section>

    <!-- 5. 결과 입력 화면 -->
    <section id="input-screen" class="screen">
      <h2>무엇을 알아차렸나요?</h2>
      <p class="small-text">여러 개를 골라도 괜찮습니다.</p>
      <form id="result-form">
        <div class="checkbox-list" id="feeling-list"></div>
        <textarea id="memo" placeholder="몸에서 기억나는 느낌을 한 줄로 적어보세요."></textarea>
        <button class="primary-button" type="submit">결과 보기</button>
      </form>
    </section>

    <!-- 6. 결과 화면 -->
    <section id="result-screen" class="screen">
      <h2>오늘의 감각 기록</h2>
      <div class="result-box">
        <p><strong>선택한 부위:</strong> <span id="result-part"></span></p>
        <p><strong>느낀 감각:</strong> <span id="result-feelings"></span></p>
        <p><strong>메모:</strong> <span id="result-memo"></span></p>
      </div>
      <ul class="feedback-list">
        <li>잘했어요. 느낀 것보다 알아차린 것이 더 중요해요.</li>
        <li>아무 느낌이 없어도 괜찮아요. 몸을 향해 주의를 돌린 것만으로 훈련이 시작되었습니다.</li>
        <li>오늘의 15초가 몸과 다시 연결되는 작은 시작입니다.</li>
      </ul>
      <button class="primary-button" id="restart-button">다시 하기</button>
    </section>
  </main>

  <script>
    // 화면에서 사용할 선택지 목록입니다.
    const bodyParts = ["얼굴", "목", "어깨", "가슴", "배", "손", "발", "등", "전신"];
    const examples = ["따뜻함", "차가움", "저림", "무거움", "가벼움", "맥박", "긴장", "이완", "아무 느낌 없음"];
    const feelings = [
      "따뜻했어요",
      "차가웠어요",
      "저렸어요",
      "무거웠어요",
      "가벼웠어요",
      "맥박이 느껴졌어요",
      "긴장이 느껴졌어요",
      "이완됐어요",
      "잘 모르겠어요",
      "아무 느낌 없었어요"
    ];

    // 현재 사용자가 선택한 신체 부위를 저장합니다.
    let selectedPart = "";
    let timerId = null;

    // 자주 사용하는 HTML 요소를 변수로 저장합니다.
    const screens = document.querySelectorAll(".screen");
    const startButton = document.querySelector("#start-button");
    const bodyPartList = document.querySelector("#body-part-list");
    const exampleList = document.querySelector("#example-list");
    const feelingList = document.querySelector("#feeling-list");
    const beginTrainingButton = document.querySelector("#begin-training-button");
    const countNumber = document.querySelector("#count-number");
    const resultForm = document.querySelector("#result-form");
    const memoInput = document.querySelector("#memo");
    const restartButton = document.querySelector("#restart-button");

    // 원하는 화면 하나만 보이게 하는 함수입니다.
    function showScreen(screenId) {
      screens.forEach(function(screen) {
        screen.classList.remove("active");
      });
      document.querySelector("#" + screenId).classList.add("active");
    }

    // 신체 부위 버튼을 화면에 만듭니다.
    function makeBodyPartButtons() {
      bodyParts.forEach(function(part) {
        const button = document.createElement("button");
        button.type = "button";
        button.className = "choice-button";
        button.textContent = part;

        button.addEventListener("click", function() {
          selectedPart = part;
          document.querySelector("#example-selected-part").textContent = "선택한 부위: " + selectedPart;
          showScreen("example-screen");
        });

        bodyPartList.appendChild(button);
      });
    }

    // 감각 예시 태그를 화면에 만듭니다.
    function makeExampleTags() {
      examples.forEach(function(example) {
        const tag = document.createElement("span");
        tag.className = "tag";
        tag.textContent = example;
        exampleList.appendChild(tag);
      });
    }

    // 결과 입력용 체크박스를 화면에 만듭니다.
    function makeFeelingCheckboxes() {
      feelings.forEach(function(feeling, index) {
        const label = document.createElement("label");
        label.className = "checkbox-item";

        const checkbox = document.createElement("input");
        checkbox.type = "checkbox";
        checkbox.name = "feeling";
        checkbox.value = feeling;
        checkbox.id = "feeling-" + index;

        const text = document.createElement("span");
        text.textContent = feeling;

        label.appendChild(checkbox);
        label.appendChild(text);
        feelingList.appendChild(label);
      });
    }

    // 외부 음원 없이 Web Audio API로 부드러운 알림음을 만듭니다.
    function playSoftBell() {
      const AudioContext = window.AudioContext || window.webkitAudioContext;
      const audioContext = new AudioContext();
      const now = audioContext.currentTime;

      // 두 개의 부드러운 음을 아주 짧게 겹쳐서 맑은 느낌을 만듭니다.
      [523.25, 659.25].forEach(function(frequency, index) {
        const oscillator = audioContext.createOscillator();
        const gain = audioContext.createGain();

        oscillator.type = "sine";
        oscillator.frequency.setValueAtTime(frequency, now);

        gain.gain.setValueAtTime(0, now);
        gain.gain.linearRampToValueAtTime(0.16, now + 0.04 + index * 0.04);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 1.15 + index * 0.08);

        oscillator.connect(gain);
        gain.connect(audioContext.destination);
        oscillator.start(now + index * 0.04);
        oscillator.stop(now + 1.25 + index * 0.08);
      });
    }

    // 1부터 15까지 1초마다 숫자를 보여주는 함수입니다.
    function startTraining() {
      let count = 1;
      countNumber.textContent = count;
      document.querySelector("#training-selected-part").textContent = "선택한 부위: " + selectedPart;
      showScreen("training-screen");

      timerId = setInterval(function() {
        count += 1;

        if (count <= 15) {
          countNumber.textContent = count;
          return;
        }

        clearInterval(timerId);
        timerId = null;
        playSoftBell();
        showScreen("input-screen");
      }, 1000);
    }

    // 결과 화면에 사용자의 선택 내용을 보여줍니다.
    function showResult(event) {
      event.preventDefault();

      const checkedFeelings = Array.from(document.querySelectorAll("input[name='feeling']:checked"))
        .map(function(checkbox) {
          return checkbox.value;
        });

      const memo = memoInput.value.trim();

      document.querySelector("#result-part").textContent = selectedPart;
      document.querySelector("#result-feelings").textContent = checkedFeelings.length > 0
        ? checkedFeelings.join(", ")
        : "선택하지 않았어요";
      document.querySelector("#result-memo").textContent = memo || "메모가 없어요";

      showScreen("result-screen");
    }

    // 처음부터 다시 시작할 수 있도록 값을 초기화합니다.
    function restartGame() {
      selectedPart = "";
      memoInput.value = "";
      document.querySelectorAll("input[name='feeling']").forEach(function(checkbox) {
        checkbox.checked = false;
      });
      countNumber.textContent = "1";
      showScreen("start-screen");
    }

    // 버튼과 폼에 동작을 연결합니다.
    startButton.addEventListener("click", function() {
      showScreen("part-screen");
    });

    beginTrainingButton.addEventListener("click", startTraining);
    resultForm.addEventListener("submit", showResult);
    restartButton.addEventListener("click", restartGame);

    // 페이지가 처음 열릴 때 필요한 버튼과 태그를 만듭니다.
    makeBodyPartButtons();
    makeExampleTags();
    makeFeelingCheckboxes();
  </script>
</body>
</html>
