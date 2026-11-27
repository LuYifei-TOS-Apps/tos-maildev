# MailDev for TOS 7

MailDev 3.0.0 captures development emails from a test application and displays them in a browser. Open MailDev in App Center or visit `http://NAS:19290`. Configure your test application to use SMTP on `NAS:19291`.

The first start creates `maildev.json` in `DockerAppData/maildev` on the selected volume. The NAS administrator can read this mode `0600` file. Use `webUser` and `webPass` for the browser prompt, and `incomingUser` and `incomingPass` for SMTP. The packaged ports use plain HTTP and SMTP for trusted development networks. Captured mail stays local by default. To change credentials, stop the app, update the file while preserving its permissions, and start the app again.

The service runs as UID and GID `1000`. Messages persist in the `mail` subdirectory. Back up the data directory, including its credential file, in storage restricted to administrators.

[Privacy policy](PRIVACY.md) · [Upstream documentation and MIT license](https://github.com/maildev/maildev/tree/maildev%403.0.0)
