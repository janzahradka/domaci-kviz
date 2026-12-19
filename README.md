# Domácí kvíz

Kvízová hra v češtině pro dva hráče, každý na svém telefonu. Jeden telefon založí hru, druhý se připojí čtyřpísmenným kódem. Oba odpovídají na stejnou otázku a odpovědi soupeře se ukážou až při vyhodnocení.

- `index.html` – celá hra v jednom souboru (UI, otázky, knihovna MQTT.js 5.10.4).
- Zprávy mezi telefony běží přes veřejné MQTT brokery (broker.emqx.io a broker.hivemq.com současně), stejně jako u Karavan Hold'em. Stav hry drží telefon, který hru založil.
- Test proti lokálnímu brokeru: `index.html?broker=ws://127.0.0.1:8899`.
