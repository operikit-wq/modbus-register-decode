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

### Modbus register decoding: four examples to check in 5 minutes

If a Modbus value looks plausible but does not match the device reading, check the data type, word order and scaling before changing the communication settings. These exercises use fictional register values only. Enter the values below in the offline decoder, using a factor of 1 and an offset of 0 unless otherwise specified.

| Test | Register 1 | Register 2 | Format and word order | Multiplier / offset | Expected raw → engineering value |
|---|---|---|---|---|---|
| Scaling and offset | `0x07D0` | — | UInt16 | 0.1 / −5 | 2000 → 195 |
| Signed measurement | `0xFE70` | — | Int16 | 0.01 / 0 | −400 → −4 |
| Word order | `0x0002` | `0x0001` | UInt32, register 1 high | 1 / 0 | 131073 → 131073 |
| Float32 | `0x4120` | `0x0000` | Float32, register 1 high | 1 / 0 | 10 → 10 |

**Try changing one setting at a time:**

- In the signed example, select UInt16 and reset the multiplier to 1: the same bits now represent 65136. A successful response does not guarantee a correct engineering value.
- In the word-order example, select “Register 2 = high word”: the raw result is 65538. Both values are valid integers; only the device's register map identifies the intended one.
- Compare the raw and scaled outputs. A scale factor converts the decoded value; it cannot correct an incorrect data type or word order.

If you have no register response at all, this tool cannot diagnose the transport: it neither sends requests nor connects to equipment. Check the authorized device documentation, address conventions, function code and communication settings in an appropriate test environment. This decoder supports word ordering, not every possible manufacturer-specific encoding or byte permutation.

**Next step:** already have the basic decoding right and want to practise diagnosing communication and register problems? The existing [Modbus troubleshooting lab – English edition](https://payhip.com/b/YEVMc) is a separate paid resource from OperiKit. The decoder and examples on this page remain free.

For an extended practical introduction, see [Build Industrial Apps with ChatGPT & Claude – Modbus TCP Guide + Python Starter Kit](https://payhip.com/b/bB8Ku). The paid guide includes a local Python lab, fictional register map, sample code and tests.

## Italiano

Scarica o clona il repository e apri `index.html` in un browser moderno. Non richiede installazione e funziona offline; non si collega a dispositivi, PLC o reti industriali.

- Inserisci valori decimali o esadecimali a 16 bit.
- Seleziona formato UInt16, Int16, UInt32, Int32 o Float32.
- Scegli l'ordine delle due word.
- Applica fattore di scala e offset.
- Visualizza byte e rappresentazione binaria.
- Prova gli esempi inclusi.

### Decodifica registri Modbus: quattro prove da fare in 5 minuti

Se un valore Modbus sembra plausibile ma non coincide con la lettura del dispositivo, verifica tipo di dato, ordine delle word e scala prima di cambiare i parametri di comunicazione. Gli esercizi utilizzano esclusivamente registri fittizi. Inserisci i valori nel decoder offline e, salvo diversa indicazione, imposta moltiplicatore 1 e offset 0.

| Prova | Registro 1 | Registro 2 | Formato e ordine delle word | Moltiplicatore / offset | Valore grezzo → ingegneristico |
|---|---|---|---|---|---|
| Scala e offset | `0x07D0` | — | UInt16 | 0.1 / −5 | 2000 → 195 |
| Misura con segno | `0xFE70` | — | Int16 | 0.01 / 0 | −400 → −4 |
| Ordine delle word | `0x0002` | `0x0001` | UInt32, registro 1 = word alta | 1 / 0 | 131073 → 131073 |
| Float32 | `0x4120` | `0x0000` | Float32, registro 1 = word alta | 1 / 0 | 10 → 10 |

**Cambia un solo parametro per volta:**

- Nella prova con segno seleziona UInt16 e riporta il moltiplicatore a 1: gli stessi bit rappresentano 65136. Una risposta corretta a livello di protocollo non garantisce un valore ingegneristico corretto.
- Nella prova dell'ordine delle word seleziona “Registro 2 = word alta”: il risultato grezzo diventa 65538. Entrambi sono interi validi; solo la mappa registri del dispositivo indica quale interpretazione usare.
- Confronta il risultato grezzo con quello ingegneristico. Il fattore di scala converte il valore decodificato, ma non corregge un tipo di dato o un ordine delle word errato.

Se non ricevi alcuna risposta dal dispositivo, questo strumento non può diagnosticare il trasporto: non invia richieste e non si collega ad apparecchiature. Verifica documentazione autorizzata, convenzione degli indirizzi, codice funzione e parametri di comunicazione in un ambiente di test adeguato. Il decoder gestisce l'ordine delle word, non tutti i possibili formati proprietari o scambi di byte.

**Passo successivo:** hai compreso la decodifica ma vuoi esercitarti nella diagnosi dei problemi di comunicazione e dei registri? Il [Laboratorio di troubleshooting Modbus – edizione italiana](https://payhip.com/b/Xbph4) è una risorsa a pagamento già disponibile di OperiKit. Il decoder e gli esercizi di questa pagina rimangono gratuiti.

Per approfondire: [Sviluppare applicazioni industriali con ChatGPT e Claude – guida Modbus TCP](https://payhip.com/b/RyF1W), con laboratorio Python locale, mappa registri fittizia, codice di partenza e test.

## Tests / Test

With Node.js installed, run `node test-decoder.cjs`. No package installation is required.

## Important / Importante

This is an educational example using fictional values, not production control or safety software. Actual word order, scaling and the meaning of registers depend on the specific device documentation. Do not rely on this example for operational or safety decisions.

Esempio didattico, non software di controllo o sicurezza. Per dispositivi reali, consultare la documentazione ufficiale del costruttore.

Reference / Riferimento: [Modbus application protocol specification](https://www.modbus.org/docs/Modbus_Application_Protocol_V1_1b3.pdf).

OperiKit is an independent publisher, unaffiliated with the named technology vendors. / OperiKit è un editore indipendente, non affiliato ai produttori citati.

[OperiKit technical resources and services](https://payhip.com/OperiKit)
