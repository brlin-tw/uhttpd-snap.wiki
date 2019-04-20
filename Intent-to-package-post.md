## Maintenance
* [Link to ITP post]()

## Intent to package: Snaps are universal Linux packages
Dear maintainer(s), 

[Snaps are universal Linux packages](https://snapcraft.io) that can be installed and run on many GNU+Linux distributions with ease.  I've been following the [Snapcrafters](https://forum.snapcraft.io/t/join-snapcrafters/1325) instructions and [have built a working snap on the Snap Store](https://snapcraft.io/uhttpd), you may try it by running the following commands after [installing snapd](https://docs.snapcraft.io/installing-snapd/6735):
 
    sudo snap install --channel=edge --devmode uhttpd
    sudo sh -c "printf '<h1>Hello uhttpd snap</h1>' > /var/snap/uhttpd/common/index.html
    xdg-open http://localhost:80

I'm also looking forward to working with you to make the packaging work upstream (if you're interested).  You may want to check out the current [packaging recipe](https://github.com/Lin-Buo-Ren/uhttpd-snap/blob/master/snap/snapcraft.yaml), the [documentation](https://docs.snapcraft.io)url, registering a developer account on the [Snap Store](https://snapcraft.io/store), and [get in touch with us](https://forum.snapcraft.io) to transfer the work under your control.

Thanks for your time and attention.