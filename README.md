<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>과제 체크 - 수행평가/숙제 관리 앱</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Pretendard', 'Malgun Gothic', sans-serif;
    }

    body {
      background-color: #eef2f6;
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .app-container {
      width: 100%;
      max-width: 430px;
      background-color: #f8fafc;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      box-shadow: 0 0 20px rgba(0, 0, 0, 0.08);
    }

    /* 상단 헤더 및 메뉴 */
    header {
      background-color: #1e3a8a;
      color: white;
      padding: 20px 16px 0 16px;
    }

    header h1 {
      font-size: 20px;
      margin-bottom: 4px;
    }

    header p {
      font-size: 12px;
      color: #bfdbfe;
      margin-bottom: 16px;
    }

    nav {
      display: flex;
      border-top: 1px solid rgba(255, 255, 255, 0.15);
    }

    nav button {
      flex: 1;
      background: none;
      border: none;
      padding: 12px 0;
      color: #93c5fd;
      font-size: 14px;
      font-weight: 600;
      border-bottom: 3px solid transparent;
      cursor: pointer;
    }

    nav button.active {
      color: #ffffff;
      border-bottom: 3px solid #38bdf8;
    }

    /* 메인 컨텐츠 영역 */
    main {
      padding: 16px;
      flex: 1;
    }

    .page-section {
      display: none;
    }

    .page-section.active {
      display: block;
    }

    .card {
      background: white;
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 14px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
      border: 1px solid #e2e8f0;
    }

    label {
      display: block;
      font-size: 13px;
      font-weight: 700;
      color: #334155;
      margin-bottom: 8px;
      margin-top: 14px;
    }

    label:first-child {
      margin-top: 0;
    }

    input[type="text"],
    input[type="date"] {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 14px;
    }

    /* 버튼 선택 그룹 */
    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .choice-btn {
      padding: 8px 14px;
      border: 1px solid #cbd5e1;
      background: #f1f5f9;
      color: #475569;
      border-radius: 20px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }

    .choice-btn.selected {
      background: #2563eb;
      color: white;
      border-color: #2563eb;
    }

    .submit-btn {
      width: 100%;
      padding: 14px;
      background-color: #2563eb;
      color: white;
      border: none;
      border-radius: 10px;
      font-size: 15px;
      font-weight: 700;
      margin-top: 20px;
      cursor: pointer;
    }

    .submit-btn:active {
      background-color: #1d4ed8;
    }

    .alert-box {
      display: none;
      background-color: #dcfce7;
      color: #166534;
      padding: 12px;
      border-radius: 8px;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 14px;
      border: 1px solid #86efac;
    }

    /* 목록 아이템 스타일 */
    .task-item {
      display: flex;
      align-items: flex-start;
      gap: 12px;
    }

    .task-item input[type="checkbox"] {
      width: 20px;
      height: 20px;
      margin-top: 2px;
      accent-color: #2563eb;
      cursor: pointer;
    }

    .task-info {
      flex: 1;
    }

    .task-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 4px;
    }

    .badge {
      font-size: 11px;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 6px;
      background: #dbeafe;
      color: #1e40af;
    }

    .due-date {
      font-size: 12px;
      color: #ef4444;
      font-weight: 600;
    }

    .task-title {
      font-size: 15px;
      font-weight: 700;
      color: #0f172a;
      margin-bottom: 4px;
    }

    .task-memo {
      font-size: 13px;
      color: #64748b;
    }

    .completed .task-title,
    .completed .task-memo {
      text-decoration: line-through;
      color: #94a3b8;
    }

    /* 통계 화면 스타일 */
    .stat-summary {
      display: flex;
      gap: 10px;
      margin-bottom: 14px;
    }

    .stat-box {
      flex: 1;
      background: white;
      border-radius: 12px;
      padding: 16px;
      text-align: center;
      border: 1px solid #e2e8f0;
    }

    .stat-num {
      font-size: 24px;
      font-weight: 800;
      color: #1e3a8a;
    }

    .stat-label {
      font-size: 12px;
      color: #64748b;
      margin-top: 4px;
    }

    .bar-row {
      margin-bottom: 12px;
    }

    .bar-info {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 4px;
    }

    .bar-bg {
      width: 100%;
      height: 10px;
      background: #e2e8f0;
      border-radius: 5px;
      overflow: hidden;
    }

    .bar-fill {
      height: 100%;
      background: #2563eb;
      border-radius: 5px;
    }
  </style>
</head>
<body>
  <div class="app-container">
    <header>
      <h1>📌 과제 체크</h1>
      <p>수행평가와 숙제 마감을 놓치지 않게 관리해요</p>
      <nav>
        <button id="nav-register" class="active" onclick="switchTab('register')">과제 등록</button>
        <button id="nav-list" onclick="switchTab('list')">할 일 목록</button>
        <button id="nav-stat" onclick="switchTab('stat')">진행 통계</button>
      </nav>
    </header>

    <main>
      <!-- 1. 과제 등록 탭 -->
      <section id="page-register" class="page-section active">
        <div id="alertBox" class="alert-box">✓ 저장 완료! 목록과 통계에 즉시 반영되었습니다.</div>

        <div class="card">
          <label>과목 선택</label>
          <div class="btn-group" id="subjectGroup">
            <button type="button" class="choice-btn selected" onclick="selectChoice('subjectGroup', this)">정보</button>
            <button type="button" class="choice-btn" onclick="selectChoice('subjectGroup', this)">국어</button>
            <button type="button" class="choice-btn" onclick="selectChoice('subjectGroup', this)">수학</button>
            <button type="button" class="choice-btn" onclick="selectChoice('subjectGroup', this)">영어</button>
            <button type="button" class="choice-btn" onclick="selectChoice('subjectGroup', this)">탐구</button>
          </div>

          <label>과제 유형</label>
          <div class="btn-group" id="typeGroup">
            <button type="button" class="choice-btn selected" onclick="selectChoice('typeGroup', this)">수행평가</button>
            <button type="button" class="choice-btn" onclick="selectChoice('typeGroup', this)">숙제/프린트</button>
            <button type="button" class="choice-btn" onclick="selectChoice('typeGroup', this)">준비물</button>
          </div>

          <label>과제 제목</label>
          <input type="text" id="taskTitle" placeholder="예: 모바일 웹 개발 PPT 제출">

          <label>마감 날짜</label>
          <input type="date" id="dueDate">

          <label>주의사항 / 메모</label>
          <input type="text" id="taskMemo" placeholder="예: 클래스룸에 오전 9시까지 업로드">

          <button type="button" class="submit-btn" onclick="saveTask()">과제 저장하기</button>
        </div>
      </section>

      <!-- 2. 할 일 목록 탭 -->
      <section id="page-list" class="page-section">
        <div class="card">
          <label>과목별 필터</label>
          <div class="btn-group" id="filterGroup">
            <button class="choice-btn selected" onclick="filterTasks('전체', this)">전체</button>
            <button class="choice-btn" onclick="filterTasks('정보', this)">정보</button>
            <button class="choice-btn" onclick="filterTasks('국어', this)">국어</button>
            <button class="choice-btn" onclick="filterTasks('수학', this)">수학</button>
            <button class="choice-btn" onclick="filterTasks('영어', this)">영어</button>
          </div>
        </div>

        <div id="taskListArea"></div>
      </section>

      <!-- 3. 진행 통계 탭 -->
      <section id="page-stat" class="page-section">
        <div class="stat-summary">
          <div class="stat-box">
            <div class="stat-num" id="totalCount">0</div>
            <div class="stat-label">전체 과제 수</div>
          </div>
          <div class="stat-box">
            <div class="stat-num" id="doneRate">0%</div>
            <div class="stat-label">과제 완료율</div>
          </div>
        </div>

        <div class="card">
          <label>과목별 과제 분포</label>
          <div id="subjectChart" style="margin-top: 12px;"></div>
        </div>

        <div class="card" style="background:#eff6ff; border-color:#bfdbfe;">
          <p id="feedbackText" style="font-size:13px; color:#1e40af; font-weight:600;"></p>
        </div>
      </section>
    </main>
  </div>

  <script>
    // 오늘 날짜 기본 세팅
    document.getElementById('dueDate').valueAsDate = new Date();
    let currentFilter = '전체';

    // 초기 샘플 데이터 세팅
    function initSampleData() {
      if (!localStorage.getItem('myTasks')) {
        const sample = [
          { id: 1, subject: '정보', type: '수행평가', title: '모바일 웹 개발 및 PPT 발표', dueDate: '2026-12-01', memo: 'GitHub 저장소 이름 test로 배포', done: false },
          { id: 2, subject: '수학', type: '숙제/프린트', title: '이차함수 학습지 12쪽까지 풀기', dueDate: '2026-12-03', memo: '풀이 과정 필수', done: true },
          { id: 3, subject: '영어', type: '수행평가', title: '영어 에세이 초안 제출', dueDate: '2026-12
