# Spin wheel

A small static page: load or paste a list of names, set how many spins, spin. Each winner leaves the wheel. No data is stored or uploaded; the list stays in the browser tab.

Live: https://gapnapats.github.io/spin-wheel/

A launcher can open it with a list in the address fragment: `https://gapnapats.github.io/spin-wheel/#d=<base64 of a JSON array of strings>`. Browsers never send the fragment to the server, and the page removes it from the address bar after reading it.
