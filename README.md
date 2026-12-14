# Vehicle Builder

A TypeScript command-line program for practising classes: create a car, truck or motorbike, then start it, drive it, tow with it or pop a wheelie.

Coursework by Bryen Gatt, February to April 2025. The base `Vehicle` and `Car` classes came from the course starter. I added the truck and motorbike classes and their menu actions.

## Run it

Needs Node.js 18 or newer.

```bash
git clone https://github.com/PHTMGatt/08-Car-Truck-Motorbike.git
cd 08-Car-Truck-Motorbike
npm install
npm start
```

## How it is built

| Class | What it adds |
|---|---|
| `Vehicle` | Start, stop, speed, turn and reverse |
| `Car` | Four wheels |
| `Truck` | Towing, up to its towing capacity and never itself |
| `Motorbike` | Two wheels and a wheelie |
| `Cli` | The menu, built with Inquirer |

There are no automated tests.

## What I learned

- Sharing behaviour through a base class, and overriding only what differs.
- Using an interface (`AbleToTow`) for something only one kind of vehicle can do.
- Letting one list hold several types, then checking which one it is before towing.
