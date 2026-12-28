<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Convertio - Image Format Converter</title>
  <!-- Google Material Icons -->
  <link href="https://fonts.googleapis.com/icon?family=Material+Icons"
      rel="stylesheet">
  <style>
    body {font-family: Arial, sans-serif; margin: 0; padding: 20px; background:#f5f7fa; color:#333;}
    .container {max-width: 800px; margin: auto;}
    h1 {text-align: center; margin-bottom: 10px;}
    p {text-align: center; color:#666; margin-top:0;}
    .formats {display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin: 20px 0;}
    .format-chip {
      display: inline-flex;
      align-items: center;
      background:#fff;
      border: 1px solid #ddd;
      border-radius: 20px;
      padding: 6px 12px;
      font-size: 0.95em;
      cursor: pointer;
      transition: background .2s;
    }
    .format-chip:hover {background:#e2e6ea;}
    .material-icons {margin-right: 6px; font-size: 1.2em;}
  </style>
</head>
<body>
  <div class="container">
    <h1>Image Format Converter</h1>
    <p>Convert images locally in your browser — no uploads required</p>

    <div class="formats">
      <!-- Supported image formats with Material Icons -->
      <div class="format-chip"><span class="material-icons">picture_as_pdf</span>PNG</div>
      <div class="format-chip"><span class="material-icons">photo</span>JPEG</div>
      <div class="format-chip"><span class="material-icons">gif</span>GIF</div>
      <div class="format-chip"><span class="material-icons">blurcapped</span>BMP</div>
      <div class="format-chip"><span class="material-icons">image</span>TIFF</div>
      <div class="format-chip"><span class="material-icons">filter_hdr_weak</span>WebP</div>
      <div class="format-chip"><span class="material-icons">vector</span>SVG</div>
    </div>

    <!-- Placeholder for drop area or file input -->
    <div style="border:2px dashed #aaa; border-radius:8px; padding:40px; text-align:center; margin-top:20px;">
      <span class="material-icons" style="font-size:48px; color:#aaa;">cloud_upload</span>
      <h3>Drop your image here</h3>
      <p>Supported: PNG, JPEG, GIF, BMP, TIFF, WebP, SVG</p>
    </div>
  </div>
</body>
</html>