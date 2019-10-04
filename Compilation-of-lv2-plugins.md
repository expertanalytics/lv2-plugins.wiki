Clone the repo
```
git clone ...
```

# Install requirements:

## for Linux

install lv2core and lv2-dev:
```
apt install lv2core lv2-dev
```

## for mac

Installation of lv2core is the same as for Linux.

When building and installing your own LV2 plugins and you need pkg-config installed. Run
```
brew update
brew install pkg-config
```


# Build and install using CMake
## Prerequisites:
Have pkg_config and lv2 installed on your computer.
## Building:
From the project root directory:
```shell
mkdir build
cd build
```
Then configure, build and install by running
```shell
cmake ..
make 
make install
```
The plugins are the installed where your LV2_INSTALL_DIR variable points to.
If LV2_INSTALL_DIR is not defined, it defaults to a new folder `plugins` in the build directory: `plugins/plugin_name.lv2`.

You can also pass it to cmake using the command
```shell
cmake -DLV2_INSTALL_DIR=<path/you/want> ..
```
replacing the previous cmake command.

## Default install locations for plugins 

All plugins found in folders defined by LV2_PATH should be found by LV2 plugin hosts.
```
echo $LV2_PATH
```
### Linux
The standard place to install plugins on Linux is `/usr/local/lib/lv2` or `/usr/lib/lv2`.
If the `$LV2_PATH` is not set make sure to set it to at least:
```
export LV2_PATH=/usr/lib/lv2:/usr/local/lib/lv2
```
Now the plugin should be available in Ardour, if not uncheck hidden checkbox in plugin search.

Installing without `-DLV2_INSTALL_DIR=/usr/local/lib/lv2` run:
```
sudo cp -r build/plugins/simple_delay.lv2 /usr/local/lib/lv2
```
or define it in the build process, see above.

###
The standard path to plugins on mac are:
```

```
Set the `$LV2_PATH` and the `$LV2_INSTALL_DIR` accordingly, see above.