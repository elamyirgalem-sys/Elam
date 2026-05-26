<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My First Website</title>

    <style>
        body{
            margin:0;
            font-family: Arial, sans-serif;
            background: linear-gradient(to right, #4facfe, #00f2fe);
            color:white;
            text-align:center;
        }

        header{
            padding:40px;
            background-color: rgba(0,0,0,0.3);
        }

        h1{
            font-size:50px;
        }

        p{
            font-size:20px;
        }

        .btn{
            display:inline-block;
            margin-top:20px;
            padding:15px 30px;
            background:white;
            color:#0077ff;
            text-decoration:none;
            border-radius:10px;
            font-weight:bold;
        }

        .content{
            padding:50px;
        }

        footer{
            background-color: rgba(0,0,0,0.3);
            padding:20px;
            margin-top:40px;
        }
    </style>
</head>

<body>

    <header>
        <h1>Welcome To My Website</h1>
        <p>This is my first beautiful web page.</p>

        <a href="#" class="btn">Learn More</a>
    </header>

    <div class="content">
        <h2>About Me</h2>

        <p>
            Hello guys! I am learning HTML and website design.
            I am excited to build amazing websites in the future.
        </p>

        <h2>My Goals</h2>

        <p>
            ✔ Learn HTML <br>
            ✔ Learn CSS <br>
            ✔ Learn JavaScript <br>
            ✔ Become a web developer
        </p>
    </div>

    <footer>
        <p>© 2026 My First Website</p>
    </footer>

</body>
</html>
