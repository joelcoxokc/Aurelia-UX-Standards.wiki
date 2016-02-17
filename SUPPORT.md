#WKSupport

```javascript
export class WKPlatform {
  isIOS: Boolean;
  isOSX: Boolean;
  isAndroid: Boolean;
  isWindows: Boolean;
  version: String;    // current platform version
  name: String;       // current platform name <iphone | android | windows | osx>
}

export class WKBrowser {
  isChrome: Boolean;
  isFirefox: Boolean;
  isIE: Boolean;
  isOpera: Boolean;
  isSafari: Boolean;
  version: String;    // current browser version
  name: String;       // current browser name <chrome | firefox | ie | opera | safari>
}

export class WKDevice {
  isHandheld: Boolean;  // mobile or tablet
  isMobile: Boolean;
  isTablet: Boolean;
  isDesktop: Boolean;
}


export class WKSupport {
  platform = new WKPlatform();
  browser  = new WKBrowser();
  device   = new WKDevice();
}

```