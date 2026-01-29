# Codematics-internship task1
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Proper Web Page Layout</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
        }

        header, nav, footer {
            background-color: #e6e6e6;
            padding: 25px;
            text-align: center;
            margin: 15px;
        }

        main {
            display: grid;
            grid-template-columns: 1fr 3fr 1fr;
            gap: 15px;
            margin: 15px;
        }

        aside, section {
            background-color: #e6e6e6;
            padding: 40px 20px;
            text-align: center;
            min-height: 250px;
        }
    </style>
</head>

<body>

    <header>
        Header
    </header>

    <nav>
        Navigation Menu
    </nav>

    <main>
        <aside>
            Content
        </aside>

        <section>
            Main Content
        </section>

        <aside>
            Content
        </aside>
    </main>

    <footer>
        Footer
    </footer>

</body>
</html>
