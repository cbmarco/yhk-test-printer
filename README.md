# YHK BLE Test Printer

Experimental browser-based BLE diagnostic tool for the YHK-911C / X5 thermal printer. The protocol is based on the documentation in [reneezmp/yhk-ble-printer](https://github.com/reneezmp/yhk-ble-printer); compatibility with the YHK-911C is not yet verified.

## Usage

Open the web app over HTTPS in Chrome on Android, disconnect any other printer app, connect to the printer, and print the test pattern. Start with 56-byte packets and a 10 ms row delay; try 20-byte packets and 30 ms if necessary. Copy the diagnostic log if printing fails.

Images are processed locally. No backend is required.
