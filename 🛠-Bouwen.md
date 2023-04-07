Aangezien we met EJS werken maken we ook gebruik van partials, ik had eerst in de head.ejs een header aangemaakt. Hierin staat het logo van UltiTV en deze heb ik wat styling gegeven voor de rest is de header leeg. Daarna ging ik werken aan de rest van de pagina. Voor de indeling heb ik gekozen om een grid te gebruiken. Deze heb ik gemakkelijk kunnen maken via een website, hier is een screenshot van hoe ik de grid had ingedeeld.

<img src="https://user-images.githubusercontent.com/112860052/225872623-a040ceec-36b7-4c6c-9b55-ad4a95898ebb.png" width="60%">

Het opzetten van een goed Node.js bestand gaat makkelijker. In package.json moest ik `"type": "module"` neerzetten zodat de packages gebruikt konden worden. Daarna heb ik `"start": "node index.js"` veranderd in `"start": "node app.js"`. Ik heb dus ook mijn `index.js` bestand veranderd naar `app.js`

Ik heb een loop geschreven om de data uit de API's te halen en ze vervolgens op de website zichtbaar te maken. Omdat je twee teams hebt heb je ook twee sets aan spelers. Dit onderscheid kan je vinden in de API hier zijn de spelers van de teams aangegeven door team1players of team2players. De regels `<% data1.team1Players.forEach(player => { %>` laat de spelers van team één zien en `<% data1.team2Players.forEach(player => { %>` de spelers van team twee.

Om deze data te kunnen gebruiken moet ik eerst de data uit de API's halen. Dit heb ik als volgt gedaan.

Hier haal ik API's op:
```js
const urls = [
    "https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/game/943.json",
    "https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/game/943/statistics.json",
    "https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/facts/Player/8607.json"
];
```

En hier combineer ik ze:
```js
app.get("/", async function (request, response) {
    const [data1, data2, data3] = await Promise.all(urls.map(fetchJson));
    const data = { data1, data2, data3 };
    response.render("index", data);
});
```

Hier is de EJS waar ik de speler lijst aanmaak waar ook de loops in staan:
```ejs
        <section class="player-list">
            <section class="home-team">
                <h2>HOME TEAM</h2>
                <% data1.team1Players.forEach(players=> { %>
                    <p id="playerss">
                        <%= players.name %>
                            <span id="number"><%=players.jerseyNumber%></span>
                            
                    </p>
                    <% }) %>
            </section>
            <section class="away-team">
                <h2>AWAY TEAM</h2>
                <% data1.team2Players.forEach(players=> { %>
                    <p id="playerss">
                        <%= players.name %>
                            <span id="number"><%=players.jerseyNumber%></span>
                            
                    </p>
                    <% }) %>
            </section>
```

Ik heb ook een formulier gemaakt waarbij je een speler kunt toevoegen, het formulier is gemaakt met EJS en daar heb ik stijl aan gegeven met CSS. De code die zorgt dat het posten mogelijk is, is gemaakt in Node. Hier onder staat het formulier in de EJS:

```ejs
  <form id="post" action="/form" method="post" name="newPlayer">
                <fieldset>
                    <legend><span>1</span>Personal Information</legend>
                    <div>
                        <label for="name">Name</label>
                        <input type="text" name="name" placeholder="..." value="<%= locals.values?.name ?? '' %>" />
                    </div>

                    <div>
                        <label for="name">Gender</label>
                        <input type="text" name="gender" placeholder="..." />
                    </div>

                    <div>
                        <label for="name">Jersey Number</label>
                        <input type="number" min="1" max="100" name="jerseyNumber" placeholder="..." />
                    </div>

                    <div>
                        <label for="name">Team</label>
                        <input type="text" name="team" placeholder="..." />
                    </div>
                </fieldset>
                <fieldset>
                    <legend><span>2</span>Player Questions</legend>
                    <label>
                        Questions
                        <select name="question">
                            <option disabled selected>--- Select ---</option>
                            <% data5.questions.forEach(answer=> { %>
                                <option value="<%= answer.id %>">
                                    <%= answer.title %>
                                </option>
                                <% }) %>
                        </select>
                    </label>
                    <label>
                        Answer
                        <input type="text" name="content" value="<%= locals.values?.content ?? ''%>" />
                    </label>
                </fieldset>
            <button id="submit" type="submit" value="Submit">Submit</button>
        </form>
```

Ik maak hier eigenlijk voor elke vraag/gegeven een input aan, zodat deze informatie ingevuld kan worden en ook weer weergegeven kan worden zoals het moet.

Het posten heb ik hier uitgewerkt in NodeJS, dit zorgt ervoor dat het in de API wordt gepost:
```js
server.post("/form", (request, response) => {
  request.body.answers = [
    {
      content: request.body.content,
      questionId: request.body.question,
    },
  ];
  postJson(postUrl, request.body).then((data) => {
    if (data.success) {
      response.redirect("/?memberPosted=true");
    }
    response.redirect("/");
  });
});
```

Ik heb ook de kleuren van de styleguide voor deze opdracht meegenomen in mijn website, ik heb voor elke kleur variabelen aangemaakt zodat ik ze makkelijk kan gebruiken. Dit heb ik in mijn CSS gedaan en ik heb deze in de root aangemaakt.

<img src="https://user-images.githubusercontent.com/112860052/230612541-6b4cc418-9367-4b2f-afd8-a48e003e56ea.png" width="60%">