<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>DETECTIVE 2D · MEGA EDITION</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            image-rendering: pixelated;
            image-rendering: crisp-edges;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: #0a0a0a;
            font-family: 'Courier New', monospace;
            color: #e0e0e0;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            touch-action: none;
        }

        #gameContainer {
            width: 100vw;
            height: 100vh;
            max-width: 1280px;
            max-height: 720px;
            background: #000;
            border: 4px solid #8b4513;
            position: relative;
            box-shadow: 0 0 50px rgba(139, 69, 19, 0.5);
            margin: auto;
            overflow: hidden;
        }

        canvas {
            width: 100%;
            height: 100%;
            display: block;
            image-rendering: pixelated;
            image-rendering: crisp-edges;
            touch-action: none;
        }

        /* UI Overlay */
        .ui-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 10;
        }

        .top-bar {
            display: flex;
            justify-content: space-between;
            padding: 10px;
            background: rgba(0,0,0,0.8);
            border-bottom: 2px solid #8b4513;
            pointer-events: auto;
            flex-wrap: wrap;
        }

        .player-info {
            display: flex;
            gap: 15px;
            color: #8b4513;
            font-size: clamp(10px, 2vw, 14px);
            flex-wrap: wrap;
        }

        .case-info {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .case-badge {
            background: #8b4513;
            color: white;
            padding: 2px 10px;
            font-size: clamp(10px, 2vw, 12px);
            white-space: nowrap;
        }

        .inventory-bar {
            position: absolute;
            bottom: 10px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 5px;
            background: rgba(0,0,0,0.8);
            padding: 10px;
            border: 2px solid #8b4513;
            pointer-events: auto;
            flex-wrap: wrap;
            justify-content: center;
            max-width: 90%;
        }

        .inventory-slot {
            width: clamp(30px, 8vw, 50px);
            height: clamp(30px, 8vw, 50px);
            background: #1a1a1a;
            border: 2px solid #333;
            image-rendering: pixelated;
            position: relative;
        }

        .inventory-slot.selected {
            border-color: #8b4513;
            box-shadow: 0 0 10px #8b4513;
        }

        .inventory-slot.active {
            border-color: #ffd700;
        }

        /* Virtual Joystick for mobile */
        .joystick-container {
            position: absolute;
            bottom: 100px;
            left: 50px;
            width: 120px;
            height: 120px;
            background: rgba(0,0,0,0.5);
            border: 2px solid #8b4513;
            border-radius: 60px;
            display: none;
            pointer-events: auto;
            touch-action: none;
            z-index: 50;
        }

        .joystick {
            width: 50px;
            height: 50px;
            background: #8b4513;
            border-radius: 25px;
            position: absolute;
            top: 35px;
            left: 35px;
            pointer-events: none;
        }

        /* Dialogue Box */
        .dialogue-box {
            position: absolute;
            bottom: 10%;
            left: 50%;
            transform: translateX(-50%);
            width: min(600px, 90%);
            max-height: 60vh;
            background: #0f0f0f;
            border: 4px solid #8b4513;
            padding: 20px;
            display: none;
            pointer-events: auto;
            z-index: 20;
            overflow-y: auto;
            box-shadow: 0 0 30px rgba(139, 69, 19, 0.5);
        }

        .dialogue-box.active {
            display: block;
        }

        .dialogue-name {
            color: #8b4513;
            font-size: clamp(14px, 3vw, 18px);
            margin-bottom: 10px;
            border-bottom: 1px solid #333;
            padding-bottom: 5px;
        }

        .dialogue-text {
            color: #ccc;
            font-size: clamp(12px, 2.5vw, 14px);
            line-height: 1.6;
            margin-bottom: 20px;
            min-height: 60px;
        }

        .dialogue-options {
            display: flex;
            flex-direction: column;
            gap: 8px;
            max-height: 300px;
            overflow-y: auto;
        }

        .dialogue-option {
            background: #1a1a1a;
            border: 2px solid #333;
            padding: 12px;
            color: white;
            cursor: pointer;
            font-size: clamp(11px, 2.5vw, 13px);
            transition: all 0.2s;
            word-break: break-word;
        }

        .dialogue-option:hover {
            border-color: #8b4513;
            background: #2a2a2a;
            transform: translateX(5px);
        }

        .dialogue-option:active {
            background: #8b4513;
        }

        /* Notification */
        .notification {
            position: absolute;
            top: 50px;
            right: 20px;
            background: #0f0f0f;
            border: 2px solid #8b4513;
            padding: 10px 20px;
            z-index: 30;
            animation: slideIn 0.3s;
            pointer-events: none;
            font-size: clamp(10px, 2vw, 12px);
            max-width: 80%;
        }

        @keyframes slideIn {
            from { right: -100%; }
            to { right: 20px; }
        }

        /* Auth Screen */
        .auth-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #0a0a0a;
            z-index: 100;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .auth-box {
            background: #0f0f0f;
            border: 4px solid #8b4513;
            padding: clamp(20px, 5vw, 40px);
            width: min(400px, 90%);
            text-align: center;
        }

        .auth-title {
            font-size: clamp(20px, 6vw, 32px);
            color: #8b4513;
            margin-bottom: 30px;
            letter-spacing: 4px;
        }

        .auth-input {
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            background: #1a1a1a;
            border: 2px solid #333;
            color: #fff;
            font-family: 'Courier New', monospace;
            font-size: clamp(12px, 3vw, 16px);
        }

        .auth-button {
            width: 100%;
            padding: 15px;
            background: #8b4513;
            color: white;
            border: none;
            font-size: clamp(14px, 4vw, 18px);
            cursor: pointer;
            margin: 20px 0;
        }

        .auth-button:hover {
            background: #a05a1e;
        }

        /* Case Solved */
        .solved-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.95);
            z-index: 200;
            display: none;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .solved-box {
            background: #0f0f0f;
            border: 4px solid #8b4513;
            padding: clamp(20px, 5vw, 40px);
            text-align: center;
            max-width: min(600px, 90%);
        }

        .solved-title {
            font-size: clamp(24px, 8vw, 48px);
            color: #8b4513;
            margin-bottom: 30px;
        }

        .solved-stats {
            font-size: clamp(12px, 3vw, 16px);
            color: #ccc;
            margin: 30px 0;
            line-height: 2;
        }

        .solved-button {
            padding: 15px 30px;
            background: #8b4513;
            color: white;
            border: none;
            font-size: clamp(14px, 4vw, 18px);
            cursor: pointer;
            width: 100%;
        }

        /* Mobile/Desktop adaptability */
        @media (max-width: 768px) {
            .top-bar {
                flex-direction: column;
                gap: 5px;
            }
            
            .joystick-container {
                display: block;
            }
            
            .inventory-bar {
                bottom: 120px;
            }
        }

        @media (min-width: 1280px) {
            #gameContainer {
                margin: 20px auto;
            }
        }
    </style>
</head>
<body>
    <div id="gameContainer">
        <canvas id="gameCanvas" width="1280" height="720"></canvas>

        <!-- UI Overlay -->
        <div class="ui-overlay">
            <div class="top-bar">
                <div class="player-info">
                    <span id="playerName">DETECTIVE</span>
                    <span id="playerHealth">❤️ 100</span>
                    <span id="playerStamina">⚡ 100</span>
                    <span id="playerMoney">💰 500</span>
                </div>
                <div class="case-info">
                    <span class="case-badge" id="activeCaseCount">0 CASES</span>
                    <span class="case-badge" id="currentDistrict">DOWNTOWN</span>
                    <span class="case-badge" id="currentTime">08:00</span>
                </div>
            </div>

            <div class="inventory-bar" id="inventoryBar"></div>

            <!-- Virtual Joystick (mobile) -->
            <div class="joystick-container" id="joystickContainer">
                <div class="joystick" id="joystick"></div>
            </div>

            <div class="dialogue-box" id="dialogueBox">
                <div class="dialogue-name" id="dialogueName">Witness</div>
                <div class="dialogue-text" id="dialogueText">Hello, detective...</div>
                <div class="dialogue-options" id="dialogueOptions"></div>
            </div>
        </div>

        <!-- Auth Screen -->
        <div class="auth-screen" id="authScreen">
            <div class="auth-box">
                <div class="auth-title">DETECTIVE 2D</div>
                <input type="text" class="auth-input" id="authUsername" placeholder="ENTER YOUR NAME">
                <button class="auth-button" id="authButton">BEGIN INVESTIGATION</button>
            </div>
        </div>

        <!-- Case Solved Screen -->
        <div class="solved-screen" id="solvedScreen">
            <div class="solved-box">
                <div class="solved-title">CASE CLOSED</div>
                <div class="solved-stats" id="solvedStats"></div>
                <button class="solved-button" id="continueButton">CONTINUE</button>
            </div>
        </div>
    </div>

    <script>
        // ==================== WORLD GENERATOR ====================
        class WorldGenerator {
            constructor() {
                this.tileSize = 16;
                this.worldWidth = 150;
                this.worldHeight = 150;
                
                this.tiles = {
                    EMPTY: 0,
                    WALL: 1,
                    DOOR: 2,
                    ROAD: 3,
                    BUILDING: 4,
                    TREE: 5,
                    WATER: 6,
                    SHOP: 7,
                    POLICE: 8,
                    HOSPITAL: 9,
                    HOUSE: 10,
                    BAR: 11
                };

                // 10 districts
                this.districts = [
                    { name: "DOWNTOWN", color: "#8b4513", x: 10, y: 10, width: 25, height: 25, wealth: 80, crime: 40 },
                    { name: "INDUSTRIAL", color: "#555", x: 45, y: 10, width: 30, height: 25, wealth: 20, crime: 90 },
                    { name: "RIVERSIDE", color: "#2a5a2a", x: 85, y: 10, width: 25, height: 25, wealth: 90, crime: 20 },
                    { name: "OLD TOWN", color: "#b8860b", x: 10, y: 45, width: 25, height: 30, wealth: 50, crime: 60 },
                    { name: "DOCKS", color: "#2a5a8b", x: 45, y: 45, width: 30, height: 30, wealth: 30, crime: 85 },
                    { name: "SUBURBS", color: "#5a5a2a", x: 85, y: 45, width: 25, height: 30, wealth: 70, crime: 30 },
                    { name: "MARKET", color: "#cd853f", x: 10, y: 85, width: 30, height: 25, wealth: 60, crime: 50 },
                    { name: "UNIVERSITY", color: "#6a5acd", x: 50, y: 85, width: 25, height: 25, wealth: 75, crime: 25 },
                    { name: "CEMETERY", color: "#2f4f4f", x: 85, y: 85, width: 25, height: 25, wealth: 0, crime: 70 },
                    { name: "RED LIGHT", color: "#8b0000", x: 120, y: 45, width: 20, height: 40, wealth: 40, crime: 95 }
                ];

                this.generateWorld();
            }

            generateWorld() {
                this.world = Array(this.worldHeight).fill().map(() => Array(this.worldWidth).fill(this.tiles.EMPTY));
                
                // Generate base terrain
                for (let y = 0; y < this.worldHeight; y++) {
                    for (let x = 0; x < this.worldWidth; x++) {
                        // Roads (grid pattern)
                        if (x % 15 === 0 || y % 15 === 0) {
                            this.world[y][x] = this.tiles.ROAD;
                        }
                        // Random trees in empty areas
                        else if (Math.random() > 0.9 && this.world[y][x] === this.tiles.EMPTY) {
                            this.world[y][x] = this.tiles.TREE;
                        }
                    }
                }

                // Generate districts with buildings
                this.districts.forEach(district => {
                    for (let y = district.y; y < district.y + district.height; y++) {
                        for (let x = district.x; x < district.x + district.width; x++) {
                            if (y < this.worldHeight && x < this.worldWidth) {
                                let roll = Math.random();
                                if (roll > 0.7) {
                                    // Random building types based on district
                                    if (district.name === "MARKET") {
                                        this.world[y][x] = this.tiles.SHOP;
                                    } else if (district.name === "DOWNTOWN") {
                                        this.world[y][x] = [this.tiles.POLICE, this.tiles.BUILDING, this.tiles.SHOP][Math.floor(Math.random() * 3)];
                                    } else if (district.name === "RED LIGHT") {
                                        this.world[y][x] = this.tiles.BAR;
                                    } else {
                                        this.world[y][x] = [this.tiles.BUILDING, this.tiles.HOUSE][Math.floor(Math.random() * 2)];
                                    }
                                }
                            }
                        }
                    }
                });

                // Add water
                for (let y = 130; y < 150; y++) {
                    for (let x = 0; x < 40; x++) {
                        this.world[y][x] = this.tiles.WATER;
                    }
                }

                return this.world;
            }

            getDistrictAt(x, y) {
                return this.districts.find(d => 
                    x >= d.x && x < d.x + d.width &&
                    y >= d.y && y < d.y + d.height
                ) || this.districts[0];
            }

            getBuildingTypeAt(x, y) {
                if (x >= 0 && x < this.worldWidth && y >= 0 && y < this.worldHeight) {
                    return this.world[y][x];
                }
                return this.tiles.EMPTY;
            }
        }

        // ==================== MEGA DIALOGUE GENERATOR ====================
        class DialogueGenerator {
            constructor() {
                // Massive name database (100+ names)
                this.firstNames = [
                    "James", "Mary", "John", "Patricia", "Robert", "Jennifer", "Michael", "Linda",
                    "William", "Elizabeth", "David", "Barbara", "Richard", "Susan", "Joseph", "Jessica",
                    "Thomas", "Sarah", "Charles", "Karen", "Christopher", "Nancy", "Daniel", "Lisa",
                    "Matthew", "Betty", "Anthony", "Margaret", "Donald", "Sandra", "Mark", "Ashley",
                    "Paul", "Kimberly", "Steven", "Donna", "Andrew", "Michelle", "Kenneth", "Dorothy",
                    "George", "Carol", "Joshua", "Amanda", "Kevin", "Melissa", "Brian", "Deborah",
                    "Edward", "Stephanie", "Ronald", "Rebecca", "Timothy", "Laura", "Jason", "Helen",
                    "Jeffrey", "Sharon", "Ryan", "Cynthia", "Jacob", "Kathleen", "Gary", "Amy",
                    "Nicholas", "Shirley", "Eric", "Angela", "Stephen", "Anna", "Jonathan", "Ruth",
                    "Larry", "Brenda", "Justin", "Pamela", "Scott", "Nicole", "Brandon", "Katherine",
                    "Benjamin", "Virginia", "Samuel", "Christina", "Gregory", "Debra", "Frank", "Rachel",
                    "Alexander", "Carolyn", "Raymond", "Janet", "Patrick", "Maria", "Jack", "Heather",
                    "Dennis", "Diane", "Jerry", "Julie", "Tyler", "Joyce", "Aaron", "Victoria",
                    "Henry", "Kelly", "Douglas", "Christine", "Peter", "Joan", "Jose", "Evelyn",
                    "Adam", "Martha", "Zachary", "Cheryl", "Walter", "Megan", "Nathan", "Andrea"
                ];

                this.lastNames = [
                    "Smith", "Johnson", "Williams", "Brown", "Jones", "Garcia", "Miller", "Davis",
                    "Rodriguez", "Martinez", "Hernandez", "Lopez", "Gonzalez", "Wilson", "Anderson",
                    "Thomas", "Taylor", "Moore", "Jackson", "Martin", "Lee", "Perez", "Thompson",
                    "White", "Harris", "Sanchez", "Clark", "Ramirez", "Lewis", "Robinson", "Walker",
                    "Young", "Allen", "King", "Wright", "Scott", "Torres", "Nguyen", "Hill",
                    "Flores", "Green", "Adams", "Nelson", "Baker", "Hall", "Rivera", "Campbell",
                    "Mitchell", "Carter", "Roberts", "Gomez", "Phillips", "Evans", "Turner", "Diaz",
                    "Parker", "Cruz", "Edwards", "Collins", "Reyes", "Stewart", "Morris", "Morales",
                    "Murphy", "Cook", "Rogers", "Gutierrez", "Ortiz", "Morgan", "Cooper", "Peterson",
                    "Bailey", "Reed", "Kelly", "Howard", "Ramos", "Kim", "Cox", "Ward",
                    "Richardson", "Watson", "Brooks", "Chavez", "Wood", "James", "Bennett", "Gray",
                    "Mendoza", "Ruiz", "Hughes", "Price", "Alvarez", "Castillo", "Sanders", "Patel",
                    "Myers", "Long", "Ross", "Foster", "Jimenez", "Powell", "Jenkins", "Perry",
                    "Russell", "Sullivan", "Bell", "Coleman", "Butler", "Henderson", "Barnes", "Gonzales"
                ];

                // Crime types
                this.crimes = [
                    "MURDER", "ROBBERY", "ASSAULT", "BURGLARY", "FRAUD", "KIDNAPPING",
                    "ARSON", "POISONING", "STRANGLING", "SHOOTING", "STABBING", "POISON",
                    "BLACKMAIL", "EXTORTION", "MANSLAUGHTER", "VEHICULAR MANSLAUGHTER"
                ];

                // Locations
                this.locations = [
                    "at home", "at work", "in the bar", "at the market", "in the park",
                    "near the river", "in the alley", "at the station", "in the hotel",
                    "at the hospital", "in the church", "at the cemetery", "in the basement",
                    "on the roof", "in the garage", "in the warehouse", "at the docks"
                ];

                // Times
                this.times = [
                    "midnight", "3 AM", "dawn", "morning", "noon", "afternoon",
                    "dusk", "evening", "late night", "early hours", "sunset", "sunrise"
                ];

                // Witness statements (100+ combinations)
                this.witnessStatements = [
                    "I saw a shadow", "heard a scream", "noticed someone running",
                    "saw a car speeding away", "heard glass breaking", "saw a fight",
                    "heard arguing", "noticed strange lights", "saw someone hiding",
                    "heard footsteps", "saw a figure in the window", "heard a gunshot"
                ];

                // Relationship types
                this.relationships = [
                    "friend", "enemy", "lover", "spouse", "ex-spouse", "sibling",
                    "parent", "child", "cousin", "colleague", "boss", "employee",
                    "neighbor", "cellmate", "drug dealer", "client", "stalker",
                    "blackmailer", "accomplice", "witness", "stranger", "relative"
                ];

                // Secrets (50+)
                this.secrets = [
                    "having an affair", "hiding money", "lying about alibi",
                    "knows the killer", "was at the scene", "has the weapon",
                    "owes money", "was threatened", "is being blackmailed",
                    "has a criminal record", "is undercover cop", "is FBI agent",
                    "witnessed everything", "was drugged", "lost memory",
                    "is actually the killer's relative", "works for the mafia",
                    "is in witness protection", "is a former convict",
                    "has gambling debts", "sells drugs", "is an informant"
                ];

                // Moods
                this.moods = [
                    "nervous", "calm", "aggressive", "scared", "confident",
                    "lying", "truthful", "evasive", "cooperative", "hostile",
                    "drunk", "sober", "tired", "energetic", "suspicious"
                ];
            }

            // Generate UNIQUE dialogue for NPC (50,000+ combinations)
            generateDialogue(npc, victim, killerId, allNPCs) {
                const isKiller = npc.id === killerId;
                const dialogue = [];
                
                // Generate 10-15 questions
                const questionCount = 10 + Math.floor(Math.random() * 6);
                
                for (let i = 0; i < questionCount; i++) {
                    const questionType = Math.floor(Math.random() * 15);
                    let question = "";
                    let answer = "";
                    
                    switch(questionType) {
                        case 0: // Alibi
                            question = "Where were you at " + this.times[Math.floor(Math.random() * this.times.length)] + "?";
                            if (isKiller) {
                                answer = "I was " + this.locations[Math.floor(Math.random() * this.locations.length)] + ". Alone. No one saw me.";
                            } else {
                                answer = "I was " + this.locations[Math.floor(Math.random() * this.locations.length)] + ". " +
                                        (Math.random() > 0.5 ? "My friend saw me there." : "I was alone but I remember clearly.");
                            }
                            break;
                            
                        case 1: // Relationship with victim
                            question = `How did you know ${victim}?`;
                            const relation = this.relationships[Math.floor(Math.random() * this.relationships.length)];
                            if (isKiller && Math.random() > 0.7) {
                                answer = `We were ${relation}. But we had problems. Serious problems.`;
                            } else {
                                answer = `We were ${relation}. ` + (Math.random() > 0.5 ? "Good relationship." : "We didn't talk much.");
                            }
                            break;
                            
                        case 2: // Witness statement
                            question = "Did you see anything suspicious?";
                            if (isKiller) {
                                answer = "No. Nothing. I saw nothing.";
                            } else {
                                answer = this.witnessStatements[Math.floor(Math.random() * this.witnessStatements.length)] + ". " +
                                        (Math.random() > 0.5 ? "It was around " + this.times[Math.floor(Math.random() * this.times.length)] : "");
                            }
                            break;
                            
                        case 3: // Secret
                            question = "Do you have any secrets you want to share?";
                            const secret = this.secrets[Math.floor(Math.random() * this.secrets.length)];
                            if (isKiller) {
                                answer = `I... I'm ${secret}. But please don't tell anyone.`;
                            } else {
                                answer = `Well, I'm ${secret}. But that has nothing to do with the case.`;
                            }
                            break;
                            
                        case 4: // Other NPCs
                            if (allNPCs.length > 1) {
                                let otherNPC = allNPCs.find(n => n.id !== npc.id);
                                if (otherNPC) {
                                    question = `What about ${otherNPC.name}?`;
                                    if (Math.random() > 0.6) {
                                        answer = `I saw ${otherNPC.name} near the crime scene. They were acting strange.`;
                                    } else if (Math.random() > 0.3) {
                                        answer = `${otherNPC.name} and the victim were enemies. Everyone knows that.`;
                                    } else {
                                        answer = `I don't know. ${otherNPC.name} seems trustworthy.`;
                                    }
                                }
                            }
                            break;
                            
                        case 5: // Motive
                            question = "Who would want them dead?";
                            if (isKiller) {
                                answer = "I have no idea. They were loved by everyone.";
                            } else {
                                let suspects = allNPCs.filter(n => !n.isKiller).map(n => n.name.split(' ')[0]).join(", ");
                                answer = `Maybe ${suspects}? Someone had a reason.`;
                            }
                            break;
                            
                        case 6: // Weapon
                            question = "Do you know anything about the weapon?";
                            if (isKiller) {
                                answer = "No. I never saw it.";
                            } else {
                                answer = "I heard it was a " + ["knife", "gun", "rope", "poison"][Math.floor(Math.random() * 4)] + ". " +
                                        (Math.random() > 0.5 ? "I saw someone with something similar." : "");
                            }
                            break;
                            
                        case 7: // Time
                            question = "What time did you arrive?";
                            let hour = Math.floor(Math.random() * 12) + 1;
                            let period = Math.random() > 0.5 ? "PM" : "AM";
                            answer = `Around ${hour}:${Math.floor(Math.random() * 6)}0 ${period}. I think.`;
                            break;
                            
                        case 8: // Fear
                            question = "What are you afraid of?";
                            answer = ["Being caught", "The dark", "The killer", "Nothing", "Losing my job", 
                                     "My family", "The police", "This city"][Math.floor(Math.random() * 8)];
                            break;
                            
                        case 9: // Personal life
                            question = "Tell me about yourself.";
                            answer = `I work as a ${npc.occupation}. I live in ${npc.district}. ` +
                                    (Math.random() > 0.5 ? "I have a family." : "I live alone.");
                            break;
                            
                        case 10: // Evidence
                            question = "Did you see any evidence?";
                            if (isKiller) {
                                answer = "No. I wasn't there.";
                            } else {
                                answer = "I saw " + ["a knife", "blood", "footprints", "a note", "broken glass", "nothing"][Math.floor(Math.random() * 6)] + ".";
                            }
                            break;
                            
                        case 11: // Suspicions
                            question = "Who do you suspect?";
                            if (isKiller) {
                                answer = "I don't know. It could be anyone.";
                            } else {
                                let suspect = allNPCs[Math.floor(Math.random() * allNPCs.length)].name;
                                answer = `I think ${suspect} is hiding something.`;
                            }
                            break;
                            
                        case 12: // Weather
                            question = "What was the weather like?";
                            answer = ["Rainy", "Foggy", "Clear", "Stormy", "Cold", "Warm"][Math.floor(Math.random() * 6)] + ". " +
                                    (Math.random() > 0.5 ? "I remember clearly." : "Hard to remember.");
                            break;
                            
                        case 13: // Feelings
                            question = "How do you feel about all this?";
                            answer = ["I'm scared", "I'm sad", "I'm angry", "I'm confused", "I'm relieved", 
                                     "I don't care", "I want justice", "I want revenge"][Math.floor(Math.random() * 8)];
                            break;
                            
                        case 14: // Final question
                            question = "Is there anything else you want to say?";
                            if (isKiller && Math.random() > 0.8) {
                                answer = "I... I didn't mean to do it. It was an accident.";
                            } else {
                                answer = ["No", "That's all", "Be careful", "The killer is still out there", 
                                         "I need to go", "Good luck detective"][Math.floor(Math.random() * 6)];
                            }
                            break;
                    }
                    
                    dialogue.push({ question, answer });
                }
                
                return dialogue;
            }

            // Generate random occupation
            getRandomOccupation() {
                const occupations = [
                    "bartender", "doctor", "teacher", "lawyer", "mechanic", "sailor",
                    "priest", "nurse", "engineer", "artist", "writer", "musician",
                    "chef", "driver", "security", "clerk", "manager", "owner",
                    "unemployed", "retired", "student", "professor", "scientist",
                    "detective", "journalist", "photographer", "actor", "musician"
                ];
                return occupations[Math.floor(Math.random() * occupations.length)];
            }

            // Generate random schedule (where they go at different times)
            generateSchedule(district, world) {
                const schedule = [];
                
                // Morning (6-12): work or home
                schedule.push({
                    hour: 8,
                    location: Math.random() > 0.3 ? "work" : "home",
                    x: 0, y: 0 // Will be set by world
                });
                
                // Afternoon (12-18): work or market
                schedule.push({
                    hour: 14,
                    location: Math.random() > 0.4 ? "work" : "market",
                    x: 0, y: 0
                });
                
                // Evening (18-22): bar or home
                schedule.push({
                    hour: 20,
                    location: Math.random() > 0.5 ? "bar" : "home",
                    x: 0, y: 0
                });
                
                // Night (22-6): home
                schedule.push({
                    hour: 23,
                    location: "home",
                    x: 0, y: 0
                });
                
                return schedule;
            }
        }

        // ==================== MEGA CASE GENERATOR ====================
        class MegaCaseGenerator {
            constructor(world) {
                this.world = world;
                this.dialogueGen = new DialogueGenerator();
                
                // Massive victim database (50+)
                this.victims = [
                    "Victor Blackwood", "Eleanor Vance", "Marcus Webb", "Diana Prince",
                    "Thomas Crown", "Victoria Sterling", "Richard Castle", "Patricia Hale",
                    "Leonard Wolfe", "Catherine Cross", "Jonathan Reed", "Elizabeth Shaw",
                    "William Graves", "Margaret White", "Charles Bishop", "Rebecca Lowe",
                    "Alexander Pierce", "Isabella Ross", "Benjamin Fox", "Sophia Knight",
                    "Gabriel Stone", "Aurora Grey", "Sebastian Cole", "Penelope Moss",
                    "Julian Frost", "Serena Winters", "Damian Black", "Veronica Chase",
                    "Lucian Wolfe", "Arabella Thorn", "Caspian Vale", "Ophelia Dark",
                    "Magnus Iron", "Lilith Raven", "Orion Star", "Celeste Moon",
                    "Atticus Finch", "Scarlett O'Hara", "Jay Gatsby", "Holden Caulfield",
                    "Sherlock Holmes", "Hercule Poirot", "Sam Spade", "Philip Marlowe",
                    "Nancy Drew", "Veronica Mars", "Dexter Morgan", "Joe Goldberg"
                ];

                // Crime methods (20+)
                this.methods = [
                    "STABBING", "POISONING", "STRANGULATION", "BLUNT FORCE", "DROWNING",
                    "FALL FROM HEIGHT", "GUNSHOT", "ASPHYXIATION", "ELECTROCUTION",
                    "EXPLOSION", "HIT AND RUN", "ARSON", "HYPOTHERMIA", "STARVATION",
                    "BLEEDING OUT", "CRUSHING", "DISMEMBERMENT", "SUFFOCATION",
                    "BEATING", "SNAKE VENOM", "RADIATION", "FREEZING", "BURNING"
                ];
            }

            // Generate a MEGA case with 8-15 NPCs
            generateCase(district) {
                const caseId = Math.floor(Math.random() * 100000).toString().padStart(6, '0');
                const victim = this.victims[Math.floor(Math.random() * this.victims.length)];
                const method = this.methods[Math.floor(Math.random() * this.methods.length)];
                
                // Generate 8-15 NPCs
                const npcCount = 8 + Math.floor(Math.random() * 8);
                const npcs = [];
                const killerId = Math.floor(Math.random() * npcCount);
                
                // Create relationships map
                const relationships = new Map();
                
                for (let i = 0; i < npcCount; i++) {
                    const firstName = this.dialogueGen.firstNames[Math.floor(Math.random() * this.dialogueGen.firstNames.length)];
                    const lastName = this.dialogueGen.lastNames[Math.floor(Math.random() * this.dialogueGen.lastNames.length)];
                    const name = `${firstName} ${lastName}`;
                    const occupation = this.dialogueGen.getRandomOccupation();
                    
                    // Generate relationships with other NPCs
                    const npcRelationships = [];
                    for (let j = 0; j < Math.min(3, npcCount); j++) {
                        if (i !== j) {
                            npcRelationships.push({
                                with: j,
                                type: this.dialogueGen.relationships[Math.floor(Math.random() * this.dialogueGen.relationships.length)],
                                intensity: Math.floor(Math.random() * 100)
                            });
                        }
                    }
                    
                    // Generate schedule (living city)
                    const schedule = [];
                    const baseX = district.x + Math.floor(Math.random() * district.width);
                    const baseY = district.y + Math.floor(Math.random() * district.height);
                    
                    // Home
                    schedule.push({ hour: 0, x: baseX, y: baseY, activity: "sleeping" });
                    schedule.push({ hour: 8, x: baseX + 2, y: baseY, activity: "breakfast" });
                    
                    // Work/roaming
                    if (Math.random() > 0.3) {
                        schedule.push({ hour: 10, x: baseX + 5, y: baseY + 5, activity: "working" });
                        schedule.push({ hour: 14, x: baseX + 8, y: baseY + 8, activity: "lunch" });
                        schedule.push({ hour: 18, x: baseX + 3, y: baseY + 10, activity: "shopping" });
                    }
                    
                    // Evening
                    schedule.push({ hour: 20, x: baseX - 2, y: baseY + 3, activity: "bar" });
                    schedule.push({ hour: 23, x: baseX, y: baseY, activity: "home" });
                    
                    // Mood based on whether they're killer
                    const mood = this.dialogueGen.moods[Math.floor(Math.random() * this.dialogueGen.moods.length)];
                    
                    npcs.push({
                        id: i,
                        name: name,
                        occupation: occupation,
                        district: district.name,
                        x: baseX,
                        y: baseY,
                        homeX: baseX,
                        homeY: baseY,
                        schedule: schedule,
                        relationships: npcRelationships,
                        mood: mood,
                        isKiller: i === killerId,
                        interrogated: false,
                        trust: 50 + Math.floor(Math.random() * 50),
                        dialogue: [] // Will be set after all NPCs created
                    });
                }
                
                // Generate dialogue for each NPC (using full context)
                npcs.forEach(npc => {
                    npc.dialogue = this.dialogueGen.generateDialogue(npc, victim, killerId, npcs);
                });
                
                // Generate evidence (10-15 pieces)
                const evidenceCount = 10 + Math.floor(Math.random() * 6);
                const evidence = [];
                
                for (let i = 0; i < evidenceCount; i++) {
                    evidence.push({
                        id: i,
                        type: this.dialogueGen.secrets[Math.floor(Math.random() * this.dialogueGen.secrets.length)].toUpperCase(),
                        found: false,
                        x: district.x + Math.floor(Math.random() * district.width),
                        y: district.y + Math.floor(Math.random() * district.height),
                        description: "Important evidence for the case",
                        linkedNPC: Math.floor(Math.random() * npcCount),
                        importance: Math.floor(Math.random() * 10) + 1
                    });
                }
                
                return {
                    id: caseId,
                    district: district.name,
                    victim: victim,
                    method: method,
                    npcs: npcs,
                    evidence: evidence,
                    solved: false,
                    killerId: killerId,
                    startedAt: Date.now()
                };
            }
        }

        // ==================== PLAYER CLASS ====================
        class Player {
            constructor(name, world) {
                this.name = name;
                this.x = 50;
                this.y = 50;
                this.health = 100;
                this.stamina = 100;
                this.money = 500;
                this.inventory = [];
                this.maxInventory = 12;
                this.speed = 2;
                this.direction = 0;
                this.activeCase = null;
                this.cases = [];
                this.solvedCases = 0;
            }

            move(dx, dy, world) {
                const newX = this.x + dx;
                const newY = this.y + dy;
                
                if (newX >= 0 && newX < world.worldWidth && 
                    newY >= 0 && newY < world.worldHeight) {
                    
                    const tile = world.world[Math.floor(newY)][Math.floor(newX)];
                    if (tile !== world.tiles.WATER) { // Can walk through most tiles
                        this.x = newX;
                        this.y = newY;
                        
                        if (dx !== 0 || dy !== 0) {
                            this.stamina = Math.max(0, this.stamina - 0.05);
                        }
                        
                        if (dx > 0) this.direction = 3;
                        else if (dx < 0) this.direction = 2;
                        else if (dy > 0) this.direction = 0;
                        else if (dy < 0) this.direction = 1;
                        
                        return true;
                    }
                }
                return false;
            }

            addToInventory(item) {
                if (this.inventory.length < this.maxInventory) {
                    this.inventory.push(item);
                    return true;
                }
                return false;
            }

            rest() {
                this.health = Math.min(100, this.health + 20);
                this.stamina = Math.min(100, this.stamina + 20);
            }
        }

        // ==================== GAME STATE ====================
        let canvas = document.getElementById('gameCanvas');
        let ctx = canvas.getContext('2d');
        ctx.imageSmoothingEnabled = false;
        
        let worldGen = new WorldGenerator();
        let world = worldGen;
        let player = null;
        let caseGen = null;
        let cases = [];
        let keys = {};
        let camera = { x: 0, y: 0 };
        
        // UI Elements
        let dialogueBox = document.getElementById('dialogueBox');
        let currentNPC = null;
        let dialogueIndex = 0;
        
        // Game time
        let gameHour = 8;
        let gameMinute = 0;
        
        // Joystick for mobile
        let joystickActive = false;
        let joystickVector = { x: 0, y: 0 };
        
        // Gamepad support
        let gamepadIndex = null;

        // ==================== AUTH ====================
        document.getElementById('authButton').addEventListener('click', () => {
            let name = document.getElementById('authUsername').value.trim();
            if (!name) name = "DETECTIVE";
            
            player = new Player(name, world);
            caseGen = new MegaCaseGenerator(world);
            document.getElementById('playerName').textContent = name;
            document.getElementById('authScreen').style.display = 'none';
            
            // Generate first case
            let firstDistrict = world.districts[0];
            let firstCase = caseGen.generateCase(firstDistrict);
            cases.push(firstCase);
            player.activeCase = firstCase;
            
            updateCaseDisplay();
            setupControls();
            gameLoop();
        });

        // ==================== INPUT HANDLING ====================
        function setupControls() {
            // Keyboard
            window.addEventListener('keydown', (e) => {
                const key = e.key.toLowerCase();
                keys[key] = true;
                
                if (key === 'e' && !dialogueBox.classList.contains('active')) {
                    interact();
                }
                
                if (key >= '1' && key <= '9') {
                    selectInventorySlot(parseInt(key) - 1);
                }
                if (key === '0') selectInventorySlot(9);
                
                // Rest
                if (key === 'r') {
                    player.rest();
                }
            });

            window.addEventListener('keyup', (e) => {
                keys[e.key.toLowerCase()] = false;
            });

            // Mouse/Touch for movement (mobile)
            let joystick = document.getElementById('joystick');
            let joystickContainer = document.getElementById('joystickContainer');
            
            joystickContainer.addEventListener('touchstart', (e) => {
                e.preventDefault();
                joystickActive = true;
            });
            
            joystickContainer.addEventListener('touchmove', (e) => {
                e.preventDefault();
                let touch = e.touches[0];
                let rect = joystickContainer.getBoundingClientRect();
                let centerX = rect.left + rect.width / 2;
                let centerY = rect.top + rect.height / 2;
                
                let dx = touch.clientX - centerX;
                let dy = touch.clientY - centerY;
                let distance = Math.sqrt(dx*dx + dy*dy);
                let maxDistance = rect.width / 2;
                
                if (distance > maxDistance) {
                    dx = (dx / distance) * maxDistance;
                    dy = (dy / distance) * maxDistance;
                }
                
                joystick.style.transform = `translate(${dx}px, ${dy}px)`;
                joystickVector.x = dx / maxDistance;
                joystickVector.y = dy / maxDistance;
            });
            
            joystickContainer.addEventListener('touchend', () => {
                joystickActive = false;
                joystick.style.transform = 'translate(0, 0)';
                joystickVector.x = 0;
                joystickVector.y = 0;
            });

            // Gamepad support
            window.addEventListener('gamepadconnected', (e) => {
                gamepadIndex = e.gamepad.index;
            });
            
            window.addEventListener('gamepaddisconnected', () => {
                gamepadIndex = null;
            });
        }

        function handleMovement() {
            if (!player || dialogueBox.classList.contains('active')) return;
            
            let dx = 0, dy = 0;
            
            // Keyboard
            if (keys['w'] || keys['arrowup']) dy -= player.speed;
            if (keys['s'] || keys['arrowdown']) dy += player.speed;
            if (keys['a'] || keys['arrowleft']) dx -= player.speed;
            if (keys['d'] || keys['arrowright']) dx += player.speed;
            
            // Joystick (mobile)
            if (joystickActive) {
                dx += joystickVector.x * player.speed;
                dy += joystickVector.y * player.speed;
            }
            
            // Gamepad
            if (gamepadIndex !== null) {
                let gamepad = navigator.getGamepads()[gamepadIndex];
                if (gamepad) {
                    dx += gamepad.axes[0] * player.speed;
                    dy += gamepad.axes[1] * player.speed;
                }
            }
            
            if (dx !== 0 || dy !== 0) {
                player.move(dx, dy, world);
            }
        }

        function interact() {
            if (!player || !player.activeCase) return;
            
            // Check for NPCs
            player.activeCase.npcs.forEach(npc => {
                const dist = Math.sqrt(
                    Math.pow(player.x - npc.x, 2) + 
                    Math.pow(player.y - npc.y, 2)
                );
                
                if (dist < 3) {
                    startDialogue(npc);
                }
            });
            
            // Check for evidence
            player.activeCase.evidence.forEach(evidence => {
                if (!evidence.found) {
                    const dist = Math.sqrt(
                        Math.pow(player.x - evidence.x, 2) + 
                        Math.pow(player.y - evidence.y, 2)
                    );
                    
                    if (dist < 2) {
                        evidence.found = true;
                        if (player.addToInventory(evidence)) {
                            showNotification("EVIDENCE FOUND", evidence.type);
                        }
                        updateCaseDisplay();
                    }
                }
            });
            
            // Check for shops/buildings
            let tile = world.getBuildingTypeAt(Math.floor(player.x), Math.floor(player.y));
            if (tile === world.tiles.SHOP) {
                showNotification("SHOP", "Press E to buy supplies");
            } else if (tile === world.tiles.BAR) {
                showNotification("BAR", "Press E to get information");
            }
        }

        // ==================== DIALOGUE ====================
        function startDialogue(npc) {
            currentNPC = npc;
            dialogueIndex = 0;
            
            document.getElementById('dialogueName').textContent = npc.name + " · " + npc.occupation;
            document.getElementById('dialogueText').textContent = npc.mood + " ...";
            
            showDialogueOptions();
            dialogueBox.classList.add('active');
        }

        function showDialogueOptions() {
            if (!currentNPC) return;
            
            const dialogue = currentNPC.dialogue;
            const options = document.getElementById('dialogueOptions');
            options.innerHTML = '';
            
            // Show 10+ questions
            const startIdx = dialogueIndex * 5;
            for (let i = 0; i < Math.min(5, dialogue.length - startIdx); i++) {
                const q = dialogue[startIdx + i];
                if (!q) break;
                
                let opt = document.createElement('div');
                opt.className = 'dialogue-option';
                opt.textContent = '❓ ' + q.question;
                opt.addEventListener('click', () => {
                    document.getElementById('dialogueText').textContent = q.answer;
                    
                    // Update trust
                    currentNPC.trust += Math.random() * 5;
                    
                    // Chance for evidence
                    if (Math.random() > 0.7) {
                        let evidence = player.activeCase.evidence.find(e => !e.found && e.linkedNPC === currentNPC.id);
                        if (evidence) {
                            evidence.found = true;
                            player.addToInventory(evidence);
                            showNotification("EVIDENCE DISCOVERED", evidence.type);
                        }
                    }
                    
                    // Check if killer confession
                    if (currentNPC.isKiller && Math.random() > 0.8) {
                        setTimeout(() => {
                            document.getElementById('dialogueText').textContent = "Okay... I did it. It was me.";
                            let accuseOpt = document.createElement('div');
                            accuseOpt.className = 'dialogue-option';
                            accuseOpt.textContent = '⚖️ ACCUSE NOW';
                            accuseOpt.addEventListener('click', () => {
                                solveCase(currentNPC);
                            });
                            document.getElementById('dialogueOptions').appendChild(accuseOpt);
                        }, 1000);
                    }
                    
                    // Show next set of questions
                    setTimeout(() => {
                        dialogueIndex++;
                        if (dialogueIndex * 5 < dialogue.length) {
                            showDialogueOptions();
                        } else {
                            // End dialogue
                            let endOpt = document.createElement('div');
                            endOpt.className = 'dialogue-option';
                            endOpt.textContent = '🚪 END CONVERSATION';
                            endOpt.addEventListener('click', () => {
                                dialogueBox.classList.remove('active');
                            });
                            options.innerHTML = '';
                            options.appendChild(endOpt);
                        }
                    }, 800);
                });
                options.appendChild(opt);
            }
            
            // Add accuse option
            let accuseOpt = document.createElement('div');
            accuseOpt.className = 'dialogue-option';
            accuseOpt.textContent = '⚖️ ACCUSE OF MURDER';
            accuseOpt.addEventListener('click', () => {
                if (currentNPC.isKiller) {
                    solveCase(currentNPC);
                } else {
                    document.getElementById('dialogueText').textContent = "You're wrong! I'm innocent!";
                    currentNPC.trust -= 30;
                }
            });
            options.appendChild(accuseOpt);
            
            // Add leave option
            let leaveOpt = document.createElement('div');
            leaveOpt.className = 'dialogue-option';
            leaveOpt.textContent = '🚪 LEAVE';
            leaveOpt.addEventListener('click', () => {
                dialogueBox.classList.remove('active');
            });
            options.appendChild(leaveOpt);
        }

        // ==================== CASE SOLVING ====================
        function solveCase(killer) {
            let solved = document.getElementById('solvedScreen');
            let stats = document.getElementById('solvedStats');
            
            let evidenceFound = player.activeCase.evidence.filter(e => e.found).length;
            let totalEvidence = player.activeCase.evidence.length;
            
            stats.innerHTML = `
                KILLER: ${killer.name}<br>
                VICTIM: ${player.activeCase.victim}<br>
                METHOD: ${player.activeCase.method}<br>
                EVIDENCE: ${evidenceFound}/${totalEvidence}<br>
                TIME: ${Math.floor(Math.random() * 60) + 10} MINUTES<br>
                REWARD: $${500 + evidenceFound * 50}
            `;
            
            player.money += 500 + evidenceFound * 50;
            player.solvedCases++;
            
            solved.style.display = 'flex';
            
            // Remove solved case
            cases = cases.filter(c => c.id !== player.activeCase.id);
            
            if (cases.length === 0) {
                // Generate new case in random district
                let district = world.districts[Math.floor(Math.random() * world.districts.length)];
                let newCase = caseGen.generateCase(district);
                cases.push(newCase);
                player.activeCase = newCase;
            } else {
                player.activeCase = cases[0];
            }
            
            updateCaseDisplay();
        }

        document.getElementById('continueButton').addEventListener('click', () => {
            document.getElementById('solvedScreen').style.display = 'none';
        });

        // ==================== UI UPDATES ====================
        function updateCaseDisplay() {
            if (!player || !player.activeCase) return;
            
            document.getElementById('activeCaseCount').textContent = 
                `${cases.length} CASE${cases.length > 1 ? 'S' : ''}`;
            
            let district = world.getDistrictAt(player.x, player.y);
            document.getElementById('currentDistrict').textContent = district ? district.name : "WILDERNESS";
            
            document.getElementById('playerHealth').textContent = `❤️ ${Math.floor(player.health)}`;
            document.getElementById('playerStamina').textContent = `⚡ ${Math.floor(player.stamina)}`;
            document.getElementById('playerMoney').textContent = `💰 ${player.money}`;
            
            // Update inventory
            let invBar = document.getElementById('inventoryBar');
            invBar.innerHTML = '';
            
            for (let i = 0; i < player.maxInventory; i++) {
                let slot = document.createElement('div');
                slot.className = 'inventory-slot';
                
                if (player.inventory[i]) {
                    slot.style.background = '#2a2a2a';
                    let type = player.inventory[i].type.substring(0, 3);
                    let text = document.createElement('span');
                    text.style.position = 'absolute';
                    text.style.bottom = '2px';
                    text.style.right = '2px';
                    text.style.color = '#8b4513';
                    text.style.fontSize = '10px';
                    text.textContent = type;
                    slot.appendChild(text);
                }
                
                invBar.appendChild(slot);
            }
        }

        function selectInventorySlot(index) {
            let slots = document.querySelectorAll('.inventory-slot');
            slots.forEach((slot, i) => {
                if (i === index) {
                    slot.classList.add('selected');
                } else {
                    slot.classList.remove('selected');
                }
            });
        }

        function showNotification(title, message) {
            let notif = document.createElement('div');
            notif.className = 'notification';
            notif.innerHTML = `<strong>${title}</strong><br>${message}`;
            document.getElementById('gameContainer').appendChild(notif);
            
            setTimeout(() => {
                notif.remove();
            }, 3000);
        }

        // ==================== RENDERING ====================
        function render() {
            if (!player) return;
            
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Camera follow
            camera.x = player.x * world.tileSize - canvas.width / 2;
            camera.y = player.y * world.tileSize - canvas.height / 2;
            
            // Render world
            for (let y = 0; y < world.worldHeight; y++) {
                for (let x = 0; x < world.worldWidth; x++) {
                    let screenX = x * world.tileSize - camera.x;
                    let screenY = y * world.tileSize - camera.y;
                    
                    if (screenX < -world.tileSize || screenX > canvas.width ||
                        screenY < -world.tileSize || screenY > canvas.height) continue;
                    
                    let tile = world.world[y][x];
                    
                    // Color based on tile type
                    switch(tile) {
                        case world.tiles.ROAD:
                            ctx.fillStyle = '#444';
                            break;
                        case world.tiles.BUILDING:
                            ctx.fillStyle = '#8b4513';
                            break;
                        case world.tiles.TREE:
                            ctx.fillStyle = '#2a5a2a';
                            break;
                        case world.tiles.WATER:
                            ctx.fillStyle = '#2a5a8b';
                            break;
                        case world.tiles.SHOP:
                            ctx.fillStyle = '#cd853f';
                            break;
                        case world.tiles.POLICE:
                            ctx.fillStyle = '#2a2a8b';
                            break;
                        case world.tiles.HOSPITAL:
                            ctx.fillStyle = '#8b2a2a';
                            break;
                        case world.tiles.HOUSE:
                            ctx.fillStyle = '#5a3a2a';
                            break;
                        case world.tiles.BAR:
                            ctx.fillStyle = '#8b4a2a';
                            break;
                        default:
                            ctx.fillStyle = '#2a2a2a';
                    }
                    
                    ctx.fillRect(screenX, screenY, world.tileSize, world.tileSize);
                    
                    // Grid
                    ctx.strokeStyle = '#333';
                    ctx.lineWidth = 1;
                    ctx.strokeRect(screenX, screenY, world.tileSize, world.tileSize);
                }
            }
            
            // Render NPCs
            if (player.activeCase) {
                // Update NPC positions based on time
                updateNPCPositions();
                
                player.activeCase.npcs.forEach(npc => {
                    let screenX = npc.x * world.tileSize - camera.x;
                    let screenY = npc.y * world.tileSize - camera.y;
                    
                    if (screenX < -world.tileSize || screenX > canvas.width ||
                        screenY < -world.tileSize || screenY > canvas.height) return;
                    
                    // NPC body
                    ctx.fillStyle = npc.isKiller ? '#8b0000' : 
                                   (npc.trust > 70 ? '#2a8b2a' : '#8b4513');
                    ctx.fillRect(screenX + 2, screenY + 2, 12, 12);
                    
                    // Eyes
                    ctx.fillStyle = '#fff';
                    ctx.fillRect(screenX + 5, screenY + 5, 2, 2);
                    ctx.fillRect(screenX + 9, screenY + 5, 2, 2);
                    
                    // Mood indicator
                    if (npc.trust < 30) {
                        ctx.fillStyle = '#f00';
                        ctx.fillRect(screenX + 14, screenY, 4, 4);
                    }
                    
                    // Name
                    ctx.fillStyle = '#fff';
                    ctx.font = '8px Courier New';
                    ctx.fillText(npc.name.substring(0, 3), screenX + 4, screenY - 2);
                });
                
                // Render evidence
                player.activeCase.evidence.forEach(evidence => {
                    if (!evidence.found) {
                        let screenX = evidence.x * world.tileSize - camera.x;
                        let screenY = evidence.y * world.tileSize - camera.y;
                        
                        if (screenX < -world.tileSize || screenX > canvas.width ||
                            screenY < -world.tileSize || screenY > canvas.height) return;
                        
                        ctx.fillStyle = '#ffd700';
                        ctx.fillRect(screenX + 4, screenY + 4, 8, 8);
                        
                        ctx.fillStyle = '#000';
                        ctx.font = '8px Courier New';
                        ctx.fillText('?', screenX + 6, screenY + 10);
                    }
                });
            }
            
            // Render player
            let playerScreenX = player.x * world.tileSize - camera.x;
            let playerScreenY = player.y * world.tileSize - camera.y;
            
            // Player sprite
            ctx.fillStyle = '#8b4513';
            ctx.fillRect(playerScreenX + 2, playerScreenY + 2, 12, 12);
            
            // Hat
            ctx.fillStyle = '#2a2a2a';
            ctx.fillRect(playerScreenX, playerScreenY, 16, 4);
            
            // Face
            ctx.fillStyle = '#fff';
            switch(player.direction) {
                case 0: // down
                    ctx.fillRect(playerScreenX + 5, playerScreenY + 5, 2, 2);
                    ctx.fillRect(playerScreenX + 9, playerScreenY + 5, 2, 2);
                    ctx.fillRect(playerScreenX + 6, playerScreenY + 9, 4, 2);
                    break;
                case 1: // up
                    ctx.fillRect(playerScreenX + 5, playerScreenY + 5, 2, 2);
                    ctx.fillRect(playerScreenX + 9, playerScreenY + 5, 2, 2);
                    break;
                case 2: // left
                    ctx.fillRect(playerScreenX + 5, playerScreenY + 5, 2, 2);
                    ctx.fillRect(playerScreenX + 9, playerScreenY + 5, 2, 2);
                    ctx.fillRect(playerScreenX + 2, playerScreenY + 8, 4, 2);
                    break;
                case 3: // right
                    ctx.fillRect(playerScreenX + 5, playerScreenY + 5, 2, 2);
                    ctx.fillRect(playerScreenX + 9, playerScreenY + 5, 2, 2);
                    ctx.fillRect(playerScreenX + 10, playerScreenY + 8, 4, 2);
                    break;
            }
            
            // Update UI
            updateGameTime();
            updateCaseDisplay();
        }

        function updateNPCPositions() {
            if (!player || !player.activeCase) return;
            
            // Update NPCs based on time
            player.activeCase.npcs.forEach(npc => {
                // Find current activity based on hour
                const currentHour = gameHour;
                let targetX = npc.homeX;
                let targetY = npc.homeY;
                
                // Simple AI: wander or follow schedule
                if (Math.random() > 0.99) {
                    // Move randomly
                    npc.x += (Math.random() - 0.5) * 0.5;
                    npc.y += (Math.random() - 0.5) * 0.5;
                    
                    // Keep in district bounds
                    let district = world.getDistrictAt(npc.x, npc.y);
                    if (!district || district.name !== npc.district) {
                        npc.x = npc.homeX;
                        npc.y = npc.homeY;
                    }
                }
            });
        }

        function updateGameTime() {
            gameMinute++;
            if (gameMinute >= 60) {
                gameMinute = 0;
                gameHour = (gameHour + 1) % 24;
            }
            document.getElementById('currentTime').textContent = 
                `${gameHour.toString().padStart(2,'0')}:${gameMinute.toString().padStart(2,'0')}`;
        }

        // ==================== GAME LOOP ====================
        function gameLoop() {
            handleMovement();
            render();
            requestAnimationFrame(gameLoop);
        }
    </script>
</body>
</html>
