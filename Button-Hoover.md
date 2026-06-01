```


<?php
if (isset($_GET['ajax']) && $_GET['ajax'] === '1') {
    header('Content-Type: application/json; charset=utf-8');

    $dbHost = 'localhost';
    $dbUser = 'root';
    $dbPass = '';
    $dbName = 'your_database';
    $tableName = 'your_table';

    $buttonId = intval($_GET['button'] ?? 0);

    $mysqli = new mysqli($dbHost, $dbUser, $dbPass, $dbName);
    if ($mysqli->connect_errno) {
        echo json_encode(['success' => false, 'error' => 'DB 연결 실패: ' . $mysqli->connect_error]);
        exit;
    }
    $mysqli->set_charset('utf8mb4');

    $sql = "SELECT * FROM {$tableName}";
    $params = [];
    if ($buttonId > 0) {
        $sql .= ' WHERE category_id = ?';
        $params[] = $buttonId;
    }
    $sql .= ' LIMIT 50';

    $stmt = $mysqli->prepare($sql);
    if (!$stmt) {
        echo json_encode(['success' => false, 'error' => '쿼리 준비 실패: ' . $mysqli->error]);
        exit;
    }

    if (count($params) === 1) {
        $stmt->bind_param('i', $params[0]);
    }
    $stmt->execute();
    $result = $stmt->get_result();

    $rows = [];
    while ($row = $result->fetch_assoc()) {
        $rows[] = $row;
    }

    echo json_encode(['success' => true, 'rows' => $rows]);
    exit;
}
?>
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hover DB 조회</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 20px; 
    }
    .button-row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 20px;
    }
    .button-row button {
      padding: 12px 16px;
      border: none;
      background: #3498db;
      color: #fff;
      cursor: pointer;
      border-radius: 6px;
      transition: background 0.2s ease;
    }
    .button-row button:hover {
      background: #2980b9;
    }
    .hover-popup {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: min(95%, 760px);
      max-height: 85vh;
      overflow: auto;
      background: #fff;
      border-radius: 12px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.18);
      padding: 20px;
      display: none;
      z-index: 999;
    }
    .hover-popup.active {
      display: block;
    }
    .hover-popup__header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }
    .hover-popup__header h2 {
      margin: 0;
      font-size: 1.2rem;
    }
    .hover-popup__close {
      border: none;
      background: transparent;
      font-size: 1.3rem;
      cursor: pointer;
    }
    .hover-popup__body {
      overflow-x: auto;
    }
    .hover-popup table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 12px;
    }
    .hover-popup th,
    .hover-popup td {
      border: 1px solid #ddd;
      padding: 10px;
      text-align: left;
    }
    .hover-popup th {
      background: #f1f1f1;
    }
    .overlay {
      position: fixed;
      inset: 0; 
      display: none;
      z-index: 900;
    }
    .overlay.active {
      display: block;
    }
    .info-text {
      color: #555;
      line-height: 1.6;
    }
  </style>
</head>
<body>
  <div class="button-row">
    <?php for ($i = 1; $i <= 8; $i++): ?>
      <button type="button" data-button="<?= $i ?>">버튼 <?= $i ?></button>
    <?php endfor; ?>
  </div>

  <div class="info-text">
    버튼을 누르면 hover 창이 열리고 서버에서 MySQL 데이터를 가져와 출력합니다.
    <br />
    실제 DB 정보는 코드 상단의 <code>$dbHost</code>, <code>$dbUser</code>, <code>$dbPass</code>, <code>$dbName</code>와 <code>$tableName</code>을 변경하세요.
  </div>

  <div class="overlay" id="overlay"></div>

  <div class="hover-popup" id="hoverPopup">
    <div class="hover-popup__header">
      <h2 id="popupTitle">데이터 조회</h2>
      <button class="hover-popup__close" id="popupClose">×</button>
    </div>
    <div class="hover-popup__body" id="popupBody">
      <p>데이터를 불러오는 중입니다...</p>
    </div>
  </div>

  <script>
    const overlay = document.getElementById('overlay');
    const hoverPopup = document.getElementById('hoverPopup');
    const popupTitle = document.getElementById('popupTitle');
    const popupBody = document.getElementById('popupBody');
    const popupClose = document.getElementById('popupClose');
    const buttons = document.querySelectorAll('.button-row button');

    function openPopup(title) {
      popupTitle.textContent = title;
      hoverPopup.classList.add('active');
      overlay.classList.add('active');
    }

    function closePopup() {
      hoverPopup.classList.remove('active');
      overlay.classList.remove('active');
    }

    function renderTable(rows) {
      if (!rows || rows.length === 0) {
        return '<p>조회된 데이터가 없습니다.</p>';
      }

      const columns = Object.keys(rows[0]);
      let html = '<table><thead><tr>';
      columns.forEach(col => html += `<th>${col}</th>`);
      html += '</tr></thead><tbody>';

      rows.forEach(row => {
        html += '<tr>';
        columns.forEach(col => html += `<td>${row[col] ?? ''}</td>`);
        html += '</tr>';
      });
      html += '</tbody></table>';
      return html;
    }

    async function loadData(buttonId) {
      popupBody.innerHTML = '<p>데이터를 불러오는 중입니다...</p>';
      openPopup(`버튼 ${buttonId} 데이터`);

      try {
        const response = await fetch(`?ajax=1&button=${buttonId}`);
        const result = await response.json();

        if (!result.success) {
          popupBody.innerHTML = `<p style="color: red;">오류: ${result.error}</p>`;
          return;
        }

        popupBody.innerHTML = renderTable(result.rows);
      } catch (error) {
        popupBody.innerHTML = `<p style="color: red;">데이터 요청 중 오류가 발생했습니다. ${error.message}</p>`;
      }
    }

    buttons.forEach(button => {
      button.addEventListener('click', () => {
        const buttonId = button.getAttribute('data-button');
        loadData(buttonId);
      });
    });

    popupClose.addEventListener('click', closePopup);
    overlay.addEventListener('click', closePopup);
  </script>
</body>
</html>


```