VZ Editor is a graphical user interface allowing editing and management of Casio VZ synthesizer patches.

Build instructions for Ubuntu

```
sudo apt install -y git build-essential libwxgtk3.0-dev libportmidi-dev
git clone --recurse-submodules https://github.com/riban-bw/vzeditor.git
cd vzeditor
make vzeditor
```
