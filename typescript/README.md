# NurApi TypeScript

Resources for using Nordic ID NUR UHF RFID readers from TypeScript and JavaScript, in the browser and in Node.js.

- [API and developer documentation](https://nordicid.github.io/nur_nurapi_typescript/): API reference and release notes
- [Samples](https://github.com/NordicID/nur_samples_typescript): browser and Node.js sample applications
- [Live demo](https://nordicid.github.io/nur_samples_typescript/): the browser sample, for Chrome or Edge

### Packages
The libraries are published on npm.

| Package | Description |
| --- | --- |
| [`@nordicid/nurapi`](https://www.npmjs.com/package/@nordicid/nurapi) | Core library |
| [`@nordicid/nurapi-web`](https://www.npmjs.com/package/@nordicid/nurapi-web) | Browser transports: Web Serial and Web Bluetooth |
| [`@nordicid/nurapi-node`](https://www.npmjs.com/package/@nordicid/nurapi-node) | Node.js transports: serial port and TCP |
| [`@nordicid/nurapi-update`](https://www.npmjs.com/package/@nordicid/nurapi-update) | Firmware update for Nordic ID devices |

Install the core library and the transports for your platform:

```bash
# Browser
npm install @nordicid/nurapi @nordicid/nurapi-web

# Node.js
npm install @nordicid/nurapi @nordicid/nurapi-node
```
