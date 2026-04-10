<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<title>点击弹出图片</title>

<style>
body { text-align:center; margin-top:100px; font-family:Arial; }

#overlay {
    display:none;
    position:fixed;
    top:0; left:0;
    width:100%; height:100%;
    background:rgba(0,0,0,0.7);
    justify-content:center;
    align-items:center;
}

#overlay img {
    max-width:90%;
    max-height:90%;
    border-radius:10px;
}
</style>
</head>

<body>

<h2>点一下试试 👇</h2>

<a href="#" onclick="showImage()">👉 点我</a>

<div id="overlay" onclick="hideImage()">
    <img src="https://picsum.photos/600">
</div>

<script>
function showImage() {
    document.getElementById("overlay").style.display = "flex";
}
function hideImage() {
    document.getElementById("overlay").style.display = "none";
}
</script>

</body>
</html>
