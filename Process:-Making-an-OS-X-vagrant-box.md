# Process: Making an OS X Vagrant Box


## A: run OSX on OSX via VirtualBox (from the host)
Original guide is here: [https://ntk.me/2012/09/07/os-x-on-os-x/](https://ntk.me/2012/09/07/os-x-on-os-x/)

1. use the App Store to get the latest OSX installer

2. get the latest VirtualBox

3. `gem install iesd`

4. use VirtualBox to make a new VM:

    - Name: osx

    - Type: Mac OS X

    - Operating System Version: Mac OS X (64-bit)

    - File size: 128GB

5. change the VM's settings in VirtualBox:

    - System -> Enable EFI: checked

    - Display -> Video Memory: 128MB

    - Audio -> Enable Audio: unchecked

    - Ports -> Enable USB Controller: unchecked

6. `iesd -i /Application/Install\ OS\ X\ ... .app -o ~/Download/OSX.dmg -t BaseSystem`

7. `VBoxManage modifyvm osx --cpuidset 00000001 000306a9 00020800 80000201 178bfbff`

8. `VBoxManage modifyvm osx --vrde on`

9. run the VM, mounting ~/Download/OSX.dmg in the virtual optical drive


## B: configure guest VM with Vagrant conventions (from inside the VM)
Original guide is here: [https://docs.vagrantup.com/v2/boxes/base.html](https://docs.vagrantup.com/v2/boxes/base.html)

1. in the OSX installer, run Disk Utility from the Utilities menu

2. create a 1-partition layout; Options -> GUID

3. proceed with installation, targeting the partition you created

4. in Setup Assistant:

    - Location: Australia

    - Keyboard: US

    - skip iCloud and Apple ID options

    - create a "vagrant" user with "vagrant" password

    - Send diagnostics & usage data to Apple: disable

5. after boot, eject the installation media

6. System Preferences -> Desktop & Screensaver -> Screensaver -> Start after: Never

7. System Preferences -> Sharing

    - Computer name: vagrant

    - Remote Login: enabled

    - Remote Management: enabled; enable all Options

    - Remote Management -> Computer Settings: enable all; VNC password = vagrant

8. System Preferences -> Spotlight -> Bing Web Searches: disabled

9. System Preferences -> Energy Saver: everything set to Never

10. System Preferences -> App Store -> Automatically check for updates: disabled

11. System Preferences -> Users & Groups -> Login Options -> Automatic Login: Vagrant

12. Keychain Access -> Preferences -> Show keychain status in menu bar: enabled

13. `sudo visudo`
    - add: `%admin ALL=(ALL) NOPASSWD: ALL`

14. `sudo easy_install pip`

15. in a Safari Private Window, go to [https://developer.apple.com/xcode/](https://developer.apple.com/xcode/)

    - go to Download -> Additional Tools, and sign in

    - download and install Xcode

    - download and install Command Line Tools as appropriate

    - launch Xcode and agree to the EULA

16. `sudo pip install --upgrade ansible`

17. `mkdir ~/.ssh`

18. `curl  https://raw.githubusercontent.com/mitchellh/vagrant/master/keys/vagrant.pub > ~/.ssh/authorized_keys`

19. `chmod -R go-rwx ~/.ssh`

20. `crontab -e`
    - add: `*/10 * * * * sudo /usr/sbin/ntpdate -u time.apple.com`

21. shutdown the VM (from within)


## C: create vagrant box (from the host)
Original guide is here: [https://docs.vagrantup.com/v2/virtualbox/boxes.html](https://docs.vagrantup.com/v2/virtualbox/boxes.html)

1. `vagrant package --base osx`

This step takes 25 minutes on a MacBook Pro 2012.
