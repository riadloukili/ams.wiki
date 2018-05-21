# Prerequisites

To get started with AMS, you'll need a Ubuntu 16.04 with Docker installed. If you're looking forward to hosting this in a server, I'd highly recommend using [DigitalOcean](https://m.do.co/c/c20e7f6943c3) or [Vultr](https://www.vultr.com/?ref=7356213) as they provide an option for servers with Docker preinstalled.

You'll also need to point six A records to your server's ip via your domain provider: (names could be different, of course)
  * monitor.<your_domain.tld>
  * docker.<your_domain.tld>
  * plex.<your_domain.tld>
  * deluge.<your_domain.tld>
  * sonarr.<your_domain.tld>
  * radarr.<your_domain.tld>

![A records needed](https://i.imgur.com/z8byauw.png)

***Note**: During the development phase, I used [DigitalOcean](https://m.do.co/c/c20e7f6943c3)... It's been great.*

# Installation

First, **SSH** to your server, and as **root** run the following commands:

```shell
cd ~
curl -s https://raw.githubusercontent.com/riadloukili/ams/master/ams > ams
chmod +x ams
./ams install
```

And answer all the input. It should be something similar to this:

![Shell output of the installation commands](https://i.imgur.com/YMyucCz.png)

At this point everything should be installed and in place, and you should be able to access your monitor domain.

![Monitor login](https://i.imgur.com/lSSmhOg.png)

And login with no issue.

![Monitor UI](https://i.imgur.com/dLTp1rS.png)

***P.S.** As you can see the SSL is automatically set up thanks to Traefik.*

# What's next?

Check how to configure the server [here](https://github.com/riadloukili/ams/wiki/Configuration-Guide).