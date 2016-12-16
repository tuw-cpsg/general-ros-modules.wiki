# `dagobert`'s Network
Please do not change the basic networking settings (several students and employees use the rovers). However, you can propose and implement better solutions in consultation with Denise.

## Connect to `dagobert`

`dagobert` runs Ubuntu with ROS and provides an access point when started. Denise manages the accounts and connection details (SSID, fixed IP, personal username and password) -> contact for account creation.

Connect to `dagobert`'s SSID and ssh to the rover. Use a manual connection and select a static IP for your notebook if you want to run ROS nodes on multiple machines.

## Setup ROS network between your notebook and `dagobert`

It is more convenient to run your developed nodes on your own notebook and just start the Pioneer driver on the rover (communicate with the rover directly via ROS). This way you don't have to develop on the rover directly, i.e., you don't need an internet connection, you don't have to copy/pull code, the rover remains "clean", etc.

For that to work you need to be able to `ssh dagobert` and `ssh your-notebook` vice versa.

* Add `dagobert` to your `/etc/hosts` file and add `your-notebook` to the `/etc/hosts` of the rover.
* Add `dagobert` and your username to your ssh config, e.g. (you choose the ssh-key-pair by setting `IdentityFile .ssh/id_rsa`):
```
Host your-notebook
    HostName your-notebook
    User your-username-on-your-notebook
```
* Exchange ssh-keys such that you can ssh without password-prompt. Unfortunately, ROS connections can only be established with RSA keys ([known_hosts error](http://answers.ros.org/question/41446/a-is-not-in-your-ssh-known_hosts-file/)).
  * If you already connected to the rover, by default the ECDSA key is added to the `known_hosts` in `~/.ssh`. You have to remove these keys with `ssh-keygen -R "dagobert"` or `ssh-keygen -R "dagobert-ip-address"`.
  * Then copy your notebook's public key using rsa: `ssh-copy-id -i /path/to/id_rsa.pub -oHostKeyAlgorithms='ssh-rsa' dagobert`. You should be asked to verify the RSA fingerprint. If there occurs another warning you may have missed to delete a key in `known_hosts`.
  * The public key of your notebook should now be in the `.ssh/authorized_keys` file of your account on `dagobert`.
  * Add `PubKeyAuthentication yes` to the ssh config of `dagobert` in `.ssh/config`.
  * Perform the same for `dagobert` vice versa, i.e., generate a rsa-key on dagobert (`ssh-keygen -t rsa -b 4096` without password), call `ssh-copy-id` to `your-notebook`.

See also [ROS on multiple machines](http://wiki.ros.org/ROS/Tutorials/MultipleMachines) and [ROS network setup](http://wiki.ros.org/ROS/NetworkSetup).