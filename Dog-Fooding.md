# Dogfooding Instructions

Alright all, it's time for some dogfooding. I'm going to include some instructions to get started.
Below are the links for downloading different methods of testing the Conjure client. The download
links coming from s3 will be live for the next two weeks. Feel free to add any issues to the
[gotapdance github](https://github.com/refraction-networking/gotapdance) and contact us over slack
or email with any questions.

## Psiphon Android:

I've included two versions of the apk and psiphon library, the only difference between the two
is the clientconf compiled into it. `full` includes all of the decoys from the placement
scripts (plus some v6 decoys), while `dev` includes only a handfull of hosts. Every decoy in dev
will route past the currently running station, where a significant number of the decoys from
full may not. They should both function properly, it may just take a bit longer (a few seconds)
to connect when using full.

### Full

[ca.psiphon.aar]( https://refraction-networking.s3.amazonaws.com/refraction-networking/gotapdance/conjure-full/ca.psiphon.aar?AWSAccessKeyId=AKIA3EAUK52B5I72NMW6&Signature=%2FO84mMJjAJY9SVxuT59Ds2lEnkA%3D&Expires=1575911604)

[PsiphonAndroid-CJ-debug.apk]( https://refraction-networking.s3.amazonaws.com/refraction-networking/gotapdance/conjure-full/PsiphonAndroid-CJ-debug.apk?AWSAccessKeyId=AKIA3EAUK52B5I72NMW6&Signature=LgHKMHQ5KY%2BKx%2BabBIrgKuQ4aVU%3D&Expires=1575911603)

### Dev

[ca.psiphon.aar](https://refraction-networking.s3.amazonaws.com/refraction-networking/gotapdance/conjure/ca.psiphon.aar?AWSAccessKeyId=AKIA3EAUK52B5I72NMW6&Signature=hL0D88pRLuKdhGxFIAg15MEmytc%3D&Expires=1575911736)

[PsiphonAndroid-CJ-debug.apk](https://refraction-networking.s3.amazonaws.com/refraction-networking/gotapdance/conjure/PsiphonAndroid-CJ-debug.apk?AWSAccessKeyId=AKIA3EAUK52B5I72NMW6&Signature=AbtlGw6F%2FkablG6KWORoTsq1eDs%3D&Expires=1575911735)

### Run

* Enable **Install unknown apps** in Settings

* Uninstall existing app before installing new version

* Connect phone to computer to view TapDance logs via [adb logcat](https://developer.android.com/studio/command-line/logcat)
or use the android app [Logcat reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp) filtered by
`GoLog` as before.

```sh
adb logcat -s GoLog
```

## Psiphon ConsoleClient:
[ConsoleClient-cj-linux]( https://refraction-networking.s3.amazonaws.com/refraction-networking/gotapdance/conjure/ConsoleClient-cj-linux?AWSAccessKeyId=AKIA3EAUK52B5I72NMW6&Signature=eT0vi%2FxRVMJYWI3XP4jyAFa5S0w%3D&Expires=1575911735)

[ConsoleClient-cj-osx]( https://refraction-networking.s3.amazonaws.com/refraction-networking/gotapdance/conjure/ConsoleClient-cj-osx?AWSAccessKeyId=AKIA3EAUK52B5I72NMW6&Signature=7YowrpXjufcx5PSsg6jI78Un%2FM4%3D&Expires=1575911736)

To run this you will need psiphon's tapdance.config file, a clientconf, and the roots file from [conjure assets](https://github.com/refraction-networking/gotapdance/tree/conjure/assets).

```sh
# start the proxy
chmod +x ConsoleClient-{linux,osx}
./ConsoleClient-{linux,osx} -config tapdance.config -formatNotices

# test the connection
curl -x 127.0.0.1:8080 https://refraction.network/
```

Then, configure your browser to use either

**SOCKSv5: 127.0.0.1:1080**

**HTTP Proxy: 127.0.0.1:8080**

## Conjure CLI:

[dev clientconf](https://github.com/refraction-networking/gotapdance/raw/conjure/assets/ClientConf)

[full clientconf](https://github.com/refraction-networking/gotapdance/raw/conjure-full/assets/ClientConf)

[cli-linux](https://refraction-networking.s3.amazonaws.com/refraction-networking/gotapdance/conjure/cli-linux?AWSAccessKeyId=AKIA3EAUK52B5I72NMW6&Signature=gxmX%2B%2BLWQJeJ%2F%2Bd04DBzMnx0a2A%3D&Expires=1575911734)

[cli-osx](https://refraction-networking.s3.amazonaws.com/refraction-networking/gotapdance/conjure/cli-osx?AWSAccessKeyId=AKIA3EAUK52B5I72NMW6&Signature=e5QkS9eTg6WJewpUo5MjAA6Ijag%3D&Expires=1575918188)

This cli creates a minimal connection to the conjure station. To run this you will need a
clientconf and the roots file from
[conjure assets](https://github.com/refraction-networking/gotapdance/tree/conjure/assets). You can again
choose to use either the dev or full clientconf by replacing the 'ClientConf` file in the assets directory.

This does not test the integration with Psiphon but it might be useful for debugging purposes.

```sh
# start the proxy
chmod +x cli-{linux, osx}
./cli-{linux, osx} -connect-addr="<destination:port>" -debug

# Connect locally to browse to <destination:port>
openssl s_client -connect 127.0.0.1:10500

# alternatively open a proxy connection over conjure to <destination:port>
#  - make sure the `connect-addr` is a server that you have ssh access to
ssh -D 1080 -q -C -N user@127.0.0.1 -p 10500
```
