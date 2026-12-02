# device-info

Displays the language, country, and currency of the Android or iPhone device
Node version: v22.19.0

## Install

To use npm

```bash
npm install device-info
````

To use yarn

```bash
yarn add device-info
```

Sync native files

```bash
npx cap sync
```

## API

<docgen-index>

* [`getInfo()`](#getinfo)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### getInfo()

```typescript

import { DeviceInfo } from '@luismiguelbravo/device-info';
import { Capacitor } from '@capacitor/core';

async getInfo() {
    if (Capacitor.isNativePlatform()){
        info = await DeviceInfo.getInfo();
    }
    return info;
};


getInfo() => Promise<{ language: string; country: string; currency: string; identifier: string; }>
```

**Returns:** <code>Promise&lt;{ language: string; country: string; currency: string; identifier: string; }&gt;</code>

--------------------

</docgen-api>
