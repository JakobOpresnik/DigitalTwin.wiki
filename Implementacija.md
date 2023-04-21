# OPIS IMPLEMENTACIJE KLJUČNIH FUNKCIONALNOSTI

## 1. Tehnologije uporabljene za razvoj pri celotnem projektu

### Tehnologije uporabljene za razvoj spletne storitve - zalednega dela (backend)

- Node.js
- Express
- Mongoose
- MongoDB podatkovna baza
- MVC model (brez uporabe pogledov)

### Tehnologije uporabljene za razvoj spletnega vmesnika - čelnega dela (frontend)

- React (namedomestitev za poglede pri MVC)
- HTML
- CSS
- Bootstrap

Pri razvoju spletne aplikacije smo torej uporabili sklad rešitev MERN (MongoDB, Express, React, Node.js).

Za razvoj z naštetimi tehnologijami smo se odločili zaradi njihove trenutne popularnosti v svetu razvoja in, ker smo jih podrobno obravnavali že pri individualnih vajah v tem in prejšnjem semestru.

### Tehnologije uporabljene za razvoj parserja podatkov

- Kotlin

### Tehnologije uporabljene za razvoj domensko specifičnega jezika

- Kotlin
- ANTLR
- GeoJSON.io


## 2. Implementacija zalednega dela

### Vzpostavitev projekta

Ustvarili smo nov direktorij, ga odprli in zagnali ukaz `npm install express-generator -g`, kar je trenutni direktorij inicializiralo na Node.js projekt (ustvarili so se direktoriji `node_modules`, `package-lock.json` in `package.json`, kjer se hranijo informacije o naloženih knjižnicah).

Za generiranje kode kontrolerjev in modelov za uporabo modela MVC smo uporabili knjižnico <u>**express mongoose generator**</u>, ki smo jo v projekt dodali s pomočjo ukaza `npm install express-mongoose-generator -g`.

Da smo omogočili povezavo z našo podatkovno bazo smo uporabili knjižnico <u>**mongoose**</u>, ki jo namestimo z ukazom `npm install mongoose --save`.

### Generiranje MVC modela

Z ukazom `mongoose-gen` smo definirali podatkovne modele za naše entitete, ki jih hranimo v podatkovni bazi (uporabniki, MBajk postajališča, kolesarnice ipd.).

![Mongoose Generator](https://github.com/MarkoRoskar/DigitalniDvojcek/blob/main/wiki_assets/mongoose_gen.PNG)

```js
/**
 * datoteka -> userModel.js
 * zgenerirana koda za definicijo 'user' modela
 */
var userSchema = new Schema({
        'username' : {
		type : String,
		required : true
	},
	'password' : {
		type : String,
		required : true
	},
	'email' : {
		type : String,
		required : true
	},
	'admin' : {
		type : Boolean,
		default : false,
		required : false
	},
        // JWT
	'token' : {
		type : String,
		default : null,
		required : false
	}
}, {
	timestamps : true     // doda datum in čas kreiranja
});
```

Po definiciji le-teh pa je ukaz avtomatsko zgeneriral controller datoteke, ki privzeto vsebujejo 5 metod (`list` - izpis vseh primerkov entitete v bazi, `show` - izpis določenega primerka entitete, `insert` - vstavi primerek v bazo, `update` - posodobi obstoječ primerek entitete in `delete` - izbriše določen primerek entitete iz baze).

```js
/**
 * datoteka -> userController.js
 * userController.list() - funkcija uporabi MongoDB poizvedbo 'find' za pridobitev vseh uporabnikov iz podatkovne baze in vrača JSON vseh uporabnikov
 */
list: function (req, res) {
    UserModel.find(function (err, users) {
        if (err) {
            return res.status(500).json({
                message: 'Error when getting user.',
                error: err
            });
        }

        return res.json(users);
    });
},
```

Poleg `model` in `controller` datotek pa ukaz ustvari tudi `route` datoteke v direktoriju `routes`. Tu so definirane preusmeritve URL naslova glede na posamezne HTTP zahteve (request), ob katerih se vrši zraven določena metoda, ki je definirana v controller datoteki. Na koncu je datoteka izvožena kot modul (`module.exports = router;`), zaradi česar jo lahko uporabljamo tudi v `app.js` datoteki, kjer jo z ukazom `require()` uvozimo in definiramo njen URL naslov (`app.use('/users', require(./routes/userRoutes);`).

```js
/**
 * datoteka -> userRoutes.js
 */
var express = require('express');
var router = express.Router();
var userController = require('../controllers/userController.js');

/*
 * GET
 */
router.get('/', userController.list);
router.get('/:id', userController.show);

/*
 * POST
 */
router.post('/', userController.create);

/*
 * PUT
 */
router.put('/:id', userController.update);

/*
 * DELETE
 */
router.delete('/:id', userController.remove);

module.exports = router;
```

Ta postopek smo ponovili za vse različne lokacije, ki smo jih shranjevali v naši podatkovni bazi.


### Implementacija in delovanje JWT (JavaScript Web Tokens) žetonov

Kot eno od dodatnih funkcionalnosti smo si izbrali, da bomo naši rešitvi dodali prijavljanje uporabnikov s pomočjo JWT žetonov. Koncept JWT je dokaj preprost, in sicer naj bi bili alternativa sejam.

Torej po tem, ko je uporabnik v sistemu registriral nov račun in, ko se je prijavil, mu je bil dodeljen unikaten žeton. Ta žeton je dejansko samo dolg in naključen niz znakov, ki je uporabniku dodeljen le toliko časa, dokler je prijavljen na naš sistem in mu omogoča uporabljati našo aplikacijo. Ko se uporabnik iz sistema odjavi, se mu žeton nastavi nazaj na `null`, kot je bil takoj po registraciji.

```js
/**
 * datoteka -> authenticateJWT.js
 */

const authHeader = req.headers['authorization'];    // dobimo celoten header
var token;
if (authHeader) {
    token = authHeader.split(" ")[1];    // dobimo del headerja, kjer se nahaja žeton (za 1. presledkom)
}
```

Ob avtentikaciji žetona, le-tega pridobimo iz avtorizacijskega header-ja (authorization header) HTTP odgovora (response), kjer se žeton nahaja v obliki `Bearer <token>`. Zato v zgornjem izseku kode žeton pridobimo s funkcijo `split()` na prvem presledku niza.

```js
/**
 * datoteka -> authenticateJWT.js
 */

jwt.verify(user.token, process.env.ACCESS_TOKEN_SECRET, (err, user_jwt) => {
    // no access to the token, if user isn't logged in (token is null)
    if (err || user.token == null) {
        return res.sendStatus(403);
    }
    req.user = user_jwt;    // uporabniku dodelimo veljaven žeton
    console.log("token authentication successful")
    next();
});
```

Ob verifikaciji žetona si pomagamo z dateteko `.env`, ki je v repozitoriju skrita s pomočjo datoteke `gitignore`. V tej datoteki se nahaja okoljska konstanta `ACCESS_TOKEN_SECRET` s pomočjo katerega zgeneriramo nov žeton za uporabnika.

Da funkcijo zapisano v datoteki `authenticateJWT.js`, ki ustvarja in preverja žetone ter jih dodeljuje uporabnikov izvozimo za uporabo izven njene datoteke moramo funkcijo oviti v `module.exports` blok.

```js
module.exports = {
    authenticateToken: function(req, res, next) {
        ...
    }
}
```

Uporabnikov JWT žeton lahko sedaj preverjamo pri kateri koli metodi v datotekah `routes`, ter s tem uporabniku, ki ni prijavljen, preprečimo uporabo določenih metod.

```js
const jwtAuth = require('../authenticateJWT.js');    // uvozimo funkcijo definirano v datoteki authenticateJWT.js
...
router.post('/', jwtAuth.authenticateToken, MBajkController.insert);    // za dodajanje novih MBajk lokacij, uporabnik potrebuje JWT žeton
```


## 3. Implementacija čelnega dela

### Implementacija zemljevida

Za implementacijo zemljevida smo uporabili knjižnici `leaflet` in `react-leaflet`.

Knjižnica `react-leaflet` vsebuje React značko (tag) `<MapContainer/>`, ki nam predstavlja temelj za izris zemljevida. Znotraj te značke lahko določimo privzeti zoom in lokacijo zemljevida ob vsaki osvežitvi strani. Znotraj njega pa definiramo elemente kot so `<Marker/>` in `<Popup/>` za dodajanje označb na zemljevidu in okenc, ki se ob kliku na njih pojavijo.

```js
<MapContainer center={position} zoom={14} scrollWheelZoom={true} id="map-div">
    ...
</MapContainer>
```

### Prikaz lokacij na zemljevidu

Marker-je in Popup-e smo definirali znotraj zank, ki so iterirale skozi sezname točk lokacij, ki smo jih pridobili s spleta.

```js
{MBajkChecked ?
    mbajk_locations.map(location => (
        <Marker>
            ...
            <Popup>
                ...
            </Popup>
            ...
        </Marker>
    ))
:
    <></>
}
```

Pri pridobivanju podatkov s spleta smo si pomagali z React hooks `useEffect` in `useState`.

```js
const [bikeStands, setBikeStands] = useState([]);
// pridobivanje lokacij kolesarskih stojal iz podatkovne baze
useEffect(function() {
    const getBikeStands = async function() {
	const res = await fetch("http://localhost:3001/stand");    // na tem URL naslovu naš router pokliče funkcijo za izpis vseh stojal trenutno shranjenih v podatkovno bazo
	const data = await res.json();    // asinhrono čakamo na odgovor iz zaledja
	setBikeStands(data);    // polju lokacij 'bikeStands' dodamo vse lokacije in boolean spremenljivko 'setBikeStands' postavimo na 'true'
    }
    getBikeStands();    // pravkar definirano funkcijo za pridobivanje lokacij izvedemo
}, [])
```

### Filtriranje lokacij

Filtriranje lokacij smo implementirali s pomočjo HTML forme, ki jo sestavljajo polja (checkboxes) in 1 submit gumb za potrditev filtriranja. Ob spremembi vsakega polja se izvede funkcija `Filter`, ki preprosto spremeni npr. stanje boolean spremenljivke `setMBajkChecked` na nasprotno vrednost od njene trenutne vrednosti.

```js
const [ MBajkChecked, setMBajkChecked ] = useState(false);
const MBajkFilter = () => {
    setMBajkChecked(!MBajkChecked);
}
```

```html
<!-- del filtra -->
<form className="card" id="filter-form">
    <table>
        <tr>
	    <td><input type="checkbox" id="mbajk" name="mbajk" value="mbajk" checked={MBajkChecked} onChange={MBajkFilter}></input></td>
	    <td><label>MBAJK LOCATIONS</label></td>
        </tr>
        ...
    </table>
</form>
```

### Implementacija grafov

Za implementacijo grafov smo uporabili JavaScript knjižnico `D3`, ki je namenjena napredni vizualizaciji podatkov.

V HTML delu React komponent smo najprej določili div znotraj katerega smo definirali `<svg>` značko z referenco na graf, ki uporablja React hook `useRef`.

```html
<div id="d3-graph">
    <svg ref={d3Graph}></svg>
</div>
```

```js
const d3Graph = useRef();
```

Nato smo definirali odmik, širino in višino grafa na strani. Za tem pa smo definirali `svg` konstanto, kateri dejansko dodelimo graf z vsemi njegovimi dimenzijami.

```js
// odmik in dimenzije
const margin = { top: 100, right: 30, bottom: 100, left: 30 };
const width = parseInt(D3.select("#d3-graph").style("width")) - margin.left - margin.right;
const height = parseInt(D3.select("#d3-graph").style("height")) - margin.top - margin.bottom;

// dodajanje specifikacij grafu
const svg = D3.select(d3Graph.current)
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
    .append("g")
        .attr("transform", "translate(" + (margin.left+20) + ", " + margin.top + ")");
```

Grafu smo morali definirati tudi x-os in y-os. Za x-os kot domeno vrednosti vzeli kapacitete lokacij MBajk postajališč in os se pri tem razteza po širini grafa. Pri y-osi pa smo kot domeno vrednosti vzeli vrednosti od 0 do `max`pri čemer je to max maksimalna možna vrednost, ki jo lahko prikažemo z našim grafom, razteza pa se seveda po celotni višini grafa.

```js
// x-os
const x = D3.scaleLinear()
    .domain(D3.extent(capacitiesByLocation, function(d){ return d.number; }))
    .range([1, width])

// y-os
const y = D3.scaleLinear()
    .domain([0, max])
    .range([height, 0])
```

Da smo osema podali tekst smo na grafu uporabili metodo `append("text")`.

```js
// title text
svg.append("text")
    .attr("x", (width/2))
    .attr("y", (margin.top/10 - 50))
    .attr("text-anchor", "middle")
    .attr("font-size", "30px")
    .attr("font-weight", "bold")
    .text("ŠTEVILO KOLES NA POSAMEZNIH MBAJK POSTAJALIŠČ")
```

### Implementacija tortnega diagrama

Enako kot grafe smo tudi tortni diagram implementirali s pomočjo knjižnice `D3`.

Tudi tu smo kot pri grafu v HTML delu komponente definirali `<svg>` značko ter ji dodali naš tortni diagram.

```js
const pieChart = useRef();
```

```html
<div id="d3-pie-chart">
    <svg ref={pieChart}></svg>
</div>
```

```js
// definicija barv tortnega diagrama
const colors = D3.scaleOrdinal(["yellow", "blue", "green", "red", "orange", "cyan", "grey", "#15be4c", "#8c52cd", "#0f1833", "#85f2ad", "#f2ad85", "#0361d0", "#e5dcd6", "#cc3584", "#721220", "#660066"]);

// definicija tortnega diagrama in njegovih dimenzij
const svg = D3.select(pieChart.current)
    .attr("width", 600)
    .attr("height", 600)
    .append("g")
        .attr("transform", "translate(300, 300)")

...

```

### Implementacija administrativnega vmesnika

Administrativni vmesnik smo implementirali s pomočjo React knjižnic `react-admin` in `ra-data-json-server`. Ta vmesnik nam dejansko omogoča prikaz lokacij, dodajanje novih lokacij v bazo ter urejanje že obstoječih lokacij v bazi direktno preko našega spletnega uporabniškega vmesnika.

Iz prej omenjene knjižnice smo uporabili vnaprej definirano značko `<Admin/>` znotraj katere definiramo našega REST ponudnika (REST provider), ki nam bo zgoraj omenjene funkcije omogočal izvajati (v našem primeru je REST provider kar naš API, ki smo ga ustvarili za delovanje zalednega dela aplikacije). Poleg tega sem noter dodamo tudi 'vire', ki so dejansko definicije React komponent za izvajanje prej omenjenih funkcij vmesnika.

```js
<Admin dataProvider={restProvider("http://localhost:3001")}>
    <Resource
        name="/admin/mbajk"
        list={MBajkList}    // izpis lokacij
        create={MBajkCreate}    // kreiranje nove lokacije
        edit={MBajkEdit}    // urejanje obstoječe lokacije
    />
</Admin>
```

Spodnja koda je funkcija, ki se vrši znotraj React komponente 'MBajkCreate', ki pri našem administrativnem vmesniku v bazo doda novo MBajk lokacijo.

```js
/**
 * datoteka -> MBajkCreate.js
 * ustvari novo lokacijo preko administrativnega vmesnika
 */
function MBajkCreate(props) {
    return (
        <Create title="ADD MBAJK LOCATION" {...props}>
            <SimpleForm>
                <TextInput source="title"/>
                <TextInput multiline source="body"/>
                <DateInput label="added" source="createdAt"/>
            </SimpleForm>
        </Create>
    );
}
```

## 4. Implementacija Parserja podatkov

Parser smo implementirala s pomočjo programskega jezika Kotlin, ki smo ga spoznali tekom vaj pri predmetih Principi programskih jezikov in Prevajanje programskih jezikov.

Razčlembe (parsing) smo se lotili tako, da smo najprej iz API-ja in datotek prebrali podatke, ki smo jih pri tem pretvorili v tip `String`.

```kotlin
val fileKolesarnice = File("Podatki/GeoJSON_worldGrid/kolesarnice.geojson").readText()
val urlMbajk = URL("https://api.jcdecaux.com/vls/v3/stations?apiKey=frifk0jbxfefqqniqez09tw4jvk37wyf823b5j1i&contract=maribor").readText()
```

Nato smo nize (string) pretvorili v objekte podatkovnih razredov (data class) v mapi `util`, ki dejansko preslikajo podatke iz GeoJSON formata v Kotlin objekte.

```kotlin
/**
 * datoteka -> MbajkUtil.kt
 * podatkovni razredi za preslikavo GeoJSON podatkov v Kotlin objekte
 */
@Serializable
data class MbajkGEOJSON(
    val address: String,
    val banking: Boolean,
    val bonus: Boolean,
    val connected: Boolean,
    val contractName: String,
    val lastUpdate: String,
    val mainStands: MainStands,
    val name: String,
    val number: Int,
    val overflow: Boolean,
    val overflowStands: String?,
    val position: Position,
    val shape: String?,
    val status: String,
    val totalStands: TotalStands
)

@Serializable
data class Position(
    val latitude: Double,
    val longitude: Double
)

@Serializable
data class TotalStands(
    val availabilities: AvailabilitiesX,
    val capacity: Int
)

// ...

```

```kotlin
// datoteka -> Mbajk.kt
val mbajk = Json.decodeFromString<ArrayList<MbajkGEOJSON>>(a)    // pretvorba iz niza (spremenljivka 'a') v polje (array) objektov razreda iz mape util
```

Nato smo podatke pretvorili iz kompleksnejšega formata definiranega v mapi `util` v preprostejši format s katerim smo potem nadalje upravljali.

```kotlin
/**
 * datoteka -> Mbajk.kt
 * podatkovni razred v katerega podatke sedaj pretvarjamo
 */
@Serializable
data class MbajkFormat(
    val number: Int,
    val name: String,
    val address: String,
    val longitude: Double,
    val latitude: Double,
    val status: String,
    val bikes: Int,
    val capacity: Int,
    val lastUpdateSensor: String
)

// ...

// zanka skozi polje (array) objektov razreda iz mape util
for (i in mbajk.indices) {
    // pretvorba v preprostejši, zgoraj definirani format
    val temp = MbajkFormat(mbajk[i].number, mbajk[i].name, mbajk[i].address, mbajk[i].position.longitude, mbajk[i].position.latitude, 
                           mbajk[i].status, mbajk[i].totalStands.availabilities.bikes, mbajk[i].mainStands.capacity, mbajk[i].lastUpdate)
    // pretvorba v JSON in nato v String
    val temp2 = gson.toJson(temp).toString()
```

Pravilno formatirane podatke nato pošljemo na naš API, pri čemer se shranijo v podatkovno bazo.

```kotlin
// datoteka -> Mbajk.kt
postMbajk(temp2)
```

```kotlin
/**
 * datoteka -> SendToAPI.kt
 */
fun postMbajk(a: String) {
    // Kotlin objekt pretvorjen v niz sedaj pretvorimo v request body za delo s HTTP protokolom
    val requestBody = a.toRequestBody("application/json".toMediaTypeOrNull())

    // na API, ki se nahaja na storitvi Heroku pošljemo zahtevo POST skupaj z avtorizacijskim header-jem in JWT žetonom
    val request = Request.Builder()
        .header("Authorization", "Bearer <token>")
        .url("https://digitalni-dvojcek-feri.herokuapp.com/mbajk")
        .post(requestBody)
        .build()

    // HTTP zahtevo izvršimo in lovimo izjeme
    client.newCall(request).execute().use { response ->
        if (!response.isSuccessful) throw IOException("Unexpected code $response")
        println(response.body!!.string())
    }
}
```

## 5. Načrtovanje in implementacija domensko specifičnega jezika

### Načrtovanje jezika

Na začetku smo si naredili osnutek jezika v obliki datoteke pdf, tako da smo zapisali konstrukte, iz katerih smo predvidevali, da bo naš jezik sestavljen.

![Bloki](https://github.com/MarkoRoskar/DigitalniDvojcek/blob/main/wiki_assets/city_road_blok.PNG)

![Ukazi](https://github.com/MarkoRoskar/DigitalniDvojcek/blob/main/wiki_assets/line_bend_box_ukazi.PNG)

![Zanke in vejitve](https://github.com/MarkoRoskar/DigitalniDvojcek/blob/main/wiki_assets/zanke_vejitve.PNG)

Zatem smo se lotili zapisa produkcij naše gramatike jezika v obliki BNF (Backus Naur Form), ki jih je bilo kar precej (okoli 60).

```
PROGRAM ::= FUNCTIONS CITY
FUNCTIONS ::= FUNCTION FUNCTIONS | epsilon
CITY ::= city name { BLOCKS }
BLOCKS ::= BLOCK MOREBLOCKS
MOREBLOCKS ::= BLOCK MOREBLOCKS | epsilon

...

LINE ::= line( POINTORVAR , POINTORVAR , WIDTH )
BEND ::= bend( POINTORVAR , POINTORVAR , ANGLE )
ANGLE ::= integer | variable_name    //integer ::= [0-9]+

...

FOR ::= for ( SPR to SPR ) { COMMANDS }
IF ::= if ( SPR OPERATOR SPR ) { COMMANDS } ELSEORELSEIFSELSE
ELSEORELSEIFSELSE :: = ELSE | ELSEIFSELSE | epsilon
ELSEIFSELSE ::= ELSEIFS ELSE
ELSEIFS ::= ELSEIF MOREELSEIFS
MOREELSEIFS ::= ELSEIF MOREELSEIFS | epsilon
ELSEIF ::= elseif ( SPR OPERATOR SPR ) { COMMANDS }
ELSE ::= else { COMMANDS }
OPERATOR ::= > | => | <= | < | == | !=

...
```

Za tem smo opravili testiranje produkcij s pomočjo tehnologije `ANTLR`, ki dejansko izriše abstraktno sintaktično drevo (AST) ob zapisu primerov programa naše gramatike.

Zgornje produkcije v jeziku ANTLR izgledajo nekoliko drugače.

```antlr
grammar antlr;

program: func* city EOF;
city: 'city ' name '{' blocks '}';
blocks: block+;
block: road | bikepath | tourpath | coridor | building | river | park | marked;

...

line: 'line(' point ', ' point ', ' width ')';
width: exp;
bend: 'bend(' point ', ' point ', ' angle ')';
angle: INTEGER;

...

for: 'for ' spr ' to ' spr '{' commands '}';
if: 'if ' spr operator spr '{' commands '}' elseif* else?;
elseif: 'elseif ' spr operator spr '{' commands '}';
else: 'else {' commands '}';
operator: '>'|'=>'|'<='|'<'|'=='|'!=';

...
```

Kot del sintaktične analize jezika smo izračunali še `first` in `follow` množici za vse produkcije.

```
FIRST:
    PROGRAM : { func, epsilon, city }
    FUNCTIONS : { func, epsilon }
    CITY : { city }
    BLOCK : { road, bikePath, tourPath, corridor, building, river, park, bikeStand, bikeShed, mBajk, rentBike }
    BLOCKS : { road, bikePath, tourPath, corridor, building, river, park, bikeStand, bikeShed, mBajk, rentBike }
    MOREBLOCKS : { road, bikePath, tourPath, corridor, building, river, park, bikeStand, bikeShed, mBajk, rentBike, epsilon }

    ...

    LINE : { line }
    BEND : { bend }
    ANGLE : { integer | identifier }

    ....

    FOR : { for }
    IF : { if }
    ELSEORELSEIFSELSE : { else, elseif, epsilon }
    ELSEIFSELSE : { elseif }
    ELSEIFS : { elseif }
    MOREELSEIFS : { elseif, epsilon }
    ELSEIF : { elseif }
    ELSE : { else }
    OPERATOR : { >, =>, <, ==, != }

    ...

FOLLOW:
    PROGRAM : { EOF }
    FUNCTIONS : { city }
    CITY : { EOF }
    BLOCKS : { '}' }
    MORE_BLOCKS : { '}' }
    BLOCK : FIRST(MOREBLOCKS) + FOLLOW(MOREBLOCKS) U FIRST(MOREBLOCKS) + FOLLOW(BOLCKS) =
    = { road, bikePath, tourPath, corridor, building, river, park, rentBike, bikeStand, bikeShed, mBajk, rentBike, epsilon } + { '}' } U
    + { road, bikePath, tourPath, corridor, building, river, park, rentBike, bikeStand, bikeShed, mBajk, rentBike, epsilon } + { '}' } =
    = { road, bikePath, tourPath, corridor, building, river, park, rentBike, bikeStand, bikeShed, mBajk, rentBike, '}' }

    ...

    LINE : { line, bend, box, for, if, var, const, identifier, '}', return }
    BEND : { line, bend, box, for, if, var, const, identifier, '}', return }
    ANGLE : { ')' }

    ...

    FOR : { line, bend, box, for, if, var, const, identifier, '}', return }
    IF : { line, bend, box, for, if, var, const, identifier, '}', return }
    ELSEORELSEIFSELSE : { line, bend, box, for, if, var, const, identifier, '}', return }
    ELSEIFSELSE : { line, bend, box, for, if, var, const, identifier, '}', return }
    ELSEIFS : { else }
    MOREELSEIFS : { else }
    ELSEIF : { elseif, epsilon }
    ELSE : { line, bend, box, for, if, var, const, identifier, '}', return }
    OPERATOR : { float, identifier, integer }

    ...
```

Po tem smo se končno lahko lotili dejanske implementacije našega jezika za opis kolesarstva v mestu.

### Implementacija jezika

#### Leksikalna analiza

Najprej smo definirali rezervirane besede.

```kotlin
val RESERVED_WORDS = mapOf(
    "bend" to BEND, "bikeCorridor" to BIKE_CORRIDOR, "bikePath" to BIKE_PATH, "bikeShed" to BIKE_SHED,
    "bikeStand" to BIKE_STAND, "bikeTourPath" to BIKE_TOUR_PATH, "box" to BOX, "building" to BUILDING, "call" to CALL,
    "const" to CONST, "circ" to CIRC, "city" to CITY, "else" to ELSE, "elseif" to ELSE_IF, "for" to FOR, "func" to FUNC,
    "if" to IF, "line" to LINE, "mBajk" to M_BAJK, "park" to PARK, "rentBike" to RENT_BIKE, "return" to RETURN,
    "river" to RIVER, "road" to ROAD, "to" to TO, "var" to VAR
)
```

Implementirali smo avtomat za definicijo možnih zapisov stavkov v našem jeziku.

```kotlin
// vmesnik za avtomat
interface Automaton {
    val states: Set<Int>
    val alphabet: IntRange
    fun next(state: Int, symbol: Int): Int
    fun value(state: Int): Int
    val startState: Int
    val finalStates: Set<Int>
}

object Example : Automaton {
    // vsa možna stanja avtomata
    override val states =
        setOf(1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29)
    override val alphabet = 0..255
    // začetno stanje
    override val startState = 1
    // končna stanja
    override val finalStates =
        setOf(1, 2, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 19, 20, 21, 22, 23, 24, 26, 29)

    // ...

    // inicializacija vrednosti vozlišč in tranzicij med vozlišči avtomata
    init {
        for (symbol in '0'..'9') {
            setTransition(1, symbol, 2)
            setTransition(2, symbol, 2)
        }
        setValue(2, INT)

        setTransition(2, '.', 3)
        for (symbol in '0'..'9') {
            setTransition(3, symbol, 4)
            setTransition(4, symbol, 4)
        }
        setValue(4, FLOAT)

        for (symbol in 'A'..'Z') {
            setTransition(1, symbol, 5)
            setTransition(5, symbol, 5)
        }
        for (symbol in 'a'..'z') {
            setTransition(1, symbol, 5)
            setTransition(5, symbol, 5)
        }
        for (symbol in '0'..'9') {
            setTransition(5, symbol, 6)
            setTransition(6, symbol, 6)
        }
        setValue(5, IDENTIFIER)
        setValue(6, IDENTIFIER)

        setTransition(1, ',', 7)
        setValue(7, COMMA)
        setTransition(1, '(', 8)
        setValue(8, L_PAREN)
        setTransition(1, ')', 9)
        setValue(9, R_PAREN)
        setTransition(1, '{', 10)
        setValue(10, LB_PAREN)
        setTransition(1, '}', 11)
        setValue(11, RB_PAREN)
        setTransition(1, '=', 12)
        setValue(12, ASSIGN)
        setTransition(12, '>', 13)
        setValue(13, MORE_OR_EQUAL)
        setTransition(12, '=', 14)
        setValue(14, EQUAL)
        setTransition(1, '<', 15)
        setValue(15, LESS)
        setTransition(15, '=', 16)
        setValue(16, LESS_OR_EQUAL)
        setTransition(1, '>', 17)
        setValue(17, MORE)
        setTransition(1, '^', 20)
        setValue(20, POW)
        setTransition(1, '+', 21)
        setValue(21, PLUS)
        setTransition(1, '-', 22)
        setValue(22, MINUS)
        setTransition(1, '*', 23)
        setValue(23, TIMES)
        setTransition(1, '/', 24)
        setValue(24, DIVIDE)
        setTransition(24, '/', 25)
        for (symbol in alphabet) {
            setTransition(25, symbol.toChar(), 25)
        }
        setTransition(25, '\n', 26)
        setValue(26, SKIP_VALUE)
        setTransition(24, '*', 27)
        for (symbol in alphabet) {
            setTransition(27, symbol.toChar(), 27)
        }
        setTransition(27, '*', 28)
        for (symbol in alphabet) {
            setTransition(28, symbol.toChar(), 27)
        }
        setTransition(28, '/', 26)
        setTransition(1, '!', 18)
        setTransition(18, '=', 19)
        setValue(19, NOT_EQUAL)
        setTransition(1, ' ', 26)
        setTransition(1, '\n', 26)
        setTransition(1, '\t', 26)
        setTransition(1, '\r', 26)

        setTransition(1, ';', 29)
        setValue(29, SEMI)
    }
}
```

Nato smo implementirali Scanner/Lexer za pobiranje žetonov pri leksikalni analizi jezika. Scanner kot argumenta sprejme zgoraj definiran avtomat in InputStream (tok vhodnih podatkov).

```kotlin
class StreamScanner(private val automaton: Automaton, private val stream: InputStream) : Scanner {
    private var state = automaton.startState
    private var last: Int? = null
    private var buffer = LinkedList<Byte>()
    private var row = 1
    private var column = 1

    private fun updatePosition(symbol: Int) {
        if (symbol == NEWLINE) {
            row += 1
            column += 1
        } else {
            column += 1
        }
    }

    private fun reverseUpdatePosition(symbol: Int) {
        if (symbol == NEWLINE) {
            row -= 1
            column -= 1
        } else {
            column -= 1
        }
    }

    // ...

}
```

#### Sintaktična in semantična analiza

Za implementacijo sintakse in semantike jezika, smo za prej omenjene konstrukte definirali Kotlin razrede, znotraj katerih ovrednotimo stavke jezika.

Vsak od teh razredov ima tudi `toString()` metodo, za izpis ukaza ob izvedbi programa.

```kotlin
// konstrukt Point (točka)
class Point(val longitude: Expr, val latitude: Expr): Expr {
    override fun toString(): String =
        "($longitude,$latitude)"

    // ovrednotimo geografsko dolžino in širino (koordinati x in y znotraj oklepajev točke)
    override fun evalPartial(env: Map<String, Expr>): Expr =
        Point(longitude.evalPartial(env), latitude.evalPartial(env))

    // pretvorba v format GeoJSON
    override fun toGeoJSON(): String =
        when {
            longitude is Num && latitude is Num -> "[" + longitude.toGeoJSON() + ", " + latitude.toGeoJSON() + "]"
            else -> throw TypeException
        }
}

// ...

// ovrednotenje seštevanja
class Add(private val left: Expr, private val  right: Expr): Expr{
    override fun toString(): String =
        "($left + $right)"

    override fun evalPartial(env: Map<String, Expr>): Expr =
        left.evalPartial(env).add(right.evalPartial(env))
}

// ovrednotenje odštevanja
class Sub(private val left: Expr, private val  right: Expr): Expr{
    override fun toString(): String =
        "($left - $right)"

    override fun evalPartial(env: Map<String, Expr>): Expr =
        left.evalPartial(env).sub(right.evalPartial(env))
}

// ...


// konstrukt Line (črta)
class Line(private val from: Expr, private val to: Expr, private val width: Expr, override var next: Stmt): Stmt {
    override fun toString(): String =
        "\tline($from,$to, $width)\n$next"

    override fun evalPartial(env: Map<String, Expr>): Stmt =
        Line(from.evalPartial(env), to.evalPartial(env), width.evalPartial(env), next.evalPartial(env))

    override fun toGeoJSON(): String {
        when {
            from is Point && to is Point && width is Num -> {
                if (from.longitude == to.longitude && from.latitude == to.latitude) {
                    throw LineException()
                }else{
                    return  "    {\n" +
                            "      \"type\": \"Feature\",\n" +
                            "      \"properties\": {\n" +
                            "        \"stroke-width\": ${width.toGeoJSON()},\n" +
                            "        \"stroke\": \"${blockColor[currentBlock]}\",\n"+
                            "        \"class\": \"${currentBlock}\"\n"+
                            "      },\n" +
                            "      \"geometry\": {\n" +
                            "        \"type\": \"LineString\",\n" +
                            "        \"coordinates\": [\n" +
                            "          ${from.toGeoJSON()},\n" +
                            "          ${to.toGeoJSON()}\n" +
                            "        ]\n" +
                            "      }\n" +
                            "    },\n${next.toGeoJSON()}"
                }
            }
            else -> throw TypeException
        }
    }
}

// ...

// konstrukt MBajk (predstavlja lokacijo MBajk postajališča)
class MBajk(private val name: String, private val point: Point, override var next: Stmt): Stmt{
    override fun toString(): String{
        return "mBajk $name { $point }\n$next"
    }

    override fun evalPartial(env: Map<String, Expr>): Stmt {
        currentBlock="mBajk"
        return MBajk(name, point.evalPartial(env) as Point, next.evalPartial(mutableMapOf()))
    }

    override fun toGeoJSON(): String {
        currentBlock="mBajk"
        return  "    {\n" +
                "      \"type\": \"Feature\",\n" +
                "      \"properties\": {\n" +
                "        \"marker-color\": \"${blockColor[currentBlock]}\",\n" +
                "        \"class\": \"${currentBlock}\"\n"+
                "      },\n" +
                "      \"geometry\": {\n" +
                "        \"type\": \"Point\",\n" +
                "        \"coordinates\": [\n" +
                "          ${point.longitude},\n" +
                "          ${point.latitude}\n" +
                "        ]\n" +
                "      }\n" +
                "    },\n${next.toGeoJSON()}"
    }
}

```

#### Primer programa napisanega v našem jeziku

V primeru tega programa najprej definiramo funkcijo `sum` za seštevanje dveh vrednosti.

Nato definiramo nov `city blok`, ki si ga lahko predstavljamo kot `main` funkcijo programa, znotraj katerega nato definiramo vse ostale konstrukte. V tem primeru smo definirali še 3 MBajk postajališča, 1 kolesarnico, 1 kolesarsko stojalo s privzeto kapaciteto 5 koles (podana v oklepaju), 2 zgradbi škatlaste oblike, park, odsek kolesarske steze, znotraj katere deklariramo 2 spremenljivki, ki jih nato uporabimo pri ukazu `line` in pa reko, v kateri kličemo prej definirano funkcijo `sum` in ukaz `bend`.

```
func sum(x, y){
    var sum=0
    sum = x+y
    return sum
}

city Maribor{
    mBajk mBike1{(547575.6292748451, 46.56272584156842)}
    mBajk mbike2{(547575.6413984299, 46.55847668504357)}
    mBajk mBike3{(547575.6374716759, 46.56169309108066)}
    bikeShed bikeShed1{(547575.6470364332, 46.55738483414326)}
    bikeStand(5) bikeStand1{(547575.6292104721, 46.56103654662082)}
    building building1{box((547575.6095901132, 46.556309560855844), (547575.6098207831, 46.556451579303726))}
    building building2{box((547575.6095445156, 46.55604212250993), (547575.6098020077, 46.55622287408808))}
    park park1{box((547575.6087934971, 46.555986790273806), (547575.6092816591, 46.55660650809569))}
    bikePath bikePath1{
        var point1=(547575.6098583341, 46.55670241617381)
        var point2=(547575.6101962924, 46.55686656614495)
        line(point1, point2, 2)
    }
    river river1{
        var z=call sum(447575.6057786940, 100000.0000000002)
        bend((z, 46.56847937726347), (547575.6169366837, 46.56570595418568), 35)
    }
}
```

#### Izhod programa

Kot izhod se torej izpišejo prej omenjene `toString()` funkcije znotraj vsakega razreda sintaktičnega konstrukta.

```
{
  "type": "FeatureCollection",
  "features": [
       {
      "type": "Feature",
      "properties": {
        "marker-color": "#0317a7",
        "class": "mBajk"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          547575.6292748451,
          46.56272584156842
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "marker-color": "#0317a7",
        "class": "mBajk"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          547575.6413984299,
          46.55847668504357
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "marker-color": "#0317a7",
        "class": "mBajk"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          547575.6374716759,
          46.56169309108066
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "marker-color": "#716c39",
        "class": "bikeShed"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          547575.6470364332,
          46.55738483414326
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "marker-color": "#aa0004",
        "class": "bikeStand",
        "capacity": "5"      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          547575.6292104721,
          46.56103654662082
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "fill": "#545655",
        "class": "building"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              547575.6095901132,
              46.556309560855844
            ],
            [
              547575.6098207831,
              46.556309560855844
            ],
            [
              547575.6098207831,
              46.556451579303726
            ],
            [
              547575.6095901132,
              46.556451579303726
            ],
            [
              547575.6095901132,
              46.556309560855844
            ]
          ]
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "fill": "#545655",
        "class": "building"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              547575.6095445156,
              46.55604212250993
            ],
            [
              547575.6098020077,
              46.55604212250993
            ],
            [
              547575.6098020077,
              46.55622287408808
            ],
            [
              547575.6095445156,
              46.55622287408808
            ],
            [
              547575.6095445156,
              46.55604212250993
            ]
          ]
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "fill": "#447238",
        "class": "park"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              547575.6087934971,
              46.555986790273806
            ],
            [
              547575.6092816591,
              46.555986790273806
            ],
            [
              547575.6092816591,
              46.55660650809569
            ],
            [
              547575.6087934971,
              46.55660650809569
            ],
            [
              547575.6087934971,
              46.555986790273806
            ]
          ]
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "stroke-width": 2.0,
        "stroke": "#63475c",
        "class": "bikePath"
      },
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [547575.6098583341, 46.55670241617381],
          [547575.6101962924, 46.55686656614495]
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "stroke-angle": 35.0,
        "stroke": "#096ca2",
        "class": "river"
      },
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [547575.6057786942, 46.56847937726347], [547575.6118154521, 46.568934330817484], [547575.6169366837, 46.56570595418568]
        ]
      }
    }
  ]
}
```

#### Prikaz izhoda programa v orodju GeoJSON.io

![GeoJSON.io](https://github.com/MarkoRoskar/DigitalniDvojcek/blob/main/wiki_assets/geojson_io.PNG)