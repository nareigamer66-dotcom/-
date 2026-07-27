<!DOCTYPE html>  
<html lang="ar">  
<head>  
<meta charset="UTF-8">  
<title>Disco Party</title>  
  
<style>  
body {  
    margin: 0;  
    height: 100vh;  
    overflow: hidden;  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    background: black;  
    flex-direction: column;  
}  
  
/* **الإضاءة** **الديسكو** */  
body::before {  
    content: "";  
    position: fixed;  
    width: 200%;  
    height: 200%;  
    background: conic-gradient(  
        red, yellow, lime, cyan, blue, magenta, red  
    );  
    animation: spin 5s linear infinite;  
    opacity: 0.3;  
}  
  
@keyframes spin {  
    from { transform: rotate(0deg); }  
    to { transform: rotate(360deg); }  
}  
  
/* **صورة** **الـ** GIF */  
#gif {  
    width: 250px;  
    z-index: 2;  
}  
  
/* **عنوان** */  
h1 {  
    color: white;  
    z-index: 2;  
    text-shadow: 0 0 20px #fff;  
}  
  
/* **زر** **تغيير** GIF */  
button {  
    margin-top: 15px;  
    padding: 10px 20px;  
    border: none;  
    background: #111;  
    color: white;  
    cursor: pointer;  
    z-index: 2;  
}  
</style>  
</head>  
  
<body>  
  
<h1>🎉 Disco Mode</h1>  
  
<img id="gif" src="https://cultofthepartyparrot.com/parrots/hd/parrot.gif">  
  
<br>  
  
<input type="file" id="upload" accept="image/gif">  
  
<button onclick="changeGif()">**غيّر** **الـ** GIF</button>  
  
<script>  
function changeGif() {  
    const file = document.getElementById("upload").files[0];  
    if (file) {  
        const url = URL.createObjectURL(file);  
        document.getElementById("gif").src = url;  
    }  
}  
</script>  
  
</body>  
</html>  
