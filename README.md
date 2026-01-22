html
<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Imposter Badini - Visual Edition</title>
    <style>
        /* دیزاینا گشتی */
        * { -webkit-tap-highlight-color: transparent; box-sizing: border-box; }
        
        body {
            font-family: -apple-system, system-ui, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background: #000000 url('https://images.unsplash.com/photo-1614850523459-c2f4c699c52e?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80') no-repeat center center fixed;
            background-size: cover;
            color: white;
            margin: 0;
            padding: 15px;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
        }

        .container {
            background: rgba(18, 18, 18, 0.92);
            width: 100%;
            max-width: 400px;
            padding: 20px;
            border-radius: 28px;
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255,255,255,0.1);
            box-shadow: 0 20px 60px rgba(0,0,0,0.9);
            margin-top: 10px;
        }

        h1 { 
            color: #2ecc71; 
            text-align: center; 
            font-size: 28px; 
            margin-bottom: 20px; 
            font-weight: 900;
            text-shadow: 0 0 15px rgba(46, 204, 113, 0.4);
        }

        /* فۆرم */
        input, select {
            width: 100%;
            height: 55px;
            padding: 12px 15px;
            border-radius: 16px;
            border: 2px solid #333;
            font-size: 16px;
            margin-bottom: 12px;
            background: #f0f0f0;
            color: #000;
            outline: none;
            font-weight: 600;
        }

        input:focus, select:focus { border-color: #2ecc71; background: #fff; }

        button {
            width: 100%;
            height: 55px;
            border-radius: 16px;
            border: none;
            font-weight: 800;
            font-size: 19px;
            cursor: pointer;
            margin-bottom: 12px;
            transition: transform 0.1s;
            box-shadow: 0 4px 0 rgba(0,0,0,0.3);
        }

        button:active { transform: scale(0.97); box-shadow: none; }

        .add-btn { background: #27ae60; color: white; }
        .start-btn { background: linear-gradient(135deg, #e67e22, #d35400); color: white; margin-top: 10px; }
        .reset-btn { background: #c0392b; color: white; margin-top: 20px; }
        .next-btn { background: #3498db; color: white; }

        /* لیست */
        .player-list { 
            background: rgba(255,255,255,0.05); 
            border-radius: 16px; 
            margin-bottom: 15px; 
            max-height: 160px; 
            overflow-y: auto; 
            border: 1px solid rgba(255,255,255,0.05);
        }

        .player-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 15px;
            border-bottom: 1px solid rgba(255,255,255,0.05);
            font-size: 16px;
        }

        .delete-icon { color: #ff4757; padding: 5px; cursor: pointer; font-size: 20px; }

        /* کارت - دیزاینا نوی بۆ وێنەی */
        .card-display {
            background: #f1c40f;
            color: #2c3e50;
            min-height: 280px; /* کارت مەزنتر لێهات */
            border-radius: 24px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            margin: 20px 0;
            text-align: center;
            padding: 15px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.5);
            cursor: pointer;
            position: relative;
            overflow: hidden;
            transition: all 0.2s ease;
        }

        .card-display:active { transform: scale(0.98); }

        .word-ku { font-size: 32px; font-weight: 900; margin: 10px 0 5px 0; line-height: 1.2; z-index: 2; }
        .word-en { font-size: 18px; font-weight: 600; opacity: 0.8; font-family: sans-serif; letter-spacing: 0.5px; z-index: 2; }
        
        /* ستایلێ وێنەی */
        .card-image {
            width: 100%;
            height: 180px;
            object-fit: cover; /* دا وێنە جوان بڕیت */
            border-radius: 16px;
            margin-bottom: 10px;
            display: none; /* سەرەتا ڤەشارتییە */
            background: #ddd;
            border: 4px solid rgba(255,255,255,0.5);
        }

        .loading-spinner {
            border: 4px solid rgba(0, 0, 0, 0.1);
            width: 36px;
            height: 36px;
            border-radius: 50%;
            border-left-color: #333;
            animation: spin 1s linear infinite;
            margin-bottom: 10px;
            display: none;
        }

        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        .hidden { display: none !important; }
    </style>
</head>
<body>

<div class="container">
    <div id="setup-screen">
        <h1>🕵️‍♂️ یارییا خائین</h1>
        
        <select id="category-select">
            <option value="Random">🎲 هەمی تێکەل (Random - Best)</option>
            <option value="تەپاپێ">⚽ تەپاپێ (Football)</option>
            <option value="کەسایەتی">👤 کەسایەتی (Famous)</option>
            <option value="تشتێن_ناڤمال">🏠 تشتێن مالێ (Home)</option>
            <option value="خوارن">🍔 خوارن (Food)</option>
            <option value="ئاژەڵ">🦁 ئاژەڵ (Animals)</option>
            <option value="باژێر">🌍 باژێر (Places)</option>
            <option value="تڕۆمبێل">🚗 تڕۆمبێل (Cars)</option>
            <option value="کار">🛠️ کار (Jobs)</option>
            <option value="تەکنەلۆژیا">📱 تەکنەلۆژیا (Tech)</option>
            <option value="جلوبەرگ">👕 جلوبەرگ (Clothes)</option>
            <option value="سروشت">🌳 سروشت (Nature)</option>
        </select>

        <div style="display: flex; gap: 10px;">
            <input type="text" id="player-name" placeholder="ناڤێ یاریزانی..." enterkeyhint="done" style="margin-bottom: 0;">
            <button type="button" class="add-btn" id="add-btn-id" style="width: 70px; margin-bottom: 0;">+</button>
        </div>
        <p style="font-size: 13px; color: #888; margin-top: 8px; text-align: right;">ناڤێ بنڤیسە و پاشێ (+) لێ بدە</p>

        <div id="player-list-ui" class="player-list"></div>
        
        <button id="start-btn" class="start-btn hidden">دەستپێکرن ▶️</button>
    </div>

    <div id="game-screen" class="hidden">
        <h2 id="turn-name" style="color: #f1c40f; text-align: center; font-size: 24px;"></h2>
        <p style="text-align: center; opacity: 0.7; font-size: 14px; margin-top: -10px;">مۆبایلێ بدە ڤی کەسی و کلیک ل کارتێ بکە</p>
        
        <div id="card" class="card-display">
            <span class="word-ku" style="font-size: 26px;">نیشان بدە 👁️</span>
        </div>
        
        <button id="next-player-btn" class="next-btn hidden">یێ دی لێ بدەت ⏭️</button>
        
        <div id="finish-area" class="hidden">
            <h3 style="color:#2ecc71; text-align:center; font-size: 28px;">هەمییان دیت! ✅</h3>
            <p style="text-align: center; color: #bbb;">نۆکە دەست ب گەنگەشێ بکەن...</p>
            <button class="reset-btn" id="reset-btn-id">دوبارە یاری بکە 🔄</button>
        </div>
    </div>
</div>

<script>
    /* داتابەیسا مەزن (Infinity Database)
       Format: "Kurdish Name|English Search Term"
    */
    const rawData = {
        "کەسایەتی": [
            "سیداد|Sidad", "ئاماد|Amad", "ئەیاد|Ayad", "عمران|Imran", "ڕەیان|Rayan",
            "Messi|Lionel Messi", "Ronaldo|Cristiano Ronaldo", "Neymar|Neymar", "Elon Musk|Elon Musk", "The Rock|Dwayne Johnson", 
            "Khabib|Khabib Nurmagomedov", "Jackie Chan|Jackie Chan", "MrBeast|MrBeast", "Spider-Man|Spider-Man", "Batman|Batman", 
            "Superman|Superman", "Iron Man|Iron Man", "Tom Cruise|Tom Cruise", "Justin Bieber|Justin Bieber", "Eminem|Eminem", 
            "Conor McGregor|Conor McGregor", "Mike Tyson|Mike Tyson", "Muhammad Ali|Muhammad Ali", "Bruce Lee|Bruce Lee", 
            "Donald Trump|Donald Trump", "Joe Biden|Joe Biden", "Putin|Vladimir Putin", "Zelensky|Zelensky", "Kim Jong Un|Kim Jong Un", 
            "Barack Obama|Barack Obama", "Mr. Bean|Mr. Bean", "Steve Jobs|Steve Jobs", "Bill Gates|Bill Gates", "Mark Zuckerberg|Mark Zuckerberg",
            "Johnny Depp|Johnny Depp", "Will Smith|Will Smith", "Harry Potter|Harry Potter", "John Wick|John Wick", "Undertaker|Undertaker", 
            "John Cena|John Cena", "Mario|Super Mario", "SpongeBob|SpongeBob", "Tom & Jerry|Tom and Jerry", "Joker|Joker", "Deadpool|Deadpool",
            "Thor|Thor", "Captain America|Captain America", "Hulk|Hulk", "Thanos|Thanos", "Michael Jackson|Michael Jackson", "Shakira|Shakira",
            "Adele|Adele", "Saddam Hussein|Saddam Hussein", "Adolf Hitler|Adolf Hitler", "Einstein|Albert Einstein", "Tesla|Nikola Tesla", "Edison|Thomas Edison",
            "Cillian Murphy|Cillian Murphy", "Barbie|Barbie Movie", "Oppenheimer|Oppenheimer", "Naruto|Naruto", "Goku|Goku", "Luffy|Luffy"
        ],
        "تەپاپێ": [
            "Messi|Lionel Messi", "Ronaldo|Cristiano Ronaldo", "Neymar|Neymar Jr", "Mbappe|Kylian Mbappe", "Haaland|Erling Haaland", "Salah|Mo Salah", "Benzema|Karim Benzema", "Vinicius|Vinicius Jr",
            "Bellingham|Jude Bellingham", "Lewandowski|Robert Lewandowski", "Lamine Yamal|Lamine Yamal", "Pedri|Pedri", "Gavi|Gavi", "De Bruyne|Kevin De Bruyne", 
            "Harry Kane|Harry Kane", "Neuer|Manuel Neuer", "Ter Stegen|Ter Stegen", "Courtois|Thibaut Courtois", "Alisson|Alisson Becker", "Ederson|Ederson", "Modric|Luka Modric",
            "Kroos|Toni Kroos", "Ramos|Sergio Ramos", "Zidane|Zinedine Zidane", "Maradona|Diego Maradona", "Pele|Pele", "Ronaldinho|Ronaldinho", "R9|Ronaldo Nazario",
            "Beckham|David Beckham", "Xavi|Xavi Hernandez", "Iniesta|Andres Iniesta", "Buffon|Gianluigi Buffon", "Casillas|Iker Casillas", "Ibrahimovic|Zlatan Ibrahimovic", "Rooney|Wayne Rooney",
            "Real Madrid|Real Madrid Logo", "Barcelona|FC Barcelona Logo", "Man City|Manchester City Logo", "Liverpool|Liverpool FC Logo", "Bayern Munich|Bayern Munich Logo", 
            "PSG|PSG Logo", "Man United|Manchester United Logo", "Arsenal|Arsenal Logo", "Chelsea|Chelsea FC Logo", "Juventus|Juventus Logo", "AC Milan|AC Milan Logo", "Inter Milan|Inter Milan Logo", "Dortmund|Borussia Dortmund Logo",
            "نادی زاخۆ|Zakho SC Logo", "نادی دهۆک|Duhok SC Logo", "نادی هەولێر|Erbil SC Logo", "هەڵبژاردێ عیراقێ|Iraq Football Team", "هەڵبژاردێ بەرازیل|Brazil Football Team", 
            "هەڵبژاردێ ئەرجەنتین|Argentina Football Team", "هەڵبژاردێ ئەڵمانیا|Germany Football Team", "هەڵبژاردێ فەرەنسا|France Football Team", "هەڵبژاردێ ئیسپانیا|Spain Football Team", "هەڵبژاردێ ئیتالیا|Italy Football Team",
            "گۆڵچی|Goalkeeper", "حەکەم|Referee", "یاریگەهـ|Football Stadium", "کۆپا ئەمریکا|Copa America Trophy", "مۆندیال|World Cup Trophy", "ئۆفساید|Offside Flag", 
            "پەنالتی|Penalty Kick", "کۆرنەر|Corner Kick", "کارتا سۆر|Red Card", "کارتا زەر|Yellow Card", "ڕاهێنەر|Football Coach", "تەپا پێ|Football Ball", "فیکە|Whistle",
            "گۆڵ|Goal Net", "دەقیقا ۹۰|90th Minute Scoreboard", "تەپا دەستی|Handball Football", "کاپتن|Football Captain Armband", "خولا ئیسپانیا|La Liga Logo", "خولا ئینگلیزی|Premier League Logo"
        ],
        "تشتێن_ناڤمال": [
            "کورسی|Chair", "مێز|Table", "تەلەفزیۆن|TV Set", "سەلاجە|Refrigerator", "سپلیت|Air Conditioner Split", "پەردە|Curtains", "کەوچک|Spoon", "چەتاڵ|Fork", 
            "قاپ|Plate", "پەرداخ|Glass of Water", "مەنجەڵ|Cooking Pot", "فڕن|Oven", "غەسالە|Washing Machine", "جارۆکە|Broom", "کۆمپیوتەر|Desktop Computer", 
            "مۆبایل|Smartphone", "ئێستیکان|Tea Glass", "بەتانی|Blanket", "بۆری|Water Pipe", "ئاڤدەست|Toilet Seat", "دەوشەک|Mattress", "پێنجەرە|Window", 
            "دەرگەهـ|Door", "خەلات|Kitchen Mixer", "مەکتەبە|Bookshelf", "سۆپا|Oil Heater", "پانیکە|Ceiling Fan", "شەحن|Phone Charger", "هێدفۆن|Headphones", 
            "کلیل|Key", "قوفڵ|Padlock", "چەرخ|Lighter", "خاولی|Towel", "سابین|Soap Bar", "شامپۆ|Shampoo Bottle", "تەشت|Plastic Basin", "سەتڵ|Bucket", 
            "چەکوچ|Hammer", "بڕغی|Screw", "دەزی|Thread Spool", "دەرزیک|Sewing Needle", "مەقەست|Scissors", "ئاوێنە|Mirror", "شانە|Hair Comb", 
            "فێر|Hair Straightener", "مکینا تراشێ|Electric Shaver", "گڵۆپ|Light Bulb", "وایفای|WiFi Router", "سەبەتە|Laundry Basket", "زەنگ|Doorbell", "تەخت|Bed",
            "بالیف|Pillow", "مافور|Carpet Rug", "سقف|Ceiling", "دیوار|Wall", "پلاک|Wall Socket", "وایر|Electrical Wire", "مێزا نانخوارنێ|Dining Table",
            "کەوەنتەر|Kitchen Cupboard", "تەباخ|Gas Stove", "چایدان|Teapot", "کتری|Kettle", "سینی|Serving Tray", "دەرنەفیز|Screwdriver", "مەنجەلا بخارێ|Pressure Cooker"
        ],
        "خوارن": [
            "یاپراخ|Dolma Food", "کفتە|Kufta", "پیزا|Pizza", "بەرگر|Burger", "بریانی|Biryani", "کباب|Kebab Skewers", "ساڤار|Bulgur Dish", "شۆربە|Soup", 
            "شیش کباب|Shish Kebab", "فەلافل|Falafel", "مەقەلۆبە|Maqluba", "برنج|White Rice", "ماسیا برژى|Grilled Fish", "مریشک|Roasted Chicken", 
            "پەتاتە|French Fries", "زەڵاتە|Salad", "ماست|Yogurt", "کولا|Coca Cola Glass", "چای|Black Tea Glass", "قەهوە|Coffee Cup", "ئاڤ|Water Bottle", "دۆلمە|Dolma", 
            "سەر و پێ|Sheep Head Food", "باجلە|Broad Beans Dish", "نیسک|Lentil Soup", "نۆک|Chickpeas", "لۆبی|Green Beans Dish", "قەلی|Fried Meat", "تەشریب|Tashreeb", 
            "ئیندوومی|Indomie Noodles", "مەعکەرۆنی|Pasta", "شامی|Watermelon", "باقلاوە|Baklava", "کولێچە|Kleicha", "کێک|Cake", "دۆندرمە|Ice Cream Cone", 
            "هەنار|Pomegranate", "سێڤ|Red Apple", "تڕی|Grapes", "خەیار|Cucumber", "تەماتە|Tomato", "پیڤاز|Onion", "سیر|Garlic Bulb", "نان|Flat Bread", 
            "هێک|Fried Egg", "پەنیر|Cheese Block", "کەرە|Butter Block", "موز|Banana", "پرتەقال|Orange Fruit", "لەیمون|Lemon", "فراولە|Strawberry", "گێلاس|Cherry",
            "خوێ|Salt Shaker", "شەکر|Sugar Bowl", "بیبەر|Chili Pepper", "زەیتوون|Olives", "خورمە|Dates Fruit", "گوێز|Walnut", "باوی|Almond", "فستەق|Pistachio",
            "ترشی|Pickles Jar", "دوشاڤ|Grape Syrup", "رەژو|Charcoal Grill", "شربەت|Fruit Juice Glass", "پەپسی|Pepsi Can", "سەفەر|Picnic Table", "کوتلک|Kibbeh", 
            "شەلەم|Turnip", "گازۆ|Cashews", "چپس|Potato Chips", "نستەلە|Chocolate Bar", "بسکیت|Biscuits", "حەلاوە|Halva", "مەحشی|Stuffed Vegetables"
        ],
        "ئاژەڵ": [
            "شێر|Lion", "پڵنگ|Tiger", "فیل|Elephant", "کەرۆشک|Rabbit", "پێشی|Cat", "سە|Dog", "ئەسپ|Horse", "میمیک|Monkey", "کێسەل|Turtle", 
            "مار|Snake", "گورگ|Wolf", "رێڤی|Fox", "ورچ|Bear", "چێڵ|Cow", "بزن|Goat", "مەهـ|Sheep", "کەڵەشێر|Rooster", "کەفۆک|Pigeon", 
            "دایناسۆر|Dinosaur", "نەهەنگ|Whale", "قورقورک|Frog", "پەز|Sheep Flock", "مریشک|Hen", "مێش|Fly Insect", "پێسی|Mosquito", "زەرافە|Giraffe", 
            "کەنگەر|Kangaroo", "تیمساح|Crocodile", "قرژال|Crab", "عەقرەب|Scorpion", "هەسپێ ئاڤێ|Hippo", "کەر|Donkey", "هێشتر|Camel", 
            "کوچک|Puppy", "پاق|Duck", "قەل|Turkey Bird", "چەقەل|Jackal", "مایین|Mare Horse", "بالندە|Bird", "کەو|Partridge Bird", "باز|Falcon", 
            "کوتر|Dove Bird", "مێری|Ant", "پەپوولە|Butterfly", "زێبە|Zebra", "گەرگەدەن|Rhino", "قرش|Shark", "دۆلفین|Dolphin", "ئەختەبوت|Octopus",
            "حەسپێس|Spider", "مێشا هەنگڤینی|Honey Bee", "کرم|Worm", "بۆق|Frog", "پاندا|Panda", "کوێلا|Koala", "سمۆرە|Squirrel", "ژژک|Hedgehog",
            "مشک|Mouse", "لەق لەق|Stork", "تیتک|Chick", "تەیر|Eagle"
        ],
        "باژێر": [
            "دهۆک|Duhok City", "هەولێر|Erbil City Citadel", "سلێمانی|Sulaymaniyah City", "زاخۆ|Zakho Bridge", "ئامێدی|Amedi City", "ئاکرێ|Akra City", "بەغدا|Baghdad City", 
            "کەرکوک|Kirkuk City", "ئیستەنبوڵ|Istanbul", "دوبای|Dubai Burj Khalifa", "پاریس|Eiffel Tower", "لەندەن|London Big Ben", "نیویۆرک|New York City", "مەککە|Mecca Kaaba", 
            "مەدینە|Medina Mosque", "ئەڵمانیا|Germany Flag", "تورکیا|Turkey Flag", "ئەمریکا|USA Flag", "کوردستان|Kurdistan Flag", "بەرازیل|Brazil Flag", "ئەرجەنتین|Argentina Flag", 
            "شێلادزێ|Sheladze Nature", "سێمێل|Semel City", "سۆران|Soran City", "هەڵەبجە|Halabja Monument", "موسڵ|Mosul City", "بەسرە|Basra City", "چین|China Great Wall", "یابان|Japan City", 
            "ڕوسیا|Russia Kremlin", "کەنەدا|Canada Flag", "ئوسترالیا|Sydney Opera House", "هندستان|Taj Mahal", "میسر|Pyramids of Giza", "بەردەرەش|Bardarash", "شەقلاوە|Shaqlawa", 
            "بەحرکە|Bahrka", "رۆما|Colosseum Rome", "بەرلین|Berlin City", "تۆکیۆ|Tokyo City", "مەسکەو|Moscow City", "ئیسپانیا|Spain Flag", "ئیتالیا|Italy Flag", "فەرەنسا|France Flag",
            "سعودیە|Saudi Arabia Flag", "کوێت|Kuwait Towers", "ئیران|Iran Flag", "سوریا|Syria Flag", "لوبنان|Lebanon Flag", "قەتەر|Qatar City", "ئەوروپا|Europe Map", "ئاسیا|Asia Map",
            "رەواندز|Rawanduz Canyon", "کەلار|Kalar City", "ڕانیە|Ranya City"
        ],
        "تڕۆمبێل": [
            "BMW|BMW Car", "Mercedes|Mercedes Benz Car", "Toyota|Toyota Car", "Nissan|Nissan Car", "Ford|Ford Car", "Hyundai|Hyundai Car", "Kia|Kia Car", "Land Cruiser|Toyota Land Cruiser", 
            "Hilux|Toyota Hilux", "Patrol|Nissan Patrol", "Sunny|Nissan Sunny", "Optima|Kia Optima", "Elantra|Hyundai Elantra", "Avalon|Toyota Avalon", "Camry|Toyota Camry", "G-Class|Mercedes G Class", 
            "Range Rover|Range Rover Car", "Ferrari|Ferrari Car", "Lamborghini|Lamborghini Car", "Bugatti|Bugatti Car", "Tesla|Tesla Car", "Jeep|Jeep Car", "Chevrolet|Chevrolet Car", 
            "تەکسى|Taxi Car", "پاس|Bus", "لۆری|Truck", "تڕێلە|Semi Trailer Truck", "ماتۆڕ|Motorcycle", "پایسکل|Bicycle", "تەیارە|Airplane", "قیتار|Train", 
            "کەشتی|Ship", "ئەمبۆلانس|Ambulance", "سەیارا پۆلیسا|Police Car", "شۆفڵ|Excavator", "ڕافیعە|Forklift", "تایەر|Car Tire", "گێڕ|Car Gear Stick", 
            "ئیستۆپ|Car Brake Pedal", "بەزین|Petrol Station", "غاز|Gas Canister", "دیزڵ|Diesel Pump", "گزۆز|Car Exhaust", "جام|Car Windshield", "سکان|Steering Wheel", "هەلیکۆپتەر|Helicopter",
            "پیکەب|Pickup Truck", "تراکتۆر|Tractor", "کرێن|Construction Crane", "دەبابە|Military Tank", "مەکینە|Car Engine", "رۆن|Motor Oil", "پەمپ|Air Pump", "باتری|Car Battery"
        ],
        "کار": [
            "دکتۆر|Doctor", "مامۆستا|Teacher Classroom", "ئەندازیار|Civil Engineer", "پۆلیس|Police Officer", "پێشمەرگە|Peshmerga Soldier", "ئاسایش|Security Guard", "حەلاق|Barber Shop", 
            "شۆفێر|Driver", "فیتەر|Car Mechanic", "وەستایێ کەهرەبێ|Electrician", "وەستایێ خانیێ|Construction Worker", "پارێزەر|Lawyer", "دادوەر|Judge Gavel", 
            "بازرگان|Businessman", "فرۆشیار|Salesman", "نەجار|Carpenter", "خەیات|Tailor", "نانپێژ|Baker", "قەساب|Butcher Meat", "فڕۆکەڤان|Pilot", 
            "یاریزان|Football Player", "رۆژنامەڤان|Journalist Reporter", "وەرزێڕ|Farmer", "ماسیگر|Fisherman", "ئاگرکوژ|Firefighter", "پەرستار|Nurse", 
            "دەرمانساز|Pharmacist", "فۆتۆگرافەر|Photographer", "شێف|Chef Cooking", "گارسۆن|Waiter", "وەرگێڕ|Translator", "نوڤیسەر|Writer", 
            "گۆرانیبێژ|Singer on Stage", "ئەکتەر|Actor Movie", "مەڵا|Imam Mosque", "سەرباز|Soldier", "رەسام|Artist Painter", "سەرۆک|President Podium", "وەزیر|Minister",
            "بەربەر|Barber", "کابرایێ دلیڤەری|Delivery Man", "پاسەوان|Bodyguard", "خزمەتگوزار|Cleaner Janitor", "زێرینگر|Goldsmith", "بەقال|Grocer Store",
            "دکتۆرێ ددانا|Dentist"
        ],
        "تەکنەلۆژیا": [
            "لاپتۆپ|Laptop", "ئایپاد|iPad", "تەباخ|Gas Stove", "پلایستەیشن|PlayStation 5", "ئێکس بۆکس|Xbox Series X", "ماوس|Computer Mouse", "کیبۆرد|Computer Keyboard", 
            "فلاش|USB Flash Drive", "هارد|Hard Drive", "کامیرە|DSLR Camera", "درۆن|Drone Camera", "ڕۆبۆت|Robot", "سەتەلایت|Satellite Dish", "ڕادێۆ|Radio Set", 
            "باتری|AA Battery", "وایەر|Electric Cable", "پلاک|Power Plug", "سێرڤەر|Datacenter Server", "ئینتەرنێت|Internet Icon", "شاشە|Computer Monitor", "مایکرۆفۆن|Microphone", 
            "دەنگ|Speaker Sound", "بلوتوث|Bluetooth Icon", "سیمکارت|SIM Card", "تەبرید|Air Cooler", "گڵۆپ|Light Bulb", "سویچ|Light Switch", "مۆدێم|Internet Modem",
            "تەلەفۆن|Landline Phone", "سەماعە|Audio Speaker", "پرێنتەر|Printer"
        ],
        "جلوبەرگ": [
             "قەمسەلە|Winter Jacket", "پانتۆڵ|Jeans Trousers", "تیشێرت|T-Shirt", "کراس|Dress Shirt", "شەروال|Kurdish Men Clothing", "جلی کوردی|Kurdish Traditional Clothes",
             "کەڤوک|Coat", "پێلاڤ|Shoes", "نەعال|Slippers", "گۆرە|Socks", "کڵاڤ|Hat", "شەبکە|Baseball Cap", "پشتێن|Belt", "سەعەت|Wrist Watch",
             "چاڤیلکە|Glasses", "ملپێچ|Scarf", "دەستکێش|Gloves", "بیجامە|Pajamas", "شۆرت|Shorts", "بەرگ|Men Suit", "کراسێ خەوێ|Nightgown",
             "بوت|Boots", "جزدان|Wallet", "جانتا|Backpack", "زێر|Gold Jewellery", "زیڤ|Silver Ring", "ئەلقە|Wedding Ring"
        ],
        "سروشت": [
            "چیایێ گارە|Gara Mountain Kurdistan", "چیایێ مەتین|Mateen Mountain", "ڕووبار|River", "دەریا|Sea Beach", "ئەسمان|Blue Sky", "هەیڤ|Moon", "ڕۆژ|Sun",
            "ستێرک|Stars Night", "عەور|Clouds", "باران|Rain", "بەفر|Snow", "تەزرە|Hail Weather", "با|Windy Weather", "تۆز|Dust Storm", "گژوگیا|Green Grass", "دار|Tree",
            "گوڵ|Flower", "بەرمای|Lake Water", "بیابان|Desert Sand", "دارستان|Forest", "ئاڤ|Water Splash", "خوێ|Sand Beach", "بەڤر|Ice Cube", "ئاگر|Fire Flame",
            "دویکێل|Smoke", "خاڕ|Soil Earth", "بەر|Rock Stone", "شکەفت|Cave", "سێلاڤ|Waterfall", "قەوسەقەزەح|Rainbow"
        ]
    };

    let players = [];
    let gameData = { imposterIndex: -1, wordKu: "", wordEn: "", currentIndex: 0 };
    
    // لیستا هاڤالێن تە بۆ ڕاگرتنا وێنەی
    const friendsList = ["Sidad", "Amad", "Ayad", "Imran", "Rayan"];

    const addBtn = document.getElementById('add-btn-id');
    const inputField = document.getElementById('player-name');

    // چارەسەرییا ئایفۆنێ
    ['click', 'touchstart'].forEach(evt => {
        addBtn.addEventListener(evt, function(e) {
            if(e.cancelable && evt === 'touchstart') e.preventDefault(); 
            if(evt === 'click' || evt === 'touchstart') addPlayerLogic();
        }, {passive: false});
    });

    inputField.addEventListener("keypress", function(event) {
        if (event.key === "Enter") {
            event.preventDefault();
            addPlayerLogic();
        }
    });

    function addPlayerLogic() {
        const name = inputField.value.trim();
        if (name) {
            players.push(name);
            inputField.value = "";
            renderPlayers();
            inputField.focus();
        }
    }

    function renderPlayers() {
        const list = document.getElementById('player-list-ui');
        list.innerHTML = players.map((p, i) => `
            <div class="player-item">
                <span>${i + 1}. ${p}</span>
                <span class="delete-icon" onclick="removePlayer(${i})">✖</span>
            </div>
        `).join('');
        
        const startBtn = document.getElementById('start-btn');
        if (players.length >= 3) {
            startBtn.classList.remove('hidden');
        } else {
            startBtn.classList.add('hidden');
        }
    }

    window.removePlayer = function(i) {
        players.splice(i, 1);
        renderPlayers();
    };

    // Game Start Logic
    document.getElementById('start-btn').addEventListener('click', function() {
        const cat = document.getElementById('category-select').value;
        let list = [];
        
        if (cat === "Random") {
            Object.values(rawData).forEach(arr => list.push(...arr));
        } else {
            list = rawData[cat];
        }
        
        const rawSelection = list[Math.floor(Math.random() * list.length)];
        const splitWord = rawSelection.split('|');
        gameData.wordKu = splitWord[0];
        gameData.wordEn = splitWord[1];

        gameData.imposterIndex = Math.floor(Math.random() * players.length);
        gameData.currentIndex = 0;

        document.getElementById('setup-screen').classList.add('hidden');
        document.getElementById('game-screen').classList.remove('hidden');
        document.getElementById('finish-area').classList.add('hidden');
        
        showTurn();
    });

    function showTurn() {
        document.getElementById('turn-name').innerText = "نۆکا ( " + players[gameData.currentIndex] + " )";
        const card = document.getElementById('card');
        
        // Reset Card State
        card.innerHTML = '<span class="word-ku" style="font-size:28px">نیشان بدە 👁️</span>';
        card.style.background = "#f1c40f";
        card.style.color = "#2c3e50";
        card.style.pointerEvents = "auto";
        
        document.getElementById('next-player-btn').classList.add('hidden');
    }

    // Click on Card Logic
    document.getElementById('card').addEventListener('click', function() {
        const card = this;
        // Prevent re-click if already revealed
        if (card.style.background === "rgb(231, 76, 60)" || card.style.background === "rgb(46, 204, 113)") return;

        if (gameData.currentIndex === gameData.imposterIndex) {
            // IMPOSTER
            card.innerHTML = `
                <span class="word-ku" style="font-size:36px">🤫 تو خائینی!</span>
                <span class="word-en">(You are the Imposter)</span>
            `;
            card.style.background = "#e74c3c"; 
            card.style.color = "white";
        } else {
            // REGULAR PLAYER
            const isFriend = friendsList.includes(gameData.wordEn);
            
            // Generate Image URL dynamically using Pollinations AI (It's free and covers everything)
            // We clean the string and add "photo" to ensure realistic results
            const safeSearch = encodeURIComponent(gameData.wordEn);
            const imageUrl = `https://image.pollinations.ai/prompt/photorealistic%20image%20of%20${safeSearch}?width=400&height=300&nologo=true&model=flux`;

            let imageHtml = '';
            if (!isFriend) {
                // Show loading first, then image
                imageHtml = `
                    <div class="loading-spinner" id="spinner"></div>
                    <img src="${imageUrl}" class="card-image" onload="this.style.display='block'; document.getElementById('spinner').style.display='none';" onerror="this.style.display='none';">
                `;
            }

            card.innerHTML = `
                ${imageHtml}
                <span class="word-ku">${gameData.wordKu}</span>
                <span class="word-en">(${gameData.wordEn})</span>
            `;
            card.style.background = "#2ecc71"; 
            card.style.color = "white";
        }
        
        if (gameData.currentIndex < players.length - 1) {
            document.getElementById('next-player-btn').classList.remove('hidden');
        } else {
            document.getElementById('finish-area').classList.remove('hidden');
        }
    });

    document.getElementById('next-player-btn').addEventListener('click', function() {
        gameData.currentIndex++;
        showTurn();
    });

    document.getElementById('reset-btn-id').addEventListener('click', function() {
        document.getElementById('game-screen').classList.add('hidden');
        document.getElementById('setup-screen').classList.remove('hidden');
        gameData.imposterIndex = -1;
        gameData.wordKu = "";
        gameData.wordEn = "";
        gameData.currentIndex = 0;
    });

</script>

</body>
</html>
