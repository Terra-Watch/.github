![TerraWatch. Where will India's forests burn next? A map of India with the forest that burns most often glowing brightest](https://raw.githubusercontent.com/Terra-Watch/.github/main/profile/images/banner.jpg)

**TerraWatch tells forest departments where fires are likely tomorrow and, once one is burning, which ground around it to check first.** It is one web app for rangers and control rooms, built on satellite detections, weather and seven fire seasons of India's forests.

### [Open the app](https://terra-watch-tawny.vercel.app) · [Get the dataset](https://zenodo.org/records/23804432) · [See the code](#the-code)

<table>
<tr>
<td width="25%" valign="top"><h3>81%</h3>of the areas we rated Extreme had a fire the next day, over the whole of 2025</td>
<td width="25%" valign="top"><h3>66%</h3>of what a fire went on to burn lay in our top band; the nearest ground of the same size held 52%</td>
<td width="25%" valign="top"><h3>17 states</h3>and seven years of daily data, free to download</td>
<td width="25%" valign="top"><h3>0 field trials</h3>so far. Every number here comes from archived data or simulation</td>
</tr>
</table>

## Tomorrow: which forests to watch

![Assam on 4 March 2025 in the app, with the forecast drawn over the terrain](https://raw.githubusercontent.com/Terra-Watch/.github/main/profile/images/forecast-assam-3d.jpg)

*Assam, 4 March 2025, from the archive. We rated 17 areas High or Extreme and 14 of them had a fire. Two areas with a fire had been rated lower.*

Every area of forest, about 55 km across, gets one of four levels for the next day. The models learned from 2019 to 2023. This is how the levels held up in 2025, a year they had never seen:

| Level | We said the chance was | A fire followed in |
|---|---|---|
| **Extreme** | 60% or more | **81%** |
| **High** | 30 to 60% | **42%** |
| **Moderate** | 10 to 30% | **17%** |
| **None** | under 10% | **0.7%** |

Many forests burn for days, so part of that is easy. Where nothing was burning yet, a fire followed in 60% of the Extreme areas; a forecast that knows only the fire history managed 48%.

## Today: where a burning fire goes next

![The outlook for a fire near Bommaganahalli, Karnataka, with the burned area hatched](https://raw.githubusercontent.com/Terra-Watch/.github/main/profile/images/spread-karnataka-night.jpg)

*Near Bommaganahalli, Karnataka, February 2025. Colours rank the ground, hatching shows what burned. The top band held 79% of the 6.2 km².*

The ground within 8 km is ranked in three bands for the next one to two days. We checked it on 244 fires of 2025. It beat the nearest-ground rule in 171 of them, lost in 45 and tied in 28. In one fire out of five the top band held less than 30% of the burn. The ranking says where to look first; it cannot say when the fire will arrive.

## Where there is no phone signal: stations that listen

A lookout station measures smoke, temperature and humidity, listens for chainsaws and gunshots on its own chip, and hands its reports from station to station by radio until they reach a gateway.

This part is a prototype. In simulation the network still delivers 98% of reports after relays fail. The sound model is the weak link: on forest recordings it raises hundreds of false alarms per hour, and our aim is one.

## How it fits together

![Satellite detections, weather and terrain feed the forecast and the spread outlook; stations report by radio through a gateway; everything meets in the app, where people decide](https://raw.githubusercontent.com/Terra-Watch/.github/main/profile/images/how-it-fits.jpg)

The models only suggest. A person decides what to check, whom to send and whom to warn.

## The code

| Repository | What you will find |
|---|---|
| [**dashboard**](https://github.com/Terra-Watch/dashboard) | The web app, its backend and the daily jobs |
| [**wildfire-ignition-forecasting**](https://github.com/Terra-Watch/wildfire-ignition-forecasting) | Nine models for tomorrow's fires, compared, and how scores become levels |
| [**fire-spread-model**](https://github.com/Terra-Watch/fire-spread-model) | The spread outlook, checked fire by fire against what burned |
| [**acoustic-ml**](https://github.com/Terra-Watch/acoustic-ml) | The sound classifier, including where it fails |
| [**node-firmware**](https://github.com/Terra-Watch/node-firmware) | The station: sensors, sound, radio routing and the network simulation |
| [**relay-firmware**](https://github.com/Terra-Watch/relay-firmware) | The relay, and a step-by-step guide for testing the radios |
| [**gateway-firmware**](https://github.com/Terra-Watch/gateway-firmware) | The receiver that hands station reports to the app |

## Start here

- **You work in a forest department:** [open the app](https://terra-watch-tawny.vercel.app). The forecast runs every day for Tamil Nadu and Karnataka; other states show archived days of 2025.
- **You study fire:** the [forecast dataset](https://zenodo.org/records/23804432) covers 7,148 forest cells in 17 states, 2019 to 2025, and the [notebooks](https://github.com/Terra-Watch/wildfire-ignition-forecasting/tree/main/notebooks) explain it from raw detections to model input. There are Zenodo records for the [spread](https://doi.org/10.5281/zenodo.25594857) and [sound](https://doi.org/10.5281/zenodo.25595011) work too.
- **You have an ESP32 and an SX1278 radio:** follow the [hardware test guide](https://github.com/Terra-Watch/relay-firmware/blob/main/TESTING.md) and tell us what happened. Real radio measurements are what the project lacks most.

<sub>A fire here means a satellite detection inside mapped forest boundaries. Small fires and fires under cloud are missed, so an empty map does not prove that nothing is burning. Data: NASA FIRMS, ERA5-Land, NOAA GFS, Open-Meteo, MODIS, Sentinel-2, Copernicus DEM, ESA WorldCover, WorldPop. Maps © OpenStreetMap contributors.</sub>
