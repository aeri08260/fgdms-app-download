[index.html.txt](https://github.com/user-attachments/files/22132349/index.html.txt)
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>어구부표 보증금 앱 다운로드</title>
  <script>
    window.onload = function() {
      const ua = navigator.userAgent.toLowerCase();

      if (/iphone|ipad|ipod/.test(ua)) {
        // iOS → 앱스토어
        window.location.replace("https://apps.apple.com/kr/app/%EC%96%B4%EA%B5%AC%EB%B6%80%ED%91%9C-%EB%B3%B4%EC%A6%9D%EA%B8%88/id6748421334");
      } else if (/android/.test(ua)) {
        // 안드로이드 → 구글플레이
        window.location.replace("https://play.google.com/store/apps/details?id=kr.fdp.fishinggear");
      } else {
        // PC 등 기타 기기 → 안내 페이지
        document.body.innerHTML = `
          <h2>어구부표 보증금 앱 다운로드</h2>
          <p>스마트폰으로 접속하시면 앱스토어로 자동 연결됩니다.</p>
          <p>
            <a href="https://apps.apple.com/kr/app/%EC%96%B4%EA%B5%AC%EB%B6%80%ED%91%9C-%EB%B3%B4%EC%A6%9D%EA%B8%88/id6748421334">iOS (앱스토어)</a><br>
            <a href="https://play.google.com/store/apps/details?id=kr.fdp.fishinggear">Android (구글플레이)</a>
          </p>
        `;
      }
    }
  </script>
</head>
<body>
</body>
</html>
