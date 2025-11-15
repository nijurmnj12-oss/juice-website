<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fresh Juice Store</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #fce9cf;
        }

        .header {
            background: #aee6ff;
            padding: 40px;
            text-align: center;
        }

        .header h1 {
            background: #f7a53b;
            display: inline-block;
            padding: 15px 25px;
            border-radius: 10px;
            color: white;
            font-size: 40px;
            margin: 0;
        }

        .menu-title {
            background: #f7a53b;
            padding: 15px;
            color: white;
            font-size: 25px;
            font-weight: bold;
        }

        .menu-section {
            padding: 20px;
        }

        .item {
            background: white;
            padding: 15px;
            margin: 10px 0;
            border-radius: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .item-name {
            font-size: 20px;
            font-weight: bold;
        }

        .item-desc {
            font-size: 14px;
            color: #666;
        }

        .footer {
            background: #f7a53b;
            color: white;
            padding: 15px;
            text-align: center;
            font-size: 18px;
        }
    </style>
</head>
<body>

    <div class="header">
        <h1>FRESH JUICE</h1>
    </div>

    <div class="menu-title">MENU</div>

    <div class="menu-section">

        <div class="item">
            <div>
                <div class="item-name">Orange Juice</div>
                <div class="item-desc">Freshly squeezed oranges.</div>
            </div>
            <div>₹25</div>
        </div>

        <div class="item">
            <div>
                <div class="item-name">Apple Juice</div>
                <div class="item-desc">100% pure apple extract.</div>
            </div>
            <div>₹25</div>
        </div>

        <div class="item">
            <div>
                <div class="item-name">Watermelon Juice</div>
                <div class="item-desc">Cold and refreshing.</div>
            </div>
            <div>₹30</div>
        </div>

        <div class="item">
            <div>
                <div class="item-name">Lemon Juice</div>
                <div class="item-desc">Fresh lemon with mint.</div>
            </div>
            <div>₹25</div>
        </div>

        <div class="item">
            <div>
                <div class="item-name">Pineapple Juice</div>
                <div class="item-desc">Fresh tropical flavor.</div>
            </div>
            <div>₹30</div>
        </div>

        <div class="item">
            <div>
                <div class="item-name">Pear Juice</div>
                <div class="item-desc">Sweet and healthy.</div>
            </div>
            <div>₹25</div>
        </div>

    </div>

    <div class="footer">
        Fresh Juice Store • www.freshjuice.com
    </div>

</body>
</html>