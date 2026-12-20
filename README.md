# OperiKit Modbus Register Decoder

A free, bilingual browser-based educational tool for interpreting fictional Modbus register values as unsigned/signed integers or IEEE 754 Float32. No installation or hardware required.

**[Italiano](#italiano)** · **[English](#english)**

## English

Download or clone this repository and open `index.html` in a modern browser. It works offline and does not connect to a PLC, industrial plant, or network.

- Input decimal or hexadecimal register values (0–65535).
- Choose UInt16, Int16, UInt32, Int32 or Float32.
- Select word order for paired registers.
- Apply multiplier and offset to calculate an engineering value.
- Inspect interpreted bytes and binary bits.
- Try the built-in examples for a negative signed value and swapped words.

For an extended practical introduction, see [Build Industrial Apps with ChatGPT & Claude – Modbus TCP Guide + Python Starter Kit](https://payhip.com/b/bB8Ku). The paid guide includes a local Python lab, fictional register map, sample code and tests.

## Italiano

Scarica o clona il repository e apri `index.html` in un browser moderno. Non richiede installazione e funziona offline; non si collega a dispositivi, PLC o reti industriali.

- Inserisci valori decimali o esadecimali a 16 bit.
- Seleziona formato UInt16, Int16, UInt32, Int32 o Float32.
- Scegli l'ordine delle due word.
- Applica fattore di scala e offset.
- Visualizza byte e rappresentazione binaria.
- Prova gli esempi inclusi.

Per approfondire: [Sviluppare applicazioni industriali con ChatGPT e Claude – guida Modbus TCP](https://payhip.com/b/RyF1W), con laboratorio Python locale, mappa registri fittizia, codice di partenza e test.

## Tests / Test

With Node.js installed, run `node test-decoder.cjs`. No package installation is required.

## Important / Importante

This is an educational example using fictional values, not production control or safety software. Actual word order, scaling and the meaning of registers depend on the specific device documentation. Do not rely on this example for operational or safety decisions.

Esempio didattico, non software di controllo o sicurezza. Per dispositivi reali, consultare la documentazione ufficiale del costruttore.

Reference / Riferimento: [Modbus application protocol specification](https://www.modbus.org/docs/Modbus_Application_Protocol_V1_1b3.pdf).

OperiKit is an independent publisher, unaffiliated with the named technology vendors. / OperiKit è un editore indipendente, non affiliato ai produttori citati.

[OperiKit technical resources and services](https://payhip.com/OperiKit)
