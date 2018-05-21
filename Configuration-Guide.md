# Did I miss something?
If you came from the installation guide, then no. Otherwise, make sure you visit the installation guide to fulfill a fully functioning server.

# Configuration

AMS comes with a lot of preconfigured stuff. But still, you will need to do some work to secure it or complete its setup.

## Configuration of Deluge

With Deluge, it's really easy. Just go to the deluge domain, and type the default Deluge password "*deluge*".

![Deluge UI](https://i.imgur.com/FHVJZPe.png)

To change password (it's **crucial** that you do), go to `Preferences -> Interface` and change the password.

**IMPORTANT** You also have to go to `Preferences -> Plug-ins` and activate the `Labels` plug-in.

And that's it with Deluge, it's all ready now.

## Portainer

Protainer is a UI that allows you to visualize what's going on under the hood in Docker, you'll be able to see all the pulled images, created volumes, running containers...

Its setup is also easy, all you need to do is go to Portainer domain:

![Portainer UI](https://i.imgur.com/a0NjuQz.png)

Create an admin account and choose the `Local` option

![Portainer setup](https://i.imgur.com/nebOGnC.png)

And connect. Make sure to go after logging in to `Images` to delete any unused images.

![Portainer Images](https://i.imgur.com/9Uq6cJU.png)

## Sonarr and Radarr

Sonarr and Radarr don't require any complex setup, it's quite straightforward... You'll just have to download to the volume `/media`, and when linking them with Deluge, use `deluge` as hostname.

## Plex

Now to the tricky one, Plex.

Plex can be tricky because they only allow you to configure it from your localhost (but you can still access it from everywhere). The solution for that matter is to link our computer's localhost with the server's localhost through SSH.

To fulfill this you should run the following command from your computer:

```shell
ssh root@<server_ip> -L 32400:localhost:32400
```

Now your local localhost:32400 is connected to the remote localhost:32400 (pretty neat, huh?)

So, all you have to do is go to `http://localhost:32400/web/index.html` and set up Plex like you normally would.

![Plex UI in localhost](https://i.imgur.com/1z8fHre.png)

After signing in and giving you server a name, click on add `Add Library` and add a `Movies` library and link it to `/media/movies`

![Plex Movies Library](https://i.imgur.com/x70zNb4.png)

The libraries should be linked as follows:
  * `Movies Library -> /media/movies`
  * `TV Shows Library -> /media/tv`
  * `Music Library -> /media/music`

Afterwards, it should look something like this:

![Plex Libraries set up](https://i.imgur.com/4P14znt.png)

And, at the end, you can click on `Finish` and exit the current tab. And of course access Plex again but this time from the domain you choose in the install process.

![Plex UI](https://i.imgur.com/zIMOQSE.png)

And that concludes the configuration.

# What's next?

I don't know... You can start downloading movies and stuff, I mean isn't that the whole point of all of this.

Enjoy and stay **awesome** 😄 