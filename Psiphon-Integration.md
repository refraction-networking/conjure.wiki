Building and testing with Psiphon before deployment. 

Pull the Psiphon-client-core into your `$GOPATH` because much of the client is written in Go and it will be expected to be in place. 

Psiphon Client Library (core) - [github repo](https://github.com/Psiphon-Labs/psiphon-tunnel-core)

Psiphon Android Code - [bitbucket repo](https://bitbucket.org/psiphon/psiphon-circumvention-system/src/tip/Android/?at=default)

Conjure ClientConfig - [ClientConfig](https://github.com/refraction-networking/gotapdance/blob/master/assets/ClientConf?raw=true)

Psiphon Conjure Config [DO NOT MAKE PUBLIC]- [conjure.config](https://gitlab.refraction.network/re/dark-decoys/snippets/2/raw)

Psiphon Embedded Java Values [DO NOT MAKE PUBLIC] - [EmbeddedValues.java](https://gitlab.refraction.network/re/dark-decoys/snippets/3/raw)

## ConsoleClient

#### Build the ConsoleClient

Conjure Code is vendored into the Psiphon application so 

**0.** Replace `vendor/github.com/refraction-networking/*` with the associated directories from the code to be tested.

**1.** Add Any `Dialer` options to `psiphon/common/tapdance/tapdance.go` as below:

```git
@@ -250,7 +250,9 @@ func Dial(
        manager := newDialManager(netDialer.DialContext)

        tapdanceDialer := &refraction_networking_tapdance.Dialer{
                TcpDialer: manager.dial,
+               DarkDecoy: true,
+               UseProxyHeader: true,
        }
 
        // If the dial context is cancelled, use dialManager to interrupt
```

**1.5** To enable Conjure debug logging make the following change in `vendor/github.com/refraction-networking/logger.go`

```git
@@ -23,5 +23,5 @@ func Logger() *logrus.Logger {
        logrusLogger.Formatter = new(formatter)
-        logrusLogger.Level = logrus.InfoLevel
+        logrusLogger.Level = logrus.DebugLevel

        // buildInfo const will be overwritten by CI with `sed` for test builds
```
**2.a** Add the ClientConf and any assets to `ConsoleClient/tapdance/` (i.e. roots, etc.)

Used when building ConsoleClient

**2.b** Compact the ClientConf down into `psiphon/common/tapdance/embedded_config.go`

Used when building the core library for inclusion in the Psiphon android app.

```sh
hexdump -ve '"\\\x" 1/1 "%.2x"' ClientConf > embeddedClientConf

# Alternatively, this has been added as a script:
./psiphon_digest_cc.sh $PATH_TO_ASSETS/ClientConf $PATH_TO_PSIPHON_CORE/psiphon/common/tapdance/embedded_config.go
```

Replace the hex embeddedClientConf var at **line 58** in `psiphon/common/tapdance/embedded_config.go`

**3.** Build the ConsoleClient

```sh
cd ConsoleClient
go build -a -v -race -tags "TAPDANCE"
```

#### Test the ConsoleClient

Use the Psiphon Conjure config linked at the top to test the application.

```sh 
./ConsoleClient -config conjure.config -formatNotices

curl -x 127.0.0.1:8080 https://refraction.network/
```

**NOTE:**: The ConsoleClient caches ClientConf in `ca.psiphon.PsiphonTunnel.tunnel-core/tapdance/tapdance/ClientConf` which can end up stale if the clientconf changes over builds. The ClientConf can just be replaced. Alternatively you can remove the entire `ca.psiphon.PsiphonTunnel.tunnel-core/` directory and it will pull the ClientConf from `embedded_config.go`. Also the data-store in this directory can become stale and you will end up using psiphon servers that are no longer active. Deleting the `ca.psiphon.PsiphonTunnel.tunnel-core/` directory will cause the ConsoleClient to pull the updated data-store. 

Configure Browser to use the proxy (http-proxy or SOCKSv5)

**SOCKSv5: 127.0.0.1:1080**

**HTTP Proxy: 127.0.0.1:8080**

## Android Application

#### Build Environment

There are two options for obtaining the psiandroid docker container for building the Psiphon Android app.

**A)**
Use the docker image maintained by @jmwample at [refraction/psiandroid](https://hub.docker.com/r/refraction/psiandroid)

**B)**
Build the Docker Image required for building the android client

```sh
# Docker May take a few minutes to build the image but this can be reused in future builds
cd MobileLibrary/Android
docker build --no-cache=true -t psiandroid .
```
#### Build the Library

**0.** Make the changes outlined in the Console Client Build Above.

**1.** Build the psiphon client library 

```sh
cd ../.. && \
  docker run \
  --rm \
  -v $(pwd):/go/src/github.com/Psiphon-Labs/psiphon-tunnel-core \
  psiandroid \
  /bin/bash -c 'cd /go/src/github.com/Psiphon-Labs/psiphon-tunnel-core/MobileLibrary/Android && ./make.bash "TAPDANCE"' \
; cd -
```

When this is done, the “ca.psiphon.aar” file in `psiphon-tunnel-core/MobileLibrary/Android` is the library.

#### Build the Android App

**0.** Build the library (see ^) and replace "ca.psiphon.aar" found in `Android/app/libs`.

**1.** Replace "EmbeddedValues.java.stub" in `Android/app/src/main/java/com/psiphon3/psiphonlibrary` with the "EmbeddedValues.java" linked at the top.

**2.** Apply the following change to `Android/app/src/main/java/com/psiphon3/psiphonlibrary/TunnelManager.java`:

```git
@@ -732,6 +732,9 @@
                 json.put("EgressRegion", egressRegion);
             }
 
+            json.put("TunnelProtocol", "TAPDANCE-OSSH");
+            json.put("DisableTactics", true);
+            
             if (tunnelConfig.disableTimeouts) {
                 //disable timeouts
                 MyLog.g("DisableTimeouts", "disableTimeouts", true);
```
**3.** Use Android Studio and import the project located in the /Android subtree and build the project.

#### Testing

**0.** Enable `Install Unknown Apps` in Settings and uninstall existing app before installing new version

**1.** Connect phone to computer to view TapDance logs via [adb logcat](https://developer.android.com/studio/command-line/logcat). Filter for the tag **GoLog** to see conjure specific logs.

```sh
adb logcat -s GoLog
```

Alternatively, install [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp) to view them directly on the phone. You can filter by tag **GoLog** as before.


## Customizing Configs:

**Conjure configs** can be customized using the `tools/clientconf.go` utility. Once compiled this allows for parse, printing, modification, and writing of the ClientConf.

```sh
go build -a . -o clientconf
./clientconf -f ../assets/ClientConf
./clientconf -help
```

**Psiphon's conjure.config** is under investigation. // TODO

**Embedded Java Values** 

NOTE: **MAINTAIN SECRET** this value is kept encrypted in the client github repo. Do not push an unencrypted version.

This file contains values specifically for the tapdance debug build. 

To re-encrypt the file when it changes:

1. Ask @jmwample for the password/key

2. Encrypt the file using the following
```
openssl enc -nosalt -aes-256-cbc -md sha512 -pbkdf2 -iter 1000 -pass pass:[PASSWORD] -p -in [INFILE] -out [OUTFILE] -A
```
4. Add to the client github for tracking