<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Button Redirects</title>
</head>
<body>

  <button onclick="redirectToURL('https://example.com/page1')">Button 1</button>
  <button onclick="redirectToURL('https://example.com/page2')">Button 2</button>
  <button onclick="redirectToURL('https://example.com/page3')">Button 3</button>
  <button onclick="redirectToURL('https://example.com/page4')">Button 4</button>

  <script>
    function redirectToURL(url) {
      window.location.href = url;
    }
  </script>

</body>
</html>
