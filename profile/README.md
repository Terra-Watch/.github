<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/terra-watch/dashboard/main/frontend/public/brand/logo-on-dark.svg">
  <img src="https://raw.githubusercontent.com/terra-watch/dashboard/main/frontend/public/brand/logo.svg" alt="TerraWatch" height="64">
</picture>

We forecast where forest fires are likely in India tomorrow, rank the ground a burning fire may reach next, and build lookout stations for places without phone signal. The people we build for are rangers and the control rooms that send them.

[Open the app](https://terra-watch-tawny.vercel.app) · [Download the forecast dataset](https://zenodo.org/records/23804432)

![Assam on 4 March 2025 in the app, with the forecast drawn over the terrain](https://raw.githubusercontent.com/Terra-Watch/.github/main/profile/images/forecast-assam-3d.jpg)

*Assam, 4 March 2025, from the archive. Of the 17 areas rated High or Extreme, 14 had a fire. Two areas with a fire had been rated lower.*

## Tomorrow's fires

Each area of forest, about 55 km across, gets one of four levels for the next day. We trained on 2019 to 2023 and tested on 2025:

| Level | Forecast chance | Had a fire in 2025 |
|---|---|---|
| Extreme | 60% or more | 81% |
| High | 30 to 60% | 42% |
| Moderate | 10 to 30% | 17% |
| None | under 10% | 0.7% |

A fire here means a satellite detection. The forecast runs every day for Tamil Nadu and Karnataka; other states can be seen on archived days.

## A fire that is already burning

![The outlook for a fire near Bommaganahalli, Karnataka, with the burned area hatched](https://raw.githubusercontent.com/Terra-Watch/.github/main/profile/images/spread-karnataka-night.jpg)

*Near Bommaganahalli, Karnataka, February 2025. The top band held 79% of the 6.2 km² that burned.*

The app ranks the ground within 8 km in three bands for the next one to two days. Over 244 test fires the top band held on average 66% of what burned, against 52% for the same area of nearest ground. In one fire out of five it held less than 30%. The outlook says where to look first. It does not say when the fire will arrive.

## Stations in the forest

A station measures smoke, temperature and humidity, listens for chainsaws and gunshots on the chip itself, and passes its reports from station to station by radio. This part is a prototype. The radio network works in simulation and has not been range-tested, and the sound model raises far too many false alarms to be used on its own.

## Where to find things

| Repository | Contents |
|---|---|
| [dashboard](https://github.com/Terra-Watch/dashboard) | The web app and its daily jobs |
| [wildfire-ignition-forecasting](https://github.com/Terra-Watch/wildfire-ignition-forecasting) | Next-day forecast: nine models, results, levels |
| [fire-spread-model](https://github.com/Terra-Watch/fire-spread-model) | Spread outlook: models and the check against what burned |
| [acoustic-ml](https://github.com/Terra-Watch/acoustic-ml) | Sound classifier |
| [node-firmware](https://github.com/Terra-Watch/node-firmware) | Station firmware and network simulation |
| [relay-firmware](https://github.com/Terra-Watch/relay-firmware) | Relay, and how to test the radios on real boards |
| [gateway-firmware](https://github.com/Terra-Watch/gateway-firmware) | Receiver that passes reports to the app |

If you have an ESP32 and an SX1278 radio, the most useful thing you can do is follow the [hardware test guide](https://github.com/Terra-Watch/relay-firmware/blob/main/TESTING.md) and tell us what happened.

The models only suggest. People decide what to check, whom to send and whom to warn.

Data: NASA FIRMS, ERA5-Land, NOAA GFS, Open-Meteo, MODIS, Sentinel-2, Copernicus DEM, ESA WorldCover, WorldPop. Maps © OpenStreetMap contributors.
