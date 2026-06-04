<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Navbar using flexbox</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        header nav {
            background-color: rgb(227, 195, 114);
            height: 5vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        header nav p {
            font-family: Arial, Helvetica, sans-serif;
        }

        a {
            color: black;
            text-decoration: none;
        }

        .container {
            width: 80vw;
            min-height: 10vh;
            background-color: rgba(232, 232, 232, 0.782);
            margin: 20px auto;
            border: 2px solid rgb(193, 192, 192);
            display: flex;
            align-items: center;
            padding: 10px 20px;
            gap: 20px;
        }

        .logo {
            flex: 0 0 auto;
            display: flex;
            align-items: center;
        }

        .logo img {
            display: block;
        }

        ul {
            display: flex;
            gap: 20px;
            list-style: none;
            align-items: center;
            flex: 1;
            justify-content: center;
        }

        ul li {
            display: flex;
            align-items: center;
        }

        .nav-right {
            display: flex;
            align-items: center;
            gap: 12px;
            flex: 0 0 auto;
        }
    </style>
</head>

<body>
    <header>
        <div>
            <nav>
                <p>UE core & Enterprises Subscription: Get <b>10% Off</b> on your second year &#9432
                    <a href="www.google.com"><b>&nbsp Buy Now &rarr;</b></a>
                </p>
            </nav>
        </div>
    </header>

    <main>
        <div class="container">
            <div class="logo">
                <img src="https://www.ultraedit.com/wp-content/uploads/2023/01/UE-logo.svg" alt="Logo">
            </div>

            <ul>
                <li>Product
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <path
                            d="M6 9L11.2929 14.2929C11.6262 14.6262 11.7929 14.7929 12 14.7929C12.2071 14.7929 12.3738 14.6262 12.7071 14.2929L18 9"
                            stroke="#141B34" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
                    </svg>
                </li>
                <li>Buy</li>
                <li>Renew</li>
                <li>Support
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <path
                            d="M6 9L11.2929 14.2929C11.6262 14.6262 11.7929 14.7929 12 14.7929C12.2071 14.7929 12.3738 14.6262 12.7071 14.2929L18 9"
                            stroke="#141B34" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
                    </svg>
                </li>
                <li>Learn
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <path
                            d="M6 9L11.2929 14.2929C11.6262 14.6262 11.7929 14.7929 12 14.7929C12.2071 14.7929 12.3738 14.6262 12.7071 14.2929L18 9"
                            stroke="#141B34" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
                    </svg>
                </li>
                <li>Company
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <path
                            d="M6 9L11.2929 14.2929C11.6262 14.6262 11.7929 14.7929 12 14.7929C12.2071 14.7929 12.3738 14.6262 12.7071 14.2929L18 9"
                            stroke="#141B34" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
                    </svg>
                </li>
            </ul>

            <div class="nav-right">
                <a href="#" style="background-color:rgb(227, 195, 114);
                         color:black;
                         padding:8px 16px;
                         text-decoration:none;">
                    Download</a>
                <a href="#">🌐 English</a>
                <a href="#">🔍</a>
            </div>
        </div>
    </main>
</body>

</html>
