# GTA V Vehicle Categories & IDs List

**Official up-to-date list of all GTA V vehicles organized by category with vehicle IDs (hashes)**

## 📊 Statistics

- **Total Vehicles**: 665
- **Total Categories**: 24
- **Last Updated**: 2025-11-03

## 📁 File Structure

The `Vehicles.json` file contains vehicles organized by category in the following structure:

```json
{
  "categories": {
    "CategoryName": {
      "count": <number_of_vehicles>,
      "vehicles": [
        {
          "model": "VEHICLE_NAME",
          "hash": <vehicle_hash_id>
        }
      ]
    }
  },
  "total_vehicles": <total_count>,
  "total_categories": <category_count>
}
```

## 🚗 Vehicle Categories

- **Bicycle**: 7 vehicles
- **Boat**: 21 vehicles
- **Commercial**: 8 vehicles
- **Compact**: 12 vehicles
- **Coupe**: 14 vehicles
- **Emergency**: 24 vehicles
- **Helicopter**: 26 vehicles
- **Military**: 11 vehicles
- **Motorcycle**: 53 vehicles
- **Muscle**: 61 vehicles
- **Offroad**: 53 vehicles
- **Pickup**: 9 vehicles
- **Plane**: 36 vehicles
- **SUV**: 29 vehicles
- **Sedan**: 37 vehicles
- **Service**: 23 vehicles
- **Sport**: 67 vehicles
- **SportsClassic**: 38 vehicles
- **Super**: 47 vehicles
- **Trailer**: 22 vehicles
- **Train**: 7 vehicles
- **Truck**: 31 vehicles
- **Utility**: 3 vehicles
- **Van**: 26 vehicles

## 📝 Usage Example

### JavaScript/TypeScript
```javascript
const vehicles = require('./Vehicles.json');

// Get all vehicles in a category
const superCars = vehicles.categories.Super.vehicles;

// Find a vehicle by hash
const findVehicleByHash = (hash) => {
  for (const category in vehicles.categories) {
    const vehicle = vehicles.categories[category].vehicles.find(v => v.hash === hash);
    if (vehicle) return { ...vehicle, category };
  }
  return null;
};

// Get all vehicle hashes
const allHashes = Object.values(vehicles.categories)
  .flatMap(cat => cat.vehicles.map(v => v.hash));
```

### Python
```python
import json

with open('Vehicles.json', 'r') as f:
    vehicles = json.load(f)

# Get all vehicles in a category
super_cars = vehicles['categories']['Super']['vehicles']

# Find a vehicle by hash
def find_vehicle_by_hash(hash_id):
    for category, data in vehicles['categories'].items():
        for vehicle in data['vehicles']:
            if vehicle['hash'] == hash_id:
                return {**vehicle, 'category': category}
    return None

# Get all vehicle hashes
all_hashes = [v['hash'] for cat in vehicles['categories'].values() 
               for v in cat['vehicles']]
```

### FiveM Server Usage
```lua
-- Load vehicles data
local vehicles = json.decode(LoadResourceFile(GetCurrentResourceName(), 'Vehicles.json'))

-- Get all vehicles in a category
local superCars = vehicles.categories.Super.vehicles

-- Spawn a vehicle by hash
local vehicleHash = vehicles.categories.Super.vehicles[1].hash
CreateVehicle(vehicleHash, x, y, z, heading, true, false)
```

## 🔍 Vehicle Hash Format

Vehicle hashes are 32-bit signed integers that uniquely identify each vehicle model in GTA V. These hashes are used with native functions like:
- `CREATE_VEHICLE(hash, x, y, z, heading, ...)`
- `GET_VEHICLE_MODEL_FROM_NAME(hash)`
- `REQUEST_MODEL(hash)`

## 📦 Categories Overview

### Bicycle (7 vehicles)

- `BMX` (Hash: `1131912276`)
- `CRUISER` (Hash: `448402357`)
- `FIXTER` (Hash: `-836512833`)
- `SCORCHER` (Hash: `-186537451`)
- `TRIBIKE` (Hash: `1127861609`)
- ... and 2 more

### Boat (21 vehicles)

- `DINGHY` (Hash: `1033245328`)
- `DINGHY2` (Hash: `276773164`)
- `DINGHY3` (Hash: `509498602`)
- `DINGHY4` (Hash: `867467158`)
- `JETMAX` (Hash: `861409633`)
- ... and 16 more

### Commercial (8 vehicles)

- `CERBERUS` (Hash: `-801550069`)
- `CERBERUS2` (Hash: `679453769`)
- `CERBERUS3` (Hash: `1909700336`)
- `HAULER2` (Hash: `387748548`)
- `MULE4` (Hash: `1945374990`)
- ... and 3 more

### Compact (12 vehicles)

- `BLISTA` (Hash: `-344943009`)
- `BRIOSO` (Hash: `1549126457`)
- `DILETTANTE` (Hash: `-1130810103`)
- `DILETTANTE2` (Hash: `1682114128`)
- `ISSI2` (Hash: `-1177863319`)
- ... and 7 more

### Coupe (14 vehicles)

- `COGCABRIO` (Hash: `330661258`)
- `EXEMPLAR` (Hash: `-5153954`)
- `F620` (Hash: `-591610296`)
- `FACTION` (Hash: `-2119578145`)
- `FACTION2` (Hash: `-1790546981`)
- ... and 9 more

### Emergency (24 vehicles)

- `AMBULANCE` (Hash: `1171614426`)
- `BARRACKS` (Hash: `-823509173`)
- `BARRACKS2` (Hash: `1074326203`)
- `BARRACKS3` (Hash: `630371791`)
- `CRUSADER` (Hash: `321739290`)
- ... and 19 more

### Helicopter (26 vehicles)

- `AKULA` (Hash: `1181327175`)
- `ANNIHILATOR` (Hash: `837858166`)
- `BLIMP` (Hash: `-150975354`)
- `BLIMP2` (Hash: `-613725916`)
- `BUZZARD` (Hash: `788747387`)
- ... and 21 more

### Military (11 vehicles)

- `APC` (Hash: `562680400`)
- `BARRAGE` (Hash: `-212993243`)
- `CHERNOBOG` (Hash: `-692292317`)
- `HALFTRACK` (Hash: `-32236122`)
- `KHANJALI` (Hash: `-1435527158`)
- ... and 6 more

### Motorcycle (53 vehicles)

- `AKUMA` (Hash: `1672195559`)
- `AVARUS` (Hash: `-2115793025`)
- `BAGGER` (Hash: `-2140431165`)
- `BATI` (Hash: `-114291515`)
- `BATI2` (Hash: `-891462355`)
- ... and 48 more

### Muscle (61 vehicles)

- `BLADE` (Hash: `-1205801634`)
- `BTYPE2` (Hash: `-831834716`)
- `BUCCANEER` (Hash: `-682211828`)
- `BUCCANEER2` (Hash: `-1013450936`)
- `CHINO` (Hash: `349605904`)
- ... and 56 more

### Offroad (53 vehicles)

- `BFINJECTION` (Hash: `1126868326`)
- `BIFTA` (Hash: `-349601129`)
- `BLAZER` (Hash: `-2128233223`)
- `BLAZER2` (Hash: `-48031959`)
- `BLAZER3` (Hash: `-1269889662`)
- ... and 48 more

### Pickup (9 vehicles)

- `BISON` (Hash: `-16948145`)
- `BISON2` (Hash: `2072156101`)
- `BISON3` (Hash: `1739845664`)
- `BOBCATXL` (Hash: `1069929536`)
- `CONTENDER` (Hash: `683047626`)
- ... and 4 more

### Plane (36 vehicles)

- `ALPHAZ1` (Hash: `-1523619738`)
- `AVENGER` (Hash: `-2118308144`)
- `AVENGER2` (Hash: `408970549`)
- `BESRA` (Hash: `1824333165`)
- `BLIMP3` (Hash: `-307958377`)
- ... and 31 more

### SUV (29 vehicles)

- `BALLER` (Hash: `-808831384`)
- `BALLER2` (Hash: `142944341`)
- `BALLER3` (Hash: `1878062887`)
- `BALLER4` (Hash: `634118882`)
- `BALLER5` (Hash: `470404958`)
- ... and 24 more

### Sedan (37 vehicles)

- `ASEA` (Hash: `-1809822327`)
- `ASEA2` (Hash: `-1807623979`)
- `ASTEROPE` (Hash: `-1903012613`)
- `COG55` (Hash: `906642318`)
- `COG552` (Hash: `704435172`)
- ... and 32 more

### Service (23 vehicles)

- `AIRBUS` (Hash: `1283517198`)
- `AIRTUG` (Hash: `1560980623`)
- `BRICKADE` (Hash: `-305727417`)
- `BULLDOZER` (Hash: `1886712733`)
- `BUS` (Hash: `-713569950`)
- ... and 18 more

### Sport (67 vehicles)

- `ALPHA` (Hash: `767087018`)
- `BANSHEE` (Hash: `-1041692462`)
- `BESTIAGTS` (Hash: `1274868363`)
- `BLISTA2` (Hash: `1039032026`)
- `BLISTA3` (Hash: `-591651781`)
- ... and 62 more

### SportsClassic (38 vehicles)

- `ARDENT` (Hash: `159274291`)
- `BTYPE` (Hash: `117401876`)
- `BTYPE3` (Hash: `-602287871`)
- `CASCO` (Hash: `941800958`)
- `CHEBUREK` (Hash: `-988501280`)
- ... and 33 more

### Super (47 vehicles)

- `ADDER` (Hash: `-1216765807`)
- `AUTARCH` (Hash: `-313185164`)
- `BANSHEE2` (Hash: `633712403`)
- `BULLET` (Hash: `-1696146015`)
- `CHEETAH` (Hash: `-1311154784`)
- ... and 42 more

### Trailer (22 vehicles)

- `ARMYTANKER` (Hash: `-1207431159`)
- `ARMYTRAILER` (Hash: `-1476447243`)
- `ARMYTRAILER2` (Hash: `-1637149482`)
- `BALETRAILER` (Hash: `-399841706`)
- `BOATTRAILER` (Hash: `524108981`)
- ... and 17 more

### Train (7 vehicles)

- `FREIGHT` (Hash: `1030400667`)
- `FREIGHTCAR` (Hash: `184361638`)
- `FREIGHTCONT1` (Hash: `920453016`)
- `FREIGHTCONT2` (Hash: `240201337`)
- `FREIGHTGRAIN` (Hash: `642617954`)
- ... and 2 more

### Truck (31 vehicles)

- `BENSON` (Hash: `2053223216`)
- `BIFF` (Hash: `850991848`)
- `BOXVILLE` (Hash: `-1987130134`)
- `BOXVILLE2` (Hash: `-233098306`)
- `BOXVILLE3` (Hash: `121658888`)
- ... and 26 more

### Utility (3 vehicles)

- `CADDY3` (Hash: `-769147461`)
- `TRAILERLARGE` (Hash: `1502869817`)
- `TRAILERS4` (Hash: `-1100548694`)

### Van (26 vehicles)

- `BURRITO` (Hash: `-1346687836`)
- `BURRITO2` (Hash: `-907477130`)
- `BURRITO3` (Hash: `-1743316013`)
- `BURRITO4` (Hash: `893081117`)
- `BURRITO5` (Hash: `1132262048`)
- ... and 21 more


## 🛠️ Notes

- All vehicle hashes are official and up-to-date
- Duplicate entries have been removed
- Vehicles are sorted alphabetically within each category
- Categories are sorted alphabetically

## 📄 License

This vehicle list is compiled from official GTA V game data and is intended for use with FiveM servers and modding purposes.
