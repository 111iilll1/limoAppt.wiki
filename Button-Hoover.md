# Gnuboard
```
<?php
// 그누보드 설정 파일 포함
@include_once('./_common.php');

if (isset($_GET['ajax']) && $_GET['ajax'] === '1') {
    header('Content-Type: application/json; charset=utf-8');

    $wr_id = intval($_GET['wr_id'] ?? 0);

    // g5_write_free 테이블에서 특정 게시물 조회
    $sql = "SELECT * FROM {$g5['write_prefix']}free WHERE wr_id = ? AND wr_is_comment = 0";
    $stmt = $g5['connect_db']->prepare($sql);
    if (!$stmt) {
        echo json_encode(['success' => false, 'error' => '쿼리 준비 실패: ' . $g5['connect_db']->error]);
        exit;
    }

    $stmt->bind_param('i', $wr_id);
    $stmt->execute();
    $result = $stmt->get_result();
    $row = $result->fetch_assoc();

    if (!$row) {
        echo json_encode(['success' => false, 'error' => '게시물을 찾을 수 없습니다.']);
        exit;
    }

    echo json_encode(['success' => true, 'data' => $row]);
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
    <?php
    // g5_write_free 테이블에서 모든 게시물 조회
    $sql = "SELECT wr_id, wr_subject FROM {$g5['write_prefix']}free WHERE wr_is_comment = 0 ORDER BY wr_num DESC LIMIT 50";
    $result = $g5['connect_db']->query($sql);
    
    if ($result && $result->num_rows > 0) {
        while ($row = $result->fetch_assoc()) {
            $title = strip_tags($row['wr_subject']);
            $title = strlen($title) > 30 ? substr($title, 0, 30) . '...' : $title;
            ?>
            <button type="button" data-wr-id="<?= $row['wr_id'] ?>"><?= htmlspecialchars($title) ?></button>
            <?php
        }
    } else {
        echo '<p>게시물이 없습니다.</p>';
    }
    ?>
  </div>

  <div class="info-text">
    버튼을 누르면 hover 창이 열리고 해당 게시물의 상세 정보를 표시합니다.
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

    function renderContent(data) {
      let html = '<div style="line-height: 1.8;">';
      
      // 주요 필드 표시
      if (data.wr_subject) html += `<p><strong>제목:</strong> ${data.wr_subject}</p>`;
      if (data.mb_id) html += `<p><strong>작성자:</strong> ${data.mb_id}</p>`;
      if (data.wr_datetime) html += `<p><strong>작성일:</strong> ${data.wr_datetime}</p>`;
      if (data.wr_content) {
        const content = data.wr_content.substring(0, 500);
        html += `<p><strong>내용:</strong></p><p>${content}${data.wr_content.length > 500 ? '...' : ''}</p>`;
      }
      if (data.wr_hit) html += `<p><strong>조회수:</strong> ${data.wr_hit}</p>`;
      
      html += '</div>';
      return html;
    }

    async function loadData(wrId) {
      popupBody.innerHTML = '<p>데이터를 불러오는 중입니다...</p>';
      openPopup('게시물 상세 정보');

      try {
        const response = await fetch(`?ajax=1&wr_id=${wrId}`);
        const result = await response.json();

        if (!result.success) {
          popupBody.innerHTML = `<p style="color: red;">오류: ${result.error}</p>`;
          return;
        }

        popupBody.innerHTML = renderContent(result.data);
      } catch (error) {
        popupBody.innerHTML = `<p style="color: red;">데이터 요청 중 오류가 발생했습니다. ${error.message}</p>`;
      }
    }

    buttons.forEach(button => {
      button.addEventListener('click', () => {
        const wrId = button.getAttribute('data-wr-id');
        loadData(wrId);
      });
    });

    popupClose.addEventListener('click', closePopup);
    overlay.addEventListener('click', closePopup);
  </script>
</body>
</html>
```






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