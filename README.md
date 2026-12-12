# VedAstro Ephemeris · Planetary House & Sector Positions

Find an object's fractional house position or Gauquelin sector from its position in the sky. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-Planetary-House-Positions-Gauquelin-Sectors-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `place-mars` | Which house contains Mars in this chart? | The whole-number part is the house number. The decimal part is its fraction through that house. |
| `place-venus` | Which house contains Venus in the same chart? | Compare position with the Mars example while the chart stays the same. |
| `gauquelin-mars` | Which Gauquelin sector contains Mars? | Read position as a sector number and fraction. |

For the first scenario, the SDK calls `EphemerisHousePositions` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "latitude": 51.48,
  "longitude": 0,
  "houseSystem": "Placidus",
  "objectName": "Mars"
}
```

## Run it with an SDK

Run the commands from this repository. Replace `place-mars` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py place-mars
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs place-mars
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java place-mars
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . place-mars
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart place-mars
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php place-mars
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.
