# DOCUMENTATION 
This documentation is for educational purposes only. 

--- 

## OVERVIEW 
The project is a digital scorecard for *Villshärads Fotbollsgolf*. Players can be added and removed, each players strokes are counted per hole, and the program calculates a total score and picks out a winner. Games can be saved, loaded, and deleted. 

The project consists of the following: 
`index.html` - The skeleton of the page, mostly empty containers (*see 1.1 HTML CODE*). 

`style.css` - Styling. 

`client.js` - All application logic (*see 1.2, 2, and 3*). 

`info.json` - The course itself: 18 holes, each with an id, a par value, and a short description. 

Everything is stored in the browser's localStorage, so there is no server or database. Since `info.json` is fetched with `fetch()`, the page has to be run through a local server (e.g. 'Live server'), otherwise the browser blocks the request and the score table never shows up. 

### TABLE OF CONTENTS 
1. [HOW THE DATA LOOKS](#how-the-data-looks)
2. [HTML VIEW AND RENDERING](#1-html-view-and-rendering)
    - [HTML CODE](#11-html-code)
    - [JAVASCRIPT HTML FUNCTIONS](#12-javascript-html-functions)
        - [OUTPUTTING PLAYERS](#12a-outputting-players)
        - [OUTPUTTING GAME INFO](#12b-outputting-game-info)
        - [OUTPUTTING SCORES](#12c-outputting-scores)
        - [OUTPUTTING SAVED GAMES](#12d-outputting-saved-games)
3. [JAVASCRIPT](#2-javascript)
    - [PAGE LOAD](#20-on-page-load)
    - [PLAYERS](#21-players)
    - [PLAYER SCORE CONTROLS](#22-player-score-controls)
        - [INCREASE PLAYER SCORE](#22a-increase-player-score)
        - [DECREASE PLAYER SCORE](#22b-decrease-player-score)
        - [SHOW TOTALS](#22c-show-totals-on-to-the-page)
    - [GAME CONTROLS](#23-game-controls)
        - [SAVE GAME FUNCTION](#23a-save-game-function)
        - [LOAD SAVED GAME INFO](#23b-load-saved-game-info)
        - [DELETE SAVED GAME](#23c-delete-saved-game)
        - [START NEW GAME](#23d-start-new-game)
4. [HELPER SECTION IN CLIENT.JS](#3-helper-section-in-clientjs)
    - [FETCHING & LOCALSTORAGE](#31-fetching--localstorage)
        - [LOCALSTORAGE SAVING](#31a-localstorage-saving)
        - [GAME INFO](#31b-game-info)
        - [PLAYERS](#31c-players)
    - [CREATE ELEMENT](#32-create-element)
5. [KNOWN ISSUES](#4-known-issues)

--- 

### HOW THE DATA LOOKS 
A player is stored as an object: 
``` js
{ name: "Anna", scores: [ , 4, 5, 3], id: "id_1732612345678k3j9x2a" }
```

- The name represents the players name. Spaces are replaced with underscores. 
- Scores is an array where the **index is the hole id** and the value is the number of strokes. The holes in `info.json` are numbered from 1 - 18, so index 0 is always empty. A hole without a score, or with the value of 0, counts as not played. 
- The id is a unique id built from `Date.now()` and a short random string. 

LocalStorage contains two kinds of keys: 
- `List` which represents the current game, meaning the arrya of all players as a JSOn string. 
- `game_<name>` which represents a saved game, a copy of `List` from when the game has been saved. The name is determined and input by the user. 

--- 

## 1 HTML VIEW AND "RENDERING" 
### 1.1 HTML CODE 
``` html
    <main>
        <details class="addPlayer">
            <summary>Player details</summary>
            <form action="" method="get">
                <input type="text" name="name" placeholder="players name">
                <input type="submit" value="addPlayer">
            </form>
            <div class="players">

            </div>
        </details>
        <p class="whisperText">scroll horizontally to see all players</p>

        <div class="scoreTableDyn">

        </div>

        <div class="scoreTotal">

        </div>

        <button class="saveGameBtn">Save Game</button>
        <button class="startNewGameBtn">Start New Game</button>

        <details class="savedGamess">
            <summary>Saved Games</summary>
            <div class="savedGames">

            </div>
        </details>
    </main>
```
The HTML file includes sections with the tag `<details>`, which is used for content the player can open and close on demand. This works without any javascript, the browser handles it by itself. 

There are also a lot of empty box elements. These are placeholders that javascript fills with content later on, the javascript basically builds up the page (*SEE 1.2 JAVASCRIPT HTML FUNCTIONS*). 
- `.players` is filled by `printPlayers()` (*see 1.2a*) 
- `.scoreTableDyn` is filled by `printGameInfo()` (*see 1.2b*)
- `.scoreTotal` is filled by `showTotals()` (*see 1.2c*)
- `.savedGames` is filled by `displaySavedGames()` (*see 1.2d*) 

The script is loaded with `defer`, which means it runs first when the whole HTML is read in, so all the empty boxes already exist when javascript goes looking for them.  

--- 

### 1.2 JAVASCRIPT HTML FUNCTIONS 
A lot of whats visible on the page is created with javascript (*see 3.2 CREATE ELEMENT*). Every time something changes, the box in question is emptied with `replaceChildren()` and then built up again from scratch. This way the page always shows what is actually saved, and the same information does not end up on the page by 200x.  

#### 1.2a OUTPUTTING PLAYERS 
``` js
function playerInHtml(player) {
    const div = ce('div');
    div.classList.add('player');
    div.id = player.id;

    const title = ce('h3');
    title.innerText = player.name;

    const rmButton = ce('button');
    rmButton.innerText = "remove"
    rmButton.addEventListener('click', () => { removePlayer(player.id) })

    div.appendChild(title);
    div.appendChild(rmButton);
    return div;
}
```
The function receives **one** *player* object and builds the HTML for that player. All elements are created via `ce` (*see 3.2*), and their content comes from the attributes of the *player*. <br>
To be able to remove the player, `rmButton` calls the `removePlayer()` function with `player.id`, so the program knows exactly which player is to be removed (*see 2.1 REMOVE PLAYER*). <br>
The title and the button are put into a div, which is then returned. The function does not place anything on the page by itself, that is the job of `printPlayers()`. 

--- 


``` js
function printPlayers(players) {
    const playersBox = document.querySelector('.players');
    playersBox.replaceChildren();
    for (let player of players) {
        playersBox.appendChild(playerInHtml(player));
    }
}
```
The function `printPlayers()` is responsible for outputting every player in the array *players*. <br>
It picks out the empty div with the class `playerInHtml`, and the returned div is inserted into the box so it is displayed on the page. 

--- 

#### 1.2b OUTPUTTING GAME INFO 
``` js
function gameInfoHtml(court, players) {
    const infoDiv = ce('tr');
    infoDiv.classList.add('info');
    infoDiv.id = "courtId_" + court.id;

    const parNum = ce('td')
    parNum.innerText = court.par;

    const courtNum = ce('td')
    courtNum.innerText = court.id;

    infoDiv.appendChild(courtNum);
    infoDiv.appendChild(parNum);

    for (let player of players) {
        const playerScoreField = ce('td');
        const increasePlayerScore = ce('button');
        increasePlayerScore.innerText = '+';
        increasePlayerScore.addEventListener('click', () => { increaseScore(players, player.id, court.id); }, { once: true });

        const decreasePlayerScore = ce('button');
        decreasePlayerScore.innerText = '-';
        decreasePlayerScore.addEventListener('click', () => { decreaseScore(players, player.id, court.id) }, { once: true });

        const scoreSpan = ce('span');
        scoreSpan.innerText = player.scores[court.id] || 0;
        scoreSpan.style.margin = "0 6px";

        playerScoreField.appendChild(decreasePlayerScore);
        playerScoreField.appendChild(scoreSpan);
        playerScoreField.appendChild(increasePlayerScore);
        infoDiv.appendChild(playerScoreField);
    }
    return infoDiv;
}
```
This function creates **one row** in the score table, meaning one hole. <br>
A table row (`tr`) is created and gets the class 'info' as well as an id (`courtId_` + hole number) for future identification. The hole number and its par are put into their own data cells (`td`). <br>

Each player then goes through a `for` loop and gets their own cell in the row. Since every hole is its own row, every players ends uo with their own column. The cell holds the players score for the hole (0 if nothing has been recorded yet) with a **-** and **+** button on each side to decrease and increse it (*see 2.2 PLAYER SCORE CONTROLS*). <br>
The buttons have `{ once: true }`, which means they only react to one click. The whole table is rebuilt after every click anyway, so the buttons are replaced with new ones. Without it, a fast double click could make the score jump from 1 to 3. <br>
The finished row is returned so `printGameInfo` can put it into the table. 

---

``` js
async function printGameInfo(players) {
    let gameInfo = await getGameInfo();

    const infoBox = document.querySelector(".scoreTableDyn");
    infoBox.replaceChildren();

    const courtTitleRow = ce('tr');

    const parTitle = ce('th');
    parTitle.innerText = "par"

    const courtTitle = ce('th');
    courtTitle.innerText = "Hål";

    courtTitleRow.appendChild(courtTitle);
    courtTitleRow.appendChild(parTitle)

    const table = ce('table');
    table.appendChild(courtTitleRow);
    infoBox.appendChild(table);

    for (let player of players) {
        const playerTitle = ce('th')
        playerTitle.innerText = player.name;
        courtTitleRow.appendChild(playerTitle);
    }

    for (let court of gameInfo.court) {
        table.appendChild(gameInfoHtml(court, players));
    }
}
```
This function outputs the whole score table into HTML. <br>
First the course is fetched from `info.json` (*see 3.1b GAMEINFO*). The HTML file contains an empty box with the class `scoreTableDyn`, which acts as a placeholder and is emptied before anything new is put in. <br>
A title row is created with the headers 'Hål' and 'Par', and every player gets teir name as a header in the same row. The title row is added to the table. <br>
Lastly everyone hole in the course goes through `gameInfoHtml`, and each returned row is added to the table. The results look roughly like this: 

| Hål | par | Anna | Erik |
|-----|-----|------|------|
| 1 | 3 | - 4 + | - 3 + |
| 2 | 4 | - 0 + | - 0 + |

---

#### 1.2c OUTPUTTING SCORES 
``` js
function showTotals(players, gameInfo) {
    const scoreTotal = document.querySelector(".scoreTotal");
    if (!scoreTotal) return null;
    const totalTitle = ce('h3');
    totalTitle.innerText = "Total Scores";

    scoreTotal.replaceChildren(totalTitle);

    const courtArray = gameInfo?.court || [];
    const playerStats = [];

    for (let player of players) {
        const scores = player.scores || [];

        let playedScore = 0;
        let playedPar = 0;
        let playedHoles = 0;

        for (let hole of courtArray) {
            const score = scores[hole.id];
            if (score > 0) {
                playedScore += score;
                playedPar += hole.par;
                playedHoles++;
            }
        }

        let ratio = 1;
        if (playedPar > 0) {
            ratio = playedScore / playedPar;
        }

        let total = 0;
        for (let hole of courtArray) {
            const score = scores[hole.id];
            if (score > 0) {
                total += score;
            } else {
                total += Math.round(hole.par * ratio);
            }
        }

        playerStats.push({ name: player.name, total: total, playedHoles: playedHoles });
    }

    for (let player of playerStats) {
        const totalScoreForPlayerDiv = ce('div');
        const name = ce('h4');
        name.innerText = player.name;
        const totalScore = ce('p');
        totalScore.innerText = `Total score for ${player.name} : ${player.total}`;

        totalScoreForPlayerDiv.appendChild(name);
        totalScoreForPlayerDiv.appendChild(totalScore);
        scoreTotal.appendChild(totalScoreForPlayerDiv);
    }

    const validPlayers = playerStats.filter(p => p.playedHoles > 0);
    const winnerTitle = ce('h3');

    if (validPlayers.length === 0) {
        winnerTitle.innerText = "No valid scores are recorded"
    } else {
        const lowestScore = Math.min(...validPlayers.map(p => p.total));
        const winners = validPlayers.filter(p => p.total === lowestScore);
        if (winners.length > 1) {
            winnerTitle.innerText = `It's a tie between ${winners.map(p => p.name).join(", ")} with each their score being: ${lowestScore}`;
        } else {
            winnerTitle.innerText = `Winner: ${winners[0].name} with a total score of:  + ${winners[0].total}`;
        }
    }

    scoreTotal.appendChild(winnerTitle);
    return scoreTotal;
}
```
This function calculates every players total score, outputs it and picks out the winner. It works in three steps. 

###### STEP 1 
For every player the program goes through all holes and adds up the strokes (*playedScore*) and the par (*playedPar*) for the holes that have been played. A hole only counts as played if the score is above 0, since `score > 0` is false for undefined, null and 0. <br>
Dividing the two gives a *ratio* that shows how the player is doing compared to par. 1 means exactly par, above 1 means over par and below 1 means under par. If nothing has been played the ratio stays at 1. 

###### STEP 2 
The total always covers all 18 holes. Played holes use the real score, and unplayed holes get an estimated score of `par * ratio`, rounded to a whole number with `Math.round()`. This way players who have played a different number of holes can still be compared. 

> **Example:** A player played hole 1 (par 3) in 4 strokes and hole 2 (par 4) in 5 strokes. That makes *playedScore* = 9, *playedPar* = 7 and *ratio* ≈ 1.29. The remaining 16 holes are estimated (a par 3 becomes 4, a par 4 becomes 5, a par 5 becomes 6 and a par 6 becomes 8), which adds up to 88. The total becomes 9 + 88 = **97**, compared to the course par of 77. 

###### STEP 3 
Every players name and total is put into the `scoreTotal` box. <br>
Only players who have played at least one hole can win, otherwise a player without any scores would just get the course par as their total and possibly win without playing. `Math.min()` finds the lowest total, the `...` (spread operator) is needed since `Math.min()` does not take an array. Everyone with the lowest score is a winner, so if there is more than one it is announced as a tie. 

`gameInfo?.court` is optional chaining. It checks that `gameInfo` exists before looking for `court`, and otherwise returns undefined instead of crashing. `|| []` then makes sure there is at least an empty array to work with. 

--- 

#### 1.2d OUTPUTTING SAVED GAMES 
``` js
function displaySavedGames() {
    const savedGamesDiv = document.querySelector(".savedGames");
    savedGamesDiv.replaceChildren();

    for (let i = 0; i < localStorage.length; i++) {
        const key = localStorage.key(i);

        if (!key.startsWith("game_")) {
            continue;
        }

        const rawData = localStorage.getItem(key);
        let gameData;
        try {
            gameData = JSON.parse(rawData);
        } catch {
            gameData = rawData;
        }

        const singleGameDiv = ce("div");
        singleGameDiv.classList.add("savedGameItem");
        const savedGameTitle = ce("h4");
        savedGameTitle.innerText = key.replace("game_", "");

        const loadGameButton = ce("button");
        loadGameButton.innerText = "load Game";
        loadGameButton.addEventListener("click", () => {
            loadSavedGame(gameData);
        });
        const deleteSavedGameButton = ce("button");
        deleteSavedGameButton.innerText = "delete game";
        deleteSavedGameButton.addEventListener("click", () => {
            deleteSavedGame(key);
        });

        singleGameDiv.appendChild(savedGameTitle);
        singleGameDiv.appendChild(loadGameButton);
        singleGameDiv.appendChild(deleteSavedGameButton);
        savedGamesDiv.appendChild(singleGameDiv);
    }
    return savedGamesDiv;
}
```
This function outputs all saved games in the "Saved Games" section. <br>
The program loops through every key in local storage. Keys that do not start with `game_` are skipped with `continue`, since they are not saved games (for example `List`, which is the current game). <br>
The saved data is converted back from JSON into an array of players. This is done in a `try/catch`, so if a saved game is broken the program uses the raw string instead of crashing the whole list. <br>
Every saved game gets a title (the key without `game_`), a "load Game" button (*see 2.3b*) and a "delete Game" (*see 2.3c*). 

--- 

## 2 JAVASCRIPT 
### 2.0 ON PAGE LOAD 
``` js
printPlayers(getPlayers());
displaySavedGames();

window.addEventListener('load', async () => { await updateGameViews(getPlayers()) })

document.querySelector('.saveGameBtn').addEventListener('click', () => { saveGame(), displaySavedGames() })
document.querySelector('.startNewGameBtn').addEventListener('click', () => { startNewGame() })
```
When the page is opened the players and saved games are printed out right away. When the page is fully loaded the score table and totals are printed as well. Lastly, the "Save Game" and "Start New Game" buttons get their event listeners. 

--- 

### 2.1 PLAYERS 
#### ADD A PLAYER 
To add a player the input field in the HTML is used to retrieve the name. 
``` js
document.querySelector('.addPlayer form')
    .addEventListener('submit', e => {
        e.preventDefault();

        const name = e.target.name.value.trim().replaceAll(/\s+/g, "_");
        const scores = [];

        if (!name) return alert("even ghosts have names bro cmon");
        addPlayer(name, scores);
        e.target.name.value = "";
    })
```

`e.preventDefault()` stops the form from reloading the page. <br>
The name is cleaned up in two steps. `trim()` removes spaces at the start and end, and the regular expression `/\s+/g` replaces all spaces inside the name with an underscore (`\s` = space, `+` = at least once, `g` = global, meaning all matches and not just the first one). <br>
All players must have a name, which is achieved by alerting the user when the input field is empty. Every players starts with an empty *scores* array that will hold the score for each hole (*see HOW THE DATA LOOKS*). Lastly the input field is emptied. 

``` js
let tinkingAbtAdding = false;
async function addPlayer(name, scores) {
    if (!name) return console.log("even ghosts have names cmon bro");
    if (tinkingAbtAdding) return;
    tinkingAbtAdding = true;

    try {
        const player = { name, scores, id: "id_" + Date.now() + Math.random().toString(36).substring(2, 9) }
        const players = getPlayers() || [];
        players.push(player);
        saveToStorage(players);
        printPlayers(players);
        await updateGameViews(players);
    } finally {
        setTimeout(()=>{
            tinkingAbtAdding = false;
        }, 100);
    }
}
```
The `addPlayer()` function receives the values from the form. <br>
The variable `thinkingAbtAdding` works as a lock. While a player is being added, the function stops right away if it is called again, so a double click can not create the same player twice. The `finally` block always runs, even if something goes wrong in `try`, so the lock is always opened again (after 100 ms, to catch quick double clicks). <br>
The playar is created with the name, the scores and an id. The id is made from `Date.now()` together with a short random string, so two players created at the exact same millisecond still get different ids. <br>
All players are retrieved with `getPlayers` (*see 3.1c*), the new player is pushed into the list, and the list is saved to localStorage and sent to `printPlayers`. <br>
`await` makes the function wait until `updateGameViews()` is done rebuilding the table before the lock is opened again. 

--- 

#### REMOVE PLAYER 
``` js
let tinkingAbtDelete = false;

async function removePlayer(id) {
    if (tinkingAbtDelete) return;
    tinkingAbtDelete = true;

    try {
        const players = getPlayers();
        const newPlayerList = players.filter(p => p.id != id);
        if (players.length == newPlayerList.length) console.log("no player removed");
        saveToStorage(newPlayerList)
        printPlayers(newPlayerList)
        await updateGameViews(newPlayerList)
    } finally {
        setTimeout(() => {
            tinkingAbtDelete = false;
        }, 100)
    }
}
```
The function receives the id of the chosen player from the remove button in `playerInHtml` (*see 1.2a OUTPUTTING PLAYERS*). <br>
First the list of all players is fetched. The chosen player is then filtered out with `filter`, and the list without the player is called `newPlayerList`. To check that a player actually was removed, the lengths of both lists are compared. If they are the same no player matched the id, which is logged too the console. <br>
The new list is saved to localStorage (replacing the current game in `List`), sent to `printPlayers()` and lastly to `updateGameViews`, so the score table is up to date with the change. The same lock as in `addPlayer` is used here. 

--- 

### 2.2 PLAYER SCORE CONTROLS 
#### 2.2a INCREASE PLAYER SCORE 
``` js
async function increaseScore(players, id, courtId) {
    const player = players.find(p => p.id == id);

    if (player.scores[courtId] === undefined || player.scores[courtId] === null) player.scores[courtId] = 0;
    player.scores[courtId] += 1;

    saveToStorage(players);
    await updateGameViews(players);
}
```
The function is called from the + button in the score table (*see 1.2b*). The right player is found with `find()`. If the hole does not have a score yet (undefined, or null after being loaded from JSON) it is set to 0 first, since you can not add 1 to nothing. The score is increased by 1, saved, and the views are updated. 

#### 2.2b DECREASE PLAYER SCORE 
``` js
async function decreaseScore(players, id, courtId) {
    const player = players.find(p => p.id == id);

    if (player.scores[courtId] === undefined || player.scores[courtId] === null) player.scores[courtId] = 0;
    if (!player.scores[courtId]) return;

    player.scores[courtId] -= 1;
    saveToStorage(players);
    await updateGameViews(players);
}
```
Works the same way as `increaseScore` but the other way around. The difference is that if the score already is 0 the function just returns, so a score can never go negative. If a score is lowered back to 0 the hole counts as not played again (*see 1.2c*). 

#### 2.2c SHOW TOTALS ON TO THE PAGE 
The totals are calculated and printed by `showTotals`, which is explained in *1.2c OUTPUTTING SCORES*. It is called through `updateGameViews` (*see 3.1b*) every time a score changes, so the totals are always up to date. 

--- 

### 2.3 GAME CONTROLS 
#### 2.3a SAVE GAME FUNCTION 
``` js
function saveGame() {
    const currentGameInfo = localStorage.getItem('List');
    saveGameToLocalStorage(currentGameInfo);
}
```
Fetches the current game from `List` and sends it on to `saveGameToLocalStorage()` (*see 3.1a*), which asks for a name and then saves it. 

#### 2.3b LOAD SAVED GAME INFO 
``` js
async function loadSavedGame(gameData) {
    console.log(gameData);
    saveToStorage(gameData);
    printPlayers(gameData);
    await updateGameViews(gameData)
}
```
Makes a saved game the current game. The saved players are written to `List`, and the player list and the score table are printed out again. The saved copy itself is not changed, so any new scores only end up in `List` until the game is saved again. 

#### 2.3c DELETE SAVED GAME 
``` js
function deleteSavedGame(key) {
    localStorage.removeItem(key);
    displaySavedGames();
}
```
Removes the saved game with the given key from localStorage and prints the list of saved games again. The current game is not affected. 

#### 2.3d START NEW GAME 
``` js
function startNewGame() {
    if (!confirm("Are you sure you want to start a new game?")) {
        return;
    }
    let players = getPlayers();
    for (let p of players) {
        p.scores = [];
    }
    loadSavedGame(players);
}
```
Resets all socres but keeps the players. `confirm()` first asks the user if they are sure, and if they press cancel nothing happens. Every players `Scores` is then replaced with an empty array. Instead of writing the save and print steps again, the list is sent to `loadSavedGame`, which already does exactly that. 

--- 

## 3 HELPER SECTION IN CLIENT.JS 
### 3.1 FETCHING & LOCALSTORAGE 
#### 3.1a LOCALSTORAGE SAVING 
``` js
function saveToStorage(data) {
    const json = JSON.stringify(data);
    localStorage.setItem('List', json);
}
```
Saves the current list of players under `List`. LocalStorage can only store strings, so the array is first turned into a JSON string with `JSON.stringify()`. 

##### SAVE GAME TO LOCAL STORAGE 
``` js
function saveGameToLocalStorage(data) {
    let nameOfGame = null;
    while (true) {
        const input = prompt("Name your game: ")
        if (input === null) {
            return;
        }
        const trimName = input.trim();
        if (trimName.length > 0) {
            nameOfGame = trimName;
            break;
        }
        alert("even ghosts name their games bro cmon");
    }
    localStorage.setItem(`game_${nameOfGame}`, data);
}
```
Asks the user to name the game with `prompt()`. If the user presses cancel `prompt()` returns null and nothing is saved. If the name is empty the user is alerted and asked again, the `while (true)` loop keeps going until a real name is given or the user cancels. <br>
The game is saved under `game_` + the name. The data is already a JSON string since it comes straight from `List`, so it does not have to be stringified again. If a game with the same name already exists it is overwritten. 

#### 3.1b GAME INFO 
``` js
async function getGameInfo() {
    const jsonCard = await fetch("info.json");
    const card = await jsonCard.json();
    return card;
}
```
Fetches the course from `info.json`. `fetch` returns a response, and `.json()` converts its content from text into a javascript object. Both steps take time, which is why `await` is used. 

##### TOTAL SCORES HELPER
``` js
async function updateGameViews(players) {
    const gameInfo = await getGameInfo();
    await printGameInfo(players);
    showTotals(players, gameInfo);
}
```
Updates everything that depends on the scores, meaning the score table (*see 1.2b*) and the totals (*see 1.2c*). It is called after every change to players or scores, so both are always updated together. 

#### 3.1c PLAYERS 
``` js
function getPlayers() {
    let list = localStorage.getItem('List');
    if (!localStorage.length) return [];
    list = JSON.parse(list);
    return list
}
```
Returns the current list of players. If localStorage is completely empty an empty array is returned, otherwise the JSON string in `List` is converted back into an array (*but see 4 KNOWN ISSUES*). 

### 3.2 CREATE ELEMENT 
``` js
function ce(elementType, className = null) {
    const el = document.createElement(elementType);
    if (className) el.classList.add(className);
    return el;
}
```
`Ce` stands for *create Element* and is a shorter way of writing `document.createElement`, which is used a lot throughout the project. A class name can be sent in as a second argument, for example `ce('div', 'player')`. It default to null, so it can be left out. 

--- 

## 4 KNOWN ISSUES 
This field has mostly been written by AI. These changes have not yet been implemented. 
Things that do not work perfectly yet, and how they could be fixed: 

1. **getPlayers can crash**. It only checks if localStorage is empty, not if `List` exists. If there are saved games but no current game, `JSON.parse(null)` returns null and `printPlayers()` crashes when the page loads. Fix: check `if(!list) return [];`
2. **Saving an empty game.** If "Save Game" is pressed before any player is added, the string "null" is saved as a game. Fix: Stop and alert the user if `List` is empty. 
3. **info.json is fetched twice**. On every update, once in `updateGameViews` and once in `printGameInfo`. Fix: fetch it once and send it to `printGameInfo` as a parameter. 
4. **Stray + the winner text**. It says "total score of: + 97", which looks like a plus/minues score. Fix: remove the "+". 
5. **No warnings when overwriting or deleting.** Saving with a name that already exists overwrites the old game, and "delete game" removes it straight away. Fix: add a `confirm()`. 
6. **The info text for each hole is never shown,** even though it exists in `info.json`. It could for example be shown when hovering over the hole number. 
7. **Everything is in localStorage**, so the games only exist in the browser on one device, and disappear if the browser data is cleared. Good enough for this project, but a backend would be needed to share games between devices. 