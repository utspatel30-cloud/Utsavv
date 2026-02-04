<!DOCTYPE html>
<html>
<head>
    <title>Be My Valentine ❤️</title>
    <style>
        body{
            display:flex;
            justify-content:center;
            align-items:center;
            height:100vh;
            background:#ffe6f0;
            font-family:Arial, sans-serif;
            text-align:center;
        }
        .card{
            background:white;
            padding:40px;
            border-radius:20px;
            box-shadow:0 4px 15px rgba(0,0,0,0.2);
        }
        img{
            width:250px;
            border-radius:15px;
        }
        h1{
            color:#ff4d6d;
        }
        button{
            padding:10px 20px;
            font-size:18px;
            border:none;
            border-radius:10px;
            background:#ff4d6d;
            color:white;
            cursor:pointer;
        }
        button:hover{
            background:#e6004c;
        }
    </style>
</head>
<body>
    <div class="card">
        <img src="https://images.unsplash.com/photo-1518199266791-5375a83190b7" alt="Valentine">
        <h1>Will you be my Valentine? ❤️</h1>
        <button onclick="alert('Yay! ❤️')">Yes</button>
    </div>
</body>
</html>
