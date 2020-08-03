
## Generating Client libs 

A [Protobuf File](https://api-docs.igdb.com/?shell#protobuf-file) is provided. See [conversion tool](https://api-docs.igdb.com/?shell#conversion-tool) for how to use the V3 API. 

### Typescript 

We use [stephenh/ts-proto: An idiomatic protobuf generator for TypeScript](https://github.com/stephenh/ts-proto) 
- generated types are "just data", along with encode/decode factory methods - see [example-types](https://github.com/stephenh/ts-proto#example-types) 

### Dart 

We use [protobuf/protoc_plugin](https://github.com/dart-lang/protobuf/tree/master/protoc_plugin) 


## CORS 

From [CORS for JS and Ionic – IGDB API v3 (3000) docs](https://api-docs.igdb.com/?shell#cors-for-js-and-ionic):
> This feature is not yet available. In the mean time where you can set up a [proxy server](https://stackoverflow.com/questions/25468100/simple-php-proxy-with-persistent-url), [Ionic](https://blog.ionicframework.com/handling-cors-issues-in-ionic/) also has a guide for this.

### Using a Proxy 

Dio has the ability to set a proxy in the underlying `HttpClient` however `dio.httpClientAdapter` is not a `DefaultHttpClientAdapter` when building for web and the replacement (`BrowserHttpClientAdapter`) does not seem to allow setting or modifying the underlying `HttpClient`. The below code works on desktop but not web: 

```Dart
(_dio.httpClientAdapter as DefaultHttpClientAdapter).onHttpClientCreate = (HttpClient client) {
   client.findProxy = (Uri uri) {
     // proxy all request to cloud function
     return 'PROXY https://us-central1-game-club-melbourne.cloudfunctions.net';
   };
};
```

[HttpClient class](https://api.dart.dev/stable/2.9.0/dart-io/HttpClient-class.html) has a [findProxy property](https://api.dart.dev/stable/2.9.0/dart-io/HttpClient/findProxy.html) 
- tried using dio to [set the proxy](https://github.com/flutterchina/dio#using-proxy) but doesn't seem to work on web 

#### With Cloud Functions 

Docs
- [HTTP Functions  |  Cloud Functions Documentation > Authentication and CORS](https://cloud.google.com/functions/docs/writing/http#authentication_and_cors)
- [Call functions from your app  |  Firebase](https://firebase.google.com/docs/functions/callable) 
- [Call functions via HTTP requests  |  Firebase](https://firebase.google.com/docs/functions/http-events) 

Answers 
- [javascript - Enabling CORS in Cloud Functions for Firebase - Stack Overflow](https://stackoverflow.com/questions/42755131/enabling-cors-in-cloud-functions-for-firebase) 

Examples
- [7kfpun/cors-proxy: CORS Proxy calls with Cloud Functions](https://github.com/7kfpun/cors-proxy) 
- [how to self-host an instance of cors-anywhere on firebase function · Issue #160 · Rob--W/cors-anywhere](https://github.com/Rob--W/cors-anywhere/issues/160)

Packages 
- [cloud_functions | Flutter Package](https://pub.dev/packages/cloud_functions)

#### With Firebase Hosting 

Specify URL that goes [via Firebase Hosting](https://firebase.google.com/docs/hosting/functions) so it's on the same domain as my app? 
- [Answer to: Avoid CORS preflight for Firebase callable function](https://stackoverflow.com/a/55369529/1992736) 

Can we [configure hosting behavior](https://firebase.google.com/docs/hosting/full-config) to provide a proxy? 

Different but related: [Avoid CORS preflight for Firebase callable function](https://www.thetopsites.net/article/58023292.shtml) 

##### Rewrite rules  

With rewrite rules, you can direct requests that match specific patterns to a single destination. For example, to direct all requests from the page /bigben on your Hosting site to execute the bigben function.
-- https://firebase.google.com/docs/hosting/functions#direct_requests_to_function 

## References
- [Protocol Buffers  |  Google Developers](https://developers.google.com/protocol-buffers) 



