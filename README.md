# 📍 Planetary House Positions · VedAstro Ephemeris

![Two points show the fractional chart-house positions of Mars and Venus](./docs/example.png)

Find where a planet falls within a chart house or Gauquelin sector. Compare objects and observer locations.

**[Try the API builder ↗](https://vedastro.org/Swiss-Ephemeris-Planetary-House-Positions-Gauquelin-Sectors-Free-API-Builder.html)** · [Pick a scenario](#-pick-a-scenario) · [Run an example](#-run-an-example) · [Read a result](#-read-a-result)

## Where does a planet fall inside a house?

A cusp marks a house boundary. A fractional house position describes where a particular body sits within the chosen division. The calculation can account for the body’s ecliptic latitude, so comparing longitude alone with a list of cusps can give a different placement. [Swiss Ephemeris planetary house and sector positions](https://www.astro.com/swisseph/swephprg.htm#house-position-of-a-planet-swe_house_pos).

### Labelling a planet on a chart

Supply the chart time, observer coordinates, house system and target. A position of 3.5 places the body halfway through house three under that convention. For a Gauquelin study, store the sector method with the result so that geometric and rise/set-based assignments can be reproduced.

For a production integration, see [API pricing and key purchase options](https://vedastro.org/Developer-API-Pricing.html).

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py place-mars
```

**Node.js 22+**

```sh
npm ci
node run.cjs place-mars
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **Which house contains Mars in this chart?**
   Run `place-mars`. The whole-number part is the house number. The decimal part is its fraction through that house.

2. **Which house contains Venus in the same chart?**
   Run `place-venus`. Compare position with the Mars example while the chart stays the same.

3. **Which Gauquelin sector contains Mars?**
   Run `gauquelin-mars`. Read position as a sector number and fraction.

4. **Where does the Moon fall in this chart?**
   Run `place-the-moon`. Use the integer part of position for the house number.

5. **How does changing the observer to New York move Mars between houses?**
   Run `mars-in-new-york`. Keep the time fixed and compare its fractional house position.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 📊 Read a result

**Which house contains Mars in this chart?**

The whole-number part is the house number. The decimal part is its fraction through that house. Here is a shortened result from the live API. Decimals are rounded for readability.

```json
{
  "object": "Mars",
  "houseSystem": "Placidus",
  "position": 12.06036723
}
```

<details>
<summary>See the inputs for this request</summary>

The SDK calls `EphemerisHousePositions` with these inputs.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "latitude": 51.48,
  "longitude": 0,
  "houseSystem": "Placidus",
  "objectName": "Mars"
}
```

</details>

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java place-mars
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . place-mars
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart place-mars
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php place-mars
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)
