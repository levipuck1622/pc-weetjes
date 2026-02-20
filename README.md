

<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PC Weetjes 💾</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=VT323&family=Press+Start+2P&family=Azeret+Mono:wght@400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --neon-green: #00ff41;
            --neon-cyan: #00ffff;
            --neon-pink: #ff006e;
            --dark-bg: #0a0e27;
            --terminal-green: #33ff33;
            --shadow-color: rgba(0, 255, 65, 0.5);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Azeret Mono', monospace;
            background: var(--dark-bg);
            color: var(--neon-green);
            overflow-x: hidden;
            position: relative;
        }

        /* Scanline effect */
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: repeating-linear-gradient(
                0deg,
                rgba(0, 0, 0, 0.15),
                rgba(0, 0, 0, 0.15) 1px,
                transparent 1px,
                transparent 2px
            );
            pointer-events: none;
            z-index: 1000;
            animation: scanline 8s linear infinite;
        }

        @keyframes scanline {
            0% { transform: translateY(0); }
            100% { transform: translateY(10px); }
        }

        /* Pixel grid background */
        body::after {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                radial-gradient(circle at 20% 30%, rgba(0, 255, 65, 0.03) 0%, transparent 50%),
                radial-gradient(circle at 80% 70%, rgba(255, 0, 110, 0.03) 0%, transparent 50%);
            pointer-events: none;
            z-index: -1;
        }

        header {
            text-align: center;
            padding: 4rem 2rem 2rem;
            position: relative;
            animation: fadeInDown 1s ease-out;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        h1 {
            font-family: 'Press Start 2P', cursive;
            font-size: clamp(1.5rem, 5vw, 3rem);
            color: var(--neon-cyan);
            text-shadow: 
                0 0 10px var(--neon-cyan),
                0 0 20px var(--neon-cyan),
                0 0 30px var(--neon-cyan);
            margin-bottom: 1rem;
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from {
                text-shadow: 
                    0 0 10px var(--neon-cyan),
                    0 0 20px var(--neon-cyan);
            }
            to {
                text-shadow: 
                    0 0 20px var(--neon-cyan),
                    0 0 30px var(--neon-cyan),
                    0 0 40px var(--neon-cyan);
            }
        }

        .subtitle {
            font-family: 'VT323', monospace;
            font-size: 1.5rem;
            color: var(--terminal-green);
            animation: blink 1.5s step-end infinite;
        }

        @keyframes blink {
            0%, 50% { opacity: 1; }
            51%, 100% { opacity: 0; }
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }

        .facts-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .fact-card {
            background: rgba(10, 14, 39, 0.8);
            border: 2px solid var(--neon-green);
            border-radius: 0;
            padding: 2rem;
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
            animation: fadeInUp 0.8s ease-out backwards;
            box-shadow: 
                0 0 20px rgba(0, 255, 65, 0.2),
                inset 0 0 20px rgba(0, 255, 65, 0.05);
        }

        .fact-card:nth-child(1) { animation-delay: 0.05s; }
        .fact-card:nth-child(2) { animation-delay: 0.1s; }
        .fact-card:nth-child(3) { animation-delay: 0.15s; }
        .fact-card:nth-child(4) { animation-delay: 0.2s; }
        .fact-card:nth-child(5) { animation-delay: 0.25s; }
        .fact-card:nth-child(6) { animation-delay: 0.3s; }
        .fact-card:nth-child(7) { animation-delay: 0.35s; }
        .fact-card:nth-child(8) { animation-delay: 0.4s; }
        .fact-card:nth-child(9) { animation-delay: 0.45s; }
        .fact-card:nth-child(10) { animation-delay: 0.5s; }
        .fact-card:nth-child(11) { animation-delay: 0.55s; }
        .fact-card:nth-child(12) { animation-delay: 0.6s; }
        .fact-card:nth-child(13) { animation-delay: 0.65s; }
        .fact-card:nth-child(14) { animation-delay: 0.7s; }
        .fact-card:nth-child(15) { animation-delay: 0.75s; }
        .fact-card:nth-child(16) { animation-delay: 0.8s; }
        .fact-card:nth-child(17) { animation-delay: 0.85s; }
        .fact-card:nth-child(18) { animation-delay: 0.9s; }
        .fact-card:nth-child(19) { animation-delay: 0.95s; }
        .fact-card:nth-child(20) { animation-delay: 1s; }
        .fact-card:nth-child(21) { animation-delay: 1.05s; }
        .fact-card:nth-child(22) { animation-delay: 1.1s; }
        .fact-card:nth-child(23) { animation-delay: 1.15s; }
        .fact-card:nth-child(24) { animation-delay: 1.2s; }
        .fact-card:nth-child(25) { animation-delay: 1.25s; }
        .fact-card:nth-child(26) { animation-delay: 1.3s; }
        .fact-card:nth-child(27) { animation-delay: 1.35s; }
        .fact-card:nth-child(28) { animation-delay: 1.4s; }
        .fact-card:nth-child(29) { animation-delay: 1.45s; }
        .fact-card:nth-child(30) { animation-delay: 1.5s; }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .fact-card:hover {
            border-color: var(--neon-pink);
            transform: translateY(-5px) scale(1.02);
            box-shadow: 
                0 10px 40px rgba(255, 0, 110, 0.4),
                inset 0 0 30px rgba(255, 0, 110, 0.1);
        }

        .fact-card::before {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            right: -2px;
            bottom: -2px;
            background: linear-gradient(45deg, var(--neon-green), var(--neon-cyan), var(--neon-pink), var(--neon-green));
            z-index: -1;
            opacity: 0;
            transition: opacity 0.3s ease;
            background-size: 400%;
            animation: gradientMove 3s ease infinite;
        }

        @keyframes gradientMove {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .fact-card:hover::before {
            opacity: 0.3;
        }

        .fact-number {
            font-family: 'Press Start 2P', cursive;
            font-size: 0.8rem;
            color: var(--neon-pink);
            margin-bottom: 1rem;
            text-shadow: 0 0 10px var(--neon-pink);
        }

        .fact-title {
            font-family: 'VT323', monospace;
            font-size: 1.8rem;
            color: var(--neon-cyan);
            margin-bottom: 1rem;
            text-transform: uppercase;
        }

        .fact-content {
            font-size: 1rem;
            line-height: 1.6;
            color: #cccccc;
        }

        .icon {
            position: absolute;
            top: 1rem;
            right: 1rem;
            font-size: 2rem;
            opacity: 0.3;
            filter: drop-shadow(0 0 10px currentColor);
        }

        footer {
            text-align: center;
            padding: 4rem 2rem 2rem;
            font-family: 'VT323', monospace;
            font-size: 1.2rem;
            color: var(--terminal-green);
        }

        .ascii-art {
            font-family: 'VT323', monospace;
            white-space: pre;
            color: var(--neon-green);
            font-size: 0.8rem;
            line-height: 1;
            margin: 2rem auto;
            text-align: center;
            opacity: 0.5;
        }

        /* Responsive */
        @media (max-width: 768px) {
            h1 {
                font-size: 1.5rem;
            }
            
            .facts-grid {
                grid-template-columns: 1fr;
                gap: 1.5rem;
            }
            
            .fact-card {
                padding: 1.5rem;
            }
        }

        .admin-link {
            font-family: 'VT323', monospace;
            font-size: 1.2rem;
            color: var(--neon-pink);
            text-decoration: none;
            padding: 0.5rem 1rem;
            border: 2px solid var(--neon-pink);
            display: inline-block;
            transition: all 0.3s ease;
        }

        .admin-link:hover {
            background: var(--neon-pink);
            color: var(--dark-bg);
            box-shadow: 0 0 20px var(--neon-pink);
        }
    </style>
</head>
<body>
    <header>
        <h1>💾 PC WEETJES 💾</h1>
        <p class="subtitle">&gt; Interessante computerfeiten_</p>
        <div style="margin-top: 1.5rem;">
            <a href="admin.html" class="admin-link">🔐 Admin Panel</a>
        </div>
    </header>

    <div class="container">
        <div class="facts-grid">
            <div class="fact-card">
                <span class="icon">🖱️</span>
                <div class="fact-number">[01]</div>
                <h2 class="fact-title">De Eerste Muis</h2>
                <p class="fact-content">
                    De eerste computermuis werd uitgevonden in 1964 door Douglas Engelbart en was gemaakt van hout. Het werd "muis" genoemd omdat het kabel eruitzag als een staart!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">💾</span>
                <div class="fact-number">[02]</div>
                <h2 class="fact-title">Floppy Disk Capaciteit</h2>
                <p class="fact-content">
                    De originele 5,25-inch floppy disk kon slechts 360 KB opslaan. Dat is minder dan één moderne foto! Je zou meer dan 3.000 floppy disks nodig hebben voor één DVD.
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">⌨️</span>
                <div class="fact-number">[03]</div>
                <h2 class="fact-title">QWERTY Layout</h2>
                <p class="fact-content">
                    Het QWERTY toetsenbord werd ontworpen om typemachines LANGZAMER te maken. De meest gebruikte letters werden uit elkaar geplaatst om te voorkomen dat de mechanische armen vast kwamen te zitten.
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🔋</span>
                <div class="fact-number">[04]</div>
                <h2 class="fact-title">RAM Geheugen</h2>
                <p class="fact-content">
                    De allereerste RAM-chip uit 1969 had een capaciteit van slechts 1 KB. Moderne computers hebben miljarden keer meer geheugen - vaak 16 GB of meer!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🐛</span>
                <div class="fact-number">[05]</div>
                <h2 class="fact-title">De Eerste Bug</h2>
                <p class="fact-content">
                    De term "computer bug" komt letterlijk van een echte mot die in 1947 vastzat in een computer bij Harvard. Het insect werd eruit gehaald en in een logboek geplakt met de notitie "First actual case of bug being found."
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">💻</span>
                <div class="fact-number">[06]</div>
                <h2 class="fact-title">ENIAC Computer</h2>
                <p class="fact-content">
                    De ENIAC, een van de eerste computers uit 1945, woog 27.000 kg en vulde een hele kamer. Moderne smartphones zijn miljoenen keren krachtiger en passen in je zak!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🎮</span>
                <div class="fact-number">[07]</div>
                <h2 class="fact-title">Sneaky Email</h2>
                <p class="fact-content">
                    Het @ symbool in e-mailadressen werd gekozen in 1971 door Ray Tomlinson omdat het "at" betekent en waarschijnlijk nooit in een naam zou voorkomen. Hij stuurde de allereerste e-mail naar zichzelf!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🖥️</span>
                <div class="fact-number">[08]</div>
                <h2 class="fact-title">Hard Disk Storage</h2>
                <p class="fact-content">
                    De eerste harde schijf van IBM uit 1956 woog meer dan een ton, had de grootte van een koelkast, en kon slechts 5 MB opslaan. Tegenwoordig past meer dan 1000x zoveel data op een microSD kaartje!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🔢</span>
                <div class="fact-number">[09]</div>
                <h2 class="fact-title">Binary Code</h2>
                <p class="fact-content">
                    Alle data in computers wordt opgeslagen als 0'en en 1'en (binaire code). Elke letter, foto en video is uiteindelijk een gigantische reeks van aan/uit signalen. Een byte bestaat uit 8 bits!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🎨</span>
                <div class="fact-number">[10]</div>
                <h2 class="fact-title">Eerste Webcam</h2>
                <p class="fact-content">
                    De allereerste webcam werd in 1991 gebruikt om een koffiezetapparaat te monitoren op de Universiteit van Cambridge. Zo konden onderzoekers zien of er koffie was zonder de trap af te lopen!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🔊</span>
                <div class="fact-number">[11]</div>
                <h2 class="fact-title">Dialup Internet Geluid</h2>
                <p class="fact-content">
                    Het iconische "piep-kraak-gezoem" geluid van dialup internet was de computer die letterlijk met de telefoonlijn communiceerde. Elke toon vertegenwoordigde verschillende data die werd verstuurd.
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">⚡</span>
                <div class="fact-number">[12]</div>
                <h2 class="fact-title">Eerste Gigabyte Disk</h2>
                <p class="fact-content">
                    In 1980 kostte een gigabyte aan harde schijf opslag ongeveer €40.000! Nu kost 1 GB minder dan een cent. Een 1 TB harde schijf zou toen €40 miljoen hebben gekost!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🖼️</span>
                <div class="fact-number">[13]</div>
                <h2 class="fact-title">Eerste Digitale Foto</h2>
                <p class="fact-content">
                    De eerste digitale foto werd in 1957 gemaakt - ruim voor de uitvinding van de digitale camera! Het was een gescande afbeelding van de zoon van een ingenieur, met een resolutie van 176×176 pixels.
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">💿</span>
                <div class="fact-number">[14]</div>
                <h2 class="fact-title">CD Capaciteit Geheim</h2>
                <p class="fact-content">
                    Een audio-CD kan precies 74 minuten muziek bevatten omdat de bedenkers wilden dat Beethoven's 9e Symfonie erop zou passen. Die duurde toevallig 74 minuten in hun favoriete opname!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🎯</span>
                <div class="fact-number">[15]</div>
                <h2 class="fact-title">CTRL+ALT+DELETE</h2>
                <p class="fact-content">
                    De CTRL+ALT+DELETE combinatie werd ontworpen zodat je per ongeluk twee toetsen kon drukken, maar nooit alle drie tegelijk. Zo werd voorkomen dat programma's deze combinatie konden nabootsen.
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🌐</span>
                <div class="fact-number">[16]</div>
                <h2 class="fact-title">Eerste Website Ooit</h2>
                <p class="fact-content">
                    De allereerste website ging online op 6 augustus 1991 en legde uit wat het World Wide Web was. De site is nog steeds te bezoeken op info.cern.ch en ziet er extreem simpel uit!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🔐</span>
                <div class="fact-number">[17]</div>
                <h2 class="fact-title">Meest Gebruikte Wachtwoord</h2>
                <p class="fact-content">
                    "123456" en "password" zijn nog steeds de meest gebruikte wachtwoorden ter wereld. Hackers proberen deze altijd als eerste. Gebruik alsjeblieft wat beters!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🖨️</span>
                <div class="fact-number">[18]</div>
                <h2 class="fact-title">Printer Inkt Duurder dan Bloed</h2>
                <p class="fact-content">
                    Printer inkt is per liter duurder dan champagne, parfum, en zelfs menselijk bloed! Het is een van de duurste vloeistoffen ter wereld door de manier waarop printers worden verkocht.
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">📧</span>
                <div class="fact-number">[19]</div>
                <h2 class="fact-title">Spam Email Oorsprong</h2>
                <p class="fact-content">
                    De term "spam" voor ongewenste emails komt van een Monty Python sketch waar het woord "SPAM" (vlees in blik) steeds herhaald werd. Net als ongewenste emails die blijven komen!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🎮</span>
                <div class="fact-number">[20]</div>
                <h2 class="fact-title">Eerste Computer Game</h2>
                <p class="fact-content">
                    Het eerste computerspel was "Tennis for Two" uit 1958, gemaakt op een oscilloscoop. Het was letterlijk een zijwaarts aanzicht van een tennisbaan met een stuiterende bal!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">⏰</span>
                <div class="fact-number">[21]</div>
                <h2 class="fact-title">Y2K Bug</h2>
                <p class="fact-content">
                    Bij het jaar 2000 was er massale paniek over de "Y2K bug" - computers die 2000 als "00" zouden lezen en dachten dat het 1900 was. Er werd miljarden uitgegeven om dit te voorkomen!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">💡</span>
                <div class="fact-number">[22]</div>
                <h2 class="fact-title">Moore's Law</h2>
                <p class="fact-content">
                    Gordon Moore voorspelde in 1965 dat de rekenkracht van computers elke twee jaar zou verdubbelen. Deze "wet van Moore" bleek verbazingwekkend accuraat voor meer dan 50 jaar!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🔋</span>
                <div class="fact-number">[23]</div>
                <h2 class="fact-title">USB Stick Evolutie</h2>
                <p class="fact-content">
                    De eerste USB-stick uit 2000 had slechts 8 MB opslagruimte en kostte €50! Nu kun je voor minder geld USB-sticks van 1 TB kopen - dat is 125.000 keer meer ruimte!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🌍</span>
                <div class="fact-number">[24]</div>
                <h2 class="fact-title">Internet Gewicht</h2>
                <p class="fact-content">
                    Wetenschappers berekenden dat het hele internet ongeveer 50 gram weegt! Dit is het gecombineerde gewicht van alle elektronen die zich in beweging bevinden om data te verplaatsen.
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🎭</span>
                <div class="fact-number">[25]</div>
                <h2 class="fact-title">CAPTCHA Betekenis</h2>
                <p class="fact-content">
                    CAPTCHA staat voor "Completely Automated Public Turing test to tell Computers and Humans Apart". Het werd uitgevonden om spam bots tegen te houden door te testen of je een mens bent.
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🖥️</span>
                <div class="fact-number">[26]</div>
                <h2 class="fact-title">Windows Naam Oorsprong</h2>
                <p class="fact-content">
                    Microsoft Windows heette bijna "Interface Manager", maar ze kozen "Windows" vanwege de rechthoekige "vensters" op het scherm. Een veel betere naam!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🔌</span>
                <div class="fact-number">[27]</div>
                <h2 class="fact-title">Eerste Computer Virus</h2>
                <p class="fact-content">
                    Het eerste computervirus heette "Creeper" en verscheen in 1971. Het toonde alleen het bericht "I'M THE CREEPER: CATCH ME IF YOU CAN" en sprong tussen computers. Redelijk onschuldig!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">💾</span>
                <div class="fact-number">[28]</div>
                <h2 class="fact-title">Nintendo Speelkaarten</h2>
                <p class="fact-content">
                    Nintendo, nu bekend van videogames, begon in 1889 als fabrikant van speelkaarten! Ze stapten pas in de jaren 70 over naar videogames en kregen wereldwijde roem.
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">⌛</span>
                <div class="fact-number">[29]</div>
                <h2 class="fact-title">Eerste Emoji</h2>
                <p class="fact-content">
                    De allereerste emoji's werden gemaakt in 1999 in Japan door Shigetaka Kurita. Hij ontwierp 176 emoji's van 12×12 pixels voor mobiele telefoons. Nu zijn er meer dan 3.600 emoji's!
                </p>
            </div>

            <div class="fact-card">
                <span class="icon">🚀</span>
                <div class="fact-number">[30]</div>
                <h2 class="fact-title">Apollo Computer Kracht</h2>
                <p class="fact-content">
                    De Apollo 11 computer die astronauten naar de maan bracht had minder rekenkracht dan een moderne rekenmachine! Je smartphone is letterlijk miljoenen keren krachtiger dan de computers die de maanlanding mogelijk maakten.
                </p>
            </div>
        </div>

        <div class="ascii-art">
    ___________________
   /                   \
  /  [█] [█] [█] [█]   \
 /   [█] [█] [█] [█]    \
|________________________|
|  ___________________   |
| |                   |  |
| |   PC WEETJES!    |  |
| |   > _            |  |
| |___________________|  |
|   ___   ___   ___      |
|  |   | |   | |   |     |
|________________________|
        </div>
    </div>

    <footer>
        <p>// EINDE VAN TRANSMISSIE //</p>
        <p>Gemaakt met 💚 voor computer nerds</p>
    </footer>

    <script>
        // Load facts from localStorage (geen server nodig!)
        const STORAGE_KEY = 'pc-weetjes-facts';

        function loadFacts() {
            const factsGrid = document.querySelector('.facts-grid');
            const storedFacts = localStorage.getItem(STORAGE_KEY);
            
            // If there are stored facts, use them
            if (storedFacts) {
                const facts = JSON.parse(storedFacts);
                
                if (facts.length > 0) {
                    factsGrid.innerHTML = facts.map((fact, index) => `
                        <div class="fact-card" style="animation-delay: ${0.05 * (index + 1)}s;">
                            <span class="icon">${fact.emoji}</span>
                            <div class="fact-number">[${String(fact.id).padStart(2, '0')}]</div>
                            <h2 class="fact-title">${fact.title}</h2>
                            <p class="fact-content">${fact.content}</p>
                        </div>
                    `).join('');
                } else {
                    showNoFactsMessage();
                }
            } else {
                showNoFactsMessage();
            }
        }

        function showNoFactsMessage() {
            const factsGrid = document.querySelector('.facts-grid');
            factsGrid.innerHTML = `
                <div style="grid-column: 1/-1; text-align: center; color: var(--neon-cyan); font-family: 'VT323', monospace; font-size: 1.5rem; padding: 3rem;">
                    <p style="font-size: 3rem; margin-bottom: 1rem;">💾</p>
                    <p style="margin-bottom: 1rem;">Nog geen weetjes beschikbaar...</p>
                    <p style="margin-bottom: 2rem; opacity: 0.8;">Open eerst de <a href="admin.html" style="color: var(--neon-pink); text-decoration: underline;">Admin Pagina</a></p>
                    <p style="font-size: 1rem; opacity: 0.6;">De admin pagina laadt automatisch 139 weetjes in je browser!</p>
                </div>
            `;
        }

        // Load facts when page loads
        loadFacts();
    </script>
</body>
</html>
