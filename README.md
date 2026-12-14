<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Dual Search</title>
</head>
<body>
  <p style="font-family: sans-serif; color: #666;">正在打开 Google 与 Yandex...</p>
  <script>
    const params = new URLSearchParams(window.location.search);
    const q = params.get('q');
    if (q) {
      const encoded = encodeURIComponent(q);
      // 1. 先触发新标签页打开 Yandex
      window.open('https://yandex.ru/search/?text=' + encoded, '_blank');
      // 2. 延迟 300 毫秒再跳转当前页，防止新标签页创建被中断
      setTimeout(() => {
        window.location.replace('https://www.google.com/search?q=' + encoded);
      }, 300);
    }
  </script>
</body>
</html>
